# HttpApiClientSettings Configuration Guide

The `HttpApiClientSettings` class provides comprehensive configuration options for customizing the behavior of your HTTP API client. This guide covers all available settings and their usage.

## Basic Configuration

```csharp
var settings = new HttpApiClientSettings()
    .SetHandlers(new ThrottleRecoveryHandler(), new HttpErrorHandler())
    .SetContentBuilder(new JsonContentTranslator(), new XmlContentTranslator());

settings.DefaultContentType = HttpContentType.Json;
settings.DateTimeFormat = "yyyy-MM-dd HH:mm:ss";

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

## Content Type Configuration

### Default Content Translators

The library includes built-in support for multiple content types:

```csharp
var settings = new HttpApiClientSettings()
    .SetContentBuilder(
        new JsonContentTranslator(),           // application/json
        new XmlContentTranslator(),            // application/xml
        new FormDataContentTranslator(),       // multipart/form-data
        new FormUrlEncodedContentTranslator()  // application/x-www-form-urlencoded
    );
```

### Setting Default Content Type

```csharp
// Set JSON as default (recommended)
settings.DefaultContentType = HttpContentType.Json;

// Or use XML as default
settings.DefaultContentType = HttpContentType.Xml;

// Or form data
settings.DefaultContentType = HttpContentType.FormData;
```

### Custom Content Translators

You can create custom content translators by inheriting from `ContentTypeTranslator`:

```csharp
public class CustomContentTranslator : ContentTypeTranslator
{
    public override HttpContentType ContentType => HttpContentType.Json; // or custom type
    
    public override HttpContent Parse(object content)
    {
        // Custom serialization logic
        var customJson = CustomSerializer.Serialize(content);
        return new StringContent(customJson, Encoding.UTF8, "application/json");
    }
    
    public override string Serialize(object content)
    {
        return CustomSerializer.Serialize(content);
    }
    
    public override TResponse Deserialize<TResponse>(string response)
    {
        return CustomSerializer.Deserialize<TResponse>(response);
    }
}

// Register custom translator
settings.SetContentBuilder(new CustomContentTranslator());
```

## HTTP Response Handlers

### Built-in Handlers

#### Error Handler
Handles HTTP error responses and maps them to exceptions:

```csharp
settings.SetHandlers(new HttpErrorHandler());

// Handles:
// - 401 Unauthorized -> UnauthorizedAccessException
// - 429 Too Many Requests -> ThrottlingException
// - Other errors -> RequestException
```

#### Throttling Recovery Handler
Automatically retries requests when rate limited:

```csharp
settings.SetHandlers(new ThrottleRecoveryHandler());

// Automatically:
// - Waits for the time specified in Retry-After header
// - Retries the original request
// - Handles 429 status codes
```

#### Combined Handlers
Use multiple handlers for comprehensive error handling:

```csharp
settings.SetHandlers(
    new ThrottleRecoveryHandler(),  // Try to recover first
    new HttpErrorHandler()          // Then handle remaining errors
);
```

### Custom Handlers

#### Custom Error Handler
```csharp
public class CustomErrorHandler : IHttpHandlerBase
{
    public bool CanHandle(HttpResponseMessage response)
    {
        return response.StatusCode == HttpStatusCode.BadRequest;
    }
    
    public async Task<Exception> MapExceptionAsync(HttpResponseMessage response)
    {
        var content = await response.Content.ReadAsStringAsync();
        return new CustomBadRequestException(content);
    }
}
```

#### Custom Recovery Handler
```csharp
public class AuthTokenRecoveryHandler : IHttpRecoveryHandler
{
    public bool CanHandle(HttpResponseMessage response)
    {
        return response.StatusCode == HttpStatusCode.Unauthorized;
    }
    
    public async Task<HttpResponseMessage> RecoverAsync(HttpRecoveryContext context)
    {
        // Refresh authentication token
        var newToken = await RefreshTokenAsync();
        
        // Update request with new token
        context.Request.Headers.Authorization = 
            new AuthenticationHeaderValue("Bearer", newToken);
        
        // Retry request
        return await context.ResendAsync();
    }
}
```

## Format Configuration

### Date and Time Formatting

```csharp
// Configure DateTime serialization format
settings.DateTimeFormat = "yyyy-MM-dd HH:mm:ss";     // Default
settings.DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ";    // ISO 8601
settings.DateTimeFormat = "MM/dd/yyyy HH:mm:ss";     // US format

// Configure TimeSpan serialization format
settings.TimeFormat = "HH:mm:ss";                    // Default
settings.TimeFormat = @"hh\:mm\:ss";                 // Custom format
```

### Culture and Formatting

```csharp
using System.Globalization;

// Use specific culture for number formatting
settings.FormatProvider = CultureInfo.InvariantCulture;  // Default
settings.FormatProvider = CultureInfo.GetCultureInfo("en-US");
settings.FormatProvider = CultureInfo.GetCultureInfo("pt-BR");

// Custom format provider
settings.FormatProvider = new CustomFormatProvider();
```

## Global vs Instance Settings

### Global Default Settings

```csharp
// Set global default settings for all new clients
HttpApiClientSettings.Default = new HttpApiClientSettings()
    .SetHandlers(new ThrottleRecoveryHandler())
    .SetContentBuilder(new JsonContentTranslator());

HttpApiClientSettings.Default.DefaultContentType = HttpContentType.Json;

// All new clients will use these settings by default
var client1 = new HttpApiClient("https://api1.example.com");
var client2 = new HttpApiClient("https://api2.example.com");
```

### Instance-Specific Settings

```csharp
// Create custom settings for specific client
var customSettings = new HttpApiClientSettings()
    .SetHandlers(new CustomErrorHandler())
    .SetContentBuilder(new XmlContentTranslator());

var xmlClient = new HttpApiClient("https://xml-api.example.com")
{
    Settings = customSettings
};
```

## Advanced Configuration Examples

### Multi-Format API Client

```csharp
var settings = new HttpApiClientSettings()
    .SetContentBuilder(
        new CustomProtobufTranslator()  // Custom translator
    )
    .SetHandlers(
        new ThrottleRecoveryHandler(),  // Rate limiting
    );

settings.DefaultContentType = HttpContentType.Json;
settings.DateTimeFormat = "yyyy-MM-ddTHH:mm:ss.fffZ";
settings.FormatProvider = CultureInfo.InvariantCulture;
```

### Environment-Specific Configuration

```csharp
public static class ApiClientFactory
{
    public static HttpApiClient CreateClient(string environment)
    {
        var settings = new HttpApiClientSettings();
        
        switch (environment.ToLower())
        {
            case "development":
                settings.SetHandlers(new VerboseErrorHandler());
                break;
                
            case "production":
                settings.SetHandlers(
                    new ThrottleRecoveryHandler(),
                    new CircuitBreakerHandler(),
                    new HttpErrorHandler()
                );
                break;
                
            case "testing":
                settings.SetHandlers(new MockResponseHandler());
                break;
        }
        
        return new HttpApiClient(GetApiUrl(environment))
        {
            Settings = settings
        };
    }
}
```

## Configuration Best Practices

### 1. Use Appropriate Handlers for Your Use Case

```csharp
// For public APIs with rate limiting
settings.SetHandlers(
    new ThrottleRecoveryHandler(),
    new HttpErrorHandler()
);

// For APIs with token expiration
settings.SetHandlers(
    new TokenRefreshHandler(),
    new ThrottleRecoveryHandler(),
    new HttpErrorHandler()
);

// For internal APIs with circuit breaker pattern
settings.SetHandlers(
    new CircuitBreakerHandler(),
    new HttpErrorHandler()
);
```

### 2. Configure Content Types Based on API Requirements

```csharp
// JSON-only API
settings.SetContentBuilder(new JsonContentTranslator());
settings.DefaultContentType = HttpContentType.Json;

// Mixed content API
settings.SetContentBuilder(
    new JsonContentTranslator(),
    new XmlContentTranslator(),
    new FormDataContentTranslator()
);
```

### 3. Set Appropriate DateTime Formats

```csharp
// For APIs expecting ISO 8601
settings.DateTimeFormat = "yyyy-MM-ddTHH:mm:ss.fffZ";

// For APIs with custom date format
settings.DateTimeFormat = "MM/dd/yyyy HH:mm:ss";

// For APIs expecting Unix timestamps
settings.DateTimeFormat = "custom"; // Handle in custom translator
```

### 4. Use Global Settings for Common Configuration

```csharp
// Set once at application startup
HttpApiClientSettings.Default = new HttpApiClientSettings()
    .SetHandlers(new ThrottleRecoveryHandler(), new HttpErrorHandler())
    .SetContentBuilder(new JsonContentTranslator());

// All clients inherit these settings
var userClient = new HttpApiClient("https://api.example.com/users");
var orderClient = new HttpApiClient("https://api.example.com/orders");
```

## Troubleshooting

### Common Configuration Issues

1. **Handler Order Matters**: Recovery handlers should come before error handlers
2. **Content Type Conflicts**: Ensure the correct translator is registered for your content type
3. **Global Settings**: Changes to `HttpApiClientSettings.Default` only affect new client instances
4. **DateTime Formatting**: Use culture-invariant formats for API compatibility

### Debugging Configuration

```csharp
// Enable detailed logging
var settings = new HttpApiClientSettings()
    .SetHandlers(new LoggingHandler(), new HttpErrorHandler());

public class LoggingHandler : IHttpHandlerBase
{
    public bool CanHandle(HttpResponseMessage response) => true;
    
    public void LogRequest(HttpRequestMessage request)
    {
        Console.WriteLine($"Request: {request.Method} {request.RequestUri}");
        // Log headers, content, etc.
    }
}
```