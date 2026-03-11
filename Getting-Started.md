
## Installation

Install the core package via NuGet:

```bash
dotnet add package JanusRequest
```

Optional packages:

```bash
# ASP.NET Core Dependency Injection integration
dotnet add package JanusRequest.Extensions.DependencyInjection

# Newtonsoft.Json serializer (replaces System.Text.Json on .NET 5+)
dotnet add package JanusRequest.Json.Newtonsoft
```

## Supported Frameworks

- .NET 8, .NET 7, .NET 5
- .NET Standard 2.0
- .NET Framework 4.7.2, 4.5

## Quick Start

### 1. Create the client

```csharp
using JanusRequest;

var client = new HttpApiClient("https://api.example.com");
```

### 2. Define a request and response

```csharp
using JanusRequest.Attributes;

public class UserResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
}

[Request("/users/{id}")]
public class GetUserRequest : IRequestResponse<UserResponse>
{
    [PathOnly]
    public int Id { get; set; }
}
```

### 3. Send the request

```csharp
var request = new GetUserRequest { Id = 42 };
var response = await client.GetAsync(request);

Console.WriteLine(response.Data.Name); // "John"
Console.WriteLine(response.Status);    // OK
```

### 4. POST example

```csharp
public class CreateUserResponse
{
    public int Id { get; set; }
}

[Request("/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<CreateUserResponse>
{
    public string Name { get; set; }
    public string Email { get; set; }
}

var request = new CreateUserRequest { Name = "Jane", Email = "jane@example.com" };
var response = await client.PostAsync(request);

Console.WriteLine(response.Data.Id); // 123
```

## Bodiless Requests

For simple requests without a body, you can skip defining a request class:

```csharp
// GET with just a URL
var response = await client.GetAsync<UserResponse>("/users/42");

// GET with HttpRequestInfo
var info = new HttpRequestInfo { Path = "/users/42" };
var response = await client.GetAsync<UserResponse>(info);
```

## Synchronous API

Every async method has a synchronous counterpart:

```csharp
var response = client.Get(request);
var response = client.Post(request);
var response = client.Put(request);
var response = client.Delete(request);
var response = client.Patch(request);
var response = client.Send(request);
```

## Reading the Response

`RestApiResponse<T>` provides access to both the deserialized data and HTTP metadata:

```csharp
var response = await client.GetAsync(request);

// Deserialized body
UserResponse user = response.Data;

// HTTP status
HttpStatusCode status = response.Status;
string description = response.StatusDescription;

// Response headers
string contentType = response.GetHeader("Content-Type");
bool hasETag = response.HasHeader("ETag");
IEnumerable<string> cacheValues = response.GetHeaders("Cache-Control");
Dictionary<string, IEnumerable<string>> allHeaders = response.Headers;
```

## Next Steps

- [Request Models](request-models.md) - Learn how to define request/response models
- [Attributes](attributes.md) - All available attributes
- [Authentication](authentication.md) - Configure authentication
- [Error Handling](error-handling.md) - Handle errors and retries
- [Dependency Injection](dependency-injection.md) - ASP.NET Core integration
