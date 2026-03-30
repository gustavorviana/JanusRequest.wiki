`UrlQueryBuilder` constructs URL query strings from objects and key-value pairs. It provides a fluent interface for building query parameters with support for object serialization, attribute-based filtering, and URL encoding.

## Table of Contents

- [Constructors](#constructors)
- [Setting Parameters](#setting-parameters)
- [Adding from Objects](#adding-from-objects)
- [Merging and Combining](#merging-and-combining)
- [Building URLs](#building-urls)
- [Query Construction and NonStandardBodyMethods](#query-construction-and-nonstandardbodymethods)
- [References](#references)

## Constructors

```csharp
using JanusRequest.Builders;

// Default settings (InvariantCulture, default date/time formats)
var query = new UrlQueryBuilder();

// Custom settings (controls DateTime/TimeSpan formatting, culture, etc.)
var settings = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ",
    FormatProvider = CultureInfo.InvariantCulture
};
var query = new UrlQueryBuilder(settings);
```

## Setting Parameters

### `Set(string key, object value, bool allowEmptyOrNull = true)`

Sets a query parameter. If the key already exists, its value is overwritten.

```csharp
var query = new UrlQueryBuilder();

// String value
query.Set("name", "John");
// ?name=John

// Numeric value
query.Set("page", 1);
// ?page=1

// Boolean value
query.Set("active", true);
// ?active=True

// Null value (included by default)
query.Set("filter", null);
// ?filter=

// DateTime (formatted using settings)
query.Set("date", new DateTime(2025, 6, 15, 10, 30, 0));
// ?date=2025-06-15+10%3a30%3a00

// Special characters are URL-encoded
query.Set("search", "hello world & test");
// ?search=hello+world+%26+test
```

### Fluent chaining

```csharp
var query = new UrlQueryBuilder()
    .Set("page", 1)
    .Set("size", 20)
    .Set("sort", "name");
// ?page=1&size=20&sort=name
```

### Overwriting existing keys

```csharp
query.Set("page", 1).Set("page", 2);
// ?page=2  (first value is replaced)
```

## Adding from Objects

### `Add(object obj, bool strictQueryArgs = false)`

Extracts properties from an object and adds them as query parameters.

#### Simple object

```csharp
var query = new UrlQueryBuilder();
query.Add(new { Name = "John", Age = 30 });
// ?Name=John&Age=30
```

#### Nested objects

Non-native types are recursed into, producing dot-separated paths:

```csharp
query.Add(new {
    User = new {
        Name = "John",
        Age = 30
    }
});
// ?User.Name=John&User.Age=30
```

#### Collections

Arrays and enumerables are joined with commas:

```csharp
query.Add(new { Tags = new[] { "tag1", "tag2", "tag3" } });
// ?Tags=tag1%2ctag2%2ctag3
```

#### Null properties are skipped

```csharp
query.Add(new { Name = "John", Age = (int?)null });
// ?Name=John
```

#### Using `[QueryArg]` for custom names

```csharp
public class SearchRequest
{
    [QueryArg("page_size")]
    public int PageSize { get; set; }
}

query.Add(new SearchRequest { PageSize = 20 });
// ?page_size=20
```

#### Using `[QueryIgnore]` to exclude properties

```csharp
public class FilterRequest
{
    public string Name { get; set; }

    [QueryIgnore]
    public string InternalToken { get; set; }
}

query.Add(new FilterRequest { Name = "John", InternalToken = "secret" });
// ?Name=John  (InternalToken is excluded)
```

#### Strict mode: `strictQueryArgs = true`

When enabled, only properties marked with `[QueryArg]` are included. All other properties are ignored.

```csharp
public class MixedRequest
{
    public string Name { get; set; }

    [QueryArg("user_id")]
    public int UserId { get; set; }

    public string Email { get; set; }
}

// Non-strict (default): all properties included
query.Add(new MixedRequest { Name = "John", UserId = 42, Email = "j@e.com" });
// ?Name=John&user_id=42&Email=j%40e.com

// Strict: only [QueryArg] properties
query.Add(new MixedRequest { Name = "John", UserId = 42, Email = "j@e.com" }, strictQueryArgs: true);
// ?user_id=42
```

### `AddRange(IEnumerable<KeyValuePair<string, string>> args)`

Adds raw key-value pairs:

```csharp
query.AddRange(new List<KeyValuePair<string, string>>
{
    new("key1", "value1"),
    new("key2", "value2")
});
// ?key1=value1&key2=value2
```

## Merging and Combining

### `Merge(UrlQueryBuilder query)` -- Creates a new builder

Returns a **new** `UrlQueryBuilder` containing parameters from both builders. Neither original is modified.

```csharp
var query1 = new UrlQueryBuilder().Set("page", 1);
var query2 = new UrlQueryBuilder().Set("size", 20);

var merged = query1.Merge(query2);
// merged: ?page=1&size=20
// query1 and query2 are unchanged
```

### `AddAll(UrlQueryBuilder query)` -- Mutates the current builder

Adds all parameters from another builder into the current one.

```csharp
var query1 = new UrlQueryBuilder().Set("existing", "value");
var query2 = new UrlQueryBuilder().Set("new", "item");

query1.AddAll(query2);
// query1: ?existing=value&new=item
```

## Building URLs

### `BuildUrl(params string[] urlParts)`

Joins URL parts with `/` (trimming leading/trailing slashes) and appends the query string.

```csharp
var query = new UrlQueryBuilder().Set("page", 1);

// Single part
query.BuildUrl("https://api.example.com");
// https://api.example.com?page=1

// Multiple parts
query.BuildUrl("https://api.example.com", "/users");
// https://api.example.com/users?page=1

// Slashes are trimmed and normalized
query.BuildUrl("https://api.example.com/", "/users/", "/42");
// https://api.example.com/users/42?page=1
```

### `ToString()`

Returns just the query string portion (starting with `?`), or an empty string if no parameters exist.

```csharp
var query = new UrlQueryBuilder().Set("key", "value");
query.ToString(); // "?key=value"

var empty = new UrlQueryBuilder();
empty.ToString(); // ""
```

## Query Construction and NonStandardBodyMethods

The `UrlQueryBuilder` plays a key role in how request properties are mapped when using `HttpRequestInfoBuilder`. The behavior depends on the HTTP method and the `NonStandardBodyMethods` flag.

### Default behavior (no body on GET/DELETE)

When `AllowNonStandardBody` is `None` (the default), GET and DELETE requests cannot send a body. In this case, **all** object properties are added to the query string (non-strict mode), because the query string is the only way to send data.

```csharp
[Request("/api/search")]
public class SearchRequest : IRequestResponse<SearchResponse>
{
    public string Query { get; set; }
    public int Page { get; set; }
}

// GET request -- all properties go to query string
var response = await client.GetAsync(new SearchRequest { Query = "laptop", Page = 1 });
// GET /api/search?Query=laptop&Page=1
```

### With NonStandardBodyMethods enabled

When `AllowNonStandardBody` includes `Get` (or `Delete`), the request **can** send a body. In this case, only properties explicitly marked with `[QueryArg]` are added to the query string (strict mode). All other properties go to the request body.

```csharp
[Request("/api/search")]
[ContentType(HttpContentType.Json)]
public class SearchRequest : IRequestResponse<SearchResponse>
{
    [QueryArg]
    public int Page { get; set; }

    public string Query { get; set; }  // goes to body
    public string[] Filters { get; set; }  // goes to body
}

var info = new HttpRequestInfo
{
    AllowNonStandardBody = NonStandardBodyMethods.Get
};

var response = await client.GetAsync(
    new SearchRequest { Query = "laptop", Page = 1, Filters = new[] { "in-stock" } },
    info);
// GET /api/search?Page=1
// Body: {"Query":"laptop","Filters":["in-stock"]}
```

### Summary table

| Method | `AllowNonStandardBody` | Properties in query | Properties in body |
|---|---|---|---|
| GET | `None` (default) | All (except `[QueryIgnore]`, `[PathOnly]`) | None |
| GET | `Get` or `All` | Only `[QueryArg]` | Everything else |
| DELETE | `None` (default) | All (except `[QueryIgnore]`, `[PathOnly]`) | None |
| DELETE | `Delete` or `All` | Only `[QueryArg]` | Everything else |
| POST/PUT/PATCH | Any | Only `[QueryArg]` | Everything else |

## References

- [Attributes](./Attributes.md)
- [Request Models](./Request-Models.md)
- [HttpRequestInfoBuilder Reference](./HttpRequestInfoBuilder-Reference.md)
