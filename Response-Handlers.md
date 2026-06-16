## Table of Contents

- [Overview](#overview)
- [Execution Pipeline](#execution-pipeline)
- [HttpErrorHandler](#httperrorhandler)
  - [Exception Mapping](#exception-mapping)
  - [Exception Types](#exception-types)
- [ThrottleRecoveryHandler](#throttlerecoveryhandler)
- [ThrottleRetryHandler](#throttleretryhandler)
  - [Constructor Parameters](#constructor-parameters)
  - [Retryable Status Codes](#retryable-status-codes)
  - [Delay Strategies](#delay-strategies)
  - [Retry-After Support (RFC 9110)](#retry-after-support-rfc-9110)
  - [Content Buffering](#content-buffering)
- [Registering Handlers](#registering-handlers)
- [Custom Handlers](#custom-handlers)
- [Circuit Breaker (Planned)](#circuit-breaker-planned)
- [References](#references)

## Overview

JanusRequest uses a handler pipeline to process HTTP responses. Two categories of handlers exist:

| Category | Interface | Purpose |
|---|---|---|
| Recovery handlers | `IHttpRecoveryHandler` | Retry/re-send failed requests before returning to the caller |
| Error handlers | `IHttpErrorHandler` | Map non-success responses to exceptions |

Built-in handlers:

| Handler | Category | Status Codes | Behavior |
|---|---|---|---|
| `HttpErrorHandler` | Error | 4xx and 5xx (status >= 400) | Maps to `ThrottlingException` (429), `ProblemDetailsException` (RFC 9457 body), or `RequestException` |
| `ThrottleRecoveryHandler` | Recovery | 429 | Single retry after `Retry-After` delay |
| `ThrottleRetryHandler` | Recovery | 408, 429, 503, 504 (default) | Configurable multi-retry with backoff/jitter |

## Execution Pipeline

When `HttpApiClient` receives a response, the following flow executes:

1. `InternalSendRequestAsync` sends the request via `HttpClient.SendAsync`.
2. If the response is `2xx`, it returns immediately.
3. Otherwise, the handler pipeline looks for the first `IHttpRecoveryHandler` where `CanHandle(response)` returns `true`.
4. If found, `RecoverAsync` executes -- the handler may re-send the request multiple times.
5. The response from recovery (success or final failure) returns to the main flow.
6. The main flow then checks for an `IHttpErrorHandler` (e.g., `HttpErrorHandler`) to map remaining errors to exceptions.

The search is sequential: the first registered handler that accepts the response is the only one executed. Registration order in `SetHandlers` defines priority.

```csharp
// Order matters: the first compatible handler wins
settings.SetHandlers(
    new ThrottleRetryHandler(),   // Tries first for 408, 429, 503, 504
    new HttpErrorHandler()        // Then maps remaining errors to exceptions
);
```

> **Warning:** `IHttpRecoveryHandler` is evaluated in `InternalSendRequestAsync`, before `HttpErrorHandler`. The recovery handler gets a chance to recover the request before any exception is thrown.

## HttpErrorHandler

Default `IHttpErrorHandler` implementation. Maps HTTP error responses (status code >= 400) to exceptions.

```csharp
public interface IHttpErrorHandler : IHttpHandlerBase
{
    Task<Exception> MapExceptionAsync(HttpResponseMessage response, HttpApiClientSettings settings);
}

public class HttpErrorHandler : IHttpErrorHandler
{
    public virtual bool CanHandle(HttpResponseMessage response);
    public virtual Task<Exception> MapExceptionAsync(HttpResponseMessage response, HttpApiClientSettings settings);
    protected virtual Exception OnThrottling(HttpResponseMessage response);
}
```

`CanHandle` returns `true` for any 4xx or 5xx response (`(int)response.StatusCode >= 400`). 1xx and 3xx responses are not considered errors.

### Exception Mapping

| Status Code | Exception Type | Details |
|---|---|---|
| 429 | `ThrottlingException` | Includes `RetryAfter` and `RequestLimit` from response headers |
| 4xx / 5xx with RFC 9457 problem+json body | `ProblemDetailsException` | Parsed via `Settings.ProblemDeserializer` (or default JSON). Inherits from `RequestException` |
| All other 4xx / 5xx | `RequestException` | Includes `StatusCode`, response body, headers, and request URL |

To get a custom exception for specific status codes (for example, `AuthenticationFailedException` for 401), implement `IHttpErrorHandler` and register it before `HttpErrorHandler` — first match wins.

### Exception Types

**RequestException**

```csharp
public class RequestException : Exception
{
    public HttpStatusCode StatusCode { get; }
    public string Response { get; }
    public IReadOnlyDictionary<string, IReadOnlyList<string>> Headers { get; }
    public string Url { get; set; }
}
```

**ThrottlingException**

Thrown for `429 Too Many Requests` responses:

```csharp
public class ThrottlingException : Exception
{
    public int RetryAfter { get; }
    public int RequestLimit { get; }
}
```

## ThrottleRecoveryHandler

Simple recovery handler for `429 Too Many Requests`. Performs a single retry after waiting for the `Retry-After` header value.

```csharp
using JanusRequest.HttpHandlers;

var settings = new HttpApiClientSettings();
settings.SetHandlers(new ThrottleRecoveryHandler());
```

| Property | Type | Default | Description |
|---|---|---|---|
| `MaxRetryAfterSeconds` | `int` | `300` | Maximum `Retry-After` value (in seconds) the handler will wait. If the server requests a longer delay, a `ThrottlingException` is thrown instead of waiting. |

```csharp
// Custom limit
var handler = new ThrottleRecoveryHandler { MaxRetryAfterSeconds = 60 };
settings.SetHandlers(handler);
```

Behavior:

1. Checks if the status code is `429`.
2. Reads `Retry-After` header via `GetRetryAfter()` (parsed as integer seconds; returns `0` if absent).
3. If `Retry-After` exceeds `MaxRetryAfterSeconds`, throws `ThrottlingException`.
4. Disposes the original response.
5. Waits for the indicated duration.
6. Re-sends the request once via `context.ResendAsync()`.

> **Warning:** Unlike `ThrottleRetryHandler`, this handler performs only one retry. If the retry also returns `429`, the response is returned to the caller without further attempts.

When to use each handler:

| Scenario | Recommended Handler |
|---|---|
| Simple rate limiting with reliable Retry-After | `ThrottleRecoveryHandler` |
| Varied transient errors (timeout, 503, 429) | `ThrottleRetryHandler` |
| Multiple retries with backoff needed | `ThrottleRetryHandler` |
| High-concurrency scenarios | `ThrottleRetryHandler` with `Jitter` |

## ThrottleRetryHandler

Full-featured retry handler for transient HTTP errors. Supports multiple retry attempts with configurable delay strategies and respects the `Retry-After` header per RFC 9110.

### Constructor Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `maxRetries` | `int` | `3` | Maximum retry attempts. Minimum: 1. |
| `baseDelaySeconds` | `double` | `1.0` | Base delay in seconds (used when no `Retry-After` header is present). Must be positive. |
| `maxDelaySeconds` | `double` | `60.0` | Maximum delay cap in seconds. Must be positive. |
| `delayStrategy` | `RetryDelayStrategy` | `ExponentialBackoff` | Strategy for computing delays between retries. |
| `retryStatusCodes` | `IEnumerable<int>` | `{408, 429, 503, 504}` | Set of HTTP status codes that trigger retry. |

Available constructors:

```csharp
// All defaults: 3 retries, 1s base, 60s max, ExponentialBackoff
new ThrottleRetryHandler()

// Custom retry/delay parameters, ExponentialBackoff
new ThrottleRetryHandler(maxRetries: 5, baseDelaySeconds: 2.0, maxDelaySeconds: 120.0)

// Specific strategy
new ThrottleRetryHandler(maxRetries: 5, baseDelaySeconds: 2.0, maxDelaySeconds: 120.0, RetryDelayStrategy.Jitter)

// Custom status codes
new ThrottleRetryHandler(maxRetries: 3, baseDelaySeconds: 1.0, maxDelaySeconds: 60.0,
    RetryDelayStrategy.ExponentialBackoff, new[] { 500, 502, 503 })
```

Constructor validations:

- `maxRetries < 1` throws `ArgumentOutOfRangeException`
- `baseDelaySeconds <= 0` throws `ArgumentOutOfRangeException`
- `maxDelaySeconds <= 0` throws `ArgumentOutOfRangeException`

### Retryable Status Codes

Default retryable status codes:

| Status Code | Name | Typical Scenario |
|---|---|---|
| 408 | Request Timeout | Server timed out waiting for the request |
| 429 | Too Many Requests | Rate limiting |
| 503 | Service Unavailable | Server temporarily unavailable |
| 504 | Gateway Timeout | Proxy/gateway did not receive a timely response |

To customize:

```csharp
var handler = new ThrottleRetryHandler(
    maxRetries: 3,
    baseDelaySeconds: 1.0,
    maxDelaySeconds: 60.0,
    delayStrategy: RetryDelayStrategy.ExponentialBackoff,
    retryStatusCodes: new[] { 500, 502, 503, 504 });
```

> **Warning:** When providing custom status codes, the defaults (408, 429) are not included automatically. Add them explicitly if needed.

### Delay Strategies

The `RetryDelayStrategy` enum controls how delays are computed when no `Retry-After` header is present.

#### ExponentialBackoff

Formula: `baseDelay * 2^(attempt - 1)`

With `baseDelaySeconds = 1.0`:

| Attempt | Calculation | Delay |
|---|---|---|
| 1 | 1 * 2^0 | 1s |
| 2 | 1 * 2^1 | 2s |
| 3 | 1 * 2^2 | 4s |
| 4 | 1 * 2^3 | 8s |
| 5 | 1 * 2^4 | 16s |

The delay is capped at `maxDelaySeconds`.

#### Jitter

Formula: `baseDelay * 2^(attempt - 1) * random(0.5, 1.5)`

Applies exponential backoff then multiplies by a random factor between 0.5 (inclusive) and 1.5 (exclusive). This spreads retries from multiple clients over time, avoiding thundering herd.

With `baseDelaySeconds = 10.0`, attempt 1:

- Minimum: `10 * 1 * 0.5 = 5s`
- Maximum: `10 * 1 * 1.5 = 15s`

With `baseDelaySeconds = 10.0`, attempt 2:

- Minimum: `10 * 2 * 0.5 = 10s`
- Maximum: `10 * 2 * 1.5 = 30s`

The delay is also capped at `maxDelaySeconds`.

### Retry-After Support (RFC 9110)

When the response includes a `Retry-After` header, the handler respects the server-specified value directly -- no backoff or jitter is applied. The header value takes absolute priority over the configured delay strategy.

Two formats are supported per RFC 9110 section 10.2.3:

**delay-seconds** -- a non-negative integer representing seconds:

```
Retry-After: 120
```

The handler waits exactly 120 seconds (capped at `maxDelaySeconds`).

**HTTP-date** -- an IMF-fixdate timestamp:

```
Retry-After: Fri, 31 Dec 2025 23:59:59 GMT
```

The handler computes the difference between the indicated date and `DateTime.UtcNow`. If the date has already passed, the delay is zero.

Accepted date formats:

| Format | Example |
|---|---|
| IMF-fixdate (preferred) | `Fri, 31 Dec 2025 23:59:59 GMT` |
| RFC 7231 | `Fri, 31 Dec 2025 23:59:59 GMT` |
| RFC 850 (obsolete) | `Friday, 31-Dec-25 23:59:59 GMT` |
| ANSI C asctime | `Fri Dec 31 23:59:59 2025` |

### Content Buffering

.NET's `HttpRequestMessage` is single-use -- it cannot be sent more than once. To work around this, `HttpRecoveryContext` clones the request before each re-send via `CloneRequestAsync`. The clone preserves:

- HTTP method and URI
- HTTP version
- Request headers
- Body content (read as `byte[]` and recreated as `ByteArrayContent`)
- Content headers
- Request options/properties (per .NET version)

This allows requests with a body (POST, PUT, PATCH) to be retried without data loss.

## Registering Handlers

Handlers are registered via `HttpApiClientSettings.SetHandlers()` or `AddHandler()`:

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new ThrottleRetryHandler(maxRetries: 3, baseDelaySeconds: 1.0, maxDelaySeconds: 30.0),
    new HttpErrorHandler()
);

// Or incrementally:
settings
    .AddHandler(new ThrottleRetryHandler())
    .AddHandler(new HttpErrorHandler());

var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;
```

Key points:

- `SetHandlers(params IHttpHandlerBase[])` replaces the entire handler list.
- `AddHandler(IHttpHandlerBase)` appends a single handler to the existing list.
- Both return `HttpApiClientSettings` for method chaining.
- Handler registration order defines evaluation priority — register specific error handlers **before** the default `HttpErrorHandler` since its `CanHandle` matches every 4xx/5xx response.

To configure globally:

```csharp
HttpApiClientSettings.Default = new HttpApiClientSettings().SetHandlers(
    new ThrottleRetryHandler(),
    new HttpErrorHandler()
);

// All HttpApiClient instances created without explicit Settings will use these handlers
var client = new HttpApiClient("https://api.example.com");
```

## Custom Handlers

To implement a custom recovery handler, implement `IHttpRecoveryHandler`:

```csharp
using System.Net.Http;
using System.Threading.Tasks;
using JanusRequest.HttpHandlers;

public class AuthTokenRefreshHandler : IHttpRecoveryHandler
{
    private readonly Func<Task<string>> _refreshToken;

    public AuthTokenRefreshHandler(Func<Task<string>> refreshToken)
    {
        _refreshToken = refreshToken;
    }

    public bool CanHandle(HttpResponseMessage response)
    {
        return response.StatusCode == System.Net.HttpStatusCode.Unauthorized;
    }

    public async Task<HttpResponseMessage> RecoverAsync(HttpRecoveryContext context)
    {
        var newToken = await _refreshToken();

        context.Request.Headers.Authorization =
            new System.Net.Http.Headers.AuthenticationHeaderValue("Bearer", newToken);

        context.Response.Dispose();

        return await context.ResendAsync();
    }
}
```

The interface requires two members:

| Member | Description |
|---|---|
| `bool CanHandle(HttpResponseMessage response)` | Returns `true` if this handler should process the response. Inherited from `IHttpHandlerBase`. |
| `Task<HttpResponseMessage> RecoverAsync(HttpRecoveryContext context)` | Executes recovery logic and returns the new response. |

`HttpRecoveryContext` provides:

| Property | Type | Description |
|---|---|---|
| `Client` | `HttpClient` | The HttpClient used for the original request. |
| `Request` | `HttpRequestMessage` | The original request. |
| `Response` | `HttpResponseMessage` | The failed response. |
| `CancellationToken` | `CancellationToken` | Cancellation token for the operation. |
| `ResendAsync()` | `Task<HttpResponseMessage>` | Clones and re-sends the request. |

### Combining Handlers

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new AuthTokenRefreshHandler(async () => "new-jwt-token"),
    new ThrottleRetryHandler(maxRetries: 3, baseDelaySeconds: 1.0, maxDelaySeconds: 30.0),
    new HttpErrorHandler()
);

var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;

// Flow:
// 1. If 401: AuthTokenRefreshHandler refreshes the token and re-sends
// 2. If 429/408/503/504: ThrottleRetryHandler retries with backoff
// 3. Other errors: HttpErrorHandler throws exception
```

## Circuit Breaker (Planned)

A circuit breaker handler is planned for a future release. It will prevent requests from being sent to a service that is known to be unavailable, failing fast instead of waiting for timeouts.

For design details and current status, see [Circuit Breaker Design](../docs/circuit-breaker.md).

## References

- [RFC 9110 -- HTTP Semantics, Section 10.2.3 (Retry-After)](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3)
- [Exponential Backoff and Jitter (AWS Architecture Blog)](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/)
