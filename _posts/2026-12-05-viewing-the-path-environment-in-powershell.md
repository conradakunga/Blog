---
layout: post
title: Viewing the Path Environment in PowerShell
date: 2026-12-05 12:15:18 +0300
categories:
    - Windows
    - PowerShell
---

The `Path` [environment variable](https://en.wikipedia.org/wiki/Environment_variable) is where you can view where [Windows](https://www.microsoft.com/en-us/windows) looks for **executable** files whenever you execute a command in a **terminal**.

You can typically view it from the **System Properties** Applet:

![systemProperties](../images/2026/12/systemProperties.png)

From here, we can view the **Environment Variables**.

![userPathEnvironment](../images/2026/12/userPathEnvironment.png)

Selected is the `Path` environment variable at the **user** level.

![userSystemEnvironment](../images/2026/12/userSystemEnvironment.png)

There is also a second `Path` environment variable that is at the **system** level.

You can double-click to view the **actual values**.

![path](../images/2026/12/path.png)

You can also get this information in the terminal using [PowerShell](https://learn.microsoft.com/en-us/powershell/).

Execute the following command

```powershell
$env:path
```

This will print for you a comma-delimited list of all the directories in the path.

![pathTerminal](../images/2026/12/pathTerminal.png)

Happy hacking!
