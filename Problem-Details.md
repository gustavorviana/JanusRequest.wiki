## Table of Contents

- [Overview](#overview)
- [Reading Problem Details from a Response](#reading-problem-details-from-a-response)
- [ProblemDetailsException](#problemdetailsexception)
- [Capturing the Raw Response Body](#capturing-the-raw-response-body)
- [Custom Problem Deserializer](#custom-problem-deserializer)
- [Extension Members](#extension-members)
- [Newtonsoft.Json Support](#newtonsoftjson-support)
- [References](#references)

## Overview

JanusRequest understands [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) (formerly RFC 7807) *Problem Details for HTTP APIs*. When a server responds with an error (4xx/5xx) carrying a `application/problem+json` (or any JSON body conforming to the spec), the client parses it automatically into a strongly typed `ProblemDetails` object.

The standard fields are:

| Field | Type | Description |
|---|---|---|
| `Type` | `string` | URI reference identifying the problem type (defaults to `"about:blank"`) |
| `Title` | `string` | Short human-readable summary |
| `Status` | `int` | HTTP status code |
| `Detail` | `string` | Human-readable explanation specific to this occurrence |
| `Instance` | `string` | URI reference identifying this occurrence |
| `Extensions` | `IReadOnlyDictionary<string, ProblemExtensionNode>` | Additional members beyond the standard fields |

## Reading Problem Details from a Response

`RestApiResponse` exposes the parsed problem on the `Problem` property:

```csharp
using JanusRequest;

var response = await client.GetAsync<UserResponse>("/users/42");

if (!response.IsSuccessStatusCode && response.Problem != null)
{
    Console.WriteLine($"{response.Problem.Title}: {response.Problem.Detail}");
    Console.WriteLine($"Type: {response.Problem.Type}");
    Console.WriteLine($"Instance: {response.Problem.Instance}");
}
```

`response.Problem` is `null` when the response is successful or when the body is not a valid problem details document.

## ProblemDetailsException

`*DataAsync` methods throw automatically on non-2xx responses. When a `ProblemDetails` body is present, a `ProblemDetailsException` is thrown instead of a plain `RequestException`:

```csharp
try
{
    var user = await client.GetDataAsync<UserResponse>("/users/42");
}
catch (ProblemDetailsException ex)
{
    // ex.Problem      => the full ProblemDetails object
    // ex.Title        => "User not found"
    // ex.Detail       => "No user matches id 42"
    // ex.Type         => "https://example.com/errors/not-found"
    // ex.Instance     => "/users/42"
    // ex.Extensions   => additional members (see below)
    // ex.StatusCode   => HttpStatusCode.NotFound
    // ex.Response     => raw body when CaptureRawResponse is enabled
    Console.WriteLine($"{ex.Title}: {ex.Detail}");
}
catch (RequestException ex)
{
    // Fallback for non-problem-details errors
    Console.WriteLine($"HTTP {ex.StatusCode}: {ex.Message}");
}
```

`ProblemDetailsException` extends `RequestException`, so a single `catch (RequestException)` still works if you do not need the typed problem fields.

The same exception is thrown by `RestApiResponse.EnsureSuccessStatusCode()`:

```csharp
var response = await client.GetAsync<UserResponse>("/users/42");
response.EnsureSuccessStatusCode(); // throws ProblemDetailsException if Problem != null
```

## Capturing the Raw Response Body

By default the raw response body is not preserved on `RestApiResponse`. Enable `CaptureRawResponse` to keep it for diagnostics:

```csharp
using var client = new HttpApiClient("https://api.example.com")
{
    Settings = new HttpApiClientSettings { CaptureRawResponse = true }
};

var response = await client.GetAsync<UserResponse>("/users/42");

if (!response.IsSuccessStatusCode)
{
    Console.WriteLine(response.RawResponse); // raw error body
    Console.WriteLine(response.Problem?.Title);
}
```

When enabled, the same raw body is also exposed on `ProblemDetailsException.Response` and `RequestException.Response`.

## Custom Problem Deserializer

If your API returns problem details in a non-JSON format (XML, custom envelope, etc.), implement `IProblemDeserializer` and assign it to `Settings.ProblemDeserializer`:

```csharp
using JanusRequest;

public class XmlProblemDeserializer : IProblemDeserializer
{
    public async Task<ProblemDetails> DeserializeAsync(
        HttpResponseMessage response,
        HttpApiClientSettings settings)
    {
        var xml = await response.Content.ReadAsStringAsync();
        // parse xml -> ProblemDetails
        return new ProblemDetails(
            type: "about:blank",
            title: "Internal error",
            status: (int)response.StatusCode,
            detail: xml);
    }
}

settings.ProblemDeserializer = new XmlProblemDeserializer();
```

When `ProblemDeserializer` is `null` (default), the configured JSON deserializer is used.

## Extension Members

RFC 9457 allows arbitrary extension members alongside the standard fields. They are exposed via `ProblemDetails.Extensions` as `ProblemExtensionNode` values. A node holds either a scalar value or child nodes:

```csharp
public class ProblemExtensionNode
{
    public object Value { get; }                                                    // scalar
    public IReadOnlyDictionary<string, ProblemExtensionNode> Children { get; }      // object
    public bool HasChildren { get; }
}
```

Example response:

```json
{
  "type": "https://example.com/errors/validation",
  "title": "Validation failed",
  "status": 400,
  "errors": {
    "email": "must be a valid e-mail",
    "age": "must be greater than 0"
  },
  "traceId": "00-abc123-xyz-01"
}
```

Reading:

```csharp
var problem = response.Problem;

var traceId = problem.Extensions["traceId"].Value as string;

var errors = problem.Extensions["errors"];
if (errors.HasChildren)
{
    foreach (var kvp in errors.Children)
        Console.WriteLine($"{kvp.Key}: {kvp.Value.Value}");
}
```

## Newtonsoft.Json Support

The `JanusRequest.Json.Newtonsoft` package ships a `ProblemDetailsNewtonsoftJsonConverter` so problem details parsing also works under Newtonsoft.Json. It is registered automatically when calling `UseNewtonsoftJson()`:

```csharp
client.Settings = HttpApiClientSettings.Default.UseNewtonsoftJson();
```

On `net45`, Newtonsoft.Json is the default serializer and the converter is built into the core package. No extra setup is required.

## References

- [RFC 9457 – Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- [Error Handling](./ErrorHandling.md)
- [Configuration Settings](./Configuration-Settings.md)
- [Serialization](./Serialization.md)
