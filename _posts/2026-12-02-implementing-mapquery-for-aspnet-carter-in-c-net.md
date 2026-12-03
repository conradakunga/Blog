---
layout: post
title: Implementing MapQuery For ASP.NET Carter in C# & .NET
date: 2026-12-02 12:40:22 +0300
categories:
    - C#
    - ASP.NET
    - .NET
---

In a previous post, "[Using Carter to Create A ASP.NET WebAPI With QUERY Support in C# & .NET]({% post_url 2026-12-01-implementing-mapquery-for-aspnet-in-c-net  %})", we looked at how to add [HTTP Query](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY) support to a [Carter](https://github.com/CarterCommunity/Carter) module.

At present, unlike the other verbs [GET](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/GET), [POST](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/POST), [PUT](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PUT), [DELETE](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/DELETE), [PATCH,](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/PATCH) there are no ASP.NET equivalents ([MapGet](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapget?view=aspnetcore-10.0), [MapPost](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mappost?view=aspnetcore-10.0), [MapPut](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapput?view=aspnetcore-10.0), [MapDelete](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mapdelete?view=aspnetcore-10.0), [MapPatch](https://learn.microsoft.com/en-us/dotnet/api/microsoft.aspnetcore.builder.endpointroutebuilderextensions.mappatch?view=aspnetcore-10.0)) for [QUERY](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY). At least **not yet**.

In our previous post, "[Implementing MapQuery For ASP.NET in C# & .NET]({% post_url 2026-12-01-implementing-mapquery-for-aspnet-in-c-net %})", we implemented an [extension method](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/extension-methods) for this.

It looked like this:

```c#
public static class QueryEndpointExtensions
{
    public static RouteHandlerBuilder
        MapQuery(this IEndpointRouteBuilder endpoints, string pattern, Delegate handler) =>
        endpoints.MapMethods(pattern, [HttpMethods.Query], handler);
}
```

We shall **reuse** this for our API.

This means that we change this:

```c#

public class SearchModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        app.MapMethods("/", [HttpMethods.Query], (SearchRequest request) =>
        {
            var response =
                $"You requested {request.SearchText} from database {request.Database} sorted by {request.SortColumn}";
            return response;
        });
    }
}
```

To this:

```c#
public class SearchModule : ICarterModule
{
    public void AddRoutes(IEndpointRouteBuilder app)
    {
        app.MapQuery("/", (SearchRequest request) =>
        {
            var response =
                $"You requested {request.SearchText} from database {request.Database} sorted by {request.SortColumn}";
            return response;
        });
    }
}
```

Our API should work as expected:

![carterQuery](../images/2026/12/carterQuery.png)

And return the expected results:

![carterQueryResults](../images/2026/12/carterQueryResults.png)

### TLDR

**You can add support to *Carter* for `HTTP Query` via an extension method.**

The code is in my [GitHub](https://github.com/conradakunga/BlogCode/tree/master/2026-12-02%20-%20QueryCarterAPI).

Happy hacking!
