`HttpApiClient` is the main entry point for making REST API requests. It provides automatic serialization/deserialization, fluent authentication, error handling, and recovery mechanisms. `IHttpApiClient` is the interface abstraction for dependency injection and testability.

---

## Table of Contents

- [IHttpApiClient Interface](#ihttpapiclient-interface)
- [Constructors](#constructors)
- [Properties](#properties)
- [Authentication](#authentication)
- [Request Methods](#request-methods)
  - [GET (without body)](#get-without-body)
  - [GET, POST, PUT, DELETE, PATCH (with body)](#get-post-put-delete-patch-with-body)
  - [SendAsync (custom method)](#sendasync-custom-method)
  - [Raw HTTP Access](#raw-http-access)
- [Lifecycle and Disposal](#lifecycle-and-disposal)
- [Using IHttpApiClient for Testing](#using-ihttpapiclient-for-testing)

---

## IHttpApiClient Interface

`IHttpApiClient` exposes all the public members of `HttpApiClient` as an interface, enabling:
- **Dependency Injection** — register `IHttpApiClient` in your DI container
- **Unit Testing** — mock `IHttpApiClient` with NSubstitute, Moq, or any mocking framework
- **Abstraction** — decouple your code from the concrete implementation

```csharp
using JanusRequest;

public interface IHttpApiClient : IDisposable
{
    HttpApiClientSettings Settings { get; set; }
    IHttpApiClientLogger Logger { get; set; }
    string Url { get; set; }
    UrlQueryBuilder DefaultArgs { get; set; }
    HttpRequestHeaders DefaultHeaders { get; }

    // Authentication
    HttpApiClient SetBasicAuthentication(string username, string password);
    HttpApiClient SetBearerAuthentication(string token);
    HttpApiClient SetApiKeyAuthentication(string apiKey, string headerName = "X-API-Key");
    HttpApiClient SetAuthentication(string scheme, string value);
    HttpApiClient ClearAuthentication();

    // Request methods (async)
    Task<RestApiResponse<TResponse>> GetAsync<TResponse>(string url, ...) where TResponse : class;
    Task<RestApiResponse<TResponse>> GetAsync<TResponse>(HttpRequestInfo info, ...) where TResponse : class;
    Task<RestApiResponse<TResponse>> GetAsync<TResponse>(IRequestResponse<TResponse> body, ...) where TResponse : class;
    Task<RestApiResponse<TResponse>> PostAsync<TResponse>(...) where TResponse : class;
    Task<RestApiResponse<TResponse>> PutAsync<TResponse>(...) where TResponse : class;
    Task<RestApiResponse<TResponse>> DeleteAsync<TResponse>(...) where TResponse : class;
    Task<RestApiResponse<TResponse>> PatchAsync<TResponse>(...) where TResponse : class;
    Task<RestApiResponse<TResponse>> SendAsync<TResponse>(...) where TResponse : class;
    Task<RestApiResponse> SendRequestAsync(object body, ...);
    Task<HttpResponseMessage> SendHttpRequestAsync(object body, ...);
}
```

---

## Constructors

### With base URL (creates its own HttpClient)

```csharp
using var client = new HttpApiClient("https://api.example.com");
```

The internal `HttpClient` is disposed when the `HttpApiClient` is disposed.

### With base URL and custom handler

```csharp
var handler = new HttpClientHandler
{
    AutomaticDecompression = DecompressionMethods.GZip
};
using var client = new HttpApiClient("https://api.example.com", handler);
```

### With existing HttpClient

```csharp
var httpClient = new HttpClient { BaseAddress = new Uri("https://api.example.com") };

// Client does NOT own the HttpClient (default)
var client1 = new HttpApiClient(httpClient);

// Client owns the HttpClient and will dispose it
var client2 = new HttpApiClient(httpClient, disposeHttpClient: true);
```

---

## Properties

| Property | Type | Description |
|---|---|---|
| `Settings` | `HttpApiClientSettings` | Controls serialization, handlers, content types, and validation. Throws `ArgumentNullException` if set to null. |
| `Logger` | `IHttpApiClientLogger` | Optional logger for request/response/error lifecycle hooks. |
| `Url` | `string` | Base URL for API requests. Set automatically from constructor or `HttpClient.BaseAddress`. |
| `DefaultArgs` | `UrlQueryBuilder` | Default query parameters added to every request. |
| `DefaultHeaders` | `HttpRequestHeaders` | Default HTTP headers sent with every request (from the underlying `HttpClient`). |

```csharp
var client = new HttpApiClient("https://api.example.com")
{
    Settings = new HttpApiClientSettings
    {
        DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ",
        ValidateRequest = true
    },
    Logger = new ConsoleLogger()
};

// Add default query params to all requests
client.DefaultArgs.Set("api_version", "2");

// Add default headers
client.DefaultHeaders.Add("X-Client-Version", "1.0");
```

---

## Authentication

All authentication methods return `this` for fluent chaining.

```csharp
// Bearer token (OAuth 2.0 / JWT)
var client = new HttpApiClient("https://api.example.com")
    .SetBearerAuthentication("eyJhbGci...");

// HTTP Basic
var client = new HttpApiClient("https://api.example.com")
    .SetBasicAuthentication("username", "password");

// API key via custom header
var client = new HttpApiClient("https://api.example.com")
    .SetApiKeyAuthentication("my-api-key", "X-API-Key");

// Custom scheme
var client = new HttpApiClient("https://api.example.com")
    .SetAuthentication("Digest", "realm-value");

// Remove authentication
client.ClearAuthentication();
```

---

## Request Methods

### GET (without body)

For simple GETs that don't need a request body:

```csharp
// By URL string
var response = await client.GetAsync<UserResponse>("/users/42");

// By HttpRequestInfo (for extra headers, query params, etc.)
var info = new HttpRequestInfo
{
    Path = "/users/42",
    Query = new UrlQueryBuilder().Set("include", "profile")
};
var response = await client.GetAsync<UserResponse>(info);
```

The `GetAsync<TResponse>(HttpRequestInfo)` overload always forces the method to GET, regardless of what `Method` is set on the info object.

### GET, POST, PUT, DELETE, PATCH (with body)

All verbs accept a typed request body implementing `IRequestResponse<TResponse>`:

```csharp
[Request("/api/users", Method = "POST")]
[ContentType(HttpContentType.Json)]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
    public string Email { get; set; }
}

// With default path from [Request] attribute
var response = await client.PostAsync(new CreateUserRequest
{
    Name = "John",
    Email = "john@example.com"
});

// With URL override
var response = await client.PostAsync(request, "/api/v2/users");

// With HttpRequestInfo override
var info = new HttpRequestInfo
{
    Headers = new NameValueCollection { ["X-Custom"] = "value" }
};
var response = await client.PostAsync(request, info);
```

Available overloads for each verb:

```csharp
// With request body + optional HttpRequestInfo
await client.GetAsync(body, info);
await client.PostAsync(body, info);
await client.PutAsync(body, info);
await client.DeleteAsync(body, info);
await client.PatchAsync(body, info);

// With request body + string URL override
await client.GetAsync(body, "/custom/path");
await client.PostAsync(body, "/custom/path");
await client.PutAsync(body, "/custom/path");
await client.DeleteAsync(body, "/custom/path");
await client.PatchAsync(body, "/custom/path");
```

### SendAsync (custom method)

For non-standard HTTP methods or when you need full control:

```csharp
// With explicit HTTP method
var response = await client.SendAsync("OPTIONS", body, info);
var response = await client.SendAsync("OPTIONS", body, "/custom/path");

// With body, path, and method
var response = await client.SendAsync(body, "/api/items", "PUT");

// With body and HttpRequestInfo (uses method from info or [Request] attribute)
var response = await client.SendAsync(body, info);

// Without body (info-only)
var response = await client.SendAsync<UserResponse>(info);
```

### Raw HTTP Access

For cases where you need the raw `HttpResponseMessage` or an untyped response:

```csharp
// Returns HttpResponseMessage directly
var httpResponse = await client.SendHttpRequestAsync(requestBody, info);
var content = await httpResponse.Content.ReadAsStringAsync();
var headers = httpResponse.Headers;

// Returns RestApiResponse (without typed Data)
var response = await client.SendRequestAsync(requestBody, info);
Console.WriteLine(response.Status);
```

### Synchronous equivalents

All async methods have synchronous counterparts via `HttpClientExtension`:

```csharp
var response = client.Get<UserResponse>("/users/42");
var response = client.Post(request);
var response = client.Put(request, "/custom/path");
var response = client.Delete(request);
var response = client.Patch(request);
var response = client.Send(request);
var response = client.Send("PUT", request, "/custom/path");
var response = client.SendRequest(requestBody);
var response = client.SendWebRequest(requestBody);
```

---

## Lifecycle and Disposal

`HttpApiClient` implements `IDisposable`. The disposal behavior depends on how it was created:

```csharp
// Option 1: Client creates and owns its HttpClient
using var client = new HttpApiClient("https://api.example.com");
// HttpClient is disposed when client is disposed

// Option 2: Shared HttpClient (not disposed by client)
var httpClient = new HttpClient { BaseAddress = new Uri("https://api.example.com") };
var client1 = new HttpApiClient(httpClient, disposeHttpClient: false);
var client2 = new HttpApiClient(httpClient, disposeHttpClient: false);
// httpClient must be disposed separately

// Option 3: Client owns a provided HttpClient
var client = new HttpApiClient(new HttpClient(), disposeHttpClient: true);
// HttpClient is disposed when client is disposed
```

After disposal, any attempt to send requests throws `ObjectDisposedException`.

---

## Using IHttpApiClient for Testing

Since `HttpApiClient` implements `IHttpApiClient` and all request methods are `virtual`, you have two options for testing:

### Option 1: Mock the interface

```csharp
using NSubstitute;

var mockClient = Substitute.For<IHttpApiClient>();
mockClient.GetAsync<UserResponse>("/users/42")
    .Returns(new RestApiResponse<UserResponse>(
        new HttpResponseMessage(HttpStatusCode.OK),
        new UserResponse { Id = 42, Name = "Test" }));

var service = new UserService(mockClient);
var user = await service.GetUserAsync(42);

Assert.Equal("Test", user.Name);
```

### Option 2: Subclass and override

Since all request methods are `virtual`, you can create a test subclass:

```csharp
public class TestableHttpApiClient : HttpApiClient
{
    public TestableHttpApiClient() : base("https://test.example.com") { }

    public override async Task<RestApiResponse<TResponse>> GetAsync<TResponse>(
        string url, CancellationToken cancellationToken = default)
    {
        // Return test data
        return new RestApiResponse<TResponse>(
            new HttpResponseMessage(HttpStatusCode.OK),
            default);
    }
}
```

### Option 3: Inject via DI

When using `JanusRequest.Extensions.DependencyInjection`:

```csharp
public class UserService
{
    private readonly HttpApiClient _client;

    public UserService(IHttpApiClientFactory factory)
        => _client = factory.CreateClient();

    public async Task<UserResponse> GetUserAsync(int id)
    {
        var response = await _client.GetAsync<UserResponse>($"/users/{id}");
        return response.Data;
    }
}
```
