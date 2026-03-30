## Table of Contents

- [IRequestResponse\<TResponse\>](#irequestresponsetresponse)
- [Collection Responses](#collection-responses)
- [Request Attribute](#request-attribute)
- [URL Path Templates](#url-path-templates)
- [Query Parameters](#query-parameters)
  - [GET Requests](#get-requests)
- [Request Body](#request-body)
- [Validation](#validation)
- [Overriding Path and Method at Call Time](#overriding-path-and-method-at-call-time)
- [Non-Standard Body Methods](#non-standard-body-methods)
- [References](#references)

## IRequestResponse\<TResponse\>

All typed request objects must implement `IRequestResponse<TResponse>`, where `TResponse` is the expected response type:

```csharp
public class MyResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
}

public class MyRequest : IRequestResponse<MyResponse>
{
    public string Query { get; set; }
}
```

This tells the client how to deserialize the response automatically.

## Collection Responses

The response type can be arrays, lists, or collections:

```csharp
public class ListUsersRequest : IRequestResponse<UserResponse[]> { }
public class ListUsersRequest : IRequestResponse<IList<UserResponse>> { }
public class ListUsersRequest : IRequestResponse<ICollection<UserResponse>> { }
```

## Request Attribute

Use `[Request]` to define the default HTTP method and path:

```csharp
[Request("/api/users")]
public class ListUsersRequest : IRequestResponse<UserResponse[]> { }

[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
}
```

- `Path` -- URL path or template (supports `{placeholder}` syntax)
- `Method` -- HTTP method (default: `"GET"`)

## URL Path Templates

Use `{propertyName}` placeholders in paths combined with `[PathOnly]`:

```csharp
[Request("/api/users/{userId}/posts/{postId}")]
public class GetPostRequest : IRequestResponse<PostResponse>
{
    [PathOnly]
    public int UserId { get; set; }

    [PathOnly]
    public int PostId { get; set; }
}

var request = new GetPostRequest { UserId = 1, PostId = 42 };
// Resolves to: /api/users/1/posts/42
```

Properties marked with `[PathOnly]` are used only for URL construction and excluded from the request body.

## Query Parameters

Use `[QueryArg]` to mark properties as query string parameters:

```csharp
[Request("/api/users")]
public class SearchUsersRequest : IRequestResponse<UserResponse[]>
{
    [QueryArg]
    public string Name { get; set; }

    [QueryArg("page_size")]
    public int PageSize { get; set; }
}

var request = new SearchUsersRequest { Name = "John", PageSize = 10 };
// URL: /api/users?Name=John&page_size=10
```

- Without a name, the property name is used
- With a name parameter, the custom name is used in the query string
- `[QueryArg]` properties are excluded from the request body

### GET Requests

For GET requests, **all** properties are automatically added to the query string (unless marked with `[QueryIgnore]` or `[PathOnly]`).

For non-GET requests, only `[QueryArg]` properties are added to the query string.

```csharp
[Request("/api/users")]
public class SearchRequest : IRequestResponse<UserResponse[]>
{
    public string Name { get; set; }      // Added to query on GET

    [QueryIgnore]
    public string Internal { get; set; }  // Never in query
}
```

## Request Body

For POST, PUT, PATCH, and DELETE requests, properties not marked with special attributes (`[QueryArg]`, `[PathOnly]`, `[Header]`, `[HeaderCollection]`, `[Cookie]`, `[CookieCollection]`) are serialized as the request body.

```csharp
[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }    // Serialized in body
    public string Email { get; set; }   // Serialized in body

    [QueryArg]
    public string Source { get; set; }  // Goes to query string

    [Header("X-Request-Id")]
    public string RequestId { get; set; } // Goes to headers
}
```

## Validation

Request models support `System.ComponentModel.DataAnnotations`:

```csharp
[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    [Required(ErrorMessage = "Name is required")]
    public string Name { get; set; }

    [EmailAddress]
    public string Email { get; set; }
}
```

Validation is enabled by default. Disable it via settings:

```csharp
client.Settings.ValidateRequest = false;
```

## Overriding Path and Method at Call Time

You can override the path and method defined in `[Request]`:

```csharp
// Override URL
var response = await client.PostAsync(request, "/api/v2/users");

// Override everything with HttpRequestInfo
var info = new HttpRequestInfo
{
    Method = "PUT",
    Path = "/api/users/42",
    Headers = new NameValueCollection { ["X-Custom"] = "value" }
};
var response = await client.SendAsync(request, info);
```

## Non-Standard Body Methods

By default, GET and DELETE requests don't send a body. Enable it with:

```csharp
var info = new HttpRequestInfo
{
    Method = "GET",
    AllowNonStandardBody = NonStandardBodyMethods.Get
};

var response = await client.SendAsync(request, info);
```

Available flags:

| Flag | Description |
|---|---|
| `NonStandardBodyMethods.None` | Default, no body on GET/DELETE |
| `NonStandardBodyMethods.Get` | Allow body on GET |
| `NonStandardBodyMethods.Delete` | Allow body on DELETE |
| `NonStandardBodyMethods.All` | Allow body on both |

## References

- [Attributes](./Attributes.md)
- [Serialization](./Serialization.md)
- [HttpRequestInfoBuilder Reference](./HttpRequestInfoBuilder-Reference.md)
