## Table of Contents

- [Overview](#overview)
- [IHttpApiClientLogger Interface](#ihttpapiclientlogger-interface)
- [Setting a Logger on a Client Instance](#setting-a-logger-on-a-client-instance)
- [Multiple Loggers via Settings](#multiple-loggers-via-settings)
- [How Loggers Are Invoked (LogAll Pattern)](#how-loggers-are-invoked-logall-pattern)
- [Elapsed Time Tracking](#elapsed-time-tracking)
- [DI Integration](#di-integration)
- [LogResponseHeadersOnError](#logresponseheadersonerror)
- [Custom Logger Implementation](#custom-logger-implementation)
- [References](#references)

## Overview

JanusRequest provides a logging abstraction decoupled from any specific logging framework. The `IHttpApiClientLogger` interface defines the contract, and the `JanusRequest.Extensions.DependencyInjection` package ships a default adapter that bridges to `Microsoft.Extensions.Logging`.

When `Logger` is `null` (the default) and no loggers are registered in `Settings`, no logging occurs.

## IHttpApiClientLogger Interface

The interface defines three methods:

```csharp
using System;
using System.Net.Http;

namespace JanusRequest
{
    public interface IHttpApiClientLogger
    {
        void LogRequest(HttpRequestMessage request);
        void LogResponse(HttpRequestMessage request, HttpResponseMessage response, TimeSpan elapsed);
        void LogError(Exception exception, HttpRequestMessage request, HttpResponseMessage response);
    }
}
```

| Method | Parameters | When Called |
|---|---|---|
| `LogRequest` | `HttpRequestMessage request` | Before the HTTP request is sent |
| `LogResponse` | `HttpRequestMessage request`, `HttpResponseMessage response`, `TimeSpan elapsed` | After receiving the response, regardless of status code |
| `LogError` | `Exception exception`, `HttpRequestMessage request`, `HttpResponseMessage response` | When an exception occurs during sending, or when an `HttpErrorHandler` maps an error response to an exception |

> **Note:** `LogResponse` always receives the original `HttpRequestMessage` and the elapsed time measured from send to receive. The `response` parameter is never null in `LogResponse`, but `response` can be null in `LogError` (e.g., when the error happens before a response is received).

## Setting a Logger on a Client Instance

The `Logger` property is defined on `IHttpApiClientBase`, so it works with both `IHttpApiClient` and `IHttpApiDataClient`:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Logger = new MyCustomLogger();

var items = await client.GetDataAsync<ItemResponse[]>("/api/items");
```

To remove the logger:

```csharp
client.Logger = null;
```

## Multiple Loggers via Settings

`HttpApiClientSettings` supports registering multiple loggers via the `AddLogger` method. Each call adds a logger to an internal list, and all registered loggers are invoked on every request lifecycle event:

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings();
settings
    .AddLogger(new ConsoleLogger())
    .AddLogger(new FileLogger("/var/log/api.log"))
    .AddLogger(new MetricsLogger());

using var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;

// All three loggers receive LogRequest, LogResponse, and LogError calls
var items = await client.GetDataAsync<ItemResponse[]>("/api/items");
```

`AddLogger` returns the `HttpApiClientSettings` instance for method chaining. It throws `ArgumentNullException` if the logger is null.

## How Loggers Are Invoked (LogAll Pattern)

Internally, `HttpApiClient` uses a `LogAll` method that invokes both the instance-level `Logger` property and all loggers registered in `Settings.Loggers`:

1. If `client.Logger` is not null, it is called first.
2. Then every logger in `client.Settings.Loggers` is called in registration order.

This means you can combine a per-instance logger with settings-level loggers. Both sources are always called for every event:

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings();
settings.AddLogger(new AuditLogger());

using var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;
client.Logger = new DebugLogger(); // Also called, in addition to AuditLogger

// Both DebugLogger and AuditLogger receive all log events
var result = await client.GetDataAsync<ItemResponse[]>("/api/items");
```

The invocation sequence for a successful request:

1. `LogRequest(request)` -- before sending
2. HTTP request is sent, stopwatch is running
3. `LogResponse(request, response, elapsed)` -- after receiving the response
4. If the response indicates an error and an `HttpErrorHandler` matches, `LogError(exception, request, response)` is also called

If an exception occurs during the HTTP call itself (e.g., timeout, DNS failure):

1. `LogRequest(request)` -- before sending
2. `LogError(exception, request, null)` -- response is null because no response was received

## Elapsed Time Tracking

`LogResponse` receives a `TimeSpan elapsed` parameter that measures the time from sending the request to receiving the response. The measurement uses `System.Diagnostics.Stopwatch` internally for high-precision timing.

The default DI logger (`LoggingHttpApiClientLogger`) logs elapsed time in milliseconds:

```
HTTP GET https://api.example.com/items completed in 142.35ms with status 200
```

In a custom logger, use the `elapsed` parameter for metrics, alerting, or performance monitoring:

```csharp
using System;
using System.Net.Http;
using JanusRequest;

public class PerformanceLogger : IHttpApiClientLogger
{
    public void LogRequest(HttpRequestMessage request) { }

    public void LogResponse(HttpRequestMessage request, HttpResponseMessage response, TimeSpan elapsed)
    {
        if (elapsed.TotalMilliseconds > 1000)
        {
            Console.WriteLine(
                $"SLOW REQUEST: {request.Method} {request.RequestUri} took {elapsed.TotalMilliseconds:F0}ms");
        }
    }

    public void LogError(Exception exception, HttpRequestMessage request, HttpResponseMessage response) { }
}
```

## DI Integration

When using `AddJanusRequestClient()`, logging is configured automatically. The package registers `LoggingHttpApiClientLogger` as a singleton implementation of `IHttpApiClientLogger`, which bridges to `ILogger<HttpApiClient>` from `Microsoft.Extensions.Logging`:

```csharp
using JanusRequest.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddJanusRequestClient();
```

No additional configuration is needed. The `HttpApiClient` injected via DI already has its `Logger` property set.

The internal resolution works as follows:

1. `AddJanusRequestClient` registers `LoggingHttpApiClientLogger` as `IHttpApiClientLogger` (singleton, via `TryAddSingleton`)
2. `LoggingHttpApiClientLogger` receives `ILogger<HttpApiClient>` and `HttpApiClientSettings` via constructor injection
3. When creating `HttpApiClient` as a typed client, the DI container assigns `Logger = provider.GetRequiredService<IHttpApiClientLogger>()`

If you register your own `IHttpApiClientLogger` implementation **before** calling `AddJanusRequestClient`, it will be preserved because the registration uses `TryAddSingleton`.

### What the Default Logger Produces

**Requests** (LogDebug):

```
Sending HTTP GET https://api.example.com/items
```

**Responses** (LogDebug):

```
HTTP GET https://api.example.com/items completed in 142.35ms with status 200
```

**Errors** (LogError):

```
Error during HTTP request GET https://api.example.com/items (StatusCode: 500)
```

The `StatusCode` parameter is `null` when the error occurs before a response is received (e.g., timeout, DNS failure).

## LogResponseHeadersOnError

When `HttpApiClientSettings.LogResponseHeadersOnError` is set to `true`, the default logger emits an additional log entry with the response headers on error:

```csharp
using JanusRequest.Extensions.DependencyInjection;

builder.Services.AddJanusRequestClient(settings =>
{
    settings.LogResponseHeadersOnError = true;
});
```

This produces an extra `Error`-level log:

```
HTTP response headers for GET https://api.example.com/items: Content-Type=application/json; X-Request-Id=abc123
```

The default is `false` to avoid noisy logs and potential exposure of sensitive data in headers.

When the exception is a `RequestException`, headers are extracted from the exception's `Headers` property. Otherwise, they are extracted directly from the `HttpResponseMessage`.

## Custom Logger Implementation

Implement `IHttpApiClientLogger` to integrate with any logging framework. Here is a complete example using Serilog:

```csharp
using System;
using System.Net.Http;
using JanusRequest;
using Serilog;

public class SerilogHttpApiClientLogger : IHttpApiClientLogger
{
    private readonly ILogger _logger;

    public SerilogHttpApiClientLogger(ILogger logger)
    {
        _logger = logger ?? throw new ArgumentNullException(nameof(logger));
    }

    public void LogRequest(HttpRequestMessage request)
    {
        if (request == null) return;

        _logger.Debug(
            "HTTP {Method} {Url}",
            request.Method?.Method,
            request.RequestUri?.ToString());
    }

    public void LogResponse(HttpRequestMessage request, HttpResponseMessage response, TimeSpan elapsed)
    {
        if (response == null) return;

        _logger.Debug(
            "HTTP {Method} {Url} completed in {ElapsedMs}ms with status {StatusCode}",
            request?.Method?.Method,
            request?.RequestUri?.ToString(),
            elapsed.TotalMilliseconds,
            (int)response.StatusCode);
    }

    public void LogError(Exception exception, HttpRequestMessage request, HttpResponseMessage response)
    {
        if (exception == null) return;

        _logger.Error(
            exception,
            "HTTP error {Method} {Url} (Status: {StatusCode})",
            request?.Method?.Method,
            response?.RequestMessage?.RequestUri?.ToString(),
            response != null ? (int)response.StatusCode : (int?)null);
    }
}
```

### Manual usage (without DI)

```csharp
using JanusRequest;
using Serilog;

var serilogLogger = new SerilogHttpApiClientLogger(Log.Logger);

using var client = new HttpApiClient("https://api.example.com");
client.Logger = serilogLogger;

var items = await client.GetDataAsync<ItemResponse[]>("/api/items");
```

### Usage with DI (replacing the default logger)

Register before `AddJanusRequestClient` so that `TryAddSingleton` preserves your registration:

```csharp
using JanusRequest;
using JanusRequest.Extensions.DependencyInjection;
using Serilog;

var builder = WebApplication.CreateBuilder(args);

// Register before AddJanusRequestClient
builder.Services.AddSingleton<IHttpApiClientLogger>(
    new SerilogHttpApiClientLogger(Log.Logger));

builder.Services.AddJanusRequestClient();
```

### Combining instance logger with settings loggers

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings();
settings.AddLogger(new SerilogHttpApiClientLogger(Log.Logger));
settings.AddLogger(new MetricsLogger());

using var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;
client.Logger = new ConsoleDebugLogger(); // Also invoked alongside settings loggers

// All three loggers receive every event
var items = await client.GetDataAsync<ItemResponse[]>("/api/items");
```

## References

- [Getting Started](./Getting-Started.md)
- [Dependency Injection](./Dependency-Injection.md)
- [Error Handling](./Error-Handling.md)
