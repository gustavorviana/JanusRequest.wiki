## Table of Contents

- [Installation](#installation)
- [Basic Setup](#basic-setup)
- [Configuring the HttpClient](#configuring-the-httpclient)
- [Registered Services](#registered-services)
- [Injecting the Client](#injecting-the-client)
- [Named Clients](#named-clients)
  - [Using Named Clients](#using-named-clients)
  - [Configure Callback](#configure-callback)
- [IHttpApiClientFactory](#ihttpapiclientfactory)
- [Logging](#logging)
- [Using Newtonsoft.Json with DI](#using-newtonsoftjson-with-di)
- [References](#references)

## Installation

```bash
dotnet add package JanusRequest.Extensions.DependencyInjection
```

## Basic Setup

```csharp
using JanusRequest.Extensions.DependencyInjection;

var builder = WebApplication.CreateBuilder(args);

builder.Services.AddJanusRequestClient(settings =>
{
    settings.ValidateRequest = true;
    settings.SetHandlers(new HttpErrorHandler(), new ThrottleRetryHandler());
});
```

## Configuring the HttpClient

`AddJanusRequestClient` returns `IHttpClientBuilder`, so you can configure the underlying `HttpClient`:

```csharp
builder.Services.AddJanusRequestClient(settings =>
{
    settings.SetHandlers(new ThrottleRetryHandler(), new HttpErrorHandler());
})
.ConfigureHttpClient(client =>
{
    client.BaseAddress = new Uri("https://api.example.com");
    client.Timeout = TimeSpan.FromSeconds(30);
})
.AddHttpMessageHandler<LoggingHandler>();
```

## Registered Services

`AddJanusRequestClient` registers the following services:

| Service Type | Lifetime | Description |
|---|---|---|
| `HttpApiClient` | Transient | Typed client from `IHttpClientFactory` |
| `IHttpApiClient` | Transient | Resolves to `HttpApiClient` |
| `IHttpApiDataClient` | Transient | Resolves to `HttpApiClient` |
| `HttpApiClientSettings` | Singleton | Configured via `configureSettings` callback |
| `IHttpApiClientLogger` | Singleton | `LoggingHttpApiClientLogger` (bridges to `ILogger<HttpApiClient>`) |
| `IHttpApiClientFactory` | Singleton | For creating named clients |

Both `IHttpApiClient` and `IHttpApiDataClient` resolve to the same `HttpApiClient` instance within a single scope.

## Injecting the Client

Inject whichever interface matches your needs:

```csharp
// Using IHttpApiClient -- full access to properties, auth, and both method styles
public class UserService
{
    private readonly IHttpApiClient _client;

    public UserService(IHttpApiClient client)
    {
        _client = client;
    }

    public async Task<UserResponse> GetUserAsync(int id)
    {
        var request = new GetUserRequest { Id = id };
        var response = await _client.GetAsync(request);
        return response.Data;
    }
}

// Using IHttpApiDataClient -- direct data access with auto error handling
public class ProductService
{
    private readonly IHttpApiDataClient _client;

    public ProductService(IHttpApiDataClient client)
    {
        _client = client;
    }

    public Task<Product[]> GetAllAsync()
        => _client.GetDataAsync<Product[]>("/api/products");
}
```

> **Tip:** Prefer injecting `IHttpApiClient` over `IHttpApiDataClient` -- it gives access to properties, authentication, and both method styles (`*Async` and `*DataAsync`).

## Named Clients

Register multiple clients with different configurations:

```csharp
builder.Services.AddJanusRequestClient("users-api", (provider, client) =>
{
    client.Url = "https://users.example.com";
    client.SetBearerAuthentication("users-token");
});

builder.Services.AddJanusRequestClient("orders-api", (provider, client) =>
{
    client.Url = "https://orders.example.com";
    client.SetApiKeyAuthentication("orders-key");
});
```

### Using Named Clients

Inject `IHttpApiClientFactory` and create clients by name:

```csharp
public class OrderService
{
    private readonly IHttpApiClientFactory _factory;

    public OrderService(IHttpApiClientFactory factory)
    {
        _factory = factory;
    }

    public async Task<OrderResponse> GetOrderAsync(int id)
    {
        var client = _factory.CreateClient("orders-api");
        var request = new GetOrderRequest { Id = id };
        var response = await client.GetAsync(request);
        return response.Data;
    }
}
```

### Configure Callback

The `Action<IServiceProvider, HttpApiClient>` callback has access to the service provider, enabling resolution of other services:

```csharp
builder.Services.AddJanusRequestClient("my-api", (provider, client) =>
{
    var config = provider.GetRequiredService<IConfiguration>();
    client.Url = config["MyApi:BaseUrl"];
    client.SetBearerAuthentication(config["MyApi:Token"]);
});
```

## IHttpApiClientFactory

The factory interface for creating named clients:

```csharp
public interface IHttpApiClientFactory
{
    HttpApiClient CreateClient();
    HttpApiClient CreateClient(string name);
}
```

## Logging

The DI integration automatically bridges `IHttpApiClientLogger` to `ILogger<HttpApiClient>`:

- Requests logged at `Debug` level
- Responses logged at `Debug` level (with elapsed time in milliseconds)
- Errors logged at `Error` level with exception details

Enable response header logging on errors:

```csharp
builder.Services.AddJanusRequestClient(settings =>
{
    settings.LogResponseHeadersOnError = true;
});
```

If you register your own `IHttpApiClientLogger` implementation **before** calling `AddJanusRequestClient`, it will be preserved because the registration uses `TryAddSingleton`.

## Using Newtonsoft.Json with DI

```csharp
using JanusRequest.Json.Newtonsoft;

builder.Services.AddJanusRequestClient(settings =>
{
    settings.UseNewtonsoftJson();
});
```

## References

- [Getting Started](./Getting-Started.md)
- [Logging](./Logging.md)
- [Configuration Settings](./Configuration-Settings.md)
- [HttpApiClient & IHttpApiClient Reference](./HttpApiClient-&-IHttpApiClient-Reference.md)
