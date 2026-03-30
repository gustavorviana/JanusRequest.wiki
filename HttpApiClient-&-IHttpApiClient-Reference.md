## Table of Contents

- [Interface Hierarchy](#interface-hierarchy)
- [IHttpApiClient](#ihttpapiclient)
  - [Properties](#ihttpapiclient-properties)
  - [Authentication Methods](#ihttpapiclient-authentication-methods)
- [IHttpApiOperations](#ihttpapioperations)
  - [GET Methods](#get-methods)
  - [POST Methods](#post-methods)
  - [PUT Methods](#put-methods)
  - [DELETE Methods](#delete-methods)
  - [PATCH Methods](#patch-methods)
  - [Send Methods](#send-methods)
  - [Raw / Untyped Methods](#raw--untyped-methods)
- [IHttpApiDataClient](#ihttpapidataclient)
  - [GetDataAsync](#getdataasync)
  - [PostDataAsync](#postdataasync)
  - [PutDataAsync](#putdataasync)
  - [DeleteDataAsync](#deletedataasync)
  - [PatchDataAsync](#patchdataasync)
  - [SendDataAsync](#senddataasync)
  - [Synchronous Wrappers](#synchronous-wrappers)
- [HttpApiClient (Concrete Class)](#httpapiclient-concrete-class)
  - [Constructors](#constructors)
  - [Properties](#properties)
- [HttpRequestInfo](#httprequestinfo)
  - [Per-Request Timeout](#per-request-timeout)
  - [Per-Request Authenticator](#per-request-authenticator)
- [Authentication](#authentication)
- [Lifecycle & Disposal](#lifecycle--disposal)
- [Dependency Injection](#dependency-injection)
- [Testing](#testing)

## Interface Hierarchy

`HttpApiClient` implements `IHttpApiClient`, which combines all capabilities:

```
IHttpApiOperations (IDisposable)       IHttpApiDataClient (IDisposable)
  |  RestApiResponse<T> methods           |  Task<T> methods (throws on error)
  |                                       |
  +------- IHttpApiClient ---------------+
              |  Properties, Authentication
              |
         HttpApiClient (concrete)
```

`IHttpApiClient` inherits from both `IHttpApiOperations` and `IHttpApiDataClient`, adding properties and authentication methods. Choose the interface based on how you want to handle errors:

| Interface | Return Type | Error Handling |
|---|---|---|
| `IHttpApiClient` | All capabilities | Properties + auth + both method styles |
| `IHttpApiOperations` | `RestApiResponse<TResponse>` | Caller inspects `Status` property |
| `IHttpApiDataClient` | `TResponse` | Throws `RequestException` on non-2xx |

## IHttpApiClient

The primary interface combining configuration, authentication, HTTP operations (`IHttpApiOperations`), and data methods (`IHttpApiDataClient`).

### IHttpApiClient Properties

| Property | Type | Description |
|---|---|---|
| `Settings` | `HttpApiClientSettings` | Controls serialization, content types, handlers, and authenticator. |
| `Logger` | `IHttpApiClientLogger` | Logger for requests, responses, and errors. |
| `Url` | `string` | Base URL for all requests. |
| `DefaultArgs` | `UrlQueryBuilder` | Default query parameters added to all requests. |
| `DefaultHeaders` | `HttpRequestHeaders` | Default headers sent with all requests. |

### IHttpApiClient Authentication Methods

All authentication methods return `IHttpApiClient` and support fluent chaining:

```csharp
IHttpApiClient SetBasicAuthentication(string username, string password);
IHttpApiClient SetBearerAuthentication(string token);
IHttpApiClient SetApiKeyAuthentication(string apiKey, string headerName = "X-API-Key");
IHttpApiClient SetAuthentication(string scheme, string value);
IHttpApiClient ClearAuthentication();
```

```csharp
IHttpApiClient client = new HttpApiClient("https://api.example.com");
client
    .SetBearerAuthentication("my-token")
    .SetApiKeyAuthentication("key-123");
```

> **Note:** Properties and authentication methods are only available on `IHttpApiClient`. If you inject `IHttpApiDataClient` directly, you won't have access to these -- use `IHttpApiClient` instead and call both `*Async` and `*DataAsync` methods through it.

## IHttpApiOperations

Extends `IDisposable`. All request methods return `Task<RestApiResponse<TResponse>>` -- the caller is responsible for checking the response status.

### GET Methods

```csharp
Task<RestApiResponse<TResponse>> GetAsync<TResponse>(string url, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> GetAsync<TResponse>(HttpRequestInfo info, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> GetAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> GetAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### POST Methods

```csharp
Task<RestApiResponse<TResponse>> PostAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> PostAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### PUT Methods

```csharp
Task<RestApiResponse<TResponse>> PutAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> PutAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### DELETE Methods

```csharp
Task<RestApiResponse<TResponse>> DeleteAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> DeleteAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### PATCH Methods

```csharp
Task<RestApiResponse<TResponse>> PatchAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<RestApiResponse<TResponse>> PatchAsync<TResponse>(IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### Send Methods

Generic send methods that accept an explicit HTTP method:

```csharp
// Explicit HTTP method string + body + info
Task<RestApiResponse<TResponse>> SendAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

// Explicit HTTP method string + body + URL
Task<RestApiResponse<TResponse>> SendAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;

// Body + path + method (defaults to GET)
Task<RestApiResponse<TResponse>> SendAsync<TResponse>(IRequestResponse<TResponse> body, string path, string method = "GET", CancellationToken cancellationToken = default)
    where TResponse : class;

// Body + info (uses body attributes for method/path)
Task<RestApiResponse<TResponse>> SendAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

// Info only, no body
Task<RestApiResponse<TResponse>> SendAsync<TResponse>(HttpRequestInfo info, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### Raw / Untyped Methods

```csharp
// Untyped response (no deserialization of body)
Task<RestApiResponse> SendRequestAsync(object body, HttpRequestInfo info = null, CancellationToken cancellationToken = default);

// Raw HttpResponseMessage
Task<HttpResponseMessage> SendHttpRequestAsync(object body, HttpRequestInfo info = null, CancellationToken cancellationToken = default);
```

## IHttpApiDataClient

Extends `IDisposable`. All request methods return `Task<TResponse>` directly -- the deserialized response object. On non-2xx status codes, a `RequestException` is thrown automatically. On `204 No Content`, methods return `null`.

This interface contains **only** the `*DataAsync` methods -- no properties or authentication. To configure the client, use `IHttpApiClient` (which inherits `IHttpApiDataClient`).

For a dedicated reference page with examples, see [IHttpApiDataClient Reference](./IHttpApiDataClient-Reference.md).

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
Task<TResponse> SendDataAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> SendDataAsync<TResponse>(string httpMethod, IRequestResponse<TResponse> body, string url, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> SendDataAsync<TResponse>(IRequestResponse<TResponse> body, string path, string method = "GET", CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> SendDataAsync<TResponse>(IRequestResponse<TResponse> body, HttpRequestInfo info = null, CancellationToken cancellationToken = default)
    where TResponse : class;

Task<TResponse> SendDataAsync<TResponse>(HttpRequestInfo info, CancellationToken cancellationToken = default)
    where TResponse : class;
```

### Synchronous Wrappers

Extension methods on `IHttpApiDataClient` (defined in `HttpClientDataExtension`). These block the calling thread via `GetAwaiter().GetResult()`.

> **Warning:** Sync wrappers may deadlock in environments with a `SynchronizationContext` (WPF, WinForms, legacy ASP.NET). Prefer async methods when possible.

| Sync Method | Async Equivalent |
|---|---|
| `GetData<T>(string url)` | `GetDataAsync<T>(url)` |
| `GetData<T>(HttpRequestInfo info)` | `GetDataAsync<T>(info)` |
| `GetData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `GetDataAsync<T>(body, info)` |
| `GetData<T>(IRequestResponse<T> body, string url)` | `GetDataAsync<T>(body, url)` |
| `PostData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `PostDataAsync<T>(body, info)` |
| `PostData<T>(IRequestResponse<T> body, string url)` | `PostDataAsync<T>(body, url)` |
| `PutData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `PutDataAsync<T>(body, info)` |
| `PutData<T>(IRequestResponse<T> body, string url)` | `PutDataAsync<T>(body, url)` |
| `DeleteData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `DeleteDataAsync<T>(body, info)` |
| `DeleteData<T>(IRequestResponse<T> body, string url)` | `DeleteDataAsync<T>(body, url)` |
| `PatchData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `PatchDataAsync<T>(body, info)` |
| `PatchData<T>(IRequestResponse<T> body, string url)` | `PatchDataAsync<T>(body, url)` |
| `SendData<T>(string method, IRequestResponse<T> body, HttpRequestInfo info = null)` | `SendDataAsync<T>(method, body, info)` |
| `SendData<T>(string method, IRequestResponse<T> body, string url)` | `SendDataAsync<T>(method, body, url)` |
| `SendData<T>(IRequestResponse<T> body, string path, string method = "GET")` | `SendDataAsync<T>(body, path, method)` |
| `SendData<T>(IRequestResponse<T> body, HttpRequestInfo info = null)` | `SendDataAsync<T>(body, info)` |
| `SendData<T>(HttpRequestInfo info)` | `SendDataAsync<T>(info)` |

## HttpApiClient (Concrete Class)

`HttpApiClient` implements `IHttpApiClient` (which inherits both `IHttpApiOperations` and `IHttpApiDataClient`). It is the single concrete class for all HTTP operations.

### Constructors

```csharp
// Creates a new HttpClient internally (disposed when HttpApiClient is disposed)
public HttpApiClient(string url = null);

// Creates a new HttpClient with a custom HttpMessageHandler
public HttpApiClient(string url, HttpMessageHandler handler);

// Uses an existing HttpClient (caller controls disposal via disposeHttpClient flag)
public HttpApiClient(HttpClient httpClient, bool disposeHttpClient = false);
```

### Properties

| Property | Type | Description |
|---|---|---|
| `Settings` | `HttpApiClientSettings` | Serialization, handlers, authenticator. Defaults to `HttpApiClientSettings.Default`. Cannot be null. |
| `Logger` | `IHttpApiClientLogger` | Request/response logger. Null by default (no logging). |
| `Url` | `string` | Base URL. When `HttpRequestInfo.Path` starts with `http://` or `https://`, the base URL is ignored. |
| `DefaultArgs` | `UrlQueryBuilder` | Query parameters appended to every request. |
| `DefaultHeaders` | `HttpRequestHeaders` | Headers sent with every request. |

## HttpRequestInfo

`HttpRequestInfo` encapsulates per-request configuration: method, path, query parameters, headers, cookies, timeout, and authenticator.

| Property | Type | Default | Description |
|---|---|---|---|
| `Method` | `string` | `null` | HTTP method (GET, POST, PUT, DELETE, PATCH, etc.). |
| `Path` | `string` | `null` | URL path. Absolute URLs (`http://`/`https://`) bypass the client base URL. |
| `Query` | `UrlQueryBuilder` | `new()` | Query parameters for this request. |
| `Headers` | `NameValueCollection` | `new()` | Additional headers for this request. |
| `Cookies` | `CookieCollection` | `new()` | Cookies for this request. |
| `Timeout` | `TimeSpan?` | `null` | Per-request timeout override. |
| `Authenticator` | `IHttpAuthenticator` | `null` | Per-request authenticator override. |
| `AllowNonStandardBody` | `NonStandardBodyMethods` | `None` | Allows body on GET/DELETE requests. |

`HttpRequestInfo` supports deep cloning via `Clone(string method = null)`.

### Per-Request Timeout

The `Timeout` property overrides the global `HttpClient.Timeout` for a single request. When `null`, the global timeout applies.

Internally, `HttpApiClient` creates a linked `CancellationTokenSource` with `CancelAfter` set to the specified timeout, so the request is cancelled via the standard cancellation mechanism.

```csharp
using JanusRequest;

var client = new HttpApiClient("https://api.example.com");

// This request has a 5-second timeout, regardless of HttpClient.Timeout
var info = new HttpRequestInfo
{
    Path = "/api/slow-endpoint",
    Method = "GET",
    Timeout = TimeSpan.FromSeconds(5)
};

var response = await client.GetAsync<MyResponse>(info);
// Throws TaskCanceledException/OperationCanceledException if the request exceeds 5 seconds
```

### Per-Request Authenticator

The `Authenticator` property overrides `HttpApiClientSettings.Authenticator` for a single request. This is useful when different endpoints require different authentication strategies.

The authenticator implements `IHttpAuthenticator`:

```csharp
public interface IHttpAuthenticator
{
    Task AuthenticateAsync(HttpRequestMessage request, HttpClient httpClient);
    Task<bool> HandleUnauthorizedAsync(HttpRequestMessage request, HttpResponseMessage response, HttpClient httpClient);
}
```

The flow is:

1. Before the request is sent, `AuthenticateAsync` is called to apply credentials.
2. If the response is `401 Unauthorized` or `403 Forbidden`, `HandleUnauthorizedAsync` is called.
3. If `HandleUnauthorizedAsync` returns `true`, the request is retried once with the updated credentials.

Resolution order: `HttpRequestInfo.Authenticator` > `HttpApiClientSettings.Authenticator` > no authenticator.

Built-in authenticator implementations:

- `AuthorizationHeaderAuthenticator` -- sets the `Authorization` header with a given scheme and value. Has a static `Basic(username, password)` factory method.
- `ApiKeyAuthenticator` -- sets a custom header (default `X-API-Key`) with the API key value.

```csharp
using JanusRequest;

var client = new HttpApiClient("https://api.example.com");

// Global authenticator via settings
client.Settings.Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "global-token");

// Per-request override
var info = new HttpRequestInfo
{
    Path = "/api/admin/resource",
    Method = "GET",
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "admin-token")
};

var response = await client.GetAsync<AdminResponse>(info);
// Uses the per-request admin authenticator, not the global one
```

## Authentication

`HttpApiClient` provides built-in authentication methods that set headers on the underlying `HttpClient`:

| Method | Header Set |
|---|---|
| `SetBasicAuthentication(user, pass)` | `Authorization: Basic {base64}` |
| `SetBearerAuthentication(token)` | `Authorization: Bearer {token}` |
| `SetApiKeyAuthentication(key, header)` | `{header}: {key}` (default: `X-API-Key`) |
| `SetAuthentication(scheme, value)` | `Authorization: {scheme} {value}` |
| `ClearAuthentication()` | Removes `Authorization` header |

All methods return `IHttpApiClient` for fluent chaining. These methods are only available via `IHttpApiClient`, not `IHttpApiDataClient`.

For dynamic authentication (token refresh, OAuth flows), use `IHttpAuthenticator` via `HttpApiClientSettings.Authenticator` or `HttpRequestInfo.Authenticator`.

## Lifecycle & Disposal

`HttpApiClient` implements `IDisposable`. Whether the underlying `HttpClient` is disposed depends on the constructor used:

| Constructor | Disposes HttpClient? |
|---|---|
| `HttpApiClient(string url)` | Yes (created internally) |
| `HttpApiClient(string url, HttpMessageHandler handler)` | Yes (created internally) |
| `HttpApiClient(HttpClient httpClient, bool disposeHttpClient = false)` | Only if `disposeHttpClient` is `true` |

When using DI with `AddJanusRequestClient`, the `HttpClient` is managed by `IHttpClientFactory` and is not disposed by `HttpApiClient`.

## Dependency Injection

`AddJanusRequestClient` registers `HttpApiClient` as a typed client via `IHttpClientFactory` and also registers both interface aliases:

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
        http.Timeout = TimeSpan.FromSeconds(30);
    });
```

Registered services:

| Service Type | Lifetime | Resolved As |
|---|---|---|
| `HttpApiClient` | Transient | Typed client from `IHttpClientFactory` |
| `IHttpApiClient` | Transient | Resolves to `HttpApiClient` |
| `IHttpApiDataClient` | Transient | Resolves to `HttpApiClient` |
| `HttpApiClientSettings` | Singleton | Configured via `configureSettings` callback |
| `IHttpApiClientLogger` | Singleton | `LoggingHttpApiClientLogger` (bridges to `ILogger<HttpApiClient>`) |
| `IHttpApiClientFactory` | Singleton | For creating named clients |

Inject whichever interface matches your needs:

```csharp
public class OrderService
{
    private readonly IHttpApiClient _client;

    public OrderService(IHttpApiClient client)
    {
        _client = client;
    }

    public async Task<Order> GetOrderAsync(int id)
    {
        // Using DataAsync: throws RequestException on non-2xx; returns null on 204
        return await _client.GetDataAsync<Order>($"/api/orders/{id}");
    }

    public async Task<RestApiResponse<Order>> GetOrderWithStatusAsync(int id)
    {
        // Using Async: returns RestApiResponse for manual status inspection
        return await _client.GetAsync<Order>($"/api/orders/{id}");
    }
}
```

> **Tip:** Prefer injecting `IHttpApiClient` over `IHttpApiDataClient` -- it gives access to properties, authentication, and both method styles (`*Async` and `*DataAsync`).

## Testing

Both interfaces can be mocked. Because `HttpApiClient` methods are `virtual`, you can also create test doubles by subclassing.

```csharp
// Mocking IHttpApiDataClient with Moq
var mock = new Mock<IHttpApiDataClient>();
mock.Setup(c => c.GetDataAsync<Order>(It.IsAny<string>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync(new Order { Id = 1, Total = 99.99m });

var service = new OrderService(mock.Object);
var order = await service.GetOrderAsync(1);
Assert.Equal(1, order.Id);
```

```csharp
// Mocking IHttpApiClient with Moq
var mock = new Mock<IHttpApiClient>();
mock.Setup(c => c.GetAsync<Order>(It.IsAny<string>(), It.IsAny<CancellationToken>()))
    .ReturnsAsync(new RestApiResponse<Order>
    {
        Status = HttpStatusCode.OK,
        Data = new Order { Id = 1 }
    });
```
