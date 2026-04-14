---
applyTo: 'src/**/*.cs'
---

# Logging & Observability Instructions

## Core Principles

- **Observability is not optional** - Every function and service must emit meaningful logs
- **Structured logging** enables powerful queries and dashboards in Application Insights
- **Log for troubleshooting** - Imagine debugging in production without access to the code
- **Balance detail and noise** - Too few logs hide issues, too many logs create noise

## Logging Framework

### Technology Stack
- **ILogger<T>** - Microsoft.Extensions.Logging for structured logging
- **OpenTelemetry** - Modern observability framework for traces and metrics
- **Application Insights** - Azure Monitor backend for logs, metrics, and distributed tracing
- **Console Logging** - Development environment only

### Configuration (Program.cs)
```csharp
builder.Logging.AddOpenTelemetry(logging =>
{
    logging.IncludeFormattedMessage = true;
    logging.IncludeScopes = true;
});

builder.Services.AddOpenTelemetry()    
    .WithTracing(tracing =>
    {
        tracing.AddHttpClientInstrumentation();
    })
    .UseAzureMonitorExporter()
    .UseFunctionsWorkerDefaults();

// Console for local development
if (builder.Environment.IsDevelopment())
{
    builder.Logging.AddConsole();
}
```

## Logger Injection & Usage

### Always Inject via DI
```csharp
// ✅ CORRECT - Inject ILogger<T>
public class ApiService
{
    private readonly ILogger<ApiService> _logger;
    
    public ApiService(ILogger<ApiService> logger)
    {
        _logger = logger;
    }
}

// ✅ CORRECT - Primary constructor pattern
public class ResultQueueTriggeredHandler(
    ILogger<ResultQueueTriggeredHandler> logger)
{
    private readonly ILogger<ResultQueueTriggeredHandler> _logger = logger;
}

// ❌ WRONG - Never create loggers directly
var logger = LoggerFactory.Create(...);
```

### Logger Type Parameter
- Use `ILogger<T>` where `T` is the **containing class**
- This automatically adds the class name as a category in logs
- Enables filtering by class in Application Insights

## Structured Logging

### Use Named Placeholders
```csharp
// ✅ CORRECT - Structured logging with named parameters
_logger.LogInformation(
    "Fetching Data for user {UserName} for {Month}/{Year}", 
    userName, date.Month, date.Year);

_logger.LogInformation(
    "Successfully retrieved {UserCount} users", 
    users?.Count ?? 0);

// ❌ WRONG - String interpolation (not structured)
_logger.LogInformation($"Fetching Data for user {userName}");

// ❌ WRONG - String concatenation
_logger.LogInformation("User count: " + users.Count);
```

### Why Structured Logging Matters
- **Queryable**: Search in Application Insights: `customDimensions.UserName == "john.doe"`
- **Aggregatable**: Create metrics from log parameters
- **Efficient**: Parameters are stored separately, not as part of the message
- **Type-safe**: Values retain their original type (numbers, dates, booleans)

### Parameter Naming Conventions
- Use **PascalCase** for parameter names: `{UserName}`, `{ErrorCode}`, `{RequestId}`
- Use **descriptive names**: `{FilteredCount}` not `{Count1}`
- Be **consistent**: Use `{UserName}` everywhere, not sometimes `{User}` or `{Username}`

## Log Levels

### LogTrace - Detailed Debugging
Use for very detailed information, typically only valuable during development.

```csharp
_logger.LogTrace("Entering method GetSomethingAsync with parameters {UserName}, {Date}", userName, date);
_logger.LogTrace("Cache key generated: {CacheKey}", cacheKey);
```

**When to use:**
- Method entry/exit with all parameters
- Internal state changes during algorithm execution
- Loop iterations with details

**Production:** Usually disabled (too verbose)

### LogDebug - Diagnostic Information
Use for information helpful during development and debugging.

```csharp
_logger.LogDebug("Attempting to deserialize response of length {Length}", content.Length);
_logger.LogDebug("Found {Count} matching entries in data", entries.Count);
```

**When to use:**
- Intermediate calculation results
- Data transformation steps
- Conditional branch taken

**Production:** Typically disabled unless troubleshooting

### LogInformation - Normal Operations ⭐ (Most Common)
Use for tracking the general flow of the application.

```csharp
// Function entry
_logger.LogInformation("C# HTTP trigger function processed a request.");

// API calls
_logger.LogInformation("Fetching Data for users list");
_logger.LogInformation("Requesting new authentication token for user {Username}", _username);

// Operation results
_logger.LogInformation("Successfully retrieved {UserCount} users", users?.Count ?? 0);
_logger.LogInformation("Filtered {FilteredCount} users from {TotalCount} total users", 
    filteredUsers.Count, users.Count);

// Cache operations
_logger.LogInformation("Authentication token returned from cache for user {Username}", _username);
_logger.LogInformation("New authentication token cached for user {Username}, expires at {ExpirationTime}", 
    _username, expirationTime);

// Queue operations
_logger.LogInformation("Processing queue message: {QueueMessage}", queueMessage);
_logger.LogInformation("Would send email to user {Username} about {Count} missing data points", 
    username, missingDays.Count);
```

**When to use:**
- Function/method entry points
- Successful external API calls
- Significant business events (user processed, notification sent)
- Cache hits/misses
- Operation completions with summary data

**Production:** Always enabled, primary log level

### LogWarning - Unexpected But Handled
Use for unexpected situations that don't prevent operation but should be investigated.

```csharp
// Missing or unexpected data
_logger.LogWarning("No data found for user {UserName} for {Month}/{Year}", 
    userName, date.Month, date.Year);

// Validation issues
_logger.LogWarning("User {Username} has no missing data - no notification needed", 
    username);

// Fallback behavior
_logger.LogWarning("Configuration {ConfigKey} not found, using default value {DefaultValue}", 
    configKey, defaultValue);

// Rate limiting approaching
_logger.LogWarning("API call rate at {Percentage}% of limit", percentage);
```

**When to use:**
- Data not found but operation continues
- Unexpected but valid states
- Using default values due to missing configuration
- Degraded functionality

**Production:** Always enabled, triggers alerts in some cases

### LogError - Failures Requiring Attention ⚠️
Use for errors and exceptions that require investigation.

```csharp
// Exception with context
_logger.LogError(ex, "Failed to fetch users from API");

_logger.LogError(ex, 
    "Error processing data for user {UserName} in {Month}/{Year}", 
    userName, month, year);

// Operation failure
_logger.LogError("Failed to send notification to user {Username} after {Attempts} attempts", 
    username, attempts);

// Data corruption
_logger.LogError("Invalid data structure for user {UserName}: {ErrorDetails}", 
    userName, errorDetails);
```

**When to use:**
- Caught exceptions
- Operation failures that prevent completion
- Data integrity issues
- External service failures

**Production:** Always enabled, typically triggers alerts

### LogCritical - System-Level Failures
Use for catastrophic failures that might require immediate attention.

```csharp
_logger.LogCritical(ex, "Unable to connect to storage account {StorageAccountName}", accountName);
_logger.LogCritical("Key Vault {KeyVaultName} is unreachable, application cannot start", vaultName);
```

**When to use:**
- Application startup failures
- Critical infrastructure unavailable
- Data loss scenarios
- Security violations

**Production:** Always enabled, triggers immediate alerts

## What to Log

### Function Entry Points
```csharp
[Function("DoSomething")]
public async Task<SomeDataOutput> RunAsync(HttpRequest req)
{
    _logger.LogInformation("C# HTTP trigger function processed a request.");
    // ... implementation
}
```

### API Calls (Before and After)
```csharp
// Before
_logger.LogInformation("Fetching users list");

var response = await _httpClient.SendAsync(request);
response.EnsureSuccessStatusCode();

// After
_logger.LogInformation("Successfully retrieved {UserCount} users", users.Count);
```

### Operation Results
```csharp
// Include key metrics
_logger.LogInformation(
    "Successfully enqueued {EnqueuedCount} user notifications out of {TotalUsers} users",
    enqueuedCount, totalUsers);

// Include identifiers
_logger.LogInformation(
    "Processed data analysis for user {UserName} with {MissingDataCount} missing data points",
    userName, missingDataCount);
```

### Cache Operations
```csharp
// Cache hit
_logger.LogInformation("Authentication token returned from cache for user {Username}", _username);

// Cache miss + refresh
_logger.LogInformation("Requesting new authentication token for user {Username}", _username);
_logger.LogInformation("New authentication token cached, expires at {ExpirationTime}", expirationTime);
```

### Business Logic Decisions
```csharp
_logger.LogInformation("Filtered {FilteredCount} users from {TotalCount} total users", 
    filteredUsers.Count, users.Count);

_logger.LogInformation("User {Username} has no missing data - no notification needed", 
    username);
```

### Exceptions with Context
```csharp
try
{
    await _tiaApi.GetUsersAsync();
}
catch (HttpRequestException ex)
{
    _logger.LogError(ex, "Failed to fetch users from TIA API");
    throw;
}

// Better: Include context
catch (HttpRequestException ex)
{
    _logger.LogError(ex, 
        "Failed to fetch users from TIA API, BaseAddress: {BaseAddress}", 
        _httpClient.BaseAddress);
    throw;
}
```

## What NOT to Log

### Avoid Logging Sensitive Data
```csharp
// ❌ WRONG - Logging passwords
_logger.LogInformation("Authenticating with password {Password}", password);

// ❌ WRONG - Logging tokens
_logger.LogInformation("Auth token: {Token}", authResponse.Token);

// ❌ WRONG - Logging full connection strings
_logger.LogInformation("Using connection string {ConnectionString}", connectionString);

// ✅ CORRECT - Log sanitized information
_logger.LogInformation("Authenticating user {Username}", username);
_logger.LogInformation("Auth token received, expires at {ExpiresAt}", authResponse.ExpiresOn);
_logger.LogInformation("Using storage account {AccountName}", accountName);
```

### Avoid Excessive Logging
```csharp
// ❌ WRONG - Logging inside tight loops
foreach (var entry in dataset.entries)
{
    _logger.LogInformation("Processing entry {EntryId}", entry.id); // Too verbose!
}

// ✅ CORRECT - Log summary
_logger.LogInformation("Processing {EntryCount} data entries for user {UserName}", 
    dataset.entries.Count, userName);
```

### Avoid Redundant Logging
```csharp
// ❌ WRONG - Logging what's obvious from code
_logger.LogInformation("Calling GetUsersAsync");
var users = await _tiaApi.GetUsersAsync();
_logger.LogInformation("GetUsersAsync returned");

// ✅ CORRECT - Log meaningful information
_logger.LogInformation("Fetching users list");
var users = await _tiaApi.GetUsersAsync();
_logger.LogInformation("Successfully retrieved {UserCount} users", users.Count);
```

## Distributed Tracing

### OpenTelemetry Automatic Instrumentation
The project is configured with OpenTelemetry HTTP instrumentation:

```csharp
builder.Services.AddOpenTelemetry()    
    .WithTracing(tracing =>
    {
        tracing.AddHttpClientInstrumentation(); // Automatic HTTP tracing
    })
    .UseAzureMonitorExporter();
```

**Automatically traced:**
- HTTP requests (client and server)
- Azure Storage operations (Blobs, Queues)
- Durable Functions orchestrations

### Correlation in Application Insights
Every log entry is automatically correlated with:
- **Operation ID**: Groups all logs from a single request/operation
- **Parent ID**: Links child operations to parent
- **Session ID**: User session tracking (if applicable)

**Query by operation:**
```kusto
traces
| where operation_Id == "specific-operation-id"
| order by timestamp asc
```

## Application Insights Queries

### Common Queries

**Recent errors:**
```kusto
traces
| where severityLevel >= 3  // Warning and above
| where timestamp > ago(1h)
| order by timestamp desc
```

**Errors by operation:**
```kusto
traces
| where severityLevel == 4  // Error
| summarize count() by operation_Name
| order by count_ desc
```

**Cache hit rate:**
```kusto
traces
| where message contains "token"
| summarize 
    CacheHits = countif(message contains "from cache"),
    TotalRequests = count()
| extend HitRate = (CacheHits * 100.0) / TotalRequests
```

**User-specific logs:**
```kusto
traces
| where customDimensions.UserName == "john.doe"
| order by timestamp desc
```

## Performance Considerations

### Avoid String Operations in Log Arguments
```csharp
// ❌ AVOID - String operation happens even if logging disabled
_logger.LogDebug("User data: {Data}", JsonSerializer.Serialize(userData));

// ✅ BETTER - Use LoggerMessage source generator (advanced)
// Or check log level first
if (_logger.IsEnabled(LogLevel.Debug))
{
    _logger.LogDebug("User data: {Data}", JsonSerializer.Serialize(userData));
}
```

### Use Log Scopes for Context
```csharp
using (_logger.BeginScope("Processing user {UserName}", userName))
{
    _logger.LogInformation("Fetching data for user");
    // UserName is automatically included in all logs within scope
    _logger.LogInformation("Analyzing missing days");
}
```

## Monitoring & Alerts

### Key Metrics to Track
- **Error rate**: Percentage of requests with errors
- **Function duration**: P50, P95, P99 latencies
- **Cache hit rate**: Token cache effectiveness
- **Queue depth**: Backlog of unprocessed messages
- **API call rate**: External API usage

### Alert Thresholds (Examples)
- **Critical**: Error rate > 5% for 5 minutes
- **Warning**: Function duration P95 > 30 seconds
- **Info**: Queue depth > 100 messages

## Development vs Production

### Local Development
- **Console logging** enabled for immediate feedback
- **LogDebug** and **LogTrace** visible
- **Verbose** output acceptable

### Production
- **Application Insights** only
- **LogInformation** and above
- **Optimized** for performance and cost

## Best Practices Summary

✅ **DO:**
- Inject `ILogger<T>` via DI
- Use structured logging with named parameters
- Log function entry, API calls, and operation results
- Include context in error logs (parameters, state)
- Use appropriate log levels
- Think about future troubleshooting needs

❌ **DON'T:**
- Log sensitive data (passwords, tokens, PII)
- Use string interpolation or concatenation
- Log inside tight loops
- Create loggers manually
- Ignore log levels
- Log redundant information

## References
- [.NET Logging Guidelines](https://learn.microsoft.com/dotnet/core/extensions/logging)
- [Application Insights for Azure Functions](https://learn.microsoft.com/azure/azure-functions/functions-monitoring)
- [OpenTelemetry in .NET](https://learn.microsoft.com/dotnet/core/diagnostics/observability-with-otel)
- [Structured Logging Best Practices](https://learn.microsoft.com/azure/azure-monitor/logs/data-platform-logs)
