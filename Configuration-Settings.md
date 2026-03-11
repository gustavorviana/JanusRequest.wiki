Configuration class that controls content serialization, value formatting, request validation, and custom deserializers.

## Properties

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| `DefaultMediaType` | `string` | `HttpContentType.Json` | Default media type used when no `[ContentType]` attribute is specified on the request. |
| `ValidateRequest` | `bool` | `true` | Validates request models using `DataAnnotations` before sending. |
| `LogResponseHeadersOnError` | `bool` | `false` | Includes response headers in error logs. Disabled by default to avoid noisy logs and sensitive data exposure. |
| `DateTimeFormat` | `string` | `"yyyy-MM-dd HH:mm:ss"` | Format string for `DateTime` serialization. |
| `TimeFormat` | `string` | `"HH:mm:ss"` | Format string for `TimeSpan` serialization. |
| `FormatProvider` | `IFormatProvider` | `CultureInfo.InvariantCulture` | Format provider used for converting values to strings. Cannot be null. |

> `DefaultContentType` is obsolete — use `DefaultMediaType` instead.

## Default Instance

`HttpApiClientSettings.Default` is a static instance used by `HttpApiClient` when no specific settings are provided. You can replace it globally:

```csharp
HttpApiClientSettings.Default = new HttpApiClientSettings
{
    DefaultMediaType = HttpContentType.Xml,
    ValidateRequest = false
};
```

## Content Translators

By default, four content translators are registered: JSON, XML, FormData, and FormUrlEncoded. See [Content Types](content-types.md) for details.

### Override a translator

```csharp
var settings = new HttpApiClientSettings();
settings.SetContentBuilder(new MyCustomJsonTranslator());
```

### Register globally

Affects all future `HttpApiClientSettings` instances:

```csharp
HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    () => new NewtonsoftJsonContentTranslator());
```

Pass `null` as the factory to remove a global override:

```csharp
HttpApiClientSettings.RegisterGlobalContentTranslator("application/json", null);
```

## Response Handlers

Handlers process HTTP responses for error mapping and recovery. See [Response Handlers](handlers.md) for full details.

```csharp
var settings = new HttpApiClientSettings();
settings.SetHandlers(new HttpErrorHandler(), new ThrottleRecoveryHandler());
```

## Custom Deserializers

Override how a response type is deserialized from the HTTP response.

### Via attribute (recommended)

```csharp
[ResponseDeserializer(typeof(CsvDeserializer))]
public class CsvResponse
{
    public List<string[]> Rows { get; set; }
}

public class CsvDeserializer : IResponseDeserializer<CsvResponse>
{
    public async Task<CsvResponse> DeserializeAsync(
        HttpResponseMessage response, HttpApiClientSettings settings)
    {
        var content = await response.Content.ReadAsStringAsync();
        // parse CSV...
        return new CsvResponse { Rows = rows };
    }
}
```

### Via settings

```csharp
settings.AddDeserializer<CsvResponse, CsvDeserializer>();
```

### Resolution priority

1. `[ResponseDeserializer]` attribute on the response type
2. `IRequestResponse<TResponse, TDeserializer>` interface *(obsolete)*
3. Manual registration via `AddDeserializer`

Use `ClearDeserializerTypeCache()` after modifying deserializer registrations at runtime.

## Value Formatting

`ContentToString` is the central method for converting property values to strings. It is used consistently across all non-body contexts:

- **URL path placeholders** — `{id}` in `/api/users/{id}`
- **Query string parameters** — `[QueryArg]` properties
- **HTTP headers** — `[Header]` property values
- **HTTP cookies** — `[Cookie]` property values

This means `DateTimeFormat`, `TimeFormat`, and `FormatProvider` apply uniformly to query parameters, headers, and cookies.

### Conversion rules

| Type | Behavior |
|------|----------|
| `DateTime` | Formatted with `DateTimeFormat` |
| `DateTimeOffset` | Formatted with `FormatProvider` |
| `TimeSpan` | Formatted with `TimeFormat` |
| `IConvertible` | Formatted with `FormatProvider` |
| Others | `.ToString()` |
| `null` | Returns `null` |

### Example

```csharp
var settings = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-dd",
    TimeFormat = "HH:mm",
    FormatProvider = CultureInfo.InvariantCulture
};

settings.ContentToString(DateTime.Now);           // "2024-01-15"
settings.ContentToString(TimeSpan.FromHours(2));  // "02:00"
```

```csharp
// DateTime formatting applies to headers and cookies too
[Request("/api/data", Method = "GET")]
public class MyRequest : IRequestResponse<MyResponse>
{
    [Header("X-Request-Date")]
    public DateTime RequestDate { get; set; }

    [Cookie("last-visit")]
    public DateTime LastVisit { get; set; }

    [QueryArg("since")]
    public DateTime Since { get; set; }
}

// With DateTimeFormat = "yyyy-MM-dd", all three produce: "2024-01-15"
```

## Fluent API

All configuration methods return `this` for chaining:

```csharp
var settings = new HttpApiClientSettings()
    .SetHandlers(new HttpErrorHandler(), new ThrottleRecoveryHandler())
    .SetContentBuilder(new MyJsonTranslator())
    .ClearDeserializerTypeCache();
```
