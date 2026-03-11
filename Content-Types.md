JanusRequest supports multiple content types for request serialization and response deserialization.

## Available Content Types

| Attribute | HTTP Content Type | Serializer | Description |
|-----------|------------------|------------|-------------|
| `HttpContentType.Json` | `application/json` | `System.Text.Json` (.NET) / `Newtonsoft.Json` (.NET Framework) | JSON serialization. **Default content type.** |
| `HttpContentType.Xml` | `application/xml` | `XmlSerializer` | XML serialization with UTF-8 encoding and indentation. |
| `HttpContentType.FormData` | `multipart/form-data` | — | Form data with file upload support. `Stream` → `StreamContent`, `byte[]` → `ByteArrayContent`, others → `StringContent`. |
| `HttpContentType.FormUrlEncoded` | `application/x-www-form-urlencoded` | — | URL-encoded key-value pairs. |
| `HttpContentType.None` | *(empty)* | — | No body in the request. |

## Setting the Content Type

### Per-request (attribute)

Use `[ContentType]` to override the content type for a specific request:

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

### Global (settings)

Change the default content type for all requests:

```csharp
var settings = new HttpApiClientSettings
{
    DefaultMediaType = HttpContentType.Xml
};
```

## Property Exclusion

Properties marked with the following attributes are automatically excluded from body serialization across all content types:

- `[QueryArg]` — query string parameters
- `[PathOnly]` — URL path placeholders
- `[Header]` / `[HeaderCollection]` — HTTP headers
- `[Cookie]` / `[CookieCollection]` — HTTP cookies

## Media Type Resolution

The media type resolution is **case-insensitive** and strips parameters (e.g., `application/json; charset=utf-8` → `application/json`).

It also supports **RFC 6839 structured suffix matching**: if an exact match is not found, the suffix is used as fallback. For example, a response with `application/error+json` is automatically deserialized by the JSON translator.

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

### Global Registration

Register a translator globally for all future `HttpApiClientSettings` instances:

```csharp
HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    () => new NewtonsoftJsonContentTranslator());
```
