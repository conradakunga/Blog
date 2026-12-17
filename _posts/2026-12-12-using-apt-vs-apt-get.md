---
layout: post
title: Using apt vs apt-get
date: 2026-12-12 15:33:31 +0300
categories:
    - Linux	
    - Debian
    - Ubuntu
---

If you use Linux, especially [Debian](https://www.debian.org/) or one of its derivatives like [Ubuntu](https://ubuntu.com/) or [Raspberry Pi OS](https://www.raspberrypi.com/software/), you've likely run into an issue when **installing or uninstalling software**.

You can use one of two package managers: [apt](https://en.wikipedia.org/wiki/APT_(software)) & [apt-get](https://debian-handbook.info/browse/stable/sect.apt-get.html).

Some documentation will tell you:

```bash
apt install YourPackageHere
```

While other documentation will tell you:

```bash
apt-get install YourPackageHere
```

The results **generally** are the same.

So what is the differnece?

There are **two** main ones:

First, `apt-get` is designed to have a **stable CLI**, so it is safe to use in script automations without nasty surprises.

The manager `apt`, however, explicitly states that it **does not have a stable CLI** interface when **piped** into another command.

![aptCLIUnstable](../images/2026/12/aptCLIUnstable.png)

The second difference is that `apt` **will do extra work to find and install dependencies** when necessary.

Run the following scenarios on a [Raspberry P](https://www.raspberrypi.com/)i!

This is the output using `apt-get`:

![apt-getUpgrade](../images/2026/12/apt-getUpgrade.png)

And here is the output using `apt`:

![aptUpgrade](../images/2026/12/aptUpgrade.png)

You can see here that `apt-get` **does not want to do anything**, probably due to dependency issues.

On the other hand `apt` has figured out what it needs to do.

Now, it goes without saying that with some extra work you can make `apt-get` do the work as well, but that is a discussion for another day.

### TLDR

**Use `apt-get` if you are automating a script. Use `apt` if you are managing software yourself.**

Happy hacking!
