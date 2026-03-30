## Table of Contents

- [Overview](#overview)
- [When to Use IHttpApiDataClient vs IHttpApiClient](#when-to-use-ihttpapidataclient-vs-ihttpapiclient)
- [Error Behavior](#error-behavior)
- [204 NoContent Handling](#204-nocontent-handling)
- [Async Methods](#async-methods)
  - [GetDataAsync](#getdataasync)
  - [PostDataAsync](#postdataasync)
  - [PutDataAsync](#putdataasync)
  - [DeleteDataAsync](#deletedataasync)
  - [PatchDataAsync](#patchdataasync)
  - [SendDataAsync](#senddataasync)
- [Synchronous Wrappers](#synchronous-wrappers)
- [Authentication Chaining](#authentication-chaining)
- [Dependency Injection](#dependency-injection)
- [Examples](#examples)
  - [Basic Usage](#basic-usage)
  - [Error Handling](#error-handling)
  - [Using IRequestResponse Models](#using-irequestresponse-models)
  - [Per-Request Configuration](#per-request-configuration)
  - [Authentication with Fluent Chaining](#authentication-with-fluent-chaining)
  - [DI-Based Service](#di-based-service)

## Overview

`IHttpApiDataClient` is an interface for making HTTP requests that returns deserialized response data directly as `Task<TResponse>`. It removes the need to unwrap `RestApiResponse<T>` and manually check status codes -- non-2xx responses throw `RequestException` automatically.

`IHttpApiDataClient` extends `IHttpApiClientBase` and is implemented by `HttpApiClient` (the same concrete class that implements `IHttpApiClient`).

## When to Use IHttpApiDataClient vs IHttpApiClient

| Criteria | `IHttpApiDataClient` | `IHttpApiClient` |
|---|---|---|
| Return type | `Task<TResponse>` | `Task<RestApiResponse<TResponse>>` |
| Error handling | Automatic -- throws `RequestException` | Manual -- caller inspects `Status` |
| Access to status code on success | No (only the data) | Yes (`response.Status`) |
| Access to response headers on success | No | Yes (`response.Headers`) |
| 204 NoContent | Returns `null` | Returns `RestApiResponse<T>` with `Data = null` |
| Best for | CRUD operations where you only need the data | Cases where you need HTTP metadata (status, headers) |

Use `IHttpApiDataClient` when:

- You want clean, concise calling code without `response.Data` unwrapping.
- Non-success responses should always be exceptional.
- You do not need to inspect HTTP status codes or headers on success.

Use `IHttpApiClient` when:

- You need the HTTP status code or headers from the response.
- You want to handle specific status codes without exceptions (e.g., treating 404 as "not found" rather than an error).
- You need access to `SendRequestAsync` (untyped) or `SendHttpRequestAsync` (raw `HttpResponseMessage`).

## Error Behavior

Every `*DataAsync` method calls the corresponding `*Async` method on `IHttpApiClient` internally, then passes the result through `EnsureSuccessAndGetData`:

```csharp
private static TResponse EnsureSuccessAndGetData<TResponse>(RestApiResponse<TResponse> response)
{
    var statusCode = (int)response.Status;
    if (statusCode < 200 || statusCode >= 300)
        throw new RequestException(response.Status);
    return response.Data;
}
```

Key behaviors:

- Any status code outside the `200-299` range throws `RequestException`.
- The `RequestException.StatusCode` property contains the HTTP status code.
- Recovery handlers (e.g., `ThrottleRetryHandler`) still execute before the status check -- they are part of the underlying `*Async` pipeline.
- `HttpErrorHandler` also runs first if registered. If it throws, that exception propagates instead of `RequestException`.

## 204 NoContent Handling

When the server returns `204 No Content`, the response body is empty. The underlying `RestApiResponse<T>.Data` is `null`, and since `204` is a success status code (in the `200-299` range), no exception is thrown. The `*DataAsync` method returns `null`.

```csharp
var result = await client.SendDataAsync<ItemResponse>(new HttpRequestInfo
{
    Path = "/api/items/1",
    Method = "DELETE"
});
// result is null when the server returns 204
```

## Async Methods

All methods throw `RequestException` on non-2xx status codes. All `TResponse` types must be `class`.

### GetDataAsync

```csharp
Task<TResponse> GetDataAsync<TResponse>(string url, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> GetDataAsync<TResponse>(HttpRequestInfo info, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> GetDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> GetDataAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### PostDataAsync

```csharp
Task<TResponse> PostDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> PostDataAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### PutDataAsync

```csharp
Task<TResponse> PutDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> PutDataAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### DeleteDataAsync

```csharp
Task<TResponse> DeleteDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> DeleteDataAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### PatchDataAsync

```csharp
Task<TResponse> PatchDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> PatchDataAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### SendDataAsync

```csharp
// Explicit HTTP method + body + info
Task<TResponse> SendDataAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

// Explicit HTTP method + body + URL
Task<TResponse> SendDataAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;

// Body + path + method (defaults to GET)
Task<TResponse> SendDataAsync<TResponse>(IRequestResponse<TResponse> body, string path, string method = "GET", CancellationToken cancellationToken = default)
    where TResponse : class;

// Body + info (uses body attributes for method/path)
Task<TResponse> SendDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

// Info only, no body
Task<TResponse> SendDataAsync<TResponse>(HttpRequestInfo info, CancellationToken cancellationToken = default)
    where TResponse : class;
```

## Synchronous Wrappers

Extension methods defined in `HttpClientDataExtension` provide synchronous versions of all `*DataAsync` methods. They block the calling thread via `GetAwaiter().GetResult()`.

> **Warning:** These methods may deadlock in environments with a `SynchronizationContext` (WPF, WinForms, legacy ASP.NET). Prefer async methods when possible.

| Sync Method | Async Equivalent |
|---|---|
| `GetData<T>(string url)` | `GetDataAsync<T>(url)` |
| `GetData<T>(HttpRequestInfo info)` | `GetDataAsync<T>(info)` |
| `GetData<T>(body, info)` | `GetDataAsync<T>(body, info)` |
| `GetData<T>(body, url)` | `GetDataAsync<T>(body, url)` |
| `PostData<T>(body, info)` | `PostDataAsync<T>(body, info)` |
| `PostData<T>(body, url)` | `PostDataAsync<T>(body, url)` |
| `PutData<T>(body, info)` | `PutDataAsync<T>(body, info)` |
| `PutData<T>(body, url)` | `PutDataAsync<T>(body, url)` |
| `DeleteData<T>(body, info)` | `DeleteDataAsync<T>(body, info)` |
| `DeleteData<T>(body, url)` | `DeleteDataAsync<T>(body, url)` |
| `PatchData<T>(body, info)` | `PatchDataAsync<T>(body, info)` |
| `PatchData<T>(body, url)` | `PatchDataAsync<T>(body, url)` |
| `SendData<T>(method, body, info)` | `SendDataAsync<T>(method, body, info)` |
| `SendData<T>(method, body, url)` | `SendDataAsync<T>(method, body, url)` |
| `SendData<T>(body, path, method)` | `SendDataAsync<T>(body, path, method)` |
| `SendData<T>(body, info)` | `SendDataAsync<T>(body, info)` |
| `SendData<T>(info)` | `SendDataAsync<T>(info)` |

Usage:

```csharp
using JanusRequest;

var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

// Synchronous call
var items = dataClient.GetData<Item[]>("/api/items");
```

## Authentication Chaining

Authentication methods on `IHttpApiDataClient` return `IHttpApiDataClient`, preserving the interface type through fluent chains. The same `HttpApiClient` instance is returned -- no new object is created.

```csharp
IHttpApiDataClient client = new HttpApiClient("https://api.example.com");

// All methods return IHttpApiDataClient
client
    .SetBearerAuthentication("my-token")
    .SetApiKeyAuthentication("my-key", "X-Custom-Header");

// The returned reference is the same object
var result = client.SetBearerAuthentication("token");
// object.ReferenceEquals(client, result) == true
```

Available authentication methods:

```csharp
IHttpApiDataClient SetBasicAuthentication(string username, string password);
IHttpApiDataClient SetBearerAuthentication(string token);
IHttpApiDataClient SetApiKeyAuthentication(string apiKey, string headerName = "X-API-Key");
IHttpApiDataClient SetAuthentication(string scheme, string value);
IHttpApiDataClient ClearAuthentication();
```

## Dependency Injection

`AddJanusRequestClient` registers `IHttpApiDataClient` as a transient service that resolves to the same `HttpApiClient` instance provided by `IHttpClientFactory`:

```csharp
using JanusRequest;
using JanusRequest.Extensions.DependencyInjection;
using JanusRequest.HttpHandlers;
using Microsoft.Extensions.DependencyInjection;

services
    .AddJanusRequestClient(settings =>
    {
        settings.SetHandlers(new ThrottleRetryHandler(), new HttpErrorHandler());
    })
    .ConfigureHttpClient(http =>
    {
        http.BaseAddress = new Uri("https://api.example.com");
    });
```

After registration, inject `IHttpApiDataClient` directly:

```csharp
public class ProductService
{
    private readonly IHttpApiDataClient _client;

    public ProductService(IHttpApiDataClient client)
    {
        _client = client;
    }

    public Task<Product[]> GetAllAsync()
        => _client.GetDataAsync<Product[]>("/api/products");
}
```

Both `IHttpApiClient` and `IHttpApiDataClient` resolve to the same `HttpApiClient` instance within a single scope.

## Examples

### Basic Usage

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

// GET -- returns deserialized data directly
var items = await dataClient.GetDataAsync<Item[]>("/api/items");
// items is Item[], not RestApiResponse<Item[]>

// GET with HttpRequestInfo
var info = new HttpRequestInfo { Path = "/api/items/42", Method = "GET" };
var item = await dataClient.GetDataAsync<Item>(info);
```

### Error Handling

```csharp
using System.Net;
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

try
{
    var item = await dataClient.GetDataAsync<Item>("/api/items/999");
}
catch (RequestException ex) when (ex.StatusCode == HttpStatusCode.NotFound)
{
    // Handle 404
    Console.WriteLine($"Not found: {ex.StatusCode}");
}
catch (RequestException ex) when (ex.StatusCode == HttpStatusCode.InternalServerError)
{
    // Handle 500
    Console.WriteLine($"Server error: {ex.Response}");
}
catch (RequestException ex)
{
    // Handle all other non-2xx
    Console.WriteLine($"Request failed: {ex.StatusCode}");
}
```

### Using IRequestResponse Models

```csharp
using JanusRequest;

// Define request/response models
public class CreateItemRequest : IRequestResponse<ItemResponse>
{
    public string Name { get; set; }
}

public class ItemResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
}

// Usage
using var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

var request = new CreateItemRequest { Name = "New Item" };
var created = await dataClient.PostDataAsync(request);
// created.Id == server-assigned ID
// created.Name == "New Item"
```

### Per-Request Configuration

```csharp
using System;
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

// Per-request timeout
var info = new HttpRequestInfo
{
    Path = "/api/reports/generate",
    Method = "POST",
    Timeout = TimeSpan.FromMinutes(2)
};
var report = await dataClient.SendDataAsync<Report>(info);

// Per-request headers and query parameters
var searchInfo = new HttpRequestInfo
{
    Path = "/api/items",
    Method = "GET",
    Query = { ["q"] = "search term", ["page"] = "1" },
    Headers = { ["X-Request-Id"] = Guid.NewGuid().ToString() }
};
var results = await dataClient.GetDataAsync<Item[]>(searchInfo);
```

### Authentication with Fluent Chaining

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
IHttpApiDataClient dataClient = client;

dataClient.SetBearerAuthentication("my-jwt-token");

// All subsequent requests include the Authorization header
var profile = await dataClient.GetDataAsync<UserProfile>("/api/me");
var orders = await dataClient.GetDataAsync<Order[]>("/api/me/orders");

// Switch authentication
dataClient
    .ClearAuthentication()
    .SetApiKeyAuthentication("api-key-value");

var publicData = await dataClient.GetDataAsync<PublicInfo>("/api/public");
```

### DI-Based Service

```csharp
using JanusRequest;
using JanusRequest.Extensions.DependencyInjection;
using JanusRequest.HttpHandlers;
using Microsoft.Extensions.DependencyInjection;

// Registration in Program.cs / Startup.cs
services
    .AddJanusRequestClient(settings =>
    {
        settings.SetHandlers(
            new ThrottleRetryHandler(maxRetries: 3, baseDelaySeconds: 1.0, maxDelaySeconds: 30.0),
            new HttpErrorHandler());
    })
    .ConfigureHttpClient(http =>
    {
        http.BaseAddress = new Uri("https://api.example.com");
        http.Timeout = TimeSpan.FromSeconds(30);
    });

// Service consuming IHttpApiDataClient
public class OrderService
{
    private readonly IHttpApiDataClient _client;

    public OrderService(IHttpApiDataClient client)
    {
        _client = client;
    }

    public async Task<Order> GetOrderAsync(int id)
    {
        return await _client.GetDataAsync<Order>($"/api/orders/{id}");
        // Returns Order on 2xx
        // Returns null on 204
        // Throws RequestException on 4xx/5xx
    }

    public async Task<Order> CreateOrderAsync(CreateOrderRequest request)
    {
        return await _client.PostDataAsync(request);
    }

    public async Task DeleteOrderAsync(int id)
    {
        var info = new HttpRequestInfo { Path = $"/api/orders/{id}", Method = "DELETE" };
        await _client.SendDataAsync<object>(info);
        // 204 returns null, which we discard
        // Non-2xx throws RequestException
    }
}
```
