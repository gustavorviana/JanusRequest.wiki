
### Custom Headers and Cookies

```csharp
var requestInfo = new HttpRequestInfo
{
    Method = "POST",
    Path = "/api/data"
};

requestInfo.Headers.Add("Custom-Header", "value");
requestInfo.Cookies.Add(new Cookie("session", "abc123"));

var response = await client.SendAsync<DataResponse>(request, requestInfo);
```

### Query Parameters

```csharp
public class SearchRequest : IRequestResponse<SearchResponse>
{
    [QueryArg("q")]
    public string Query { get; set; }
    
    [QueryArg("limit")]
    public int Limit { get; set; } = 10;
    
    [QueryArg("sort")]
    public string SortBy { get; set; }
}

// Generates: /search?q=example&limit=20&sort=date
var request = new SearchRequest 
{
    Query = "example",
    Limit = 20,
    SortBy = "date"
};
```

### URL Templates

```csharp
[Request("/users/{userId}/posts/{postId}")]
public class GetPostRequest : IRequestResponse<PostResponse>
{
    [PathOnly]
    public int UserId { get; set; }
    
    [PathOnly]
    public int PostId { get; set; }
    
    [QueryArg("include")]
    public string Include { get; set; }
}

// Generates: /users/123/posts/456?include=comments
var request = new GetPostRequest 
{
    UserId = 123,
    PostId = 456,
    Include = "comments"
};
```
