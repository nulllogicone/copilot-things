---
applyTo: 'src/**'
---

# Application Code Instructions

## Architecture & Code Organization

### Project Structure
```
src/ApplicationName/
├── Models/              # Data models and DTOs
├── Service/             # Business logic and external API integration
│   ├── IApi.cs
│   ├── ApiService.cs
├── Health.cs                   # Health check endpoint
└── Program.cs                  # DI container & configuration
```

### Function Types & Responsibilities
- **HTTP Functions**: Entry points, thin handlers, validation, return appropriate status codes
- **Queue Functions**: Message processing, idempotent operations, short execution time
- **Durable Functions**: Orchestration logic, replay-safe, deterministic operations
- **Activity Functions**: Called by orchestrators, contain actual business logic

## Dependency Injection Patterns

### Service Registration (Program.cs)
```csharp
// HttpClient with typed client pattern
builder.Services.AddHttpClient<IApiService, ApiService>(client =>
{
    client.BaseAddress = new Uri(apiBaseAddress);
    client.DefaultRequestHeaders.Add("X-Apikey", apiKey);
})
.AddTypedClient<IApiService>((httpClient, sp) =>
{
    var cache = sp.GetRequiredService<IMemoryCache>();
    var logger = sp.GetRequiredService<ILogger<ApiService>>();
    return new ApiService(httpClient, username, password, cache, logger);
});

// Keyed services for multiple storage clients
builder.Services.AddKeyedSingleton("notify-user", (sp, key) =>
{
    var connectionString = sp.GetRequiredService<IConfiguration>()["AzureWebJobsStorage"];
    return new QueueClient(connectionString, "notify-user", new QueueClientOptions
    {
        MessageEncoding = QueueMessageEncoding.Base64
    });
});
```

### Constructor Injection
- Use **primary constructors** for simple classes:
  ```csharp
  public class ResultQueueTriggeredHandler(
      ILogger<ResultQueueTriggeredHandler> logger,
      [FromKeyedServices("email")] BlobContainerClient containerClient)
  ```
- Use **field initialization** with primary constructors:
  ```csharp
  private readonly ILogger<ResultQueueTriggeredHandler> _logger = logger;
  ```

## Service Layer Best Practices

### API Client Pattern (ApiService)
- **Inject HttpClient** via typed client pattern, never create new instances
- **Implement interface** (IApiService) for testability
- **Use IMemoryCache** for token caching to minimize API calls
- **Thread-safe token refresh** with SemaphoreSlim for concurrent requests
- **Double-check locking** pattern for cache access:
  ```csharp
  if (_cache.TryGetValue(CacheKey, out AuthResponse? cachedAuth) && cachedAuth != null)
      return cachedAuth;
  
  await _tokenLock.WaitAsync();
  try
  {
      // Check again after acquiring lock
      if (_cache.TryGetValue(CacheKey, out cachedAuth) && cachedAuth != null)
          return cachedAuth;
      // ... refresh token logic
  }
  finally
  {
      _tokenLock.Release();
  }
  ```

### Token Caching Strategy
- Cache tokens with **absolute expiration** 10 minutes before actual expiry
- Use **cache key pattern**: `"auth_token_{username}"`
- Log **cache hits** and **cache misses** for observability
- Include **expiration time** in cache logs for troubleshooting

### Business Logic Services 
- Keep services **stateless** where possible
- Pass configuration via **constructor** (e.g., excluded employers list)
- Use **HashSet** with StringComparer for case-insensitive lookups
- Add **XML documentation** for public methods explaining business logic
- Design methods to be **pure functions** for easier testing

## Azure Functions Implementation


**Key Points:**
- Use `AuthorizationLevel.Function` for production functions (requires function key)
- Return **IActionResult** for standard responses or custom output classes for multi-binding
- Always **log function entry** for request tracing
- Include **summary information** in HTTP response (counts, key IDs)

### Multi-Binding Output Pattern
```csharp
public class SomeFunctionOutput
{
    [BlobOutput("results/somefunction-{DateTime}.json", Connection = "AzureWebJobsStorage")]
    public string? BlobOutput { get; set; }
    
    [HttpResult]
    public IActionResult HttpResponse { get; set; } = null!;
}
```
- Use custom output classes when function needs **multiple outputs**
- Blob paths can use **{DateTime}** or **{sys.utcNow}** for timestamps
- Specify **Connection** parameter for non-default storage accounts

### Queue-Triggered Functions
```csharp
[Function(nameof(ResultQueueTriggeredHandler))]
public async Task Run(
    [QueueTrigger("notify-user", Connection = "AzureWebJobsStorage")] string queueMessage)
{
    _logger.LogInformation("Processing message: {Message}", queueMessage);
    
    var data = JsonSerializer.Deserialize<UserNotificationMessage>(queueMessage);
    
    // Process idempotently
}
```

**Key Points:**
- Keep function name same as class name: `nameof(ResultQueueTriggeredHandler)`
- **Deserialize** queue messages from JSON
- Handle **null or empty** data gracefully
- **Log meaningful context** including extracted data (username, counts)
- Operations must be **idempotent** (safe to retry)
- Keep execution under **5 minutes** for scalability

### Durable Functions - Orchestrators
```csharp
[Function(nameof(SomeProcessFlow))]
public async Task<Dictionary<string, List<DateTime>>> RunOrchestrator(
    [OrchestrationTrigger] TaskOrchestrationContext context)
{
    ILogger logger = context.CreateReplaySafeLogger(nameof(SomeProcessFlow));
    
    // Call activities
    var users = await context.CallActivityAsync<List<User>>("GetUsers");
    
    // Use durable timers instead of Task.Delay
    await context.CreateTimer(context.CurrentUtcDateTime.AddSeconds(10), CancellationToken.None);
    
    return result;
}
```

**Critical Rules:**
- Use **context.CreateReplaySafeLogger** instead of injecting ILogger
- Never use `DateTime.Now`, `DateTime.UtcNow`, `Guid.NewGuid()`, or random values
- Use **context.CurrentUtcDateTime** for time-based logic
- Use **context.CreateTimer** instead of `Task.Delay`
- Orchestrators must be **deterministic** and **replay-safe**
- Keep orchestrators **lightweight** - delegate logic to activities

### Durable Functions - Activity Functions
```csharp
[Function(nameof(GetUsers))]
public async Task<List<User>> GetUsers([ActivityTrigger] object input, FunctionContext executionContext)
{
    // Can inject services normally
    // Can call external APIs
    // Can use non-deterministic operations
    return await _tiaApi.GetUsersAsync();
}
```

## Time Handling

### TimeProvider Pattern
- **Never use** `DateTime.Now` or `DateTime.UtcNow` directly
- **Always inject** `TimeProvider` via DI
- Use `TimeProvider.System` in production
- Access current time: `_timeProvider.GetUtcNow().DateTime`
- This enables **FakeTimeProvider** in tests for deterministic time testing

```csharp
public SomeClass(TimeProvider timeProvider)
{
    _timeProvider = timeProvider;
}

public async Task RunAsync()
{
    var now = _timeProvider.GetUtcNow().DateTime;
    var startOfMonth = new DateTime(now.Year, now.Month, 1);
}
```

## Storage Integration

### Queue Client Usage
- Register as **keyed singleton** for connection reuse:
  ```csharp
  [FromKeyedServices("notify-user")] QueueClient queueClient
  ```
- Use **QueueMessageEncoding.Base64** for JSON messages
- Queue names must be **lowercase with hyphens** (e.g., `notify-user`)
- Serialize messages to JSON: `JsonSerializer.Serialize(userMessage)`
- Include **message count** in logs after enqueueing

### Blob Output Binding
- Use **BlobOutput attribute** for function outputs
- Path patterns support **{DateTime}** placeholder for timestamps
- Set `Connection` parameter for non-default storage
- Store **JSON formatted** results (use `WriteIndented = true`)

## Error Handling & Resilience

### API Call Error Handling
```csharp
try
{
    var response = await _httpClient.SendAsync(request);
    response.EnsureSuccessStatusCode();
}
catch (HttpRequestException ex)
{
    _logger.LogError(ex, "Failed to call API endpoint {Endpoint}", endpoint);
    throw;
}
```

### Graceful Degradation
- Check for **null responses** from external APIs
- Log **warnings** for missing data (not errors)
- Return **partial results** when possible
- Include **summary counts** to highlight incomplete data



## Data Models

### Model Design
- Place all models in `Models/` directory
- Use **record types** for immutable DTOs
- Use **nullable reference types** (`string?`) appropriately
- Match API response structure with **JsonSerializer** options:
  ```csharp
  JsonSerializer.Deserialize<User>(content, new JsonSerializerOptions 
  { 
      PropertyNameCaseInsensitive = true 
  })
  ```

## Configuration Management

### Configuration Sources
1. **appsettings.json** - Default configuration
2. **local.settings.json** - Local development (gitignored)
3. **User Secrets** - Sensitive local values
4. **Environment Variables** - Azure Function App settings
5. **Key Vault References** - Production secrets

### Accessing Configuration
```csharp
var apiBaseAddress = builder.Configuration["ApiBaseAddress"]!;
var apiKey = builder.Configuration["APIKEY"]!;
```

### Required Settings
- `AzureWebJobsStorage` - Storage connection string
- `APPLICATIONINSIGHTS_CONNECTION_STRING` - Application Insights
- `ApiBaseAddress` - External API base URL
- `APIKEY`, `APIUSERNAME`, `APIPASSWORD` - API credentials

## Logging Standards

### Structured Logging
```csharp
_logger.LogInformation(
    "Do something for user {UserName} for {Month}/{Year}", 
    userName, date.Month, date.Year);
```

### Log Levels
- **LogInformation**: Normal flow, API calls, cache hits, operation summaries
- **LogWarning**: Missing data, unexpected but handled conditions
- **LogError**: Exceptions, failures requiring attention
- **LogTrace**: Detailed debugging (development only)

### What to Log
- **Function entry**: When function starts processing
- **API calls**: Before and after with parameters
- **Operation results**: Counts, user IDs (hashed), key metrics
- **Cache operations**: Hits, misses, expirations
- **Queue operations**: Messages enqueued/processed
- **Exceptions**: Full context with structured parameters

## Performance Considerations

### Singleton Services
- Use **singleton** for services with expensive initialization
- HttpClient, QueueClient, BlobClient should be **singletons**
- Memory cache is automatically **singleton**

### Async/Await Best Practices
- **Always** use async for I/O operations
- Don't use `.Result` or `.Wait()` - causes deadlocks
- Use `ConfigureAwait(false)` only if not using ASP.NET Core context
- Return `Task<T>` from all async methods

### Memory Management
- **Dispose** HttpClient via DI (don't create manually)
- Use `using` statements for stream operations
- Be mindful of **large collections** in memory
- Consider **streaming** for large blob operations

## Testing Considerations

When writing application code, design for testability:
- Use **interfaces** for all services (IApiService, IDataAnalyzer)
- Inject **TimeProvider** instead of static DateTime
- Keep functions **thin** - testable logic in services
- Avoid **static dependencies**
- Make methods **deterministic** where possible

## References
- [Azure Functions Best Practices](https://learn.microsoft.com/azure/azure-functions/functions-best-practices)
- [Durable Functions Patterns](https://learn.microsoft.com/azure/azure-functions/durable/durable-functions-overview)
- [HttpClient Guidelines](https://learn.microsoft.com/dotnet/fundamentals/networking/http/httpclient-guidelines)
