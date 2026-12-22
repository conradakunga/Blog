---
layout: post
title: What Is the Date a Month From Now and a Month Ago in C# & .NET?
date: 2026-12-20 15:47:43 +0300
categories:
    - C#
    - .NET
---

In two previous posts, "[What Was the Date A Month Ago?]({% post_url 2026-12-17-what-was-the-date-a-month-ago %})" and "[What Is the Date A Month From Now?]({% post_url 2026-12-18-what-is-the-date-a-month-from-now %})", we looked at the potential challenge of **advancing a date by a month** into **dates that weren't representable**.

Most database engines' date functions **advance to the latest representable date**.

That means on **31 March 2026**, a month ago was **28 February 2026**.

Similarly, on **31 March 2026**, a month from then was **30 April 2026**.

In this post, we will see if the same logic holds for [C#](https://dotnet.microsoft.com/en-us/languages/csharp) & .[NET](https://dotnet.microsoft.com/en-us/).

The code is as follows:

```c#
Console.WriteLine(new DateTime(2026,3,31).AddMonths(-1));

Console.WriteLine(new DateTime(2026,3,31).AddMonths(1));
```

Running this will print the following:

![dateLogicC](../images/2026/12/dateLogicC#.png)

Here, we can see that **the same logic holds**.

Happy hacking!
