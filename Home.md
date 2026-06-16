> **⚠️ Upgrading from v1.x?** This version contains breaking changes. See the [Migration Guide: v1.x → v2.x](https://github.com/gustavorviana/JanusRequest/wiki/Migration-Guide-v1.x-to-v2.x) before updating.

## Table of Contents

- [Installation](#installation)
- [Supported Frameworks](#supported-frameworks)
- [Quick Start](#quick-start)
- [Basic Usage](#basic-usage)
  - [Define the Request](#1-define-the-request)
  - [Create the Client and Send](#2-create-the-client-and-send)
  - [Direct Data Access (IHttpApiDataClient)](#3-direct-data-access-ihttpapidataclient)
- [Bodiless Requests](#bodiless-requests)
- [Per-Request Timeout](#per-request-timeout)
- [Synchronous API](#synchronous-api)
- [Reading the Response](#reading-the-response)
- [Authentication](#authentication)
- [Dependency Injection](#dependency-injection)
- [Newtonsoft.Json](#newtonsoftjson)
- [Problem Details (RFC 9457)](./Problem-Details.md)
- [References](#references)

## Installation

Install the core package via NuGet:

```bash
dotnet add package JanusRequest
```

Optional packages:

| Package | Description |
|---------|-------------|
| `JanusRequest.Extensions.DependencyInjection` | Integration with `IHttpClientFactory` and `Microsoft.Extensions.DependencyInjection` |
| `JanusRequest.Json.Newtonsoft` | Replaces the default JSON serializer (System.Text.Json) with Newtonsoft.Json on .NET 5+ |

```bash
dotnet add package JanusRequest.Extensions.DependencyInjection
dotnet add package JanusRequest.Json.Newtonsoft
```

## Supported Frameworks

| Package | Target Frameworks |
|---------|-------------------|
| `JanusRequest` | net45, net472, netstandard2.0, net5.0, net7.0, net8.0 |
| `JanusRequest.Extensions.DependencyInjection` | netstandard2.0, net5.0, net6.0, net8.0 |
| `JanusRequest.Json.Newtonsoft` | net5.0, net6.0, net8.0 |

## Quick Start

```csharp
using JanusRequest;
using JanusRequest.Attributes;

// 1. Define the request with the endpoint and response type
[Request("/api/items", Method = "POST")]
public class CreateItemRequest : IRequestResponse<ItemResponse>
{
    public string Name { get; set; }
}

public class ItemResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
}

// 2. Create the client, send the request, and read the response
using var client = new HttpApiClient("https://api.example.com");

var response = await client.PostAsync(new CreateItemRequest { Name = "My Item" });
// response.Status   => HttpStatusCode.Created
// response.Data.Id  => 1
// response.Data.Name => "My Item"
```

`PostAsync` returns a `RestApiResponse<ItemResponse>` containing the HTTP status, headers, and the deserialized object in `Data`.

## Basic Usage

The JanusRequest usage pattern follows three steps: define a request class with attributes, call the corresponding method on the client, and consume the response.

### 1. Define the Request

Decorate the class with `[Request]` to specify the path and HTTP method. Implement `IRequestResponse<T>` to associate the expected response type:

```csharp
using JanusRequest;
using JanusRequest.Attributes;

[Request("/api/items", Method = "POST")]
public class CreateItemRequest : IRequestResponse<ItemResponse>
{
    public string Name { get; set; }
}

[Request("/api/items/{Id}", Method = "GET")]
public class GetItemRequest : IRequestResponse<ItemResponse>
{
    public int Id { get; set; }
}

public class ItemResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
}
```

Public properties on the request class are serialized as the request body (for POST, PUT, PATCH) or used for URL placeholder substitution.

### 2. Create the Client and Send

`HttpApiClient` implements `IHttpApiClient` and provides typed methods for each HTTP verb:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

// POST -- returns RestApiResponse<ItemResponse>
RestApiResponse<ItemResponse> response = await client.PostAsync(
    new CreateItemRequest { Name = "My Item" }
);

if (response.Status == System.Net.HttpStatusCode.Created)
{
    Console.WriteLine($"Created: {response.Data.Id} - {response.Data.Name}");
}

// GET
RestApiResponse<ItemResponse> getResponse = await client.GetAsync(
    new GetItemRequest { Id = 1 }
);

Console.WriteLine(getResponse.Data.Name);
// getResponse.Status => HttpStatusCode.OK
```

### 3. Direct Data Access (`IHttpApiDataClient`)

For scenarios where you only need the deserialized object and want HTTP errors thrown as exceptions, use the `*DataAsync` methods. These are available on `IHttpApiDataClient`, which `HttpApiClient` also implements:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

try
{
    // Returns ItemResponse directly -- throws RequestException if status is not 2xx
    ItemResponse item = await client.PostDataAsync(
        new CreateItemRequest { Name = "My Item" }
    );

    Console.WriteLine($"Created: {item.Id} - {item.Name}");
}
catch (RequestException ex)
{
    Console.WriteLine($"Error: {ex.StatusCode} - {ex.Message}");
}
```

The `*DataAsync` methods cover all HTTP verbs:

| Method | Description |
|--------|-------------|
| `GetDataAsync<T>(url)` | GET by URL, returns `T` |
| `GetDataAsync<T>(body)` | GET with request object, returns `T` |
| `PostDataAsync<T>(body)` | POST with request object, returns `T` |
| `PutDataAsync<T>(body)` | PUT with request object, returns `T` |
| `PatchDataAsync<T>(body)` | PATCH with request object, returns `T` |
| `DeleteDataAsync<T>(body)` | DELETE with request object, returns `T` |
| `SendDataAsync<T>(body)` | Uses method/path from `[Request]` attribute, returns `T` |
| `SendDataAsync<T>(info)` | Uses `HttpRequestInfo` for full control, returns `T` |

All `*DataAsync` methods throw `RequestException` if the response status code is outside the 2xx range. For 204 No Content responses, they return `null`.

**Choosing between `IHttpApiClient` and `IHttpApiDataClient`:**

| Aspect | `IHttpApiClient` | `IHttpApiDataClient` |
|--------|-------------------|----------------------|
| Return type | `RestApiResponse<T>` | `T` directly |
| Error handling | Check `response.Status` manually | Throws `RequestException` on non-2xx |
| Access to headers/status | Yes, via `response.Headers`, `response.Status` | No (only the data) |
| Best for | When you need HTTP metadata | Simple CRUD operations |

Both interfaces are implemented by `HttpApiClient`, and both are registered in DI when using `AddJanusRequestClient()`.

## Bodiless Requests

For simple GET requests where you only need to specify a URL (no request object), use the URL-based overloads:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

// With IHttpApiClient -- returns RestApiResponse<T>
var response = await client.GetAsync<ItemResponse[]>("/api/items");
// response.Data => ItemResponse[]

// With IHttpApiDataClient -- returns T directly
var items = await client.GetDataAsync<ItemResponse[]>("/api/items");
// items => ItemResponse[]
```

You can also use `HttpRequestInfo` for fine-grained control over the request without a body:

```csharp
using JanusRequest;

var info = new HttpRequestInfo
{
    Method = "GET",
    Path = "/api/items",
    Query = { ["page"] = "1", ["size"] = "10" }
};

var response = await client.GetAsync<ItemResponse[]>(info);
```

## Per-Request Timeout

Set a timeout on individual requests using `HttpRequestInfo.Timeout`. This overrides the global `HttpClient.Timeout` for that specific request:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

var info = new HttpRequestInfo
{
    Path = "/api/slow-endpoint",
    Timeout = TimeSpan.FromSeconds(60)
};

var response = await client.GetAsync<SlowResponse>(info);
```

When `Timeout` is null (the default), the global `HttpClient.Timeout` applies.

## Synchronous API

Every async method has a synchronous counterpart (without the `Async` suffix):

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

RestApiResponse<ItemResponse> response = client.Post(
    new CreateItemRequest { Name = "My Item" }
);
```

> **Warning:** Synchronous methods block the calling thread. Prefer async methods in ASP.NET Core, UI applications, and any context where thread pool starvation is a concern.

## Reading the Response

`RestApiResponse<T>` exposes:

| Property | Type | Description |
|----------|------|-------------|
| `Status` | `HttpStatusCode` | HTTP status code |
| `StatusDescription` | `string` | Reason phrase |
| `IsSuccessStatusCode` | `bool` | `true` when the status code is in the 2xx range |
| `Headers` | `Dictionary<string, IEnumerable<string>>` | Response headers |
| `Data` | `T` | Deserialized object |
| `Problem` | `ProblemDetails` | Parsed RFC 9457 body, when the response is an error and the body conforms to the spec |
| `RawResponse` | `string` | Raw error body, when `Settings.CaptureRawResponse` is enabled |

`RestApiResponse.EnsureSuccessStatusCode()` throws `ProblemDetailsException` (when `Problem` was parsed) or `RequestException` for any non-2xx status. See [Problem Details](./Problem-Details.md).

```csharp
using JanusRequest;

var response = await client.PostAsync(new CreateItemRequest { Name = "Test" });

Console.WriteLine($"Status: {(int)response.Status} {response.StatusDescription}");
Console.WriteLine($"Data: {response.Data.Name}");

if (response.Headers.TryGetValue("X-Request-Id", out var values))
{
    Console.WriteLine($"Request ID: {string.Join(", ", values)}");
}
```

## Authentication

The client provides fluent methods for configuring authentication:

```csharp
using var client = new HttpApiClient("https://api.example.com");

// Bearer token
client.SetBearerAuthentication("eyJhbGciOiJIUzI1NiIs...");

// Basic auth
client.SetBasicAuthentication("username", "password");

// API key via custom header
client.SetApiKeyAuthentication("my-key", "X-API-Key");

// Custom scheme
client.SetAuthentication("CustomScheme", "value");

// Clear authentication
client.ClearAuthentication();
```

For more details, see [Authentication](./Authentication.md).

## Dependency Injection

With the `JanusRequest.Extensions.DependencyInjection` package, register the client in the DI container integrated with `IHttpClientFactory`:

```csharp
using JanusRequest;
using JanusRequest.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

// Basic registration
builder.Services.AddJanusRequestClient();

// Registration with settings configuration
builder.Services.AddJanusRequestClient(settings =>
{
    // Configure HttpApiClientSettings here
});

// Named registration with client configuration
builder.Services.AddJanusRequestClient("my-api", (serviceProvider, client) =>
{
    client.Url = "https://api.example.com";
    client.SetBearerAuthentication("token");
});
```

Inject `IHttpApiClient` or `IHttpApiDataClient` where needed:

```csharp
public class MyService
{
    private readonly IHttpApiDataClient _client;

    public MyService(IHttpApiDataClient client)
    {
        _client = client;
    }

    public async Task<ItemResponse> CreateItemAsync(string name)
    {
        return await _client.PostDataAsync(
            new CreateItemRequest { Name = name }
        );
    }
}
```

For more details, see [Dependency Injection](./Dependency-Injection.md).

## Newtonsoft.Json

On .NET 5+, JanusRequest uses `System.Text.Json` by default. To switch to Newtonsoft.Json:

```csharp
using JanusRequest;
using JanusRequest.Json.Newtonsoft;

var client = new HttpApiClient("https://api.example.com");
client.Settings = HttpApiClientSettings.Default.UseNewtonsoftJson();
```

> **Note:** On `net45`, Newtonsoft.Json is already the default serializer. This package is only needed for `net472+`/`netstandard2.0+`/`net5.0+`.

## References

- [Serialization](./Serialization.md)
- [Logging](./Logging.md)
- [Authentication](./Authentication.md)
- [Error Handling](./ErrorHandling.md)
- [Problem Details](./Problem-Details.md)
- [Dependency Injection](./Dependency-Injection.md)
