---
layout: post
title: What Is the Difference Between Result.OK and TypedResult.OK In ASP.NET
date: 2026-12-08 19:30:29 +0300
categories:
    - C#
    - ASP.NET
    - OpenAPI
---

When writing a **web application** in [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet)  be it a traditional **web app** or an **API**, you generally use the [Results](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.results?view=aspnetcore-11.0) object to output your content.

For example:

```c#
app.MapGet("/Normal", () => Results.Ok(GetPerson()));
```

![normalResult](../images/2026/12/normalResult.png)

You can also use the [TypedResult](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.typedresults?view=aspnetcore-11.0) object to achieve the same result:

```c#
app.MapGet("/Typed", () => TypedResults.Ok(GetPerson()));
```

![typedResult](../images/2026/12/typedResult.png)

`GetPerson()` is a simple method that uses the [Bogus](https://github.com/bchavez/bogus) library to generate sample data.

It looks like they are **interchangeable**.

**Or are they**?

They are **not**.

The value of `TypedResults` over `Results` becomes apparent when we wire in [OpenAPI](https://openapis.org/) documentation.

Currently, the code for these APIs is like this:

```c#
using Bogus;
using Scalar.AspNetCore;
using Serilog;

Log.Logger = new LoggerConfiguration().WriteTo.Console().CreateLogger();

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSerilog();

var app = builder.Build();

app.MapGet("/Normal", () => Results.Ok(GetPerson()));
app.MapGet("/Typed", () => TypedResults.Ok(GetPerson()));

await app.RunAsync();

return;

Person GetPerson()
{
    var faker = new Faker<Person>()
        .RuleFor(person => person.FirstName, faker => faker.Person.FirstName)
        .RuleFor(person => person.LastName, faker => faker.Person.LastName);
    return faker.Generate();
}
```

Our `Person` class is as follows:

```c#
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

Our changes are as follows:

First, add the following packages:

```bash
dotnet add package Microsoft.AspNetCore.OpenApi
dotnet add package Scalar.AspNetCore
```

Then, update the program as follows;

```c#
using Bogus;
using Scalar.AspNetCore;
using Serilog;

Log.Logger = new LoggerConfiguration().WriteTo.Console().CreateLogger();

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddSerilog();
builder.Services.AddOpenApi();

var app = builder.Build();

// Add OpenAPI support, but only for development
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference(); // Use default URL - /scalar 
}

app.MapGet("/Normal", () => Results.Ok(GetPerson()));
app.MapGet("/Typed", () => TypedResults.Ok(GetPerson()));


await app.RunAsync();
return;

Person GetPerson()
{
    var faker = new Faker<Person>()
        .RuleFor(person => person.FirstName, faker => faker.Person.FirstName)
        .RuleFor(person => person.LastName, faker => faker.Person.LastName);
    return faker.Generate();
}
```

This wires OpenAPI support, and then adds an interactive browser URL at `/scalar`

If we visit this, we should see the following:

![scalarAPI](../images/2026/12/scalarAPI.png)

Here we can see that **both our endpoints have been discovered**, and we can click to view the **details.**

The `Normal` endpoint is as follows:

![normalScalar](../images/2026/12/normalScalar.png)

The `Typed` endpoint is as follows:

![typedScalar](../images/2026/12/typedScalar.png)

The difference, in case you have not noticed, is that the `Typed` url response documentation has **type information**.

![typedWithInfo](../images/2026/12/typedWithInfo.png)

You can click **Show Schema** to view information on the same:

![typedWithSchema](../images/2026/12/typedWithSchema.png)

The difference here is that the `Results` object has type information for the generic [IResult](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.iresult?view=aspnetcore-11.0), whereas `TypedResult` uses the **concrete type** it is passed to.

### TLDR

**Prefer `TypedResults` over `Results` for Minimal APIs if you need comprehensive OpenAPI documentation to be generated.**

The code is in my [GitHub](https://github.com/conradakunga/BlogCode/tree/master/2026-12-08%20-%20ApiResults).

Happy hacking!
