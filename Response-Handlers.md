Handlers process HTTP responses for error mapping and automatic recovery. JanusRequest includes two built-in handlers: `HttpErrorHandler` for exception mapping and `ThrottleRecoveryHandler` for automatic retry on rate limiting.

## HttpErrorHandler

The built-in error handler catches all non-2xx responses and maps them to typed exceptions:

| Status Code | Exception | Details |
|-------------|-----------|---------|
| 401 Unauthorized | `UnauthorizedAccessException` | `"The server refused the API credentials."` |
| 429 Too Many Requests | `ThrottlingException` | Includes `RetryAfter` and `RequestLimit` from response headers |
| All other errors | `RequestException` | Includes status code, response body, headers, and request URL |

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(new HttpErrorHandler());
```

### RequestException

Thrown for most HTTP errors. Provides full context about the failure:

| Property | Type | Description |
|----------|------|-------------|
| `StatusCode` | `HttpStatusCode` | The HTTP status code |
| `Response` | `string` | The response body content |
| `Headers` | `IReadOnlyDictionary<string, IReadOnlyList<string>>` | Response headers |
| `Url` | `string` | The request URL that failed |

```csharp
try
{
    var result = await client.GetAsync<MyResponse>("/api/data");
}
catch (RequestException ex)
{
    Console.WriteLine($"Status: {ex.StatusCode}");
    Console.WriteLine($"Body: {ex.Response}");
    Console.WriteLine($"URL: {ex.Url}");
}
```

### ThrottlingException

Thrown when the server responds with 429 (Too Many Requests):

| Property | Type | Description |
|----------|------|-------------|
| `RetryAfter` | `int` | Seconds until retry is allowed (from `Retry-After` header) |
| `RequestLimit` | `int` | Maximum requests allowed in the rate limit window |
| `IsFatal` | `bool` | Whether this error should not be retried |
| `RetryAt` | `DateTime` | UTC time when retry is allowed (`UtcNow + RetryAfter`) |

The `RequestLimit` value is extracted from the first available header: `X-RateLimit-Limit`, `X-Rate-Limit-Limit`, `RequestLimit`, or `Rate-Limit-Limit`.

### DeserializationException

Extends `RequestException`. Thrown when the response body cannot be deserialized into the expected type:

| Property | Type | Description |
|----------|------|-------------|
| `Content` | `string` | The raw response content that failed to deserialize |
| `TargetType` | `Type` | The target type for deserialization |
| `InnerException` | `Exception` | The original deserialization error |

```csharp
try
{
    var result = await client.GetAsync<MyResponse>("/api/data");
}
catch (DeserializationException ex)
{
    Console.WriteLine($"Failed to deserialize to {ex.TargetType.Name}");
    Console.WriteLine($"Raw content: {ex.Content}");
}
```

## ThrottleRecoveryHandler

Automatically retries requests that receive a 429 response. Reads the `Retry-After` header, waits for the specified duration, then resends the original request.

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(new HttpErrorHandler(), new ThrottleRecoveryHandler());
```

With this configuration, 429 responses are handled transparently — the caller does not see the throttling unless the retry also fails.

## Execution Pipeline

When a request receives a non-2xx response, handlers are evaluated in two phases:

```
Request → HTTP Response
           │
           ├─ 2xx → Success (return response)
           │
           └─ Non-2xx
               │
               ├─ Phase 1: Recovery
               │   Search for IHttpRecoveryHandler where CanHandle() is true
               │   If found → RecoverAsync() → return new response
               │
               └─ Phase 2: Error Mapping
                   Search for HttpErrorHandler where CanHandle() is true
                   If found → MapExceptionAsync() → throw exception
                   If not found → return response as-is
```

**Recovery handlers run first.** If a recovery handler exists and `CanHandle()` returns true, it gets the chance to retry the request before any error mapping occurs. If recovery succeeds (returns 2xx), the error handler is never invoked.

## Registering Handlers

Use `SetHandlers` on `HttpApiClientSettings` to register handlers:

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new HttpErrorHandler(),
    new ThrottleRecoveryHandler()
);

var client = new HttpApiClient(new HttpClient())
{
    Settings = settings
};
```

The order of registration does not matter — handlers are selected by type and `CanHandle()` evaluation, not by position.

## Creating Custom Handlers

### Custom Error Handler

Subclass `HttpErrorHandler` to customize exception mapping:

```csharp
public class MyErrorHandler : HttpErrorHandler
{
    public override async Task<Exception> MapExceptionAsync(HttpResponseMessage response)
    {
        if (response.StatusCode == HttpStatusCode.Forbidden)
        {
            var body = await response.Content.ReadAsStringAsync();
            return new ForbiddenException(body);
        }

        // Fall back to default mapping for other status codes
        return await base.MapExceptionAsync(response);
    }
}
```

Register it instead of the default:

```csharp
settings.SetHandlers(new MyErrorHandler(), new ThrottleRecoveryHandler());
```

You can also override `CanHandle` to narrow the scope:

```csharp
public class ClientErrorHandler : HttpErrorHandler
{
    public override bool CanHandle(HttpResponseMessage response)
        => (int)response.StatusCode >= 400 && (int)response.StatusCode < 500;
}
```

### Custom Recovery Handler

Implement `IHttpRecoveryHandler` for automatic retry logic:

```csharp
public class ServiceUnavailableRecoveryHandler : IHttpRecoveryHandler
{
    public bool CanHandle(HttpResponseMessage response)
        => response.StatusCode == HttpStatusCode.ServiceUnavailable;

    public async Task<HttpResponseMessage> RecoverAsync(HttpRecoveryContext context)
    {
        // Wait 2 seconds before retrying
        await Task.Delay(2000, context.CancellationToken);
        return await context.ResendAsync();
    }
}
```

#### HttpRecoveryContext

The context passed to `RecoverAsync` provides everything needed for recovery:

| Property | Type | Description |
|----------|------|-------------|
| `Client` | `HttpClient` | The HTTP client for sending requests |
| `Request` | `HttpRequestMessage` | The original request that failed |
| `Response` | `HttpResponseMessage` | The failed response |
| `CancellationToken` | `CancellationToken` | Token for cancelling the recovery |

| Method | Description |
|--------|-------------|
| `ResendAsync()` | Resends the original request using the same client and cancellation token |

### Combining Handlers

Register multiple handlers together — each is evaluated independently:

```csharp
settings.SetHandlers(
    new MyErrorHandler(),                          // custom error mapping
    new ThrottleRecoveryHandler(),                 // retry on 429
    new ServiceUnavailableRecoveryHandler()         // retry on 503
);
```

## Exception Reference

| Exception | Base Class | Thrown When |
|-----------|------------|-------------|
| `RequestException` | `Exception` | Non-2xx response (general) |
| `ThrottlingException` | `Exception` | 429 Too Many Requests |
| `DeserializationException` | `RequestException` | Response body cannot be deserialized |
| `UnauthorizedAccessException` | `SystemException` | 401 Unauthorized |
