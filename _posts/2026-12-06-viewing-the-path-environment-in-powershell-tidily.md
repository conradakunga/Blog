---
layout: post
title: Viewing the Path Environment in PowerShell Tidily
date: 2026-12-06 12:26:47 +0300
categories:
    - Windows
    - PowerShell
---

In our previous post, "[Viewing the Path Environment in PowerShell]({% post_url 2026-12-05-viewing-the-path-environment-in-powershell %})", we looked at how to view the `Path` [environment variable](https://en.wikipedia.org/wiki/Environment_variable) in [PowerShell](https://learn.microsoft.com/en-us/powershell/).

It looked like this:

![pathTerminal](../images/2026/12/pathTerminal.png)

This is very hard to read.

So we can do the following to make it more **legible**.

First, we can output **each path as a separate line** by splitting the result using the semicolon, `;`

```powe
$env:path -split ";"
```

![pathSplit](../images/2026/12/pathSplit.png)

We can do better by **sorting** the results.

```powershell
 $env:Path -split ';' | Sort-Object
```

Here we are using the [Sort-Object](https://learn.microsoft.com/en-us/powershell/scripting/samples/sorting-objects?view=powershell-7.6) [cmdlet](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.6).

This yiels the following:

![pathSorted](../images/2026/12/pathSorted.png)

**Much easier to read**. Perhaps even **more than the GUI**.

Happy hacking!
