---
layout: post
title: Installing, Configuring and Using dotnetup Toolchain Manager
date: 2026-12-10 04:25:23 +0300
categories:
    - C#
    - .NET
    - Linux
    - Ubuntu
---

One pain point when developing in most programming languages is dealing with **different toolchain versions**.

Take the [.NET ecosystem](https://dotnet.microsoft.com/en-us/).

Generally, you need to deal with two components:

1. The **SDK**
2. The **runtime**

You can view the SDKs available  as follows:

```bash
dotnet --list-sdks
```

![listSDK](../images/2026/12/listSDK.png)

Similarly, for the runtimes:

```bash
dotnet --list-runtimes
```

Challenges arise when you have **multiple versions** installed.

Which one will be used in a particular project?

You can control this using the [global.json](https://learn.microsoft.com/en-us/dotnet/core/tools/global-json) file in the **root** of your project.

Whichever version is specified within will be used.

But this is not without its challenges:

1. **Installing**, **patching** and **updating** versions is cumbersome
2. The tools to do this **vary** by **operating system**
3. Even knowing **when updates are available** is a challenge
4. Newer versions tend to **override older ones**

The solution to this is usually some sort of toolchain manager.

- [Rust](https://rust-lang.org/) has [rustup](https://rustup.rs/)
- [Node.js](https://nodejs.org/en) has [Node Version Manager (nvm)](https://www.nvmnode.com/)

The benefits of these tools are

1. **Easy** and **safe** management of toolchain versions
2. Generally don't require **admin** permissions
3. Very **flexible** setup of required toolchain versions

.NET now has one of its own - [dotnetup](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnetup/).

I'll demonstrate the setup on Linux using a new [Ubuntu](https://ubuntu.com/) [Docker](https://www.docker.com/) container.

For [macOS](https://www.apple.com/os/macos/) and [Windows](https://www.microsoft.com/en-us/windows), the setup instructions are [here](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnetup/getting-started).

```bash
docker run -d --name ubuntu ubuntu:latest sleep infinity
```

Installation is through a **setup script**.

But first, some **prerequisites**.

We need to install [curl](https://curl.se/)

```c#
apt update
apt install curl
```

![dotnetupCurl](../images/2026/12/dotnetupCurl.png)

Once that is in place, we run the **script** that installs `dotnetup`.

```bash
curl -fsSL https://aka.ms/dotnetup/get-dotnetup.sh | bash -s -- --quality daily
```

![dotnetupSetup](../images/2026/12/dotnetupSetup.png)

To get the current session to see the tool, run the folloiwng:

```bash
export PATH="/root/.dotnetup:$PATH"
```

You probably want to permanently add it to your `.bashrc`

```bash
 echo 'export PATH="/root/.dotnetup:$PATH"' >> ~/.bashrc
```

Now we can **initialize** the tool.

```bash
dotnetup init
```

You should see the following:

![dotnetupInit](../images/2026/12/dotnetupInit.png)

Using the **arrow keys**, **cycle** through the choices of:

- SDK Channel
- Access Mode

![dotnetupChannell](../images/2026/12/dotnetupChannell.png)

![dotnetupMode](../images/2026/12/dotnetupMode.png)

![dotnetupAccept](../images/2026/12/dotnetupAccept.png)

You can use the **Enter** key to **toggle** between the various choices:

![dotnetupSDKChoices](../images/2026/12/dotnetupSDKChoices.png)

![dotnetupShellOne](../images/2026/12/dotnetupShellOne.png)

![dotnetupShellTwo](../images/2026/12/dotnetupShellTwo.png)

I generally choose **latest** for SDK and **shell** for access mode.

Then **accept and install**.

![dotnetupShell](../images/2026/12/dotnetupShell.png)

Note: you probably will get the following **error**:

```plaintext
Setting up your environment.
Error: Could not detect the current shell, which is required to update the dotnetup profile entry. Re-run with --shell
<bash|zsh|fish|pwsh> to specify it explicitly.
```

Simply re-run while specifying the shell, like so:

```bash
 dotnetup init --shell bash
```

It should complete successfully.

![dotnetupInitSuccess](../images/2026/12/dotnetupInitSuccess.png)

We then need to reload our profile;

```bash
source ~/.bashrc
```

Now we can test if it runs:

```bash
dotnet --version
```

You may get this error:

```plaintext
Process terminated. Couldn't find a valid ICU package installed on the system. Please install libicu (or icu-libs) using your package manager and try again.
```

![dotnetupTerminated](../images/2026/12/dotnetupTerminated.png)

Fix this by running the following command:

```bash
apt-get install -y libicu-dev
```

![dotnetupDependcies](../images/2026/12/dotnetupDependcies.png)

Now we can re-run the command to view the version:

```bash
dotnet --version
```

We should see the following:

![dotnetupVersion](../images/2026/12/dotnetupVersion.png)

To view the installed SDKs, use the `list` command

```bash
dotnetup list
```

![dotnetupListBefore](../images/2026/12/dotnetupListBefore.png)

You can add also add a SDK.

So, to add the latest version of .NET 10:

```bash
dotnetup sdk install 10
```

![dotnetupSDKInstall](../images/2026/12/dotnetupSDKInstall.png)

Now, if we **list** again:

```bash
dotnetup list
```

We should see the following:

![dotnetupListAfter](../images/2026/12/dotnetupListAfter.png)

And we're done!

### TLDR

**The `dotnetup` tool allows you to install and manage multiple versions of .NET in your environment.**

Happy hackung!
