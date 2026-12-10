---
layout: post
title: Viewing Outdated Packages in TapRoom
date: 2026-12-04 11:58:16 +0300
categories:
    - Tools
    - Homebrew
    - macOS
---

In our previous post, "[TapRoom - A TUI for Homebrew]({% post_url 2026-12-03-taproom-a-tui-for-homebrew %})", we looked at [TapRoom](https://github.com/hzqtc/taproom), a TUI application that serves as a front end for [Homebrew](https://brew.sh/) on [macOS](https://www.apple.com/os/macos/).

We covered basic tasks like **installing** and **upgrading** software.

Today, we had an opportunity to show how `TapRoom` handles **outdated** software.

First, hit `R` to refresh the package cache.

Next, hit `o` to display **outdated** packages.

![taproomOutdated](../images/2026/12/taproomOutdated.png)

A couple of things of interest here

1. Listing of all **outdated** software, in this case only one - Neovim.
2. **Details** of the **installed** software
3. **Count** of **outdated** packages

From here, you can press `u` to update the **selected** package, or `U` to update them **all**.

![taproomUpdating](../images/2026/12/taproomUpdating.png)

Once done, the screen will be empty:

![tapRoomUpdated](../images/2026/12/tapRoomUpdated.png)

Happy hacking!
