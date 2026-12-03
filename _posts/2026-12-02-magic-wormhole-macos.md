---
layout: post
title:  "Magic Wormhole on macOS, without the terminal"
date:   2026-12-02 00:00:00 -0500
tags: magic-wormhole macos raycast
---

[Magic Wormhole](https://magic-wormhole.readthedocs.io/) is my favourite way to move a file between two computers. The sender gets a short code like `7-crossover-clockwork`, the receiver types it in, and the file comes across, encrypted end to end. No accounts, and the two computers don't need to be on the same network.

The only friction is that it's a command-line tool. Most of the time I want to send something I'm already looking at in Finder, so I made two easier ways to start a transfer on macOS.

### Finder Quick Action

[magic_wormhole_macos_quick_action](https://github.com/movermeyer/magic_wormhole_macos_quick_action) adds **Send via Magic Wormhole** to Finder's right-click menu. Choose it, and a terminal window opens showing the code and progress bar.

![Finder's right-click menu, with Quick Actions → Send via Magic Wormhole selected]({{ "/assets/img/magic_wormhole_quick_action_menu.png" }})

### Raycast extension

[magic_wormhole_raycast](https://github.com/movermeyer/magic_wormhole_raycast) does the same from [Raycast](https://www.raycast.com/), and goes a bit further:

* Send whatever is selected in Finder, with the code copied to your clipboard.
* Receive files, with the code filled in from your clipboard.
* Keep track of current and past transfers, which keep running in the background even after you close Raycast.

![Raycast search for "wormhole" listing the Magic Wormhole commands: Quick Send Finder Selection, Wormhole Transfers, Send Files, Receive Files and Cancel All Transfers]({{ "/assets/img/magic_wormhole_raycast_commands.png" }})

It isn't in the Raycast Store, so you install it from a clone of the repo as a development extension (instructions in the [README](https://github.com/movermeyer/magic_wormhole_raycast#install)).

Both just run the `wormhole` command you've installed yourself (`brew install magic-wormhole`), and neither is affiliated with the Magic Wormhole project.

Give them a try!
