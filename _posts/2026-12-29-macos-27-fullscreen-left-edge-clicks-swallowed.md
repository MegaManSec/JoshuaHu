---
layout: post
title: "macOS 27 swallows clicks on the leftmost pixel of fullscreen windows"
tags: [macos, firefox, browsers]
description: "On macOS 27, AppKit treats the outermost point of a fullscreen window as a resize handle and drops clicks there, so Firefox's back button stops working at the screen edge."
---

Since I upgraded to macOS 27, Firefox's back button no longer works when I click the left edge of the screen in fullscreen. The button lights up and even shows its tooltip, but clicking does nothing. Move a pixel or two to the right, and it works. In Chrome, it works fine.

Firefox deliberately pads the first toolbar button out to the window edge so that exactly this works as someone expects ([Fitts's law](https://en.wikipedia.org/wiki/Fitts%27s_law)). Firefox 155, which I used without problems a few months ago on macOS 26, has the same problem on macOS 27. So, what changed?

A tiny AppKit test app (with none of Firefox's code) shows the same problem: in fullscreen, `-[NSWindow sendEvent:]` receives the click at x < 1 and `hitTest:` finds the content view, but AppKit never delivers the event to it. When those points are hit, the private `_resizeDirectionForMouseLocation:` returns 4 (the left edge): AppKit still treats the outermost point of a fullscreen window as a resize handle, even though you can't resize a fullscreen window (since it's ... fullscreen). In a normal window, that resize area sits mostly outside the window, but in fullscreen, the window's edge is the screen's edge.

Hovering still works because Firefox does its own hit-testing for mouse moves (which I wonder about in relation to speed). Chrome isn't affected because in fullscreen, its toolbar lives in a separate overlay window that isn't resizable.

It's really Apple's bug though, but Firefox can work around it. So, if you remove `NSWindowStyleMaskResizable` while the window is fullscreen (and put it back in `windowWillExitFullScreen:` -- any later, and the window doesn't shrink back to its old size when leaving fullscreen), Firefox works.

A minimal reproducer, compiled with `swiftc edge.swift -o edge` and run `./edge`, opens a window in fullscreen and prints every click it receives. Clicks on the very left edge of the screen print nothing, because they are being treated as resizings. Run `./edge --fix` instead, and those clicks show up as `click at x = 0.0`.

```swift
import AppKit

let fix = CommandLine.arguments.contains("--fix")

class View: NSView {
  override var acceptsFirstResponder: Bool { true }
  override func mouseDown(with event: NSEvent) { print("click at x =", event.locationInWindow.x) }
  override func keyDown(with event: NSEvent) { NSApp.terminate(nil) }
}

class Delegate: NSObject, NSApplicationDelegate, NSWindowDelegate {
  let window = NSWindow(contentRect: NSRect(x: 200, y: 200, width: 800, height: 500),
                        styleMask: [.titled, .resizable], backing: .buffered, defer: false)

  func applicationDidFinishLaunching(_ notification: Notification) {
    window.contentView = View()
    window.makeFirstResponder(window.contentView)
    window.delegate = self
    window.makeKeyAndOrderFront(nil)
    NSApp.activate(ignoringOtherApps: true)
    window.toggleFullScreen(nil)
  }

  func windowDidEnterFullScreen(_ notification: Notification) {
    if fix { window.styleMask.remove(.resizable) }
  }

  func windowWillExitFullScreen(_ notification: Notification) {
    if fix { window.styleMask.insert(.resizable) }
  }
}

let app = NSApplication.shared
app.setActivationPolicy(.regular)
let delegate = Delegate()
app.delegate = delegate
app.run()
```
