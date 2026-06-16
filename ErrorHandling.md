## Table of Contents

- [Default Behavior](#default-behavior)
- [Setting Up Handlers](#setting-up-handlers)
- [HttpErrorHandler](#httperrorhandler)
  - [Exception Mapping](#exception-mapping)
- [ThrottleRecoveryHandler](#throttlerecoveryhandler)
- [ThrottleRetryHandler](#throttleretryhandler)
- [RequestException](#requestexception)
- [ProblemDetailsException](#problemdetailsexception)
- [ThrottlingException](#throttlingexception)
- [DeserializationException](#deserializationexception)
- [Custom Error Handlers](#custom-error-handlers)
- [Custom Recovery Handlers](#custom-recovery-handlers)
  - [HttpRecoveryContext](#httprecoverycontext)
- [Handler Order](#handler-order)
- [References](#references)

## Default Behavior

By default, `HttpApiClient` returns the response without throwing for non-success status codes. To enable automatic error mapping, register handlers.

When using the `*DataAsync` methods on `IHttpApiDataClient`, errors are always thrown: `ProblemDetailsException` when the response body conforms to RFC 9457, `RequestException` otherwise. See [Problem Details](./Problem-Details.md) for details.

## Setting Up Handlers

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new ThrottleRetryHandler(),
    new HttpErrorHandler()
);

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

## HttpErrorHandler

Default implementation of `IHttpErrorHandler`. Maps HTTP error responses (status code >= 400) to .NET exceptions. 1xx and 3xx responses are not considered errors.

### Exception Mapping

| Status Code | Exception |
|---|---|
| 429 (Too Many Requests) | `ThrottlingException` |
| Any 4xx/5xx with RFC 9457 problem details body | `ProblemDetailsException` |
| Any other 4xx/5xx | `RequestException` |

```csharp
try
{
    var response = await client.GetAsync(request);
}
catch (ThrottlingException ex)
{
    Console.WriteLine($"Rate limited. Retry after {ex.RetryAfter} seconds");
    Console.WriteLine($"Retry at: {ex.RetryAt}");
    Console.WriteLine($"Request limit: {ex.RequestLimit}");
}
catch (ProblemDetailsException ex)
{
    // Most specific: RFC 9457 problem+json bodies (also a RequestException)
    Console.WriteLine($"{ex.Title}: {ex.Detail}");
}
catch (RequestException ex)
{
    Console.WriteLine($"HTTP {ex.StatusCode}");
    Console.WriteLine($"Response: {ex.Response}");
    Console.WriteLine($"URL: {ex.Url}");

    foreach (var header in ex.Headers)
        Console.WriteLine($"{header.Key}: {string.Join(", ", header.Value)}");
}
```

To throw a specific exception for a given status (for example, your own `AuthenticationFailedException` for 401), implement `IHttpErrorHandler` with a status-specific `CanHandle` and register it **before** the default handler — first match wins:

```csharp
settings.SetHandlers(
    new UnauthorizedHandler(),  // CanHandle returns true only for 401
    new HttpErrorHandler()      // fallback for all other 4xx/5xx
);
```

## ThrottleRecoveryHandler

Simple recovery handler for `429 Too Many Requests`. Performs a single retry after waiting for the `Retry-After` header value.

```csharp
settings.SetHandlers(
    new ThrottleRecoveryHandler(),
    new HttpErrorHandler()
);
```

When a 429 is received:

1. Reads `Retry-After` header (seconds)
2. Waits the specified duration
3. Automatically resends the request
4. If recovery fails, the error flows to `HttpErrorHandler`

## ThrottleRetryHandler

Full-featured retry handler for transient HTTP errors. Supports multiple retry attempts with configurable delay strategies and respects the `Retry-After` header per RFC 9110.

Default retryable status codes: 408, 429, 503, 504.

```csharp
settings.SetHandlers(
    new ThrottleRetryHandler(maxRetries: 5, baseDelaySeconds: 2.0, maxDelaySeconds: 120.0),
    new HttpErrorHandler()
);
```

Available delay strategies:

- `RetryDelayStrategy.ExponentialBackoff` -- `baseDelay * 2^(attempt - 1)` (default)
- `RetryDelayStrategy.Jitter` -- exponential backoff multiplied by a random factor between 0.5 and 1.5

For a full reference, see [Response Handlers](./Response-Handlers.md#throttleretryhandler).

## RequestException

Contains detailed information about the failed request:

```csharp
public class RequestException : Exception
{
    public HttpStatusCode StatusCode { get; }
    public string Response { get; }
    public IReadOnlyDictionary<string, IReadOnlyList<string>> Headers { get; }
    public string Url { get; set; }
}
```

## ProblemDetailsException

Thrown by `*DataAsync` methods (and by `RestApiResponse.EnsureSuccessStatusCode()`) when the error response is an RFC 9457 problem details document. Extends `RequestException`, so a single `catch (RequestException)` still works.

```csharp
public class ProblemDetailsException : RequestException
{
    public ProblemDetails Problem { get; }
    public string Type { get; }
    public string Title { get; }
    public string Detail { get; }
    public string Instance { get; }
    public IReadOnlyDictionary<string, ProblemExtensionNode> Extensions { get; }
}
```

```csharp
try
{
    var user = await client.GetDataAsync<UserResponse>("/users/42");
}
catch (ProblemDetailsException ex)
{
    Console.WriteLine($"{ex.Title}: {ex.Detail}");
    // ex.Problem.Extensions for additional members (e.g. validation errors, traceId)
}
```

For the full reference, see [Problem Details](./Problem-Details.md).

## ThrottlingException

Contains rate limiting information:

```csharp
public class ThrottlingException : Exception
{
    public int RetryAfter { get; }      // Seconds to wait
    public int RequestLimit { get; }    // Rate limit ceiling
    public bool IsFatal { get; set; }   // Should not retry
    public DateTime RetryAt { get; }    // UTC datetime for retry
}
```

## DeserializationException

When the HTTP response is successful but the response body cannot be deserialized into the expected type, a `DeserializationException` is thrown. This exception extends `RequestException` and provides the raw response content for debugging.

```csharp
try
{
    var response = await client.GetAsync(request);
}
catch (DeserializationException ex)
{
    Console.WriteLine($"Failed to deserialize response as {ex.TargetType.Name}");
    Console.WriteLine($"HTTP {ex.StatusCode}");
    Console.WriteLine($"Raw content: {ex.Content}");
    Console.WriteLine($"Parse error: {ex.InnerException.Message}");
}
```

```csharp
public class DeserializationException : RequestException
{
    public string Content { get; }       // Raw response body
    public Type TargetType { get; }      // Type that failed to deserialize
    // InnerException contains the original deserialization error (JsonException, etc.)
}
```

## Custom Error Handlers

Implement `IHttpErrorHandler` directly when you want full control, or extend `HttpErrorHandler` to reuse the default mapping (problem details, throttling) and override pieces:

```csharp
public class CustomErrorHandler : HttpErrorHandler
{
    protected override Exception OnThrottling(HttpResponseMessage response)
    {
        // Custom throttling behavior
        return base.OnThrottling(response);
    }
}
```

Implementing the interface from scratch:

```csharp
public class UnauthorizedHandler : IHttpErrorHandler
{
    public bool CanHandle(HttpResponseMessage response)
        => response.StatusCode == HttpStatusCode.Unauthorized;

    public Task<Exception> MapExceptionAsync(HttpResponseMessage response, HttpApiClientSettings settings)
        => Task.FromResult<Exception>(new AuthenticationFailedException());
}
```

## Custom Recovery Handlers

Implement `IHttpRecoveryHandler` for custom retry logic:

```csharp
public class RetryOnServerErrorHandler : IHttpRecoveryHandler
{
    public bool CanHandle(HttpResponseMessage response)
    {
        return (int)response.StatusCode >= 500;
    }

    public async Task<HttpResponseMessage> RecoverAsync(HttpRecoveryContext context)
    {
        await Task.Delay(1000, context.CancellationToken);
        return await context.ResendAsync();
    }
}

settings.SetHandlers(
    new RetryOnServerErrorHandler(),
    new HttpErrorHandler()
);
```

### HttpRecoveryContext

Provides everything needed to retry a request:

```csharp
public class HttpRecoveryContext
{
    public HttpClient Client { get; }
    public HttpRequestMessage Request { get; }
    public HttpResponseMessage Response { get; }
    public CancellationToken CancellationToken { get; }

    public Task<HttpResponseMessage> ResendAsync();
}
```

`ResendAsync` clones the original request (preserving method, URI, headers, body, and options) before re-sending, avoiding the `InvalidOperationException` that occurs when sending an already-sent `HttpRequestMessage`.

## Handler Order

Handlers are checked in registration order. The first handler whose `CanHandle` returns `true` processes the response.

- **Recovery handlers** (`IHttpRecoveryHandler`) are checked first and can retry the request
- **Error handlers** (`IHttpErrorHandler`) are checked after and map to exceptions

> Register specific error handlers **before** the default `HttpErrorHandler`, since `HttpErrorHandler.CanHandle` matches every 4xx/5xx response and the first match wins.

```csharp
settings.SetHandlers(
    new ThrottleRetryHandler(),          // Retries on 408, 429, 503, 504 with backoff
    new RetryOnServerErrorHandler(),     // Retries on other 5xx
    new HttpErrorHandler()               // Maps remaining errors to exceptions
);
```

## References

- [Response Handlers](./Response-Handlers.md)
- [Configuration Settings](./Configuration-Settings.md)
- [Problem Details](./Problem-Details.md)