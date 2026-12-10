---
layout: post
title: Searching the Path Environment in PowerShell
date: 2026-12-07 12:41:04 +0300
categories:
    - Windows
    - PowerShell
---

In our previous posts, "[Viewing the Path Environment in PowerShell]({% post_url 2026-12-05-viewing-the-path-environment-in-powershell %})" and "[Viewing the Path Environment in PowerShell Tidily]({% post_url 2026-12-06-viewing-the-path-environment-in-powershell-tidily %})", we have looked at how to access the `Path` environment in [PowerShell](https://learn.microsoft.com/en-us/powershell/scripting/developer/cmdlet/cmdlet-overview?view=powershell-7.6) and **display** it.

In this post, we will look at a scenario where we need to **find** something in that environment.

As a reminder, the **default** value prints like this:

![pathTerminal](../images/2026/12/pathTerminal.png)

We can, of course, **split** and **sort** it to **display every line separately** like this:

```powershell
env:Path -split ';' | Sort-Object
```

![pathSorted](../images/2026/12/pathSorted.png)

But it is still **tedious** if you are looking for something in particular.

You can, however, **search**.

Take, for example, the scenario where I want to see every path containing `Python`

```powershell
$env:Path -split ';' | sort | ? { $_ -match 'Python' }
```

This will neatly print out the following:

![pythonSearch](../images/2026/12/pythonSearch.png)

Happy hacking!
