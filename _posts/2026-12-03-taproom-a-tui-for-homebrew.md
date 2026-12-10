---
layout: post
title: TapRoom - A TUI for Homebrew
date: 2026-12-03 20:47:46 +0300
categories:
    - Tools
    - Homebrew
    - macOS
---

If you are a **power user** (which you most likely are if you read this blog), you will **rarely manually download and install software**.

You would typically use a [package manager](https://github.com/showcases/package-managers).

On [Windows](https://www.microsoft.com/en-us/windows), this is generally either [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) or [Chocolatey](https://chocolatey.org/).

On [macOS](https://www.apple.com/os/macos/), this is generally [Homebrew](https://brew.sh/).

On [Linux](https://www.linux.com/what-is-linux/), this is usually the package manager your [distribution](https://en.wikipedia.org/wiki/Linux_distribution) uses:

- [apt](https://en.wikipedia.org/wiki/APT_(software)) for [Debian](https://www.debian.org/) and its children, like [Ubuntu](https://ubuntu.com/)
- [zypper](https://documentation.suse.com/smart/systems-management/html/concept-zypper/index.html) for [SUSE](https://www.suse.com/)
- [rpm](https://en.wikipedia.org/wiki/RPM_Package_Manager) for [Red Hat](https://www.redhat.com/en)
- [apk](https://wiki.alpinelinux.org/wiki/Alpine_Package_Keeper_(APK)) for [Alpine](https://alpinelinux.org/)

Package managers are generally [terminal](https://en.wikipedia.org/wiki/Computer_terminal) applications.

So for **macOS** you would **install** software like this:

```bash
brew install SevenZip
```

You can also **search** for software like this:

```bash
brew search SevenZip
```

**Removal** is just as simple:

```bash
brew uninstall SevenZip
```

I recently stumbled on a TUI (terminal user interface) for **Homebrew** named [TapRoom](https://terminaltrove.com/taproom/)

Unsurprisingly, you install it using **Homebrew**:

```bash
brew install taproom
```

On launch, it looks like this:

![taproomLaunch](../images/2026/12/taproomLaunch.png)

1. Search
2. Filter (all, installed, etc.)
3. Listing of all packages
4. Help & information

You can display what you have **currently installed** by pressing `i` to invoke the **installed** filter.

![taproomFiltered](../images/2026/12/taproomFiltered.png)

1. Indication that the visible packages are only the **installed** ones
2. Listing of all the **installed** packages
3. **Details** of the **selected** package

Over and above **viewing** the installed software, you can do convenient things like **updating all the installed packages** with the `U` key.

![taproomUpdate](../images/2026/12/taproomUpdate.png)

The UI will change to inform you the tasks it is carrying out.

Once done, you can **exit** with the `q` key.

Very convenient tool indeed.

Happy hacking!
