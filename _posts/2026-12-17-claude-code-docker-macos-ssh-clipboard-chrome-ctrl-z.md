---
layout: post
title: "Claude Code in Docker on macOS: SSH, the clipboard, Chrome, and Ctrl+Z"
tags: [ai, macos, linux, programming]
description: "How I run Claude Code in a Debian container on my Mac: the same paths on both sides, token-gated socat bridges back to the Mac for SSH, the clipboard, Chrome and arbitrary commands, a managed CLAUDE.md that tells Claude how to use them, Patchright for browsing, and making Ctrl+Z work through docker exec."
---

Running `claude` no longer runs Claude Code on my Mac :-).

Instead, `claude` in the terminal now gives me a session inside a Debian Docker container with approximately full filesystem and network access, and `claude-secure` gives me one inside a throwaway container that can only see the current folder.

The "catch" is that I actually want Claude to do things on my Mac, like use my SSH keys/agent (yes, yes, I know), access my clipboard, use Chromium, and so on. Most of this post is talking about getting those things to work from inside the container, and telling Claude how to use them.

Obviously, `claude` is not a sandbox! It mounts my whole home folder read-write, it can talk to Docker, and it has a command that runs anything on the Mac. This isn't being done for security purposes, and I'm not completely certain how secure `claude-secure` is, either (but it seems "good enough" to interact with untrusted code/repositories).

## bash alias

`claude` is a bash function. It starts (or reuses) a container called `claude-vm`, then runs `docker exec -it` into it:

```bash
local -a run=(
  --init --restart unless-stopped --network host --user node
  -e HOME="$HOME" -e TZ="$tz" -e CLAUDE_DOCKER_DIR="$d"
  -v "$HOME:$HOME"
  -v /private/tmp:/tmp -v /private/tmp:/private/tmp
  -v /private/var/folders:/var/folders -v /private/var/folders:/private/var/folders
  -v /Volumes:/Volumes
  -v /var/run/docker.sock:/var/run/docker.sock
  -v claude-home:/home/node
)
```

My home folder is mounted at the same path, `/Users/jrogers`, and the container user's `HOME` is that path too. `/tmp`, `/private/tmp`, `/var/folders` (i.e. `$TMPDIR`) and `/Volumes` are mounted at the same paths, too. Doing this ensures that any path Claude prints works in my Mac terminal, a path the Mac hands back exists inside the container, and Claude's per-project session history in `~/.claude/projects` is keyed by the same folder names whether Claude ran on the Mac or in the container, so `claude --resume` also works.

`/home/node` is the Docker volume. It holds the Claude install itself, plus npm, pip, Go and Cargo installs (`NPM_CONFIG_PREFIX`, `PYTHONUSERBASE` and friends point there), so Linux builds installed with those don't end up in my Mac's home folder, and they survive the container being recreated.

The image is `node:22-bookworm` (TBD whether to upgrade) with `gh`, the Docker CLI, `socat`, `gnupg`, `iptables`, `ripgrep`, `clangd`, the TypeScript and Pyright language servers, two browser MCP servers and Claude itself. Its tag is a hash of the Dockerfile and the scripts it copies in, plus today's date, and the date is also passed as a build argument so the package layer is rebuilt once a day. If today's image doesn't exist yet but an older build of the same files does, `claude` uses the old one and builds the new one in the background (I have a need for speed!)

The container carries a label with a hash of the image tag and the run arguments. When that changes, `claude` recreates the container, but only when no session is running in it; otherwise it prints `claude-docker: update waits until every session in claude-vm has exited` and carries on. When the last session exits, the container is stopped. Starting it again takes about 90ms (and stopping it about 25ms), so nothing is lost by stopping the container and re-starting it later.

Environment variables from my Mac's shell aren't passed into the container automatically, so `claude` also gives `docker exec` a list of the ones that Claude should see:

```bash
local -a env=(
  -e TERM -e COLORTERM -e TERM_PROGRAM -e TERM_PROGRAM_VERSION
  -e LC_TERMINAL -e LC_TERMINAL_VERSION -e LANG
  -e ANTHROPIC_API_KEY -e CLAUDE_DOCKER_UPDATE -e CLAUDE_DOCKER_SESSION="$id"
  -e ANTHROPIC_BASE_URL -e ANTHROPIC_AUTH_TOKEN -e ANTHROPIC_MODEL -e CLAUDE_CODE_SUBAGENT_MODEL
  -e ANTHROPIC_DEFAULT_OPUS_MODEL -e ANTHROPIC_DEFAULT_SONNET_MODEL -e ANTHROPIC_DEFAULT_HAIKU_MODEL
)
```

`-e` with only a name takes the value from my shell (and is ignored if it isn't set), so something like `ANTHROPIC_MODEL=... claude` works the same way as it did on the Mac. They're passed to each session rather than to the container itself, so changing one doesn't mean recreating the container, and two sessions can use different values at the same time. `claude-secure` only gets `TERM` and friends, so none of the `ANTHROPIC_*` variables work there.

## Bridges back to the Mac

Docker Desktop makes the Mac's `127.0.0.1` reachable from containers as `host.docker.internal`. The `claude` function starts four `socat` listeners on the Mac, bound to `127.0.0.1`:

| Port | What it reaches |
|---|---|
| 47821 | the Mac's GPG agent (its restricted "extra" socket) |
| 47822 | the Mac's SSH agent |
| 47823 | a helper script: the clipboard, opening links, Chrome, and running commands |
| 47825 | the same helper, but it only accepts clipboard copies and needs no token (for `claude-secure`) |

Anything on the Mac, and any container under Docker Desktop, can connect to those ports. So every connection to the first three has to start with a token: 32 random bytes in `~/.config/claude-docker/state/token`, created on first use, which the container can read because it shares my home folder (`claude-secure` doesn't, so it only gets the copy-only port.) The check in front of the agents is five lines:

```bash
#!/bin/bash
d=$(cd "$(dirname "$0")" && pwd)
IFS= read -r token || exit 0
[[ -n $token && $token == "$(cat "$d/state/token")" ]] || exit 0
exec socat - UNIX-CONNECT:"$1"
```

### SSH and GPG

Inside the container, the init script creates `$SSH_AUTH_SOCK` with `socat UNIX-LISTEN:...,fork`, and every connection runs a tiny script that sends the token and then pipes the rest to port 47822. No agent runs in the container, but `ssh`, `git` and `gh` all work, and the Mac's agent is the one that asks for confirmation if a key needs it (I don't like the idea of typing in my keys' passphrases inside Docker or Claude itself; however, the key files in `~/.ssh` are still readable from the container, like everything else in my home folder.) GPG works the same way.

My `~/.ssh/config` uses `ControlMaster` with sockets in `~/.ssh/control`, which is shared between my Mac and the container. The Linux `ssh` sees a socket file that the Mac's `ssh` created through the mount, but it can't connect to it, so it treats it as stale and deletes it, and then fails to create its own. In the container, I changed `/usr/bin/ssh` to be diverted to a wrapper that turns `ControlMaster` off, so `scp` and `sftp` (which call `ssh` by that full path) use the wrapper too.

### Running commands on the Mac: `mac`

`mac` runs a command on the Mac, in the same folder, and exits with its status:

```console?prompt=$,#
$ uname -s
Linux
$ mac uname -s
Darwin
$ mac 'sw_vers -productVersion'
26.7.3
$ mac defaults read -g AppleInterfaceStyle
Dark
$ echo x | mac 'wc -c'
2
$ cd /home/node && mac pwd
mac: /home/node does not exist on the Mac
```

The protocol is the token, then `run <stdin size> <folder>`, then the command base64-encoded on one line, then exactly that many bytes of stdin. A single argument is shell code that the Mac expands; more than one argument is a program and its arguments, quoted with `printf %q`. On the Mac, the helper writes the command to a temporary file, `cd`s into the same folder (which normally exists, because the paths are identical), and runs it with a login bash, so it gets my normal `PATH`. It runs in its own process group, and a watcher kills that group when the connection closes, so Ctrl+C or a timeout in the container stops the command on the Mac too. The last line of output is `__CLAUDE_DOCKER_EXIT__<status>`, which `mac` strips off and turns into its own exit status.

That's a lot of trust to hand out, and it's deliberate: anything the Mac can do, Claude in `claude-vm` can do, and the rule that changing the Mac needs my OK lives in Claude's instructions, not in the code.

### The clipboard and links

A single script, `claude-docker-host`, is installed under the names `pbcopy`, `pbpaste`, `xclip`, `xsel`, `wl-copy`, `wl-paste`, `xdg-open` and `open` in the Docker instance, and works out what to do from the name it was called by. Claude on Linux pastes an image by asking `xclip` (or `wl-paste`) which types the clipboard holds and then for `image/png`; the helper answers both from the Mac with `osascript` (`clipboard info`, and `the clipboard as «class PNGf»`). `BROWSER` is set to `xdg-open`, which ends up as `/usr/bin/open` on the Mac, but only for `http` and `https` URLs (for anything else, there's `mac open`). That's how Claude's login page opens in my Mac's browser, for example.

When originally working on this, my first copy of `pbcopy` simply sent `copy`, then the data, then closed the connection. However, I found that `pbcopy` on the Mac side wouldn't complete in time, so old data was copied. So now the container sends `copy <size>`, the Mac reads exactly that many bytes into `pbcopy`, and replies with `ok`, and the container's `pbcopy` only returns once it gets that reply.

## Telling Claude about all of this

From inside of the container, all Claude sees is a Linux shell, and nothing in it says there's a Mac on the other end.

On Linux, Claude reads `/etc/claude-code/CLAUDE.md` as managed policy, and it's loaded into every session. The Docker image symlinks that path to `~/.config/claude-docker/CLAUDE.md`, which is on the shared home folder, so I can change the instructions without rebuilding anything. The instructions tell Claude that it's in Debian and not on macOS, that `sed`, `awk` and friends are GNU, which paths are shared, and how to use `mac`:

```markdown
`mac 'SHELL COMMAND'` or `mac PROGRAM ARG...` runs a command on the Mac, in the same folder, through a login bash, and exits with its status. Use it for anything only the Mac has (`chflags`, `defaults`, `launchctl`, `osascript`, Keychain, BSD tool flags, paths outside the mounts) before saying something can't be done from here. Changing the Mac's state still needs the user's OK.

- One argument is shell code that the Mac expands, so single-quote it: `mac 'echo $TMPDIR'`. Two or more arguments are a program and its arguments, quoted for you; the container expands any variables in them first. The container's environment is not passed on.
- stdin is sent when it is a pipe or a file (`echo x | mac pbcopy`, `mac 'bash -s' < script.sh`). It is read to the end before the command starts, so a never-ending pipe hangs. `mac -n` sends none; use it inside `while read` loops. Send big scripts through stdin, not as an argument.
```

I think the "before saying something can't be done from here" part matters more than anything else in that file. If I ask for a macOS setting to be changed from inside a Linux container, for example, the obvious answer is that it can't be done, and that line points Claude at `mac` instead. The same file says which of the two browser tools to use for what, and what's different in `claude-secure`. My own `~/.claude/CLAUDE.md` has notes about the Mac, and the container's instructions say that those notes describe the Mac, not the shell Claude is sitting in.

The `CLAUDE_DOCKER` environment variable is set in the image and `CLAUDE_DOCKER_SECURE` in `claude-secure`, so scripts and Claude can both tell where they are. The browser tools are registered as MCP servers by the session script, which adds `chrome` and `playwright` entries to `~/.claude.json` with `jq` if they're missing.

## Chrome, twice

Claude's browser is a real Chrome on the Mac, with its own profile in `~/.config/claude-docker/chrome-profile`. The helper's `chrome` command starts it with `--remote-debugging-port=9222` if nothing is listening on that port yet (it has to be a separate profile, because Chrome ignores `--remote-debugging-port` when it's started with the default profile.)

In the container, `claude-docker-chrome-connect` does the token handshake (which also makes sure Chrome is running), then becomes `socat - TCP:host.docker.internal:9222`. MCP servers want a URL rather than a command, so each wrapper starts a local listener on a free port that runs `claude-docker-chrome-connect` for every connection, and points its server at it. The listener is started with `setpriv --pdeathsig TERM`, so it dies with the MCP server (without it, every session will leave a `socat` behind.)

So, there are two MCP servers, because there are actually two jobs:

* `chrome` is Google's [chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) which is for DevTools work. Unfortunately, it makes it easy for websites to notice that you're probably not a real user: on [rebrowser's bot detector](https://bot-detector.rebrowser.net/), it fails `runtimeEnableLeak`, because it sends CDP's `Runtime.enable` and a page can notice. But sometimes that's fine! Sometimes we just want to open Chrome for local stuff, not on the internet.
* `playwright` is [Playwright MCP](https://github.com/microsoft/playwright-mcp) running on [Patchright](https://github.com/Kaliiiiiiiiii-Vinyzu/patchright), a patched Playwright that doesn't call `Runtime.enable` and runs its scripts in isolated worlds. This gets around many of the common detection techniques for non-human users.

Running Playwright MCP on Patchright is simple enough. `@playwright/mcp` is a thin wrapper around the MCP server that ships inside `playwright-core`, so two npm overrides swap out the whole thing:

```json
{
  "private": true,
  "dependencies": { "@playwright/mcp": "latest" },
  "overrides": {
    "playwright": "npm:patchright@latest",
    "playwright-core": "npm:patchright-core@latest"
  }
}
```

The cost of isolated worlds is that the tool's scripts can see the page's DOM but not its JavaScript variables, and it doesn't capture console messages; that's what the `chrome` tool is for, though. The `playwright` server also runs with `--isolated`, which gives each session its own fresh browser context and closes its tabs when the session ends. Without it, Playwright MCP adopts whatever tabs are already open in that Chrome and starts with the first one, which I found out when it navigated away from a half-filled form I had open (annoying!)

The helper also drops a file into the profile's `External Extensions` folder so that Chrome installs uBlock Origin Lite from the Web Store. Chrome asks before it enables an extension added that way, and a managed Chrome's policies can block it altogether, so this part depends on the machine, and you'll need to confirm installation at least once (and maybe more.)

## Ctrl+Z

Originally, pressing Ctrl+Z in Claude printed ``Claude Code is suspended. Run `fg` to bring it back``, and then nothing happened: my Mac shell never came back, and `fg` and Ctrl+C did nothing.

Our original `docker exec -it` puts the Mac's terminal in raw mode, so Ctrl+Z isn't turned into a signal on the Mac; it goes into the container as a byte. Claude Code reads it, restores the terminal, prints that message and sends itself `SIGTSTP`. But `docker exec` started Claude as the leader of a new session, with its parent outside the container. Nothing in its session is in a different process group to resume it, which makes its process group *orphaned*, and Linux discards `SIGTSTP`, `SIGTTIN` and `SIGTTOU` for orphaned process groups, so that nothing can stop a program that no shell would ever continue. So, Claude didn't stop, and it simply tore down its screen and was waiting for a `SIGCONT` that was never going to come, and the Mac had no idea anything had happened.

Fixing this was kind of difficult, and required three major changes. First, the session script no longer `exec`s Claude Code. It runs it under job control with `set -m`, so the script is a parent in the same session and the stop actually works. When Claude stops, the script asks the Mac to suspend the terminal job, then resumes Claude inside the container:

```bash
set +e -m
"$bin" "$@"
status=$?
resume() {
  [[ -n $(jobs -sp) ]] || return 0
  if [[ -n ${CLAUDE_DOCKER_TTY:-} ]]; then
    { printf '%s\nsuspend %s\n' "$(cat "$state/token")" "$CLAUDE_DOCKER_TTY" >&3; IFS= read -r -t 5 _ <&3; } 2>/dev/null 3<>/dev/tcp/host.docker.internal/47823
  fi
  fg >/dev/null
  status=$?
  resume
}
resume
exit "$status"
```

Oh and TIL: when a foreground job stops inside a loop, bash breaks out of the loop, which is what you want when you press Ctrl+Z on a loop in your interactive shell, and the opposite of what we want here. So, we use a recursive function instead of a `while`.

Second, the Mac has to suspend the right thing. The `claude` function passes its terminal's name in as `CLAUDE_DOCKER_TTY`, and the helper finds that terminal's foreground process group and stops it, waiting until it really has:

```bash
"suspend /dev/ttys"*)
  tty=${line#suspend /dev/}
  [[ $tty =~ ^ttys[0-9]+$ ]] || exit 0
  pgid=$(ps -o tpgid= -t "$tty" | awk 'NR == 1 {print $1}')
  [[ $pgid =~ ^[1-9][0-9]*$ ]] && kill -TSTP -- "-$pgid" 2>/dev/null || exit 0
  for _ in $(seq 40); do [[ $(ps -o stat= -p "$pgid") == T* ]] && break; sleep 0.05; done
  echo ok ;;
```

My shell prints `[1]+ Stopped` and gives me the prompt back. Meanwhile, Claude is already running again in the container; its output waits in Docker until I resume it.

Third, `fg` on the Mac has to work. When a job stops, bash puts its own terminal settings back, and nothing switches raw mode on again when you `fg` it: bash doesn't, and the Docker CLI doesn't do it on `SIGCONT` either (is that a bug? not sure.) So `docker exec` runs in the background of a subshell that switches raw mode back on. A trapped signal interrupts `wait`, hence the (ugly) loop:

```bash
_claude_docker_attach() {
  local name=$1 id=$2 saved= cut= p s; shift 2
  if [[ -t 0 && -t 1 ]]; then
    saved=$(stty -g 2>/dev/null)
    trap 'stty raw -echo -iexten 2>/dev/null; kill -WINCH "$p" 2>/dev/null' CONT
  fi
  trap 'trap "" HUP TERM INT; cut=143; kill "$p" 2>/dev/null' HUP TERM INT
  DOCKER_CLI_HINTS=false "$@" 0<&0 &
  p=$!
  while wait "$p"; s=$?; kill -0 "$p" 2>/dev/null; do :; done
  [[ -n $saved ]] && stty "$saved" 2>/dev/null
  docker exec "$name" claude-docker-end "$id" >/dev/null 2>&1 && docker stop "$name" >/dev/null 2>&1
  return "${cut:-$s}"
}
```

The `0<&0` is needed because bash points the stdin of a background command at `/dev/null` when job control is off, unless you redirect it yourself. The `SIGWINCH` makes the Docker CLI send the terminal's size again, in case the window was resized while the job was stopped. The `claude` function calls it as `( export GH_TOKEN=$gh_token; _claude_docker_attach "$name" "$id" "${cmd[@]}" )`, which is what you see in the `Stopped` line instead of a page of shell code. The second trap and the last three lines are about the end of a session, which is the next section.

I did not investigate whether `bg` or `disown` work, since it doesn't make much sense to ever want to do that.

## Closing the terminal

Killing a `docker exec` client doesn't kill what it started in the container, so closing the terminal window in the middle of a session would leave Claude running in `claude-vm` with nothing attached to it, and because a session was still running, the container was never stopped or updated either. The second trap in `_claude_docker_attach` is for that, and for `kill`, and for Ctrl+C when the terminal isn't in raw mode: it simply kills the Docker CLI and lets the function carry on instead of dying halfway. The function then puts the terminal settings back (since a Docker CLI that gets killed doesn't leave raw mode), and finally runs `claude-docker-end` in the container with the session's id:

```bash
#!/bin/bash
id=${1:?}
pids() { grep -lzxF "CLAUDE_DOCKER_SESSION=$id" /proc/[0-9]*/environ 2>/dev/null | cut -d/ -f3; }

if pids | grep -qxF "$(pgrep -f claude-docker-session)"; then
  kill -HUP $(pids) 2>/dev/null
  for _ in $(seq 50); do [[ -n $(pids) ]] || break; sleep 0.1; done
  kill -KILL $(pids) 2>/dev/null
fi
! pgrep -f claude-docker-session >/dev/null
```

`claude` passes that id in as `CLAUDE_DOCKER_SESSION`, and everything the session starts inherits it, so `pids` finds all of it in `/proc`. If the session script is still one of those processes, the session didn't end by itself, and all of them get a `SIGHUP`, then a `SIGKILL` five seconds later if they're still running. After a normal exit the session script is gone, and nothing is killed. The script succeeds when no session is left at all, and that's when the container is stopped.

## claude-secure

`claude-secure` is for code I don't really trust, and it has almost none of the functionality from above.

* It's a fresh `docker run --rm` every time, with only the current folder and a few config files mounted (a symlink in that folder that points somewhere else on the Mac is a dead link in the container, too; it was the first thought I had.)
* Its home folder is a volume named after a hash of the project's path, so each project has its own login and history, and one project can't read another's. My `settings.json`, `CLAUDE.md`, skills, `.gitconfig` files and `.npmrc` are mounted read-only, and the container notes are copied into `/etc/claude-code/`.
* The container starts as root only to set up `iptables`: loopback, DNS to Docker's resolver, and the copy-only helper port are allowed, and every private, link-local, carrier-grade NAT, multicast and reserved range is rejected, so it can reach the internet but not my network, the Docker host, or anything else on the Mac. IPv6 is turned off. The root part runs with a fixed `PATH`: the image's `PATH` starts with folders in the home volume, which the previous session could write to, so without that, root ran whatever `iptables` it found there. Then `setpriv` drops to the `node` user with no capabilities, an empty bounding set and `no_new_privs`.
* There's no `mac`, no SSH or GPG agent and no Chrome. `pbcopy` works, so Claude can still copy text out; nothing comes back in.

Since there's no way back to the Mac's terminal, Ctrl+Z resumes Claude straight away instead of freezing it.

What the sandbox can't protect is the project folder itself (obviously). It's read-write, so code running in the container can plant something in it that runs on the Mac later, like a git hook, a `core.fsmonitor` setting in `.git/config`, a changed build script, whatever.

## Checking it

`claude-docker-check` tests the whole thing, including that each port refuses a wrong token:

```console?prompt=$,#
$ claude-docker-check --chrome
ok    full-access container (HOME=/Users/jrogers)
[...]
ok    SSH agent has keys
ok    SSH login to GitHub
ok    gh logged in as MegaManSec
skip  GPG signing: no secret key in the Mac's gpg
ok    mac command
ok    mac command reads stdin
ok    mac command refuses a folder the Mac lacks
ok    Docker 29.10.1
[...]
ok    port 47821 refuses a wrong token
ok    port 47822 refuses a wrong token
ok    port 47823 refuses a wrong token
ok    port 47825 only takes copies
ok    Chrome on the Mac
[...]
```

By the way, sending `GET /json/version HTTP/1.0` through the relay to Chrome's DevTools port fails, because Chrome 159 doesn't answer an HTTP/1.0 request on that endpoint at all, and it also doesn't answer an HTTP/1.1 request if the client closes its sending side before the reply arrives, which is what the check used to do (`printf ... | socat`). So, the check now puts the relay behind a one-shot Unix socket and asks with `curl --unix-socket`.

## Odds and ends

* The container's login shells read my Mac's `~/.bash_profile` through the shared home folder, which presents a few problems. Two blocks in it are skipped when `CLAUDE_DOCKER` is set, because the SSH agent block would otherwise find the Mac's agent socket unusable, delete it through the mount and start an agent of its own, and the nvm block (which puts my default Node version on `PATH`) would load the Mac's builds of Node. The `claude` functions live in `~/.bash_profile.work`, which returns straight away on anything but macOS, so the container never gets a `claude` function shadowing the real one.
* Claude is installed into the `/home/node` volume on the first run. The autoupdater is off in the container, and the session script runs `claude update` at most once a day instead. `claude-secure` uses a copy built into the image.

Most of this work had to be done because things break when two machines quietly disagree about which process group a program runs in, when a clipboard copy is "finished", what a socket file on a shared folder actually is, and so on.

So, weird messages like "App Blocked" and "The following application has been blocked by your organization. This action has been logged, and IT Team has been notified. Please do not attempt to launch this application again." are no more!

