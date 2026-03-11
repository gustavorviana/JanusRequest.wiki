## Default Behavior

By default, `HttpApiClient` returns the response without throwing for non-success status codes. To enable automatic error mapping, register handlers.

## Setting Up Handlers

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new HttpErrorHandler(),
    new ThrottleRecoveryHandler()
);

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

## HttpErrorHandler

Maps HTTP error responses to .NET exceptions:

| Status Code | Exception |
|-------------|-----------|
| 429 (Too Many Requests) | `ThrottlingException` |
| 401 (Unauthorized) | `UnauthorizedAccessException` |
| Other errors | `RequestException` |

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
catch (UnauthorizedAccessException)
{
    Console.WriteLine("Authentication failed");
}
catch (RequestException ex)
{
    Console.WriteLine($"HTTP {ex.StatusCode}");
    Console.WriteLine($"Response: {ex.Response}");
    Console.WriteLine($"URL: {ex.Url}");

    // Access response headers
    foreach (var header in ex.Headers)
        Console.WriteLine($"{header.Key}: {string.Join(", ", header.Value)}");
}
```

## ThrottleRecoveryHandler

Automatically retries requests that receive a 429 response, respecting the `Retry-After` header:

```csharp
settings.SetHandlers(
    new HttpErrorHandler(),
    new ThrottleRecoveryHandler()
);
```

When a 429 is received:
1. Reads `Retry-After` header (seconds)
2. Waits the specified duration
3. Automatically resends the request
4. If recovery fails, the error flows to `HttpErrorHandler`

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

This is useful when an API returns unexpected content (e.g., HTML error page instead of JSON) and you need to inspect the actual response.

## Custom Error Handlers

Extend `HttpErrorHandler` to customize error mapping:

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

## Handler Order

Handlers are checked in registration order. The first handler whose `CanHandle` returns `true` processes the response.

- **Recovery handlers** (`IHttpRecoveryHandler`) are checked first and can retry the request
- **Error handlers** (`HttpErrorHandler`) are checked after and map to exceptions

```csharp
settings.SetHandlers(
    new ThrottleRecoveryHandler(),  // Checked first for 429
    new RetryOnServerErrorHandler(), // Checked for 5xx
    new HttpErrorHandler()           // Catches everything else
);
```
