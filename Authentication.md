
`HttpApiClient` provides built-in methods for common authentication schemes. All methods return the client instance for fluent chaining.

## Bearer Token

```csharp
var client = new HttpApiClient("https://api.example.com");
client.SetBearerAuthentication("your-jwt-token");

// Sends: Authorization: Bearer your-jwt-token
```

## Basic Authentication

```csharp
client.SetBasicAuthentication("username", "password");

// Sends: Authorization: Basic dXNlcm5hbWU6cGFzc3dvcmQ=
```

## API Key

```csharp
// Default header name: X-API-Key
client.SetApiKeyAuthentication("your-api-key");

// Custom header name
client.SetApiKeyAuthentication("your-api-key", "X-Custom-Key");

// Sends: X-Custom-Key: your-api-key
```

## Custom Scheme

```csharp
client.SetAuthentication("HMAC", "signature-value");

// Sends: Authorization: HMAC signature-value
```

## Clearing Authentication

```csharp
client.ClearAuthentication();
```

## Per-Request Authentication via \[Header\]

For requests that need different authentication:

```csharp
[Request("/api/data")]
public class MyRequest : IRequestResponse<MyResponse>
{
    [Header("Authorization")]
    public string Auth { get; set; }
}

var request = new MyRequest
{
    Auth = "Bearer specific-token-for-this-request"
};
```

## Fluent Chaining

All authentication methods return the client, so you can chain:

```csharp
var client = new HttpApiClient("https://api.example.com")
    .SetBearerAuthentication(token);

var response = await client.GetAsync(request);
```
