## Table of Contents

- [Overview](#overview)
- [Bearer Token](#bearer-token)
- [Basic Auth](#basic-auth)
- [API Key](#api-key)
- [Custom Scheme](#custom-scheme)
- [Clear Authentication](#clear-authentication)
- [Fluent Chaining](#fluent-chaining)
- [IHttpAuthenticator Interface](#ihttpauthenticator-interface)
  - [AuthorizationHeaderAuthenticator (Built-in)](#authorizationheaderauthenticator-built-in)
  - [Global Authenticator (Settings)](#global-authenticator-settings)
  - [Per-Request Authenticator](#per-request-authenticator)
  - [Automatic Retry on 401 and 403](#automatic-retry-on-401-and-403)
  - [JWT Refresh Token Pattern](#jwt-refresh-token-pattern)
- [Method Reference](#method-reference)

## Overview

JanusRequest provides two levels of authentication:

1. **Fluent header methods** -- `SetBearerAuthentication`, `SetBasicAuthentication`, etc. These set `DefaultRequestHeaders` on the underlying `HttpClient`. Simple and stateless.
2. **`IHttpAuthenticator` interface** -- a pluggable authenticator that runs before each request and can automatically retry on 401/403 responses (e.g., refresh an expired token). Supports global and per-request scope.

The fluent methods are available on both interfaces with covariant return types:

| Interface | Method return type |
|---|---|
| `IHttpApiClient` | `IHttpApiClient` |
| `IHttpApiDataClient` | `IHttpApiDataClient` |

This allows chaining without losing the concrete interface type.

## Bearer Token

Sets the `Authorization: Bearer <token>` header.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetBearerAuthentication("my-secret-token");

var response = await client.GetAsync<MyDto>("/api/resource");
// Header sent: Authorization: Bearer my-secret-token
```

## Basic Auth

Sets the `Authorization: Basic <base64(username:password)>` header. Base64 encoding is done automatically.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetBasicAuthentication("admin", "password123");

var response = await client.GetAsync<MyDto>("/api/resource");
// Header sent: Authorization: Basic YWRtaW46cGFzc3dvcmQxMjM=
```

> **Warning:** Credentials are Base64-encoded, not encrypted. Always use HTTPS.

## API Key

Sends the API key in a custom header. The default header name is `X-API-Key`.

### Default header

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetApiKeyAuthentication("key-abc-123");

var response = await client.GetAsync<MyDto>("/api/resource");
// Header sent: X-API-Key: key-abc-123
```

### Custom header

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetApiKeyAuthentication("key-custom-456", "Authorization-Key");

var response = await client.GetAsync<MyDto>("/api/resource");
// Header sent: Authorization-Key: key-custom-456
```

> **Tip:** Unlike other methods, `SetApiKeyAuthentication` does not use the `Authorization` header. It adds a custom header directly to `DefaultRequestHeaders`. If the header already exists, it is removed before adding the new value.

## Custom Scheme

For authentication schemes that do not fit the methods above, use `SetAuthentication` directly with a scheme and value.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetAuthentication("HMAC", "signature-hash-value");

var response = await client.GetAsync<MyDto>("/api/resource");
// Header sent: Authorization: HMAC signature-hash-value
```

Internally, this sets `DefaultRequestHeaders.Authorization` as an `AuthenticationHeaderValue(scheme, value)`.

## Clear Authentication

Removes any previously configured `Authorization` header. Useful when the same client alternates between authenticated and unauthenticated calls.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.SetBearerAuthentication("some-token");

// Authenticated request
var authed = await client.GetAsync<MyDto>("/api/protected");

// Remove authentication
client.ClearAuthentication();

// Unauthenticated request
var unauthed = await client.GetAsync<MyDto>("/api/public");
```

> **Warning:** `ClearAuthentication` only removes the `Authorization` header. Headers added by `SetApiKeyAuthentication` (e.g., `X-API-Key`) are not removed by this method. To remove an API Key header, use `client.DefaultHeaders.Remove("X-API-Key")`.

## Fluent Chaining

All authentication methods return the instance itself, enabling fluent chaining.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

var response = await client
    .SetBearerAuthentication("my-token")
    .GetAsync<MyDto>("/api/resource");
```

### Covariant return by interface

Each interface redefines the methods with `new` to return its own type, so chaining preserves the interface type:

```csharp
using JanusRequest;

// Via IHttpApiClient -- methods return IHttpApiClient
IHttpApiClient client = new HttpApiClient("https://api.example.com");
IHttpApiClient same = client.SetBearerAuthentication("token");

// Via IHttpApiDataClient -- methods return IHttpApiDataClient
IHttpApiDataClient dataClient = new HttpApiClient("https://api.example.com");
IHttpApiDataClient sameData = dataClient.SetBearerAuthentication("token");
```

## IHttpAuthenticator Interface

For scenarios that require dynamic credentials, token refresh, or OAuth flows, implement `IHttpAuthenticator`. This interface is called by the client pipeline before sending each request and when a 401 or 403 response is received.

```csharp
namespace JanusRequest
{
    public interface IHttpAuthenticator
    {
        Task AuthenticateAsync(HttpRequestMessage request, HttpClient httpClient);

        Task<bool> HandleUnauthorizedAsync(
            HttpRequestMessage request,
            HttpResponseMessage response,
            HttpClient httpClient);
    }
}
```

| Method | When called | Expected behavior |
|---|---|---|
| `AuthenticateAsync` | Before each request is sent | Apply credentials to the request (e.g., set the `Authorization` header) |
| `HandleUnauthorizedAsync` | When a 401 or 403 response is received | Attempt re-authentication (e.g., refresh token). Return `true` to retry the request once, or `false` to return the error response as-is |

The `httpClient` parameter is the underlying `HttpClient` instance, available for making token-refresh calls from within the authenticator.

### AuthorizationHeaderAuthenticator (Built-in)

`AuthorizationHeaderAuthenticator` is a simple, built-in implementation that sets the `Authorization` header on every request. It has no re-authentication logic -- `HandleUnauthorizedAsync` always returns `false`.

```csharp
using JanusRequest;

var authenticator = new AuthorizationHeaderAuthenticator("Bearer", "my-token");
```

| Property | Type | Description |
|---|---|---|
| `Scheme` | `string` | Authentication scheme (e.g., `"Bearer"`, `"Basic"`) |
| `Value` | `string` | Authentication value (e.g., the token or encoded credentials) |

If either `Scheme` or `Value` is null or empty, the `Authorization` header is not set.

Use this class when you have a static token and do not need automatic retry or refresh. For API key authentication via custom headers, use `ApiKeyAuthenticator` instead.

### Global Authenticator (Settings)

Set `HttpApiClientSettings.Authenticator` to apply an authenticator to every request made by clients using those settings.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "global-token")
};

var response = await client.GetAsync<MyDto>("/api/protected");
// Authorization: Bearer global-token
```

When `Settings.Authenticator` is null (the default), no authenticator-based authentication is applied. The fluent methods (`SetBearerAuthentication`, etc.) still work independently -- they operate on `DefaultRequestHeaders` and are not affected by the authenticator.

### Per-Request Authenticator

Set `HttpRequestInfo.Authenticator` to override the global authenticator for a specific request.

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "global-token")
};

var info = new HttpRequestInfo
{
    Path = "/api/protected",
    Method = "GET",
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "per-request-token")
};

var response = await client.SendAsync<MyDto>(info);
// Authorization: Bearer per-request-token (global-token is NOT used)
```

The resolution order is:

1. `HttpRequestInfo.Authenticator` (per-request) -- if not null, used exclusively
2. `HttpApiClientSettings.Authenticator` (global) -- fallback when per-request is null

### Automatic Retry on 401 and 403

When an authenticator is configured (either global or per-request), the client automatically handles 401 Unauthorized and 403 Forbidden responses:

1. The request is sent with credentials applied by `AuthenticateAsync`
2. If the response status is 401 or 403, the client calls `HandleUnauthorizedAsync` on the authenticator
3. If `HandleUnauthorizedAsync` returns `true`, the client clones the request, applies the updated credentials, and retries **exactly once**
4. If `HandleUnauthorizedAsync` returns `false`, the original error response is returned as-is

> **Warning:** The retry happens at most once per request. If the retried request also returns 401/403, that response is returned without further retries.

When no authenticator is configured, 401 and 403 responses are returned normally with no retry attempt.

### JWT Refresh Token Pattern

A common use case is refreshing an expired JWT token. Implement `IHttpAuthenticator` with token refresh logic in `HandleUnauthorizedAsync`:

```csharp
using System.Net.Http;
using System.Net.Http.Headers;
using System.Text.Json;
using System.Threading.Tasks;
using JanusRequest;

public class JwtRefreshAuthenticator : IHttpAuthenticator
{
    private readonly string _refreshEndpoint;
    private string _accessToken;
    private string _refreshToken;

    public JwtRefreshAuthenticator(string accessToken, string refreshToken, string refreshEndpoint)
    {
        _accessToken = accessToken;
        _refreshToken = refreshToken;
        _refreshEndpoint = refreshEndpoint;
    }

    public Task AuthenticateAsync(HttpRequestMessage request, HttpClient httpClient)
    {
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", _accessToken);
        return Task.CompletedTask;
    }

    public async Task<bool> HandleUnauthorizedAsync(
        HttpRequestMessage request,
        HttpResponseMessage response,
        HttpClient httpClient)
    {
        // Call the refresh endpoint using the provided HttpClient
        var refreshRequest = new HttpRequestMessage(HttpMethod.Post, _refreshEndpoint);
        refreshRequest.Content = new StringContent(
            JsonSerializer.Serialize(new { refreshToken = _refreshToken }),
            System.Text.Encoding.UTF8,
            "application/json");

        var refreshResponse = await httpClient.SendAsync(refreshRequest);
        if (!refreshResponse.IsSuccessStatusCode)
            return false; // Refresh failed -- do not retry

        var json = await refreshResponse.Content.ReadAsStringAsync();
        var tokens = JsonSerializer.Deserialize<TokenResponse>(json);

        _accessToken = tokens.AccessToken;
        _refreshToken = tokens.RefreshToken;

        // Apply the new token to the retry request
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", _accessToken);
        return true; // Retry the original request with new credentials
    }

    private class TokenResponse
    {
        public string AccessToken { get; set; }
        public string RefreshToken { get; set; }
    }
}
```

Usage:

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new JwtRefreshAuthenticator(
        accessToken: "eyJhbGciOiJIUzI1NiIs...",
        refreshToken: "rt_abc123...",
        refreshEndpoint: "https://auth.example.com/token/refresh")
};

// If the token is expired and the server returns 401 or 403,
// the authenticator automatically refreshes and retries once.
var response = await client.GetAsync<UserProfile>("/api/me");
```

## Method Reference

| Method / Property | Header / Behavior | Description |
|---|---|---|
| `SetBearerAuthentication(token)` | `Authorization: Bearer <token>` | Sets via `AuthenticationHeaderValue` |
| `SetBasicAuthentication(username, password)` | `Authorization: Basic <base64>` | Encodes `username:password` in Base64 UTF-8 |
| `SetApiKeyAuthentication(apiKey, headerName?)` | `<headerName>: <apiKey>` | Default header: `X-API-Key`. Added as custom header, does not use `Authorization` |
| `SetAuthentication(scheme, value)` | `Authorization: <scheme> <value>` | Sets via `AuthenticationHeaderValue` |
| `ClearAuthentication()` | Removes `Authorization` | Sets `Authorization` to null |
| `Settings.Authenticator` | Per-client `IHttpAuthenticator` | Applied to all requests. Enables 401/403 retry |
| `HttpRequestInfo.Authenticator` | Per-request `IHttpAuthenticator` | Overrides `Settings.Authenticator` for one request |
| `AuthorizationHeaderAuthenticator(scheme, value)` | Static `Authorization` header | Built-in implementation, no retry logic |
