## Request Configuration

### `[Request]`

Defines the URL path and HTTP method for a request model:

```csharp
[Request("/api/users/{id}", Method = "GET")]
public class GetUserRequest : IRequestResponse<UserResponse>
{
    [PathOnly]
    public int Id { get; set; }
}
```

### `[ContentType]`

Overrides the default content type for a request:

```csharp
[Request("/api/data", Method = "POST")]
[ContentType(HttpContentType.Xml)]
public class XmlRequest : IRequestResponse<XmlResponse>
{
    public string Value { get; set; }
}
```

## Property Attributes

### `[PathOnly]`

Marks a property as a URL path parameter. The property is used to resolve `{placeholder}` tokens in the URL path and is excluded from the body and query string.

```csharp
[PathOnly]
public int Id { get; set; }
```

### `[QueryArg]`

Marks a property as a query string parameter. Excluded from the request body.

```csharp
[QueryArg("q")]
public string SearchTerm { get; set; }
```

### `[Header]`

Marks a property whose value becomes an HTTP request header. Supports `AllowMultiple` — multiple `[Header]` attributes on the same property each produce a separate header. See [Headers](headers.md) for details.

```csharp
[Header("Authorization")]
public string Token { get; set; }

// Multiple headers from the same property:
[Header("X-First")]
[Header("X-Second")]
public string Value { get; set; }  // Sends both headers with the same value
```

### `[HeaderCollection]`

Marks a property containing multiple HTTP headers. Supports `IDictionary`, `IHeaderCollectionConvertible`, and `IEnumerable<KeyValuePair>`. See [Headers](headers.md) for details.

```csharp
[HeaderCollection]
public Dictionary<string, string> CustomHeaders { get; set; }
```

### `[Cookie]`

Marks a property whose value becomes an HTTP cookie. The `name` parameter is the cookie name. The property value is converted via `.ToString()`. If the value is `null`, the cookie is not sent. Properties with `[Cookie]` are excluded from the JSON body.

Supports `AllowMultiple` — multiple `[Cookie]` attributes on the same property each produce a separate cookie. Optional `Path` and `Domain` properties allow scoping the cookie.

```csharp
[Request("/api/data", Method = "GET")]
public class MyRequest : IRequestResponse<MyResponse>
{
    [Cookie("session")]
    public string SessionId { get; set; }

    [Cookie("preferences")]
    public string Preferences { get; set; }

    public string Body { get; set; } // This goes to body
}

var request = new MyRequest
{
    SessionId = "abc123",
    Preferences = "dark-mode",
    Body = "data"
};

// Sends: Cookie: session=abc123; preferences=dark-mode
// Body: {"Body":"data"}
```

**Path and Domain:**

```csharp
[Cookie("session", Path = "/api", Domain = ".example.com")]
public string SessionId { get; set; }
```

**Multiple cookies from the same property:**

```csharp
[Cookie("cookie-a")]
[Cookie("cookie-b")]
public string Value { get; set; }  // Sends both cookies with the same value
```

### `[CookieCollection]`

Marks a property containing multiple HTTP cookies. Supports the same resolution order as `[HeaderCollection]`:

1. **`ICookieCollectionConvertible`** - Custom conversion interface returning `IEnumerable<Cookie>` (supports Path/Domain)
2. **`IDictionary`** - Keys and values via `.ToString()`
3. **`IEnumerable<KeyValuePair<string, string>>`** - Read-only dictionaries
4. **`IEnumerable<KeyValuePair<string, object>>`** - Values via `.ToString()`

```csharp
[Request("/api/data", Method = "POST")]
public class MyRequest : IRequestResponse<MyResponse>
{
    [CookieCollection]
    public Dictionary<string, string> Cookies { get; set; }
}

var request = new MyRequest
{
    Cookies = new Dictionary<string, string>
    {
        ["session"] = "abc123",
        ["theme"] = "dark"
    }
};

// Sends: Cookie: session=abc123; theme=dark
```

#### ICookieCollectionConvertible

Returns `IEnumerable<Cookie>` (`System.Net.Cookie`), giving full control over cookie Name, Value, Path, and Domain.

```csharp
public class SessionCookies : ICookieCollectionConvertible
{
    private readonly string _sessionId;

    public SessionCookies(string sessionId)
    {
        _sessionId = sessionId;
    }

    public IEnumerable<Cookie> ToCookieCollection()
    {
        yield return new Cookie("session", _sessionId);
        yield return new Cookie("logged_in", "true");
        // With Path and Domain:
        yield return new Cookie("scoped", "value", "/api", ".example.com");
    }
}

public class MyRequest : IRequestResponse<MyResponse>
{
    [CookieCollection]
    public SessionCookies Session { get; set; }
}
```

**Null handling:**
- If the property value is `null`, no cookies are added (no error)
- If a dictionary entry has an empty key, it is skipped
- If a dictionary entry has a `null` value, the cookie is sent with an empty string value

### Conflict Validation

A property **cannot** have both a value attribute and a collection attribute of the same kind:
- `[Header]` + `[HeaderCollection]` on the same property throws `InvalidOperationException`
- `[Cookie]` + `[CookieCollection]` on the same property throws `InvalidOperationException`

### `[FormData]`

Marks a property as a multipart form data field:

```csharp
[FormData("file")]
public Stream File { get; set; }

[FormData("description")]
public string Description { get; set; }
```

## Body Exclusion

The following attributes cause the property to be **excluded from the request body** during JSON serialization (both System.Text.Json and Newtonsoft.Json):

- `[QueryArg]`
- `[PathOnly]`
- `[Header]`
- `[HeaderCollection]`
- `[Cookie]`
- `[CookieCollection]`