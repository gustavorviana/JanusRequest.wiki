`HttpRequestInfoBuilder` provides a fluent interface for constructing `HttpRequestInfo` objects. It handles attribute extraction, path templates, query parameters, headers, and cookies -- assembling all the pieces needed for an HTTP request.

## Table of Contents

- [Constructors](#constructors)
- [Fluent API](#fluent-api)
- [Applying Request Objects](#applying-request-objects)
- [Attribute Support](#attribute-support)
- [StrictQueryArgs and Body Methods](#strictqueryargs-and-body-methods)
- [Building the Result](#building-the-result)
- [Full Example](#full-example)
- [References](#references)

## Constructors

### Default constructor

```csharp
using JanusRequest.Builders;

var builder = new HttpRequestInfoBuilder();
```

### With custom settings

```csharp
var settings = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ"
};
var builder = new HttpRequestInfoBuilder(settings);
```

### From existing HttpRequestInfo

Copies the method, path, query, headers, and cookies from an existing `HttpRequestInfo`. Also sets `StrictQueryArgs` based on `info.CanAddBody()`.

```csharp
var info = new HttpRequestInfo
{
    Method = "POST",
    Path = "/api/users",
    Headers = new NameValueCollection { ["Authorization"] = "Bearer token" }
};

var builder = new HttpRequestInfoBuilder(info);
// StrictQueryArgs = true (because POST can add body)
```

### From HttpRequestInfo with settings

```csharp
var builder = new HttpRequestInfoBuilder(info, settings);
```

## Fluent API

All methods return the builder instance for chaining.

### `SetMethod(string method)`

Sets the HTTP method. Ignored if the value is null or empty.

```csharp
builder.SetMethod("POST");
```

### `SetPath(string path)`

Sets the URL path template. Ignored if the value is null, empty, or whitespace. The value is trimmed.

```csharp
builder.SetPath("/api/users/{id}");
```

### `AddQuery(UrlQueryBuilder query)`

Merges query parameters from an existing `UrlQueryBuilder`.

```csharp
var query = new UrlQueryBuilder().Set("page", 1).Set("size", 20);
builder.AddQuery(query);
```

### `AddHeader(NameValueCollection headers)`

Adds headers from a `NameValueCollection`.

```csharp
builder.AddHeader(new NameValueCollection
{
    ["Authorization"] = "Bearer token",
    ["X-Request-Id"] = "abc123"
});
```

### `AddCookie(Cookie cookie)`

Adds a single cookie. If a cookie with the same name already exists, it is overwritten.

```csharp
builder.AddCookie(new Cookie("session", "abc123"));
```

### `AddCookie(CookieCollection cookies)`

Adds all cookies from a `CookieCollection`.

```csharp
builder.AddCookie(new CookieCollection
{
    new Cookie("session", "abc123"),
    new Cookie("theme", "dark")
});
```

## Applying Request Objects

### `ApplyRequestObject(object request)`

Extracts configuration from a request object by reading its attributes and properties:

1. **`[Request]` attribute** -- Sets the method and path (only if not already set)
2. **`[Header]` attribute** -- Adds property values as HTTP headers
3. **`[HeaderCollection]` attribute** -- Adds dictionary/convertible values as multiple headers
4. **`[Cookie]` attribute** -- Adds property values as cookies
5. **`[CookieCollection]` attribute** -- Adds dictionary/convertible values as multiple cookies

```csharp
[Request("/api/users/{id}", Method = "PUT")]
public class UpdateUserRequest
{
    [PathOnly]
    public int Id { get; set; }

    [Header("X-Auth-Token")]
    public string Token { get; set; }

    [Cookie("session")]
    public string SessionId { get; set; }

    [QueryArg("expand")]
    public string Expand { get; set; }

    public string Name { get; set; }  // goes to body
}

var builder = new HttpRequestInfoBuilder()
    .ApplyRequestObject(new UpdateUserRequest
    {
        Id = 42,
        Token = "my-token",
        SessionId = "sess-abc",
        Expand = "profile",
        Name = "John"
    });
```

**Notes:**

- Returns `this` immediately if the request is `null` or a native type (string, int, etc.)
- `[Request]` values only apply if `Method`/`Path` are not already set on the builder
- Properties marked with `[Header]`, `[HeaderCollection]`, `[Cookie]`, or `[CookieCollection]` are excluded from the request body

## Attribute Support

### Header attributes

```csharp
// Single header
[Header("X-Custom")]
public string CustomValue { get; set; }

// Multiple headers from same property
[Header("X-First")]
[Header("X-Second")]
public string SharedValue { get; set; }

// Header collection from dictionary
[HeaderCollection]
public Dictionary<string, string> CustomHeaders { get; set; }

// Header collection from IHeaderCollectionConvertible
[HeaderCollection]
public MyHeaderSource Headers { get; set; }
```

### Cookie attributes

```csharp
// Single cookie
[Cookie("session")]
public string SessionId { get; set; }

// Cookie with path and domain
[Cookie("session", Path = "/api", Domain = ".example.com")]
public string SessionId { get; set; }

// Multiple cookies from same property
[Cookie("cookie-a")]
[Cookie("cookie-b")]
public string SharedValue { get; set; }

// Cookie collection from dictionary
[CookieCollection]
public Dictionary<string, string> Cookies { get; set; }

// Cookie collection from ICookieCollectionConvertible
[CookieCollection]
public MyCookieSource Cookies { get; set; }
```

### Conflict validation

A property cannot have both `[Header]` and `[HeaderCollection]`, or both `[Cookie]` and `[CookieCollection]`. An `InvalidOperationException` is thrown if conflicts are detected.

## StrictQueryArgs and Body Methods

The `StrictQueryArgs` property controls how object properties are mapped to the query string during `Build()`:

| `StrictQueryArgs` | Behavior |
|---|---|
| `false` | All properties go to query string (except `[QueryIgnore]`, `[PathOnly]`) |
| `true` | Only `[QueryArg]` properties go to query string |

When constructing from an `HttpRequestInfo`, `StrictQueryArgs` is automatically set based on `info.CanAddBody()`:

- **POST, PUT, PATCH** -> `CanAddBody()` returns `true` -> `StrictQueryArgs = true`
- **GET, DELETE** (default) -> `CanAddBody()` returns `false` -> `StrictQueryArgs = false`
- **GET with `NonStandardBodyMethods.Get`** -> `CanAddBody()` returns `true` -> `StrictQueryArgs = true`

This means:

- For GET/DELETE without body: all properties become query parameters
- For POST/PUT/PATCH or GET/DELETE with body: only `[QueryArg]` properties become query parameters, the rest go to the request body

## Building the Result

### `Build()`

Returns a new `HttpRequestInfo` with:

- `Method` -- defaults to `"GET"` if not set
- `Path` -- resolved from the path template with `{placeholder}` substitutions
- `Query` -- merged from explicitly added queries and object properties (based on `StrictQueryArgs`)
- `Headers` -- all accumulated headers
- `Cookies` -- all accumulated cookies

```csharp
var info = builder.Build();
// info.Method, info.Path, info.Query, info.Headers, info.Cookies
```

## Full Example

```csharp
using JanusRequest;
using JanusRequest.Attributes;
using JanusRequest.Builders;
using System.Collections.Specialized;
using System.Net;

[Request("/api/orders/{orderId}/items", Method = "POST")]
[ContentType(HttpContentType.Json)]
public class CreateOrderItemRequest : IRequestResponse<OrderItemResponse>
{
    [PathOnly]
    public int OrderId { get; set; }

    [Header("X-Idempotency-Key")]
    public string IdempotencyKey { get; set; }

    [Cookie("session")]
    public string SessionId { get; set; }

    [QueryArg("notify")]
    public bool Notify { get; set; }

    public string ProductName { get; set; }  // goes to body
    public int Quantity { get; set; }         // goes to body
}

// Building manually
var info = new HttpRequestInfoBuilder()
    .SetMethod("POST")
    .SetPath("/api/orders/{orderId}/items")
    .AddHeader(new NameValueCollection { ["X-Idempotency-Key"] = "key-123" })
    .AddCookie(new Cookie("session", "sess-abc"))
    .AddQuery(new UrlQueryBuilder().Set("notify", true))
    .ApplyRequestObject(new { orderId = 42 })
    .Build();

// Result:
// info.Method  = "POST"
// info.Path    = "/api/orders/42/items"
// info.Query   = "?notify=True"
// info.Headers = { "X-Idempotency-Key": "key-123" }
// info.Cookies = { "session": "sess-abc" }

// Using with HttpApiClient (automatic -- the client calls the builder internally)
var response = await client.PostAsync(new CreateOrderItemRequest
{
    OrderId = 42,
    IdempotencyKey = "key-123",
    SessionId = "sess-abc",
    Notify = true,
    ProductName = "Widget",
    Quantity = 5
});
```

## References

- [Attributes](./Attributes.md)
- [UrlQueryBuilder Reference](./UrlQueryBuilder-Reference.md)
- [Headers](./Headers.md)
- [Request Models](./Request-Models.md)
