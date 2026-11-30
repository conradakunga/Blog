---
layout: post
title: Using The Discard Pattern In C# & .NET
date: 2026-11-28 19:42:04 +0300
categories:
    - C#
    - .NET
---

Generally, when you have a **variable**, you probably intend to **use it** at some point.

Take, for example, this code:

```c#
var dict = new Dictionary<string, string>();
dict.Add("Mi6", "James Bond");
dict.Add("CIA", "Jason Bourne");
dict.Add("Mi5", "Harry Pearce");

var found = dict.TryGetValue("CIA", out var spy);
if (found)
{
  Console.WriteLine($"The spy we want is {spy}");
}
```

We are creating a [Dictionary](https://learn.microsoft.com/en-us/dotnet/api/system.collections.generic.dictionary-2?view=net-11.0), adding  a `Spy`, then later **requesting**  the `Spy` from the particular service.

This code prints the following:

![spyResult](../images/2026/11/spyResult.png)

Suppose later, our **requirements change**, and we don't actually care **which** `Spy` it is.

We could, of course, refactor the code like this:

```c#
var found = dict.ContainsKey("CIA");
if (found)
{
  Console.WriteLine($"The spy exists!");
}
```

Alternatively, we can leave the code as is, with a **minor** change:

```c#
var found = dict.TryGetValue("CIA", out var _);
if (found)
{
  Console.WriteLine($"The spy exists!");
}
```

The change here is this line:

```c#
var found = dict.TryGetValue("CIA", out var _);
```

The underscore here, `_` ,  is a [discard parameter.](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/discards)

It basically means that the API call requires a value to be specified (in this case an [out parameter](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out)), but **we don't actually care what it is** in our code.

This enhances **clarity** as anyone reading that code knows quite clearly the **intent of the code**.

### TLDR

**Use discard parameters to signal to anyone reading the code your intent for them.**

The code is in my GitHub.

Happy hacking!
