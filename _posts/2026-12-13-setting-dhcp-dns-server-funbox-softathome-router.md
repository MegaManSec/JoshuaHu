---
layout: post
title: "Setting the DHCP DNS server on a Funbox (SoftAtHome) router"
tags: [dns, networking]
description: "The Funbox web UI won't change the DNS servers it hands out over DHCP, and the obvious API parameter is read-only. The call the UI itself uses is not."
---

I am blessed to be using Orange's "Funbox" router, which is a SoftAtHome-based router that hands out its own address as the DNS server over DHCP. The web UI has no way to change this, and attempting to set it by writing to `DHCPv4.Server.Pool.default` through the JSON-RPC API at `/ws` failed with error 13, "Permission denied".

However, as it turns out, there *is* a way to set the DNS servers: it's just hidden from the UI. Well, either that, or this is a [mass assignment vulnerability](https://en.wikipedia.org/wiki/Mass_assignment_vulnerability) in the router.

In the router's admin panel you can set a few DHCP parameters: the Funbox's own IP address, the LAN subnet mask, and the first and last addresses of the pool. Notably, there's no field for the DNS servers. Saving those settings sends:

```http
POST /ws HTTP/1.1
Host: 192.168.1.1
Content-Type: application/x-sah-ws-4-call+json
Authorization: X-Sah <contextID>
X-Context: <contextID>
Cookie: SessionID=<sessionID>

{
  "service": "NetMaster.LAN.default.Bridge.lan",
  "method": "setIPv4",
  "parameters": {
    "Address": "192.168.1.1",
    "PrefixLength": 24,
    "DHCPEnable": true,
    "DHCPMinAddress": "192.168.1.10",
    "DHCPMaxAddress": "192.168.1.150"
  }
}
```

which succeeds. Note, the context ID is just a token retrieved during login and goes in both the `Authorization` and `X-Context` headers.

Luckily for us, we can simply add `"DNSServers": "1.1.1.1,1.0.0.1"` to the parameters, and the server happily sets them.

So, to change only the DNS and leave the rest of the LAN config alone, we first read the current values with `getIPv4`, swap in the new `DNSServers`, and send them all back with `setIPv4`:

```bash
set -eo pipefail
router=https://192.168.1.1
password='admin-password-here'
dns='1.1.1.1,1.0.0.1'

tmp=$(mktemp -d); trap 'rm -r -- "$tmp"' EXIT
printf 'Authorization: X-Sah-Login\n' > "$tmp/headers"

rpc() {
  jq -nc --arg s "$1" --arg m "$2" --argjson p "${3:-"{}"}" '{service:$s,method:$m,parameters:$p}' |
    curl -kfsS --max-time 10 -b "$tmp/cookies" -c "$tmp/cookies" -H "@$tmp/headers" \
      -H "Origin: $router" -H 'Content-Type: application/x-sah-ws-4-call+json' --data-binary @- "$router/ws"
}

ctx=$(rpc sah.Device.Information createContext \
  "$(jq -nc --arg p "$password" '{applicationName:"webui",username:"admin",password:$p}')" |
  jq -er .data.contextID)
printf 'Authorization: X-Sah %s\nX-Context: %s\n' "$ctx" "$ctx" > "$tmp/headers"

lan=NetMaster.LAN.default.Bridge.lan
cfg=$(rpc $lan getIPv4 '{"Name":"lan"}' |
  jq -c --arg d "$dns" '.data | {Address,PrefixLength,DHCPEnable,DHCPMinAddress,DHCPMaxAddress,LeaseTime,DNSServers:$d}')
rpc $lan setIPv4 "$cfg" | jq -c '{status,errors}'
rpc DHCPv4.Server getDHCPServerPool '{"id":"default"}' | jq -r .status.default.DNSServers
```

The script needs `curl` and `jq`. Set `password` and `dns`. A `status` of `null` with no `errors` means it worked.

It's not obvious to me how long these settings actually persist for (i.e. a reboot, firmware update, or an update pushed by Orange). So perhaps it's worth setting it periodically?
