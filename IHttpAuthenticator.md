## Summary

- [Overview](#overview)
- [Interface Contract](#interface-contract)
- [Built-in: AuthorizationHeaderAuthenticator](#built-in-authorizationheaderauthenticator)
- [Global vs Per-Request Authenticator](#global-vs-per-request-authenticator)
- [Pipeline Behavior](#pipeline-behavior)
- [Custom Implementation Example](#custom-implementation-example)
- [Difference from SetBearerAuthentication](#difference-from-setbearerauthentication)

## Overview

`IHttpAuthenticator` defines a contract for applying authentication to HTTP requests and handling unauthorized responses automatically. It is designed for scenarios where authentication requires dynamic behavior -- token refresh, OAuth flows, certificate rotation, or any logic that goes beyond setting a static header.

The interface plugs into the `HttpApiClient` request pipeline: it runs before every request and reacts to `401 Unauthorized` and `403 Forbidden` responses with an optional retry.

## Interface Contract

```csharp
namespace JanusRequest;

public interface IHttpAuthenticator
{
    Task AuthenticateAsync(HttpRequestMessage request, HttpClient httpClient);

    Task<bool> HandleUnauthorizedAsync(
        HttpRequestMessage request,
        HttpResponseMessage response,
        HttpClient httpClient);
}
```

### AuthenticateAsync

Called **before** every request is sent. Apply credentials to the outgoing `HttpRequestMessage` here (e.g., set the `Authorization` header).

| Parameter | Description |
|---|---|
| `request` | The outgoing HTTP request message. Modify its headers to attach credentials. |
| `httpClient` | The underlying `HttpClient`. Available if you need to make a separate call (e.g., fetch a token from an identity provider). |

### HandleUnauthorizedAsync

Called when the server responds with **401 Unauthorized** or **403 Forbidden**. Use this to refresh credentials and signal whether the request should be retried.

| Parameter | Description |
|---|---|
| `request` | A **cloned** request message that will be sent if you return `true`. Update its credentials before returning. |
| `response` | The `401`/`403` response from the server. Inspect it if your refresh logic depends on response headers or body. |
| `httpClient` | The underlying `HttpClient`. Use it to call a token endpoint or any other service needed for re-authentication. |

**Return value:**

- `true` -- re-authentication succeeded; the pipeline retries the request **once** with the cloned message.
- `false` -- re-authentication failed or is not applicable; the original `401`/`403` response is returned as-is.

## Built-in: AuthorizationHeaderAuthenticator

JanusRequest ships with `AuthorizationHeaderAuthenticator`, a minimal implementation that sets the `Authorization` header with a scheme and value. It contains **no business logic** -- `HandleUnauthorizedAsync` always returns `false`.

```csharp
using JanusRequest;

var authenticator = new AuthorizationHeaderAuthenticator("Bearer", "my-token");

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = authenticator
};

// Every request will include: Authorization: Bearer my-token
var response = await client.GetAsync<MyResponse>("/resource");
```

Use `AuthorizationHeaderAuthenticator` when your token is static for the lifetime of the client and you do not need refresh logic. For API key authentication via custom headers, use `ApiKeyAuthenticator` instead. For anything more complex, implement `IHttpAuthenticator` directly.

## Global vs Per-Request Authenticator

Authentication can be configured at two levels:

| Level | Property | Scope |
|---|---|---|
| Global | `HttpApiClientSettings.Authenticator` | Applied to every request made by clients using those settings. |
| Per-Request | `HttpRequestInfo.Authenticator` | Overrides the global authenticator for a single request. |

When both are set, the **per-request authenticator takes precedence**. When neither is set, no authenticator-based authentication is applied.

### Global authenticator

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "global-token")
};

// All requests use "global-token"
var response = await client.GetAsync<MyResponse>("/resource");
```

### Per-request override

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "global-token")
};

var info = new HttpRequestInfo
{
    Path = "/admin/resource",
    Method = "GET",
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "admin-token")
};

// This specific request uses "admin-token", not "global-token"
var response = await client.SendAsync<MyResponse>(info);
```

## Pipeline Behavior

The authenticator integrates into `SendHttpRequestAsync` with the following flow:

1. The pipeline resolves the effective authenticator: `HttpRequestInfo.Authenticator ?? Settings.Authenticator`.
2. If an authenticator exists, `AuthenticateAsync` is called on the request message **before** it is sent.
3. The request is sent to the server.
4. If the response status is **401 Unauthorized** or **403 Forbidden** and an authenticator is present:
   - A **new** `HttpRequestMessage` is created (cloned from the original request info and body).
   - `HandleUnauthorizedAsync` is called with the cloned request and the error response.
   - If it returns `true`, the original response is disposed and the cloned request is sent as a **single retry**.
   - If it returns `false`, the original `401`/`403` response is returned to the caller.
5. If the response is any other status code, it is returned directly -- the authenticator is not involved.

> **Important:** The retry happens **at most once**. If the retried request also returns `401`/`403`, it is returned as-is without calling `HandleUnauthorizedAsync` again.

> **Important:** The retried request uses a freshly created `HttpRequestMessage`, not the original. This avoids the `InvalidOperationException` that occurs when sending an already-sent `HttpRequestMessage`.

## Custom Implementation Example

The following example demonstrates a JWT authenticator that refreshes an expired token on `401`/`403`. This pattern applies to any OAuth2 flow where an access token has a limited lifetime.

```csharp
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
using JanusRequest;

public class JwtRefreshAuthenticator : IHttpAuthenticator
{
    private readonly string _refreshToken;
    private string _accessToken;

    public JwtRefreshAuthenticator(string initialAccessToken, string refreshToken)
    {
        _accessToken = initialAccessToken;
        _refreshToken = refreshToken;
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
        // Call your identity provider to exchange the refresh token for a new access token.
        var tokenResponse = await httpClient.PostAsync(
            "https://auth.example.com/token",
            new FormUrlEncodedContent(new[]
            {
                new KeyValuePair<string, string>("grant_type", "refresh_token"),
                new KeyValuePair<string, string>("refresh_token", _refreshToken)
            }));

        if (!tokenResponse.IsSuccessStatusCode)
            return false; // Refresh failed -- return the original 401/403 response

        var newToken = await tokenResponse.Content.ReadAsStringAsync();
        _accessToken = newToken;

        // Apply the new token to the cloned request that will be retried
        request.Headers.Authorization = new AuthenticationHeaderValue("Bearer", _accessToken);
        return true; // Signal the pipeline to retry with the updated request
    }
}
```

### Usage

```csharp
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");
client.Settings = new HttpApiClientSettings
{
    Authenticator = new JwtRefreshAuthenticator(
        initialAccessToken: "eyJhbGciOi...",
        refreshToken: "dGhpcyBpcyBh...")
};

// If the access token is expired, the authenticator refreshes it automatically
// and retries the request once with the new token.
var response = await client.GetAsync<MyResponse>("/protected/resource");
```

## Difference from SetBearerAuthentication

`HttpApiClient` provides convenience methods that set authentication headers directly on the underlying `HttpClient`:

```csharp
client.SetBearerAuthentication("my-token");
client.SetBasicAuthentication("user", "pass");
client.SetApiKeyAuthentication("key-value", "X-API-Key");
client.SetAuthentication("Custom", "value");
```

These methods are simple one-time header assignments. They have **no awareness of the request pipeline** -- if the server responds with `401` or `403`, nothing happens automatically.

| Feature | Convenience Methods | IHttpAuthenticator |
|---|---|---|
| Sets auth header | Yes (on `HttpClient.DefaultRequestHeaders`) | Yes (on each `HttpRequestMessage`) |
| Automatic retry on 401/403 | No | Yes, via `HandleUnauthorizedAsync` |
| Token refresh logic | No | Yes, implement in `HandleUnauthorizedAsync` |
| Per-request override | No | Yes, via `HttpRequestInfo.Authenticator` |
| Requires custom class | No | Yes (or use built-in `HttpAuthenticator`) |

**When to use which:**

- Use `SetBearerAuthentication` / `SetBasicAuthentication` for static credentials that do not expire during the client's lifetime.
- Use `IHttpAuthenticator` when you need automatic token refresh, per-request credential selection, or any authentication logic that reacts to `401`/`403` responses.
- Use `ApiKeyAuthenticator` when you need to send an API key via a custom header (default `X-API-Key`) with authenticator pipeline support.
