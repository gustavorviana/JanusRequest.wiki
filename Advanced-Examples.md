## Table of Contents

- [Custom Response Deserializers](#custom-response-deserializers)
  - [Register via Attribute](#register-via-attribute)
  - [Register via Settings](#register-via-settings)
- [Custom Logging](#custom-logging)
- [HttpApiClientSettings](#httpapiclientsettings)
  - [Setting Handlers](#setting-handlers)
  - [Setting Content Translators](#setting-content-translators)
  - [Manual Deserialization](#manual-deserialization)
  - [Manual Serialization](#manual-serialization)
- [UrlQueryBuilder](#urlquerybuilder)
- [HttpRequestInfoBuilder](#httprequestinfobuilder)
- [Raw HTTP Access](#raw-http-access)
- [Client Lifecycle](#client-lifecycle)
- [Default Settings](#default-settings)
- [Cookies](#cookies)

## Custom Response Deserializers

For responses requiring special deserialization logic, implement `IResponseDeserializer<TResponse>`:

```csharp
public class CsvDeserializer : IResponseDeserializer<CsvData>
{
    public async Task<CsvData> DeserializeAsync(
        HttpResponseMessage response,
        HttpApiClientSettings settings)
    {
        var content = await response.Content.ReadAsStringAsync();
        var lines = content.Split('\n');
        return new CsvData { Lines = lines };
    }
}
```

### Register via Attribute

```csharp
[ResponseDeserializer(typeof(CsvDeserializer))]
public class CsvData
{
    public string[] Lines { get; set; }
}

[Request("/api/export")]
public class ExportRequest : IRequestResponse<CsvData> { }
```

### Register via Settings

```csharp
settings.AddDeserializer<CsvData, CsvDeserializer>();
```

## Custom Logging

Implement `IHttpApiClientLogger` for custom logging:

```csharp
public class ConsoleLogger : IHttpApiClientLogger
{
    public void LogRequest(HttpRequestMessage request)
    {
        Console.WriteLine($">> {request.Method} {request.RequestUri}");
    }

    public void LogResponse(HttpRequestMessage request, HttpResponseMessage response, TimeSpan elapsed)
    {
        Console.WriteLine($"<< {(int)response.StatusCode} {response.ReasonPhrase} ({elapsed.TotalMilliseconds:F0}ms)");
    }

    public void LogError(Exception ex, HttpRequestMessage request, HttpResponseMessage response)
    {
        Console.WriteLine($"!! Error: {ex.Message}");
    }
}

var client = new HttpApiClient("https://api.example.com")
{
    Logger = new ConsoleLogger()
};
```

Multiple loggers can be registered via settings:

```csharp
var settings = new HttpApiClientSettings();
settings
    .AddLogger(new ConsoleLogger())
    .AddLogger(new MetricsLogger());
```

## HttpApiClientSettings

Full configuration reference:

```csharp
var settings = new HttpApiClientSettings
{
    // Content type for serialization (default: "application/json")
    DefaultMediaType = HttpContentType.Json,

    // DateTime formatting (default: "yyyy-MM-dd HH:mm:ss")
    DateTimeFormat = "yyyy-MM-ddTHH:mm:ssZ",

    // TimeSpan formatting (default: "HH:mm:ss")
    TimeFormat = "HH:mm:ss",

    // Culture for value-to-string conversion (default: InvariantCulture)
    FormatProvider = CultureInfo.InvariantCulture,

    // Enable DataAnnotations validation (default: true)
    ValidateRequest = true,

    // Log response headers on error (default: false)
    LogResponseHeadersOnError = false,

    // Global authenticator (default: null)
    Authenticator = new AuthorizationHeaderAuthenticator("Bearer", "my-token")
};
```

### Setting Handlers

```csharp
settings.SetHandlers(
    new ThrottleRetryHandler(),
    new HttpErrorHandler()
);
```

### Setting Content Translators

```csharp
settings.SetContentBuilder(
    new JsonContentTranslator(),
    new XmlContentTranslator(),
    new FormDataContentTranslator(),
    new FormUrlEncodedContentTranslator()
);
```

### Manual Deserialization

```csharp
string json = "{\"Id\":1,\"Name\":\"Test\"}";
var result = settings.Deserialize<MyResponse>(json);
```

### Manual Serialization

```csharp
bool success = settings.TryParseContent("application/json", myObject, out HttpContent content);
```

## UrlQueryBuilder

Build query strings manually:

```csharp
var query = new UrlQueryBuilder();
query.Set("page", 1);
query.Set("size", 20);
query.Set("filter", "active");

string url = query.BuildUrl("https://api.example.com", "/users");
// https://api.example.com/users?page=1&size=20&filter=active

// From object
query.Add(new { name = "John", age = 30 });

// Merge builders
var merged = query1.Merge(query2);
```

## HttpRequestInfoBuilder

Build request info fluently:

```csharp
var info = new HttpRequestInfoBuilder()
    .SetMethod("POST")
    .SetPath("/api/users/{id}")
    .AddHeader(new NameValueCollection { ["X-Custom"] = "value" })
    .AddCookie(new Cookie("session", "abc123"))
    .AddQuery(new UrlQueryBuilder().Set("expand", "profile"))
    .ApplyRequestObject(new { id = 42 })
    .Build();
```

## Raw HTTP Access

For cases where you need the raw `HttpResponseMessage`:

```csharp
// Returns HttpResponseMessage directly
var httpResponse = await client.SendHttpRequestAsync(requestBody);
var content = await httpResponse.Content.ReadAsStringAsync();
var headers = httpResponse.Headers;
```

Or for untyped responses:

```csharp
// Returns RestApiResponse (without Data)
var response = await client.SendRequestAsync(requestBody);
Console.WriteLine(response.Status);
```

## Client Lifecycle

### With DI

When using DI, the client lifecycle is managed by `IHttpClientFactory`. Don't dispose manually.

### Without DI

```csharp
// Option 1: Client manages its own HttpClient (disposed together)
using var client = new HttpApiClient("https://api.example.com");

// Option 2: Shared HttpClient (not disposed by client)
var httpClient = new HttpClient { BaseAddress = new Uri("https://api.example.com") };
var client1 = new HttpApiClient(httpClient, disposeHttpClient: false);
var client2 = new HttpApiClient(httpClient, disposeHttpClient: false);

// Option 3: Client owns the HttpClient
var client = new HttpApiClient(new HttpClient(), disposeHttpClient: true);
```

## Default Settings

Modify the global default settings (affects all clients that don't override):

```csharp
HttpApiClientSettings.Default = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-dd",
    ValidateRequest = false
};
```

## Cookies

Add cookies to specific requests:

```csharp
var info = new HttpRequestInfo
{
    Cookies = new CookieCollection
    {
        new Cookie("session", "abc123"),
        new Cookie("preferences", "dark-mode")
    }
};

var response = await client.GetAsync(request, info);
// Sends: Cookie: session=abc123; preferences=dark-mode
```

## References

- [Configuration Settings](./Configuration-Settings.md)
- [Logging](./Logging.md)
- [UrlQueryBuilder Reference](./UrlQueryBuilder-Reference.md)
- [HttpRequestInfoBuilder Reference](./HttpRequestInfoBuilder-Reference.md)
