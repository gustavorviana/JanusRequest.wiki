## Table of Contents

- [Overview](#overview)
- [Properties](#properties)
- [Default Instance](#default-instance)
- [Authenticator](#authenticator)
- [Content Translators](#content-translators)
  - [Built-in Translators](#built-in-translators)
  - [Registering Custom Translators](#registering-custom-translators)
  - [Global Content Translator Overrides](#global-content-translator-overrides)
- [Response Handlers](#response-handlers)
- [Logging](#logging)
- [Custom Deserializers](#custom-deserializers)
- [Value Formatting](#value-formatting)
- [Request Validation](#request-validation)
- [Fluent API](#fluent-api)
- [References](#references)

## Overview

`HttpApiClientSettings` controls content serialization, deserialization, format providers, logging, authentication, and HTTP response handling for `HttpApiClient`. Every client instance has a `Settings` property. When not explicitly set, the static `HttpApiClientSettings.Default` is used.

## Properties

| Property | Type | Default | Description |
|---|---|---|---|
| `DateTimeFormat` | `string` | `"yyyy-MM-dd HH:mm:ss"` | Format string for `DateTime` serialization |
| `TimeFormat` | `string` | `"HH:mm:ss"` | Format string for `TimeSpan` serialization |
| `FormatProvider` | `IFormatProvider` | `CultureInfo.InvariantCulture` | Format provider for value-to-string conversions. Throws `ArgumentNullException` if set to null |
| `DefaultMediaType` | `string` | `"application/json"` | Default media type for request content when none is specified. Throws `InvalidOperationException` if set to null or empty |
| `ValidateRequest` | `bool` | `true` | Whether to validate request models using DataAnnotations before sending |
| `Authenticator` | `IHttpAuthenticator` | `null` | Initial authenticator copied to `HttpApiClient.Authenticator` when settings are assigned. After assignment, change authentication via the client (e.g. `client.SetBearerAuthentication(...)`); modifying `Settings.Authenticator` afterwards has no effect on existing clients. See [Authentication](./Authentication.md) |
| `LogResponseHeadersOnError` | `bool` | `false` | Whether to include response headers in error logs |
| `CaptureRawResponse` | `bool` | `false` | When `true`, the raw response body of error responses (4xx/5xx) is exposed on `RestApiResponse.RawResponse`, `RequestException.Response` and `ProblemDetailsException.Response`. See [Problem Details](./Problem-Details.md) |
| `ProblemDeserializer` | `IProblemDeserializer` | `null` | Custom deserializer used to parse error responses into `ProblemDetails`. When `null`, the default JSON deserializer is used. See [Problem Details](./Problem-Details.md) |

## Default Instance

`HttpApiClientSettings.Default` is a static property shared across all `HttpApiClient` instances that do not have explicit settings. You can replace it globally:

```csharp
using JanusRequest;

HttpApiClientSettings.Default = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ",
    ValidateRequest = false
};
```

Or assign settings per client:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ"
};
```

> **Warning:** Modifying `HttpApiClientSettings.Default` affects all clients that rely on the default. Prefer per-client settings when possible.

## Authenticator

The `Authenticator` property accepts any `IHttpAuthenticator` implementation. When the settings are assigned to a client, this value is copied to `HttpApiClient.Authenticator`, which is the authoritative source used per request. Subsequent changes to authentication should be made through the client (or `HttpRequestInfo.Authenticator` for per-request overrides) so that shared/`Default` settings instances are not mutated.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "my-token")
};

// Update later through the client (does not mutate Settings):
client.SetBearerAuthentication("new-token");
```

For advanced scenarios like JWT refresh, implement `IHttpAuthenticator` directly. See [Authentication](./Authentication.md#ihttpauthenticator-interface) for full details.

## Content Translators

Content translators handle serialization (request body to `HttpContent`) and deserialization (response body to object).

### Built-in Translators

| Translator | Content Type |
|---|---|
| `JsonContentTranslator` | `application/json` |
| `XmlContentTranslator` | `application/xml` |
| `FormDataContentTranslator` | `multipart/form-data` |
| `FormUrlEncodedContentTranslator` | `application/x-www-form-urlencoded` |

All four are registered by default in the constructor.

### Registering Custom Translators

Use `SetContentBuilder` to add or replace content translators:

```csharp
using JanusRequest;
using JanusRequest.ContentTranslator;

var settings = new HttpApiClientSettings();
settings.SetContentBuilder(new MyCustomTranslator());
```

`SetContentBuilder` accepts `params ContentTypeTranslator[]`, so multiple translators can be registered in a single call.

### Global Content Translator Overrides

Use `RegisterGlobalContentTranslator` to override a translator for all future `HttpApiClientSettings` instances:

```csharp
using JanusRequest;

HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    () => new MyCustomJsonTranslator());
```

Pass `null` as the factory to remove the override:

```csharp
HttpApiClientSettings.RegisterGlobalContentTranslator("application/json", null);
```

## Response Handlers

Response handlers process HTTP responses and handle error recovery. Register them with `SetHandlers` (replaces the list) or `AddHandler` (appends):

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

var settings = new HttpApiClientSettings();
settings.SetHandlers(
    new MyCustomHandler(),    // specific handlers first
    new HttpErrorHandler()    // default fallback last
);

// Incremental:
settings.AddHandler(new ThrottleRetryHandler());
```

Handlers are evaluated in order; each handler implements `IHttpHandlerBase` and uses `CanHandle(HttpResponseMessage)` to determine if it applies. The default `HttpErrorHandler` matches every 4xx/5xx response, so register more specific handlers before it.

## Logging

Use `AddLogger` to register one or more `IHttpApiClientLogger` implementations. Multiple loggers can be registered and all will be invoked for each request/response/error cycle.

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings();
settings.AddLogger(new ConsoleLogger());
settings.AddLogger(new FileLogger("/var/log/api.log"));
```

`AddLogger` returns the settings instance for method chaining:

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings()
    .AddLogger(new ConsoleLogger())
    .AddLogger(new MetricsLogger());
```

Each logger receives:

| Method | When called | Parameters |
|---|---|---|
| `LogRequest` | Before sending | `HttpRequestMessage request` |
| `LogResponse` | After receiving | `HttpRequestMessage request`, `HttpResponseMessage response`, `TimeSpan elapsed` |
| `LogError` | On exception | `Exception exception`, `HttpRequestMessage request`, `HttpResponseMessage response` |

> **Tip:** `LogResponse` includes the elapsed time from sending the request to receiving the response, useful for performance monitoring.

See [Logging](./Logging.md) for implementation examples and DI integration.

## Custom Deserializers

Register a custom deserializer for specific response types:

```csharp
using JanusRequest;

var settings = new HttpApiClientSettings();
settings.AddDeserializer<MyResponse, MyResponseDeserializer>();
```

Or using the non-generic overload:

```csharp
settings.AddDeserializer(typeof(MyResponse), typeof(MyResponseDeserializer));
```

The deserializer resolution order is:

1. Deserializer registered via `AddDeserializer` (runtime)
2. `[ResponseDeserializer]` attribute on the response class
3. `IRequestResponse<TResponse, TDeserializer>` interface on the request class

Use `ClearDeserializerTypeCache()` to reset the cache (useful in testing):

```csharp
settings.ClearDeserializerTypeCache();
```

### Fallback Open-Generic Deserializer

`SetFallbackDeserializer` registers an open-generic deserializer used when no specific deserializer is found for a response type. The type must be a generic type definition with exactly one type parameter and must implement `IResponseDeserializer<T>`:

```csharp
using JanusRequest;

settings.SetFallbackDeserializer(typeof(MyEnvelopeDeserializer<>));
```

Pass `null` to clear the fallback. This is useful when every response of an API is wrapped in a common envelope but the envelope payload type changes per endpoint.

## Value Formatting

`ContentToString` converts values to strings using the configured formats:

| Type | Format used |
|---|---|
| `DateTime` | `DateTimeFormat` property (default: `"yyyy-MM-dd HH:mm:ss"`) |
| `DateTimeOffset` | `FormatProvider` (default: `CultureInfo.InvariantCulture`) |
| `TimeSpan` | `TimeFormat` property (default: `"HH:mm:ss"`) |
| `IConvertible` | `FormatProvider` |
| Other | `ToString()` |
| `null` | Returns `null` |

## Request Validation

When `ValidateRequest` is `true` (default), request models are validated using `System.ComponentModel.DataAnnotations` before sending. Set to `false` to skip validation:

```csharp
var settings = new HttpApiClientSettings
{
    ValidateRequest = false
};
```

## Fluent API

Most configuration methods return the `HttpApiClientSettings` instance for chaining:

```csharp
using JanusRequest;
using JanusRequest.HttpHandlers;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings()
    .SetContentBuilder(new JsonContentTranslator())
    .SetHandlers(new HttpErrorHandler())
    .AddLogger(new ConsoleLogger());

client.Settings.Authenticator = new HttpAuthenticator("Bearer", "token");
```

## References

- [Authentication](./Authentication.md)
- [Logging](./Logging.md)
- [Attributes](./Attributes.md)
- [Custom Deserializers](./Custom-Deserializers.md)
