## Table of Contents

- [Default Headers](#default-headers)
- [Per-Request Headers via HttpRequestInfo](#per-request-headers-via-httprequestinfo)
- [Header Attribute](#header-attribute)
- [HeaderCollection Attribute](#headercollection-attribute)
  - [Supported Types](#supported-types)
  - [Null Handling](#null-handling)
- [Conflict Validation](#conflict-validation)
- [Combining Header Methods](#combining-header-methods)
- [References](#references)

JanusRequest provides multiple ways to set HTTP headers on requests.

## Default Headers

Set headers that apply to all requests from a client:

```csharp
var client = new HttpApiClient("https://api.example.com");
client.DefaultHeaders.Add("X-App-Version", "1.0");
client.DefaultHeaders.Add("Accept-Language", "en-US");
```

## Per-Request Headers via HttpRequestInfo

Set headers for a specific request:

```csharp
var info = new HttpRequestInfo
{
    Headers = new NameValueCollection
    {
        ["X-Request-Id"] = Guid.NewGuid().ToString(),
        ["X-Correlation-Id"] = correlationId
    }
};

var response = await client.GetAsync(request, info);
```

## [Header] Attribute

Declare headers directly on request model properties:

```csharp
[Request("/api/data", Method = "POST")]
public class MyRequest : IRequestResponse<MyResponse>
{
    [Header("Authorization")]
    public string Token { get; set; }

    [Header("X-Request-Id")]
    public string RequestId { get; set; }

    [Header("X-Retry-Count")]
    public int RetryCount { get; set; }

    public string Payload { get; set; } // This goes to body
}

var request = new MyRequest
{
    Token = "Bearer abc123",
    RequestId = Guid.NewGuid().ToString(),
    RetryCount = 0,
    Payload = "data"
};

// Sends headers:
//   Authorization: Bearer abc123
//   X-Request-Id: <guid>
//   X-Retry-Count: 0
// Body: {"Payload":"data"}
```

**Rules:**

- The `name` parameter is the HTTP header name
- The property value is converted to string via `.ToString()`
- If the property value is `null`, the header is **not sent**
- Properties with `[Header]` are **excluded from the JSON body**
- Supports `AllowMultiple` -- multiple `[Header]` attributes on the same property each produce a separate header:

```csharp
[Header("X-First")]
[Header("X-Second")]
public string Value { get; set; }  // Sends both X-First and X-Second with the same value
```

## [HeaderCollection] Attribute

For sending multiple dynamic headers from a single property:

```csharp
[Request("/api/proxy", Method = "POST")]
public class ProxyRequest : IRequestResponse<ProxyResponse>
{
    [HeaderCollection]
    public Dictionary<string, string> ForwardedHeaders { get; set; }

    public string Body { get; set; }
}

var request = new ProxyRequest
{
    ForwardedHeaders = new Dictionary<string, string>
    {
        ["X-Forwarded-For"] = "192.168.1.1",
        ["X-Forwarded-Proto"] = "https",
        ["X-Real-IP"] = "10.0.0.1"
    },
    Body = "data"
};
```

### Supported Types

`[HeaderCollection]` supports multiple property types, resolved in this order:

1. **`IHeaderCollectionConvertible`** -- uses `ToHeaderCollection()` for full control

```csharp
public class AuthHeaders : IHeaderCollectionConvertible
{
    private readonly string _token;
    private readonly string _tenantId;

    public AuthHeaders(string token, string tenantId)
    {
        _token = token;
        _tenantId = tenantId;
    }

    public IEnumerable<KeyValuePair<string, string>> ToHeaderCollection()
    {
        yield return new KeyValuePair<string, string>("Authorization", $"Bearer {_token}");
        yield return new KeyValuePair<string, string>("X-Tenant-Id", _tenantId);
    }
}

public class MyRequest : IRequestResponse<MyResponse>
{
    [HeaderCollection]
    public AuthHeaders Auth { get; set; }
}
```

2. **`IDictionary`** -- covers `Dictionary<TKey, TValue>`, `SortedDictionary<TKey, TValue>`, `Hashtable`, etc. Keys and values are converted via `.ToString()`.

3. **`IEnumerable<KeyValuePair<string, string>>`** -- covers `IReadOnlyDictionary<string, string>` and other read-only dictionary types.

4. **`IEnumerable<KeyValuePair<string, object>>`** -- values converted via `.ToString()`.

### Null Handling

- If the property value is `null`, no headers are added (no error)
- If a dictionary entry has an empty key, it is skipped
- If a dictionary entry has a `null` value, the header is sent with an empty string value

## Conflict Validation

A property **cannot** have both `[Header]` and `[HeaderCollection]` attributes. This throws `InvalidOperationException` at runtime.

## Combining Header Methods

All header sources are merged. If the same header name appears in multiple sources, later sources overwrite earlier ones.

Priority (last wins):

1. `DefaultHeaders` on the client
2. `HttpRequestInfo.Headers`
3. `[Header]` / `[HeaderCollection]` attributes on the request object

## References

- [Attributes](./Attributes.md)
- [HttpRequestInfoBuilder Reference](./HttpRequestInfoBuilder-Reference.md)
