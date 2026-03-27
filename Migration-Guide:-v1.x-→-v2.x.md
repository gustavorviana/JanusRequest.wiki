This guide covers all breaking changes and how to update your code.

---

## 1. Project structure

Source files moved from `JanusRequest/` (root) to `src/JanusRequest/`. This only affects you if you reference project files directly (e.g., `ProjectReference` paths in `.csproj`). NuGet package consumers are not affected.

---

## 2. `IHttpApiClient` interface

`HttpApiClient` now implements `IHttpApiClient`. All public async methods are also declared `virtual`, enabling mocking and subclassing.

**Action:** Replace direct `HttpApiClient` dependencies with `IHttpApiClient` where possible for better testability.

```csharp
// v1.x
public class MyService
{
    private readonly HttpApiClient _client;
    public MyService(HttpApiClient client) => _client = client;
}

// v2.x
public class MyService
{
    private readonly IHttpApiClient _client;
    public MyService(IHttpApiClient client) => _client = client;
}
```

---

## 3. Sync extension methods now target `IHttpApiClient`

Extension methods like `Get`, `Post`, `Put`, `Delete`, `Patch`, and `Send` now extend `IHttpApiClient` instead of `HttpApiClient`.

**Action:** No code changes needed if you call the methods directly. If you stored a reference to the extension method group, update the type signature.

---

## 4. `IRequestResponse<T, TDeserializer>` deprecated

The two-generic-parameter interface for specifying a custom deserializer on the request type is now deprecated.

**Action:** Use the `[ResponseDeserializer]` attribute on the response type, or register via `HttpApiClientSettings.AddDeserializer`.

```csharp
// v1.x
[Request("/users/{id}")]
public class GetUserRequest : IRequestResponse<UserResponse, UserDeserializer>
{
    [PathOnly] public int Id { get; set; }
}

// v2.x — Option A: attribute on response type
[ResponseDeserializer(typeof(UserDeserializer))]
public class UserResponse { public int Id { get; set; } }

[Request("/users/{id}")]
public class GetUserRequest : IRequestResponse<UserResponse>
{
    [PathOnly] public int Id { get; set; }
}

// v2.x — Option B: register in settings
var settings = new HttpApiClientSettings();
settings.AddDeserializer<UserResponse, UserDeserializer>();
```

---

## 5. `HttpApiClient.GetDeserializerType` deprecated

The static method `HttpApiClient.GetDeserializerType(Type)` is deprecated.

**Action:** Use `HttpApiClientSettings.GetDeserializerType` instead.

```csharp
// v1.x
var type = HttpApiClient.GetDeserializerType(typeof(MyResponse));

// v2.x
var type = settings.GetDeserializerType(typeof(MyResponse));
```

---

## 6. `DefaultContentType` renamed to `DefaultMediaType`

`HttpApiClientSettings.DefaultContentType` is now `DefaultMediaType`. The old property is kept as an `[Obsolete]` proxy.

**Action:** Replace `DefaultContentType` with `DefaultMediaType`.

```csharp
// v1.x
settings.DefaultContentType = "application/xml";

// v2.x
settings.DefaultMediaType = "application/xml";
```

---

## 7. `AddJanusRequestClient` signature changed (DI)

The `configureClient` parameter was removed from the primary overload. Configure the `HttpClient` via the returned `IHttpClientBuilder`.

**Action:** Move `HttpClient` configuration to `.ConfigureHttpClient()`.

```csharp
// v1.x
services.AddJanusRequestClient(
    configureClient: (provider, httpClient) =>
    {
        httpClient.BaseAddress = new Uri("https://api.example.com");
    },
    configureSettings: settings =>
    {
        settings.SetHandlers(new HttpErrorHandler());
    });

// v2.x
services
    .AddJanusRequestClient(settings =>
    {
        settings.SetHandlers(new HttpErrorHandler());
    })
    .ConfigureHttpClient((provider, httpClient) =>
    {
        httpClient.BaseAddress = new Uri("https://api.example.com");
    });
```

---

## 8. Named clients in DI

v2.x introduces named client support via `AddJanusRequestClient(name, configureClient)`.

```csharp
// Register named client
services
    .AddJanusRequestClient("payments", (provider, client) =>
    {
        client.SetBearerAuthentication(provider.GetRequiredService<ITokenService>().GetToken());
    })
    .ConfigureHttpClient((_, http) => http.BaseAddress = new Uri("https://payments.example.com"));

// Resolve
var client = factory.CreateClient("payments");
```

---

## 9. `DeserializationException`

Deserialization errors are now wrapped in `DeserializationException` (extends `RequestException`) instead of being thrown as raw `JsonException`/`XmlException` etc.

**Action:** If you catch specific serialization exceptions, update your catch blocks.

```csharp
// v1.x
try { await client.GetAsync<MyResponse>("/data"); }
catch (JsonException ex) { /* handle */ }

// v2.x
try { await client.GetAsync<MyResponse>("/data"); }
catch (DeserializationException ex)
{
    Console.WriteLine($"Failed to deserialize {ex.TargetType.Name}");
    Console.WriteLine($"Raw content: {ex.Content}");
    Console.WriteLine($"Original error: {ex.InnerException.Message}");
}
```

---

## 10. New attributes

v2.x adds attribute-based support for HTTP headers and cookies on request objects:

| Attribute | Purpose |
|---|---|
| `[Header("X-Custom")]` | Send property value as an HTTP header |
| `[HeaderCollection]` | Send dictionary/collection as multiple headers |
| `[Cookie("session")]` | Send property value as an HTTP cookie |
| `[CookieCollection]` | Send dictionary/collection as multiple cookies |
| `[ResponseDeserializer(typeof(T))]` | Define custom deserializer on the response type |

```csharp
[Request("/api/data")]
[ContentType(HttpContentType.Json)]
public class MyRequest : IRequestResponse<MyResponse>
{
    [Header("X-Correlation-Id")]
    public string CorrelationId { get; set; }

    [Cookie("session")]
    public string SessionToken { get; set; }

    public string Payload { get; set; }
}
```

Properties marked with `[Header]`, `[HeaderCollection]`, `[Cookie]`, or `[CookieCollection]` are automatically excluded from the request body.

---

## 11. Query string behavior for DELETE requests

In v1.x, `DELETE` requests sent all object properties as query string parameters (same as `GET`). In v2.x, `DELETE` is treated like `POST`/`PUT` — only properties marked with `[QueryArg]` are included in the query string.

**Action:** If you relied on the old behavior, add `[QueryArg]` to the properties you want in the query string, or set `AllowNonStandardBody = NonStandardBodyMethods.Delete` on `HttpRequestInfo`.

```csharp
// v1.x — all properties went to query string on DELETE
[Request("/items/{id}")]
public class DeleteItemRequest : IRequestResponse<DeleteResponse>
{
    [PathOnly] public int Id { get; set; }
    public string Reason { get; set; } // went to ?Reason=...
}

// v2.x — explicitly mark query properties
[Request("/items/{id}")]
public class DeleteItemRequest : IRequestResponse<DeleteResponse>
{
    [PathOnly] public int Id { get; set; }
    [QueryArg] public string Reason { get; set; } // now explicit
}
```

---

## 12. `net45` removed from DI package

`JanusRequest.Extensions.DependencyInjection` no longer targets `net45`. It now targets `netstandard2.0; net5.0; net6.0; net8.0`.

**Action:** If you use the DI package on .NET Framework 4.5, you must upgrade to at least `net472` (via `netstandard2.0` compatibility).
