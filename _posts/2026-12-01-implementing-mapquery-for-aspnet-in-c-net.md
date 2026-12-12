---
layout: post
title: Implementing MapQuery for ASP.NET in C# & .NET
date: 2026-12-01 05:15:41 +0300
categories:
    - C#
    - ASP.NET
    - .NET
---

This post is part of the [2026 C# Advent calendar](https://csadvent.christmas/): two C# posts a day, December 1–25.

In a previous post, "[Creating A Web API Method That Supports QUERY in C# & .NET]({% post_url 2026-11-15-creating-a-web-api-method-that-supports-query-in-c-net %})", we looked at how to add [HTTP QUERY](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY) support to an ASP.NET web API.

We also noted that unlike the other well-known methods, [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/GET), [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST), [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PUT), [DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/DELETE), [PATCH,](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PATCH) there are no ASP.NET equivalents ([MapGet](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapget?view=aspnetcore-10.0), [MapPost](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mappost?view=aspnetcore-10.0), [MapPut](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapput?view=aspnetcore-10.0), [MapDelete](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapdelete?view=aspnetcore-10.0), [MapPatch](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mappatch?view=aspnetcore-10.0)) for [QUERY](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY). At least **not yet**.

In this post, **we shall implement that**.

As a reminder our **payload** looks like this:

```json
{
  "SearchText": "conrad",
  "SortColumn": "Name",
  "PageNumber": 0,
  "PageSize": 20,
  "Database": "Animals",
  "ActiveOnly": true
}
```

Which maps to an `object` like this:

```c#
public sealed class SearchRequest
{
  public required string SearchText { get; init; }
  public required string SortColumn { get; init; }
  public required int PageNumber { get; init; }
  public required int PageSize { get; init; }
  public required string Database { get; init; }
  public required bool ActiveOnly { get; init; }
}
```

Our endpoint looked like this:

```c#
var builder = WebApplication.CreateBuilder(args);
var app = builder.Build();

app.MapMethods("/", [HttpMethods.Query],
    (SearchRequest request) =>
    {
        var response =
            $"You requested {request.SearchText} from database {request.Database} sorted by {request.SortColumn}";
        return response;
    });

app.Run();
```

It is going to be **tedious** having to **repetitively** manually add support in this fashion.

To work around this, we write an extension method for `MapQuery`.

It looks like this:

```c#
public static class QueryEndpointExtensions
{
    public static RouteHandlerBuilder
        MapQuery(this IEndpointRouteBuilder endpoints, string pattern, Delegate handler) =>
        endpoints.MapMethods(pattern, [HttpMethods.Query], handler);
}
```

This allows us to rewrite our endpoint like this:

```c#
app.MapQuery("/",
    (SearchRequest request, ILogger<Program> logger) =>
    {
        logger.LogDebug("Executing search query {@Query}", request);
        logger.LogInformation("Searching for {Search}", request.SearchText);
        return TypedResults.Ok(request);
    });


```

Here we can see that `MapQuery` has neatly **abstracted** for us the implementation.

Our API still works as expected:

![MapQuery](../images/2026/12/MapQuery.png)

And returns what we expect:

![MapQueryResponse](../images/2026/12/MapQueryResponse.png)

### TLDR

**We can develop our own `MapQuery` method to implement the missing extension.**

The code is in my [GitHub](https://github.com/conradakunga/BlogCode/tree/master/2026-12-01%20-%20QueryExtensions).

Happy hacking!
