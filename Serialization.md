## Table of Contents

- [Overview](#overview)
- [JSON (Default)](#json-default)
- [Newtonsoft.Json Override](#newtonsoftjson-override)
- [XML](#xml)
- [Multipart Form Data](#multipart-form-data)
- [Form URL Encoded](#form-url-encoded)
- [Raw Binary](#raw-binary)
- [Automatic Base64 Encoding](#automatic-base64-encoding)
  - [Serialization](#serialization)
  - [Deserialization](#deserialization)
  - [Opt-Out with RawBytes](#opt-out-with-rawbytes)
- [Custom Translators](#custom-translators)
  - [Per-Instance with SetContentBuilder](#per-instance-with-setcontentbuilder)
  - [Global with RegisterGlobalContentTranslator](#global-with-registerglobalcontenttranslator)
- [Quick Reference](#quick-reference)
- [References](#references)

## Overview

JanusRequest uses a system of **content translators** to serialize and deserialize objects in different HTTP formats. Each translator extends `ContentTypeTranslator` and is responsible for a specific media type.

The content type of a request is determined by:

1. The `[ContentType(...)]` attribute applied to the request model class
2. The `DefaultMediaType` property on `HttpApiClientSettings` (default: `application/json`)

Properties marked with `[QueryArg]`, `[PathOnly]`, `[Header]`, `[HeaderCollection]`, `[Cookie]`, or `[CookieCollection]` are automatically excluded from body serialization across all translators.

## JSON (Default)

JSON is the default content type. The serializer used depends on the target framework:

| Target Framework | Serializer |
|---|---|
| .NET 5+ / .NET Standard 2.0+ / .NET Framework 4.7.2+ | `System.Text.Json` |
| .NET Framework 4.5 (net45) | `Newtonsoft.Json` |

No attribute is needed to use JSON -- just create the request model and send it:

```csharp
using JanusRequest;
using JanusRequest.Attributes;

[Request("/api/users", Method = "POST")]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
    public string Email { get; set; }
    public int Age { get; set; }
}

public class UserResponse
{
    public int Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
}

using var client = new HttpApiClient("https://api.example.com");
var response = await client.PostAsync(new CreateUserRequest
{
    Name = "John Smith",
    Email = "john@example.com",
    Age = 30
});
// Body sent: {"Name":"John Smith","Email":"john@example.com","Age":30}
// response.Data => UserResponse { Id = 1, Name = "John Smith", Email = "john@example.com" }
```

To set JSON explicitly (useful when `DefaultMediaType` has been changed):

```csharp
using JanusRequest;
using JanusRequest.Attributes;

[ContentType(HttpContentType.Json)]
public class CreateUserRequest : IRequestResponse<UserResponse>
{
    public string Name { get; set; }
    public string Email { get; set; }
}
```

## Newtonsoft.Json Override

On .NET 5+, the default serializer is `System.Text.Json`. To replace it with `Newtonsoft.Json`, install the auxiliary package and configure settings:

```bash
dotnet add package JanusRequest.Json.Newtonsoft
```

### Per-instance configuration

```csharp
using JanusRequest;
using JanusRequest.Json.Newtonsoft;

var settings = new HttpApiClientSettings().UseNewtonsoftJson();
using var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;
```

### Global configuration

```csharp
using JanusRequest;
using JanusRequest.Json.Newtonsoft;

HttpApiClientSettings.Default = new HttpApiClientSettings().UseNewtonsoftJson();
```

> **Warning:** `UseNewtonsoftJson()` only replaces the JSON translator. Other translators (XML, form data, etc.) remain unchanged.

## XML

To send requests with an XML body, apply `[ContentType(HttpContentType.Xml)]` to the model class. Serialization uses `XmlSerializer` with UTF-8 encoding and indentation enabled.

```csharp
using System.Xml.Serialization;
using JanusRequest;
using JanusRequest.Attributes;

[Request("/api/orders", Method = "POST")]
[ContentType(HttpContentType.Xml)]
[XmlRoot("Order")]
public class CreateOrderRequest : IRequestResponse<OrderResponse>
{
    public string ProductId { get; set; }
    public int Quantity { get; set; }
    public decimal Price { get; set; }
}

using var client = new HttpApiClient("https://api.example.com");
var response = await client.PostAsync(new CreateOrderRequest
{
    ProductId = "SKU-001",
    Quantity = 2,
    Price = 49.90m
});
// Content-Type: application/xml
// Body:
// <?xml version="1.0" encoding="utf-8"?>
// <Order>
//   <ProductId>SKU-001</ProductId>
//   <Quantity>2</Quantity>
//   <Price>49.90</Price>
// </Order>
```

## Multipart Form Data

To send `multipart/form-data` (typically used for file uploads), apply `[ContentType(HttpContentType.FormData)]`. Use `[FormData("name")]` to customize the field name in the form.

```csharp
using System.IO;
using JanusRequest;
using JanusRequest.Attributes;

[Request("/api/documents", Method = "POST")]
[ContentType(HttpContentType.FormData)]
public class UploadDocumentRequest : IRequestResponse<UploadResponse>
{
    [FormData("file")]
    public Stream Document { get; set; }

    [FormData("file_name")]
    public string FileName { get; set; }

    [FormData("category")]
    public string Category { get; set; }
}

using var client = new HttpApiClient("https://api.example.com");
using var fileStream = File.OpenRead(@"C:\docs\contract.pdf");

var response = await client.PostAsync(new UploadDocumentRequest
{
    Document = fileStream,
    FileName = "contract.pdf",
    Category = "legal"
});
```

The translator handles each property type differently:

| Property Type | Handling |
|---|---|
| `Stream` | Sent as `StreamContent` with the field name as filename |
| `byte[]` | Sent as `ByteArrayContent` with the field name as filename |
| Other types | Converted to `StringContent` via `.ToString()` |

> **Warning:** Without the `[FormData("name")]` attribute, the C# property name is used as the field name in the form.

## Form URL Encoded

To send data in `application/x-www-form-urlencoded` format:

```csharp
using JanusRequest;
using JanusRequest.Attributes;

[Request("/token", Method = "POST")]
[ContentType(HttpContentType.FormUrlEncoded)]
public class LoginRequest : IRequestResponse<TokenResponse>
{
    [FormData("grant_type")]
    public string GrantType { get; set; }

    [FormData("username")]
    public string Username { get; set; }

    [FormData("password")]
    public string Password { get; set; }
}

using var client = new HttpApiClient("https://auth.example.com");
var response = await client.PostAsync(new LoginRequest
{
    GrantType = "password",
    Username = "admin",
    Password = "secret"
});
// Body sent: grant_type=password&username=admin&password=secret
```

Properties with `null` values are automatically omitted from the body.

## Raw Binary

When the request body is directly a `byte[]` or `Stream`, JanusRequest detects the type automatically via `BufferContentBuilder` and sends it without a specific content type. No attribute is needed.

```csharp
using System.IO;
using JanusRequest;

using var client = new HttpApiClient("https://api.example.com");

// Sending byte[]
byte[] imageBytes = File.ReadAllBytes(@"C:\images\photo.png");
var response = await client.PostAsync<UploadResponse>(imageBytes, "/upload");
// Sent as ByteArrayContent

// Sending Stream
using var stream = File.OpenRead(@"C:\images\photo.png");
var response2 = await client.PostAsync<UploadResponse>(stream, "/upload");
// Sent as StreamContent (with Content-Length if the stream supports seek)
```

This mechanism takes priority over content translators: if the object passed is `byte[]` or `Stream`, the `BufferContentBuilder` takes over regardless of the configured content type.

## Automatic Base64 Encoding

When `byte[]` or `Stream` properties appear inside a JSON model, JanusRequest automatically converts their values to base64 strings during serialization and converts them back during deserialization.

This behavior is available with both `System.Text.Json` and `Newtonsoft.Json` (via the `JanusRequest.Json.Newtonsoft` package).

### Serialization

```csharp
using System.IO;
using JanusRequest;
using JanusRequest.Attributes;

[Request("/api/documents", Method = "POST")]
public class DocumentRequest : IRequestResponse<DocumentResponse>
{
    public string Title { get; set; }
    public byte[] Content { get; set; }
    public Stream Attachment { get; set; }
}

public class DocumentResponse
{
    public string Title { get; set; }
    public byte[] Content { get; set; }
}

using var client = new HttpApiClient("https://api.example.com");
var response = await client.PostAsync(new DocumentRequest
{
    Title = "Report",
    Content = new byte[] { 0x48, 0x65, 0x6C, 0x6C, 0x6F },
    Attachment = new MemoryStream(new byte[] { 0x01, 0x02, 0x03 })
});
// JSON sent:
// {
//   "Title": "Report",
//   "Content": "SGVsbG8=",
//   "Attachment": "AQID"
// }
```

### Deserialization

Base64 strings in JSON responses are automatically decoded back to `byte[]` or `MemoryStream`:

```csharp
using JanusRequest;

public class DocumentResponse
{
    public string Title { get; set; }
    public byte[] Content { get; set; }
}

using var client = new HttpApiClient("https://api.example.com");
var response = await client.GetAsync<DocumentResponse>("/api/documents/1");
// JSON received: { "Title": "Report", "Content": "SGVsbG8=" }
// response.Data.Content => byte[] { 0x48, 0x65, 0x6C, 0x6C, 0x6F }
```

For `Stream` properties, the deserialized value is a `MemoryStream` containing the decoded bytes.

### Opt-Out with `[RawBytes]`

To disable automatic base64 conversion and use the default serializer behavior, apply `[RawBytes]` to the property:

```csharp
using JanusRequest;
using JanusRequest.Attributes;

public class RawDocumentRequest
{
    public string Title { get; set; }

    [RawBytes]
    public byte[] Content { get; set; }
}

var request = new RawDocumentRequest
{
    Title = "Data",
    Content = new byte[] { 0x48, 0x65, 0x6C, 0x6C, 0x6F }
};
// Without [RawBytes]: {"Title":"Data","Content":"SGVsbG8="}
// With [RawBytes]:    serializer's default behavior applies
//   System.Text.Json default for byte[] is base64 (same result)
//   Newtonsoft.Json default for byte[] is also base64
```

> **Tip:** `[RawBytes]` is primarily useful when the API consumer expects the byte array in a format other than base64, or when you need the native serializer behavior without JanusRequest's custom converter interfering.

`[RawBytes]` can be applied to both `byte[]` and `Stream` properties. It is a property-level attribute (`[AttributeUsage(AttributeTargets.Property)]`).

## XML Settings

`XmlContentTranslator` accepts custom `XmlReaderSettings` and `XmlWriterSettings` via its constructor. By default, DTD processing is disabled to prevent XXE (XML External Entity) attacks.

```csharp
using JanusRequest;
using JanusRequest.ContentTranslator;
using System.Xml;

// Default — secure (DtdProcessing.Prohibit, XmlResolver = null)
var settings = new HttpApiClientSettings();

// Custom reader settings
var readerSettings = new XmlReaderSettings
{
    DtdProcessing = DtdProcessing.Ignore,
    MaxCharactersInDocument = 1_000_000
};
settings.SetContentBuilder(new XmlContentTranslator(readerSettings));

// Custom reader + writer settings
var writerSettings = new XmlWriterSettings
{
    Indent = false,
    OmitXmlDeclaration = true
};
settings.SetContentBuilder(new XmlContentTranslator(readerSettings, writerSettings));
```

`XmlContentTranslator` caches `XmlSerializer` instances per type to avoid memory leaks from repeated dynamic assembly generation. The cache can be cleared for hot-reload or test isolation:

```csharp
XmlContentTranslator.ClearSerializerCache();
```

## Custom Translators

### Per-Instance with `SetContentBuilder`

Use `SetContentBuilder` to register or replace translators on a specific `HttpApiClientSettings` instance:

```csharp
using JanusRequest;
using JanusRequest.ContentTranslator;
using System.Net.Http;

public class MessagePackContentTranslator : ContentTypeTranslator
{
    public override string ContentType => "application/x-msgpack";

    public override HttpContent Parse(object content)
    {
        byte[] bytes = MessagePackSerializer.Serialize(content);
        return new ByteArrayContent(bytes);
    }

    public override string Serialize(object content)
    {
        throw new NotSupportedException("MessagePack is binary, use Parse instead.");
    }

    public override T Deserialize<T>(string response)
    {
        throw new NotSupportedException("MessagePack deserialization from string is not supported.");
    }
}

// Registration
var settings = new HttpApiClientSettings();
settings.SetContentBuilder(new MessagePackContentTranslator());

using var client = new HttpApiClient("https://api.example.com");
client.Settings = settings;
```

`SetContentBuilder` accepts multiple translators at once:

```csharp
settings.SetContentBuilder(
    new MessagePackContentTranslator(),
    new ProtobufContentTranslator()
);
```

### Global with `RegisterGlobalContentTranslator`

To replace a translator globally (affecting all future `HttpApiClientSettings` instances):

```csharp
using JanusRequest;

// Register global override
HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    () => new MyCustomJsonTranslator());

// Remove global override (reverts to default translator)
HttpApiClientSettings.RegisterGlobalContentTranslator(
    "application/json",
    null);
```

> **Warning:** `RegisterGlobalContentTranslator` only affects `HttpApiClientSettings` instances created **after** the registration. Existing instances are not modified.

## Quick Reference

| Content Type | Constant | Attribute | Translator |
|---|---|---|---|
| `application/json` | `HttpContentType.Json` | None (default) | `JsonContentTranslator` |
| `application/xml` | `HttpContentType.Xml` | `[ContentType(HttpContentType.Xml)]` | `XmlContentTranslator` |
| `multipart/form-data` | `HttpContentType.FormData` | `[ContentType(HttpContentType.FormData)]` | `FormDataContentTranslator` |
| `application/x-www-form-urlencoded` | `HttpContentType.FormUrlEncoded` | `[ContentType(HttpContentType.FormUrlEncoded)]` | `FormUrlEncodedContentTranslator` |
| Raw binary | N/A | None | `BufferContentBuilder` |

### Related Attributes

| Attribute | Target | Description |
|---|---|---|
| `[ContentType(mediaType)]` | Class | Sets the content type of the request model |
| `[FormData("name")]` | Property | Sets the field name in form data / form URL encoded |
| `[RawBytes]` | Property | Disables automatic base64 conversion for `byte[]` and `Stream` in JSON |

### Class Hierarchy

```
ContentTypeTranslator (abstract)
+-- JsonContentTranslator
+-- XmlContentTranslator (internal)
+-- FormBaseContentTranslator (abstract)
|   +-- FormDataContentTranslator
|   +-- FormUrlEncodedContentTranslator
+-- NewtonsoftJsonContentTranslator (separate package)

BufferContentBuilder (internal) -- direct byte[]/Stream handling
```

## References

- [Getting Started](./Getting-Started.md)
- [Request Attributes](./Request-Attributes.md)
- [Content Types](./Content-Types.md)
