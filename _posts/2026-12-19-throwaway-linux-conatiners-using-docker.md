---
layout: post
title: Throwaway Linux Containers Using Docker
date: 2026-12-19 15:02:04 +0300
categories:
    - Linux
    - Docker
---

It happens to us pretty frequently.

You want to **evaluate** a tool, but you **don't actually want to install it** on your main environment. Perhaps you don't want to clutter your environment and path.

A quick solution to this is a throwaway Linux container.

Let us say I want to evaluate how good [7-Zip](https://www.7-zip.org/) is as compared to [Zip](https://www.geeksforgeeks.org/linux-unix/zip-command-in-linux-with-examples/) at compressing a file.

But I **don't want to (or can't)** install either in my main environment.

The stock [Alpine Linux](https://alpinelinux.org/) image is tiny, at only about `9` MB

![alpineImage](../images/2026/12/alpineImage.png)

We start off a container as follows:

```bash
docker run -d --name alpine alpine sleep infinity
```

We then connect to it:

```bash
docker exec -it alpine /bin/ash
```

You should see the following:

![dockerinitRun](../images/2026/12/dockerinitRun.png)

The first thing is to update the distribution's built in packages.

```bash
apk update
apk upgrade
```

![alpineUpdates](../images/2026/12/alpineUpdates.png)

Next, install the tools we need:

```bash
apk add 7zip
apk add zip
```

Next, we download a [text file, Leo Tolstoy's War & Peace](https://github.com/mmcky/nyu-econ-370/blob/master/notebooks/data/book-war-and-peace.txt) for our comparison:

```c#
wget https://github.com/mmcky/nyu-econ-370/blob/master/notebooks/data/book-war-and-peace.txt
```

Finally, we **compress** both files with **maximum** compression:

```c#
zip -9 book-war-and-pace.zip book-war-and-peace.txt
7z a -mx=9 book-war-and-peace.7z book-war-and-peace.txt
```

We can now list the files:

![compressed](../images/2026/12/compressed.png)

We can see here that our `7z` is smaller than the `zip`.

At this point, our experiment is **done**, and we can **trash the container**.

```bash
docker stop alpine
docker rm alpine
```

![dockerStopRemove](../images/2026/12/dockerStopRemove.png)

### TLDR

***Alpine Linux* and *Docker* let you create, use, and destroy throwaway, complete Linux containers.**

Happy hacking!
