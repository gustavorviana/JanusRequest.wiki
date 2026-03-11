
JanusRequest supports multiple content types for request serialization and response deserialization.

## Default: JSON (System.Text.Json)

JSON is the default content type. On .NET 5+ and .NET Standard 2.0+, it uses `System.Text.Json`. On .NET Framework 4.5/4.6.2, it uses `Newtonsoft.Json`.

```csharp
[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
    public string Email { get; set; }
}

// Serialized as: {"Name":"John","Email":"john@example.com"}
```

### Property Exclusion

Properties marked with the following attributes are automatically excluded from JSON serialization:

- `[QueryArg]`
- `[PathOnly]`
- `[Header]`
- `[HeaderCollection]`

This exclusion works in both System.Text.Json and Newtonsoft.Json.

## XML

```csharp
[Request("/api/data", Method = "POST")]
[ContentType(HttpContentType.Xml)]
public class XmlRequest : IRequestResponse<XmlResponse>
{
    public string Value { get; set; }
}
```

Uses `System.Xml.Serialization.XmlSerializer`.

## Multipart Form Data

For file uploads and mixed content:

```csharp
[Request("/api/upload", Method = "POST")]
[ContentType(HttpContentType.FormData)]
public class UploadRequest : IRequestResponse<UploadResponse>
{
    [FormData("file")]
    public Stream File { get; set; }

    [FormData("description")]
    public string Description { get; set; }
}
```

Special handling by property type:
- `Stream` → `StreamContent`
- `byte[]` → `ByteArrayContent`
- Others → `StringContent`

## Form URL-Encoded

```csharp
[Request("/api/token", Method = "POST")]
[ContentType(HttpContentType.FormUrlEncoded)]
public class TokenRequest : IRequestResponse<TokenResponse>
{
    public string GrantType { get; set; }
    public string Username { get; set; }
    public string Password { get; set; }
}

// Serialized as: GrantType=password&Username=user&Password=pass
```

## Using Newtonsoft.Json

Install the extension package:

```bash
dotnet add package JanusRequest.Json.Newtonsoft
```

### Option 1: Via Settings

```csharp
var settings = new HttpApiClientSettings();
settings.UseNewtonsoftJson();

var client = new HttpApiClient("https://api.example.com")
{
    Settings = settings
};
```

### Option 2: Via DI

```csharp
services.AddJanusRequestClient(settings =>
{
    settings.UseNewtonsoftJson();
});
```

### Option 3: Manual Registration

```csharp
var settings = new HttpApiClientSettings();
settings.SetContentBuilder(new NewtonsoftJsonContentTranslator());
```

## Custom Content Type Translators

Create a custom translator by extending `ContentTypeTranslator`:

```csharp
public class MessagePackTranslator : ContentTypeTranslator
{
    public override string ContentType => "application/x-msgpack";

    public override HttpContent Parse(object content)
    {
        var bytes = MessagePackSerializer.Serialize(content);
        return new ByteArrayContent(bytes);
    }

    public override string Serialize(object content)
    {
        // String representation if needed
        return Convert.ToBase64String(MessagePackSerializer.Serialize(content));
    }

    public override TResponse Deserialize<TResponse>(string response)
    {
        var bytes = Convert.FromBase64String(response);
        return MessagePackSerializer.Deserialize<TResponse>(bytes);
    }
}

// Register
settings.SetContentBuilder(new MessagePackTranslator());
```

## Global Content Type Override

Register a translator globally for all settings instances:

```csharp
HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    () => new NewtonsoftJsonContentTranslator());
```

## Settings: Value Formatting

`HttpApiClientSettings` controls how values are converted to strings (for query parameters, URL paths, etc.):

```csharp
var settings = new HttpApiClientSettings
{
    DateTimeFormat = "yyyy-MM-dd",          // Default: "yyyy-MM-dd HH:mm:ss"
    TimeFormat = "HH:mm",                   // Default: "HH:mm:ss"
    FormatProvider = CultureInfo.InvariantCulture  // Default
};

// ContentToString handles DateTime, TimeSpan, IConvertible
string result = settings.ContentToString(DateTime.Now); // "2024-01-15"
```
