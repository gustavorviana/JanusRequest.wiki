The `JanusRequest.Extensions.DependencyInjection` package integrates JanusRequest with ASP.NET Core's dependency injection.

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
    settings.SetHandlers(new HttpErrorHandler(), new ThrottleRecoveryHandler());
});
```

This registers:
- `HttpApiClientSettings` as singleton
- `IHttpApiClientLogger` bridged to `ILogger<HttpApiClient>`
- `IHttpApiClientFactory` for creating clients
- `HttpApiClient` as typed client

## Configuring the HttpClient

`AddJanusRequestClient` returns `IHttpClientBuilder`, so you can configure the underlying `HttpClient`:

```csharp
builder.Services.AddJanusRequestClient(settings =>
{
    settings.SetHandlers(new HttpErrorHandler());
})
.ConfigureHttpClient(client =>
{
    client.BaseAddress = new Uri("https://api.example.com");
    client.Timeout = TimeSpan.FromSeconds(30);
})
.AddHttpMessageHandler<LoggingHandler>();
```

## Injecting HttpApiClient

```csharp
public class UserService
{
    private readonly HttpApiClient _client;

    public UserService(HttpApiClient client)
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
```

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

The factory interface for creating clients:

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
- Responses logged at `Debug` level
- Errors logged at `Error` level with exception details

Enable response header logging on errors:

```csharp
builder.Services.AddJanusRequestClient(settings =>
{
    settings.LogResponseHeadersOnError = true;
});
```

## Using Newtonsoft.Json with DI

```csharp
builder.Services.AddJanusRequestClient(settings =>
{
    settings.UseNewtonsoftJson();
});
```
