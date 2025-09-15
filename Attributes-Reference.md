
| Attribute | Purpose | Example |
|-----------|---------|---------|
| `[Request(path)]` | Define HTTP method and path | `[Request("/users", Method = "POST")]` |
| `[ContentType(type)]` | Set content type | `[ContentType(HttpContentType.Json)]` |
| `[PathOnly]` | Include in URL path only | Properties for URL templates |
| `[QueryArg(name)]` | Include as query parameter | `[QueryArg("page")]` |
| `[QueryIgnore]` | Exclude from query string | For sensitive data |
| `[FormData(name)]` | Form field name | `[FormData("upload")]` |