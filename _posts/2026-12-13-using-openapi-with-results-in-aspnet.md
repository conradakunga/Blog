---
layout: post
title: Using OpenAPI With Results In ASP.NET
date: 2026-12-13 16:06:05 +0300
categories:
---

In a previous post. "[What Is the Difference Between Result.OK and TypedResult.OK In ASP.NET]({% post_url 2026-12-08-what-is-the-difference-between-resultok-and-typedresultok-in-aspnet %})", we looked at the difference between [Results](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.results?view=aspnetcore-10.0) and [TypedResults](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.typedresults?view=aspnetcore-10.0) in [ASP.NET](https://dotnet.microsoft.com/en-us/apps/aspnet), and saw that one immediate benefit of using `TypedResults` is that you get [OpenAPI](https://openapis.org/) documentation for free.

In this post, we will look at how to get the same benefits while **retaining** the `Results` object.

As a recap, the API would look like this:

```c#
using Bogus;
using Microsoft.AspNetCore.Http.HttpResults;
using Scalar.AspNetCore;

var builder = WebApplication.CreateBuilder(args);
builder.Services.AddOpenApi();

var app = builder.Build();

// Add OpenAPI support, but only for development
if (app.Environment.IsDevelopment())
{
    app.MapOpenApi();
    app.MapScalarApiReference(); // Use default URL - /scalar 
}

app.MapGet("/PlainResult", Results<Ok<Person>, NotFound> () => TypedResults.Ok(GetPerson()));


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

Here I am using [Bogus](https://github.com/bchavez/bogus) to generate a test `Person` in the `GetPerson` method.

The `OpenAPI` documentation will look like this:

![OpenApIPlain](../images/2026/12/OpenApIPlain.png)

Which doesn't tell us much.

`TypedResults` solves this problem for us.

```c#
app.MapGet("/AnnotatedResult", () => Results.Ok(GetPerson())).Produces<Person>();
```

But if we **cannot** or **do not want to** use it, we can get the same result by calling the generic [Produces](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.openapiroutehandlerbuilderextensions.produces?view=aspnetcore-10.0#microsoft-aspnetcore-http-openapiroutehandlerbuilderextensions-produces-1(microsoft-aspnetcore-builder-routehandlerbuilder-system-int32-system-string-system-string())) extension method, passing the necessary `type` information..

![annotatedResult](../images/2026/12/annotatedResult.png)

Here we can see that a description of the return `type` has been produced.

### TLDR

**Use the `Produces` method to annotate API endpoints for `OpenAPI`**

The code is in my GitHub.

Happy hacking!
