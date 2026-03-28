# Attributes Reference

## Table of Contents

- [Overview](#overview)
- [Request](#request)
- [ContentType](#contenttype)
- [PathOnly](#pathonly)
- [QueryArg](#queryarg)
- [QueryIgnore](#queryignore)
- [Header](#header)
- [HeaderCollection](#headercollection)
- [Cookie](#cookie)
- [CookieCollection](#cookiecollection)
- [FormData](#formdata)
- [RawBytes](#rawbytes)
- [ResponseDeserializer](#responsedeserializer)
- [Body Exclusion Rules](#body-exclusion-rules)
- [Quick Reference](#quick-reference)

## Overview

JanusRequest attributes control how request classes are transformed into HTTP calls. They define the HTTP verb and path, where each property is sent (body, header, cookie, query string, path), the content type, and the response deserialization strategy.

All properties marked with transport attributes (`PathOnly`, `QueryArg`, `Header`, `HeaderCollection`, `Cookie`, `CookieCollection`, `FormData`) are **automatically excluded from the request body**.

All attributes are in the `JanusRequest.Attributes` namespace.

## Request

Defines the HTTP method and URL path for the request.

| Item | Value |
|---|---|
| Target | Class |
| AllowMultiple | No |

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `path` | `string` | Yes | - | URL path. Supports interpolation with `{PropertyName}`. |
| `Method` | `string` | No | `"GET"` | HTTP verb (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`). |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/items", Method = "POST")]
public class CreateItemRequest
{
    public string Name { get; set; }
}

[Request("/api/items/{Id}", Method = "PUT")]
public class UpdateItemRequest
{
    [PathOnly]
    public int Id { get; set; }
    public string Name { get; set; }
}
```

## ContentType

Defines the HTTP content type used for request body serialization.

| Item | Value |
|---|---|
| Target | Class |
| AllowMultiple | No |

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `mediaType` | `string` | Yes | HTTP media type (e.g., `"application/json"`). Throws `ArgumentException` if null or empty. |

The `HttpContentType` static class provides constants for common types:

| Constant | Value |
|---|---|
| `HttpContentType.Json` | `application/json` |
| `HttpContentType.Xml` | `application/xml` |
| `HttpContentType.FormData` | `multipart/form-data` |
| `HttpContentType.FormUrlEncoded` | `application/x-www-form-urlencoded` |
| `HttpContentType.QueryString` | `@query` (internal, not a real HTTP content type) |
| `HttpContentType.None` | `""` (default serializer behavior) |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/content/xml", Method = "POST")]
[ContentType(HttpContentType.Xml)]
public class XmlItemRequest
{
    public string Name { get; set; }
    public int Value { get; set; }
}

[Request("/api/files/upload", Method = "POST")]
[ContentType(HttpContentType.FormData)]
public class FileUploadRequest
{
    [FormData("file")]
    public byte[] File { get; set; }

    [FormData("description")]
    public string Description { get; set; }
}
```

## PathOnly

Marks a property for exclusive use in URL path construction. The property is excluded from the request body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

None.

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/items/{Id}", Method = "PUT")]
public class UpdateItemRequest
{
    [PathOnly]
    public int Id { get; set; }

    public string Name { get; set; }
}
// Request: PUT /api/items/42
// Body: { "Name": "new name" }
// The Id property does not appear in the body.
```

## QueryArg

Marks a property to be sent as a URL query parameter. The property is excluded from the body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `string` | No | `null` | Query parameter name. If `null`, uses the property name. |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/echo/query")]
public class QueryTestRequest
{
    [QueryArg("page")]
    public int Page { get; set; }

    [QueryArg("size")]
    public int Size { get; set; }

    [QueryArg("search")]
    public string Search { get; set; }
}
// Request: GET /api/echo/query?page=1&size=10&search=test
```

## QueryIgnore

Marks a property to be excluded from query string construction. Useful when the content type is `QueryString` and you want to exclude specific properties from the generated query string.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

None.

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/search")]
[ContentType(HttpContentType.QueryString)]
public class SearchRequest
{
    public string Term { get; set; }
    public int Page { get; set; }

    [QueryIgnore]
    public string InternalTag { get; set; }
}
// Request: GET /api/search?Term=foo&Page=1
// InternalTag is NOT included in the query string.
```

## Header

Marks a property to be sent as an HTTP header. The value is converted via `ToString()`. If the value is `null`, the header is not sent. The property is excluded from the body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | Yes |

> **Note:** `AllowMultiple = true` allows applying multiple `[Header]` attributes to the same property to send the same value with different header names.

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | HTTP header name (e.g., `"X-Custom-Header"`, `"Authorization"`). |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/echo/headers", Method = "POST")]
public class HeaderTestRequest
{
    [Header("X-Custom-Header")]
    public string CustomHeader { get; set; }

    [Header("X-Trace-Id")]
    public string TraceId { get; set; }
}
```

## HeaderCollection

Marks a property that contains a collection of HTTP headers. The property is excluded from the body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

None.

### Supported property types

Resolution follows this priority order:

1. `IHeaderCollectionConvertible` -- uses `ToHeaderCollection()`
2. `IDictionary` -- iterates entries converting keys and values via `ToString()`
3. `IEnumerable<KeyValuePair<TKey, TValue>>` -- iterates pairs

If the value is `null`, no headers are sent.

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/echo/headers", Method = "POST")]
public class HeaderCollectionTestRequest
{
    [HeaderCollection]
    public Dictionary<string, string> Headers { get; set; }
}

// Usage:
var request = new HeaderCollectionTestRequest
{
    Headers = new Dictionary<string, string>
    {
        ["X-First"] = "value1",
        ["X-Second"] = "value2"
    }
};
```

## Cookie

Marks a property to be sent as an HTTP cookie. The value is converted via `ToString()`. If the value is `null`, the cookie is not sent. The property is excluded from the body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | Yes |

### Parameters

| Parameter | Type | Required | Default | Description |
|---|---|---|---|---|
| `name` | `string` | Yes | - | Cookie name (e.g., `"session"`, `"auth_token"`). |
| `Path` | `string` | No | `null` | Path to which the cookie is scoped. |
| `Domain` | `string` | No | `null` | Domain to which the cookie is scoped. |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/echo/cookies", Method = "POST")]
public class CookieTestRequest
{
    [Cookie("session")]
    public string SessionId { get; set; }

    [Cookie("theme")]
    public string Theme { get; set; }
}
```

## CookieCollection

Marks a property that contains a collection of HTTP cookies. The property is excluded from the body.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

None.

### Supported property types

Resolution follows this priority order:

1. `ICookieCollectionConvertible` -- uses `ToCookieCollection()`
2. `IDictionary` -- iterates entries converting keys and values via `ToString()`
3. `IEnumerable<KeyValuePair<TKey, TValue>>` -- iterates pairs

If the value is `null`, no cookies are sent.

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/echo/cookies", Method = "POST")]
public class CookieCollectionTestRequest
{
    [CookieCollection]
    public Dictionary<string, string> Cookies { get; set; }
}

// Usage:
var request = new CookieCollectionTestRequest
{
    Cookies = new Dictionary<string, string>
    {
        ["session"] = "abc123",
        ["theme"] = "dark"
    }
};
```

## FormData

Defines the field name when the property is serialized as form data. Used with `[ContentType(HttpContentType.FormData)]`.

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `name` | `string` | Yes | Field name in the form data. Throws `ArgumentNullException` if null or empty. |

### Example

```csharp
using JanusRequest.Attributes;

[Request("/api/files/upload", Method = "POST")]
[ContentType(HttpContentType.FormData)]
public class FileUploadRequest
{
    [FormData("file")]
    public byte[] File { get; set; }

    [FormData("description")]
    public string Description { get; set; }
}
```

Also works with `Stream`:

```csharp
using System.IO;
using JanusRequest.Attributes;

[Request("/api/files/upload", Method = "POST")]
[ContentType(HttpContentType.FormData)]
public class FileUploadStreamRequest
{
    [FormData("file")]
    public Stream File { get; set; }

    [FormData("description")]
    public string Description { get; set; }
}
```

## RawBytes

Opts out of automatic base64 encoding for `byte[]` and `Stream` properties during JSON serialization.

By default, JanusRequest serializes `byte[]` and `Stream` properties as base64 strings in JSON. Applying `[RawBytes]` preserves the default serializer behavior instead (e.g., `byte[]` as a JSON number array in `System.Text.Json`).

| Item | Value |
|---|---|
| Target | Property |
| AllowMultiple | No |

### Parameters

None.

### Example

```csharp
using JanusRequest.Attributes;

// Without [RawBytes]: byte[] is serialized as a base64 string
[Request("/api/content/base64-json", Method = "POST")]
public class Base64Request
{
    public string Name { get; set; }
    public byte[] Image { get; set; }
}
// Body: { "Name": "photo", "Image": "AQID..." }

// With [RawBytes]: byte[] is serialized as a number array
[Request("/api/content/raw-json", Method = "POST")]
public class RawRequest
{
    public string Name { get; set; }

    [RawBytes]
    public byte[] Data { get; set; }
}
// Body: { "Name": "data", "Data": [1, 2, 3] }
```

## ResponseDeserializer

Defines a custom deserializer for converting HTTP response content into the decorated type. If the request explicitly defines its own deserialization strategy, it takes precedence over this attribute.

| Item | Value |
|---|---|
| Target | Class |
| AllowMultiple | No |
| Inherited | No |

### Parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `deserializerType` | `Type` | Yes | Type responsible for deserializing the HTTP response. |

### Example

```csharp
using JanusRequest.Attributes;

[ResponseDeserializer(typeof(CustomXmlDeserializer))]
public class XmlItemResponse
{
    public string Name { get; set; }
    public int Value { get; set; }
}
```

## Body Exclusion Rules

Properties are excluded from the request body when any of the following applies:

- Marked with a transport attribute: `[PathOnly]`, `[QueryArg]`, `[Header]`, `[HeaderCollection]`, `[Cookie]`, `[CookieCollection]`, `[FormData]`
- Marked with `[QueryIgnore]` (excluded from query string only, not from body -- unless also marked with another transport attribute)

Additionally, for JSON serialization:

- `byte[]` and `Stream` properties are **automatically serialized as base64 strings** by default. Apply `[RawBytes]` to opt out and use the serializer's native behavior instead.

## Quick Reference

| Attribute | Target | Purpose |
|---|---|---|
| `[Request]` | Class | Defines HTTP verb and URL path |
| `[ContentType]` | Class | Defines request content type |
| `[PathOnly]` | Property | Uses property only for path interpolation |
| `[QueryArg]` | Property | Sends property as query parameter |
| `[QueryIgnore]` | Property | Excludes property from query string |
| `[Header]` | Property | Sends property as HTTP header |
| `[HeaderCollection]` | Property | Sends a collection of headers |
| `[Cookie]` | Property | Sends property as HTTP cookie |
| `[CookieCollection]` | Property | Sends a collection of cookies |
| `[FormData]` | Property | Defines field name in form data |
| `[RawBytes]` | Property | Disables automatic base64 encoding for byte[]/Stream |
| `[ResponseDeserializer]` | Class | Defines custom response deserializer |
