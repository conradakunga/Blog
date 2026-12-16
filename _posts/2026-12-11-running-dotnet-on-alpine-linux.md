---
layout: post
title: Running dotnet On Alpine Linux With dotnetup
date: 2026-12-11 04:28:26 +0300
categories:
    - C#
    - .NET
    - Linux
    - Alpine
---

In our previous post, "[Installing, Configuring and Using dotnetup Toolchain Manager]({% post_url 2026-12-10-installing-configuring-and-using-dotnetup-toolchain-manager %})", we looked how to setup [dotnetup](https://learn.microsoft.com/en-us/dotnet/core/tools/dotnetup/), the .[NET](https://dotnet.microsoft.com/en-us/) toolchain manager.

There, we used [Ubuntu](https://ubuntu.com/).

In this post we will look at the same for [Alpine Linux](https://alpinelinux.org/), a much **smaller** footprint distribution.

The **Ubuntu** image, as of the time of writing this is follows:

![ubuntuImage](../images/2026/12/ubuntuImage.png)

Whereas **Alpine** is as follows:

![alpineImage](../images/2026/12/alpineImage.png)

That is quite a size difference; `121` MB vs 87 MB.

For this, we will use [Docker](https://www.docker.com/).

First, start a container with **Alpine**.

```bash
docker run -d --name alpine alpine sleep infinity
```

Next, we connect to it:

```bash
docker exec -it alpine /bin/ash
```

This allows you to connect to the container using the Alpine [ash](https://en.wikipedia.org/wiki/Almquist_shell) shell.

The first order of business is to **update the existing packages**:

```bash
apk update
apk upgrade
```

![apkUpdate](../images/2026/12/apkUpdate.png)

Next, the setup for `dotnetup`.

First, we need to install [curl](https://curl.se/).

```bash
apk add curl
```

![apkCurl](../images/2026/12/apkCurl.png)

Next, the `bash` shell, as (currently) `dotnetup` scripts only support `bash`, `fish`, `zsh` and `pwsh`. The Alpine Linux shell, `ash`, is not supported yet.

```bash
apk add bash
```

![apkaddbash](../images/2026/12/apkaddbash.png)

Next, the script to install `dotnetup`.

```bash
curl -fsSL https://aka.ms/dotnetup/get-dotnetup.sh | bash
```

![apkdotNetUp](../images/2026/12/apkdotNetUp.png)

Then we update the session, as well as future sessions:

```bash
export PATH="/root/.dotnetup:$PATH"
echo 'export PATH="/root/.dotnetup:$PATH"' >> ~/.bashrc
```

Next, we initialize the tool:

```c#
dotnetup init
```

You will get the following error:

![dotnetupError](../images/2026/12/dotnetupError.png)

Fixable by running the following:

```bash
dotnetup init --shell bash
```

![dotnetupInitShell](../images/2026/12/dotnetupInitShell.png)

Next, we add the path where the managed installs are kept to our path.

This we get from the output above - `/root/.local/share/dotnetup/dotnet`

```c#
export PATH="export PATH="/root/.local/share/dotnetup/dotnet:$PATH"
```

You will get the following **barrage** of errors:

![dotnetInfoErrors](../images/2026/12/dotnetInfoErrors.png)

Fix this by installing the following packages.

```bash
apk add libstdc++ libgcc icu-libs
```

Now, everything should work:

![dotnetInfo](../images/2026/12/dotnetInfo.png)

And we can now **list** the available SDKs.

```bash
dotnetup list 
```

![alpinedotnetupList](../images/2026/12/alpinedotnetupList.png)

### TLDR

**You can install and run dotnetup on Alpine Linux**

Happy hacking!
