---
layout: post
title: Defining Multi-Response Unions For Endpoints That Return Multiple Types In ASP.NET
date: 2026-12-09 20:40:09 +0300
categories:
    - C#
    - ASP.NET
    - OpenAPI
---

In our previous post, "[What Is The Difference Between Result.OK and TypedResult.OK In ASP.NET]({% post_url 2026-12-08-what-is-the-difference-between-resultok-and-typedresultok-in-aspnet %})", we looked at how to used [TypedResults](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.http.typedresults?view=aspnetcore-11.0) to enrich [OpenAPI](https://openapis.org/) discovery.

In that post, however, the endpoint was returning a **fixed type**, the `Person`.

```c#
public class Person
{
    public string FirstName { get; set; }
    public string LastName { get; set; }
}
```

What if the same endpoint returned different types of `object`?

We shall address that in this post.

Our use case is simple.

1. Whenever the endpoint is hit, we generate a **random number**
2. If it is even, we return a `Person`
3. If it is odd, we return a [HTTP NotFound](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/404) response.

The code looks like this:

```c#
using Bogus;
using Microsoft.AspNetCore.Http.HttpResults;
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

app.MapGet("/Typed", Results<Ok<Person>, NotFound> () =>
{
    var num = Random.Shared.Next();
    if (num % 2 == 0)
        return TypedResults.Ok(GetPerson());
    return TypedResults.NotFound();
});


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

The **magic** is happening here, in the method definition:

```c#
app.MapGet("/Typed", Results<Ok<Person>, NotFound> () =>
{
	// Logic here 
}
```

We are saying that the endpoint either returns a Person with status [HTTP OK](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/200) or a `NotFound`.

If we run it a couple of times, we should get **one of each**:

![notFoundResponse](../images/2026/12/notFoundResponse.png)

![notFoundResponse](../images/2026/12/foundResponse.png)

If we now visit our `scalar` endpoint, we should see the following;

![typedDefinitions](../images/2026/12/typedDefinitions.png)

Here our `OpenAPI` definition has detected that we return **multiple responses**.

We can even **drill down** to see the details.

![drilldownDetails](../images/2026/12/drilldownDetails.png)

### TLDR

**`TypedResults` allow you to use method signatures to generate documentation for multiple return types for the same endpoint.**

The code is in my [GitHub](https://github.com/conradakunga/BlogCode/tree/master/2026-12-09%20-%20ApiResults).

Happy hacking!
