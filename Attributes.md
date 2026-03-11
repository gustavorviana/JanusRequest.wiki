
## Class-Level Attributes

### \[Request\]

Defines the HTTP method and URL path for a request class.

```csharp
[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `path` | string | - | URL path or template with `{placeholders}` |
| `Method` | string | `"GET"` | HTTP method |

### \[ContentType\]

Specifies the serialization format for a request.

```csharp
[ContentType(HttpContentType.Xml)]
public class XmlRequest : IRequestResponse<XmlResponse>
{
    public string Data { get; set; }
}
```

Available content types via `HttpContentType`:
- `HttpContentType.Json` - `"application/json"` (default)
- `HttpContentType.Xml` - `"application/xml"`
- `HttpContentType.FormData` - `"multipart/form-data"`
- `HttpContentType.FormUrlEncoded` - `"application/x-www-form-urlencoded"`

### \[ResponseDeserializer\]

Specifies a custom deserializer for a response type.

```csharp
[ResponseDeserializer(typeof(CustomDeserializer))]
public class SpecialResponse
{
    public byte[] RawData { get; set; }
}
```

The deserializer must implement `IResponseDeserializer<TResponse>`. See [Advanced](advanced.md) for details.

---

## Property-Level Attributes

### \[PathOnly\]

Property is used only for URL path template substitution. Excluded from body and query.

```csharp
[Request("/api/users/{id}")]
public class GetUserRequest : IRequestResponse<UserResponse>
{
    [PathOnly]
    public int Id { get; set; }
}
```

### \[QueryArg\]

Property is sent as a query string parameter. Excluded from body.

```csharp
[Request("/api/search")]
public class SearchRequest : IRequestResponse<SearchResponse>
{
    [QueryArg]
    public string Term { get; set; }        // ?Term=value

    [QueryArg("page_size")]
    public int PageSize { get; set; }       // ?page_size=10
}
```

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `name` | string | `null` | Custom query parameter name. If null, uses property name. |

### \[QueryIgnore\]

Property is excluded from query string generation. Only relevant for GET requests where all properties are added to query by default.

```csharp
[Request("/api/users")]
public class ListRequest : IRequestResponse<UserResponse[]>
{
    public string Search { get; set; }       // Added to query

    [QueryIgnore]
    public string InternalFlag { get; set; } // Not in query
}
```

### \[Header\]

Property value is sent as an HTTP header. Excluded from body.

```csharp
public class ApiRequest : IRequestResponse<ApiResponse>
{
    [Header("X-API-Version")]
    public string Version { get; set; }

    [Header("Authorization")]
    public string Auth { get; set; }
}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | HTTP header name (required) |

- Value is converted via `.ToString()`
- If the property value is `null`, the header is not sent

See [Headers](headers.md) for more details.

### \[HeaderCollection\]

Property contains multiple HTTP headers. Excluded from body.

```csharp
public class ApiRequest : IRequestResponse<ApiResponse>
{
    [HeaderCollection]
    public Dictionary<string, string> CustomHeaders { get; set; }
}
```

Supported property types (checked in order):
1. `IHeaderCollectionConvertible` - custom conversion via interface
2. `IDictionary` - any dictionary type
3. `IEnumerable<KeyValuePair<string, string>>` - including `IReadOnlyDictionary<string, string>`
4. `IEnumerable<KeyValuePair<string, object>>` - values converted via `.ToString()`

If the property value is `null`, no headers are sent.

See [Headers](headers.md) for more details.

### \[FormData\]

Specifies a custom field name for multipart/form-data serialization.

```csharp
[ContentType(HttpContentType.FormData)]
public class UploadRequest : IRequestResponse<UploadResponse>
{
    [FormData("file")]
    public Stream FileContent { get; set; }

    [FormData("description")]
    public string Description { get; set; }
}
```

| Parameter | Type | Description |
|-----------|------|-------------|
| `name` | string | Form field name |

---

## Attribute Behavior Summary

| Attribute | In Body | In Query | In URL Path | In Headers |
|-----------|---------|----------|-------------|------------|
| *(none)* | Yes | GET only | No | No |
| `[PathOnly]` | No | No | Yes | No |
| `[QueryArg]` | No | Yes | No | No |
| `[QueryIgnore]` | Yes | No | No | No |
| `[Header]` | No | No | No | Yes |
| `[HeaderCollection]` | No | No | No | Yes |
| `[FormData]` | Yes* | No | No | No |

*\* `[FormData]` controls the field name in form-data serialization, the property is still part of the body.*
