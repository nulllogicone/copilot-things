---
applyTo: 'src/ApplicationName.Tests/**'
---

# Testing Instructions

## Testing Philosophy

### Core Principles
- **Every new feature requires corresponding tests** before merging
- Write tests **during development**, not after (TDD approach preferred)
- Aim for **high coverage** including happy paths, edge cases, and error scenarios
- Tests should be **fast, isolated, and deterministic**
- Tests are **living documentation** - make them readable and maintainable

### Test Types
1. **Unit Tests**: Test individual components in isolation (majority of tests)
2. **Integration Tests**: Test interaction between components (fewer, focused on critical paths)
3. **Edge Case Tests**: Boundary conditions, null values, empty collections
4. **Error Path Tests**: Exception handling, API failures, validation errors

## Testing Framework & Tools

### Technology Stack
- **xUnit** - Testing framework (use `[Fact]` and `[Theory]`)
- **Moq** - Mocking library for interfaces and dependencies
- **FluentAssertions** - Readable assertions with better error messages
- **FakeTimeProvider** - From `Microsoft.Extensions.TimeProvider.Testing` for time-based tests

### Project Structure
```
ApplicationName.Tests/
├── ApiServiceTests.cs          # API client tests
├── ResultQueueTriggeredHandlerTests.cs  # Queue function tests
├── TestHelpers/                   # Shared test utilities
└── Examples/                      # Test data files
```

## Test Naming & Organization

### Test Method Naming
Use pattern: `MethodName_Scenario_ExpectedBehavior`

```csharp
[Fact]
public async Task GetUsersAsync_ShouldAuthenticate_WhenCredentialsAreValid()

[Fact]
public async Task GetDataAsync_ShouldReturnNull_WhenUserHasNoData()

[Fact]
public void GetMissingDates_ShouldExcludeWeekends_WhenCalculatingMissingDates()
```

### Class Naming
- Match the class being tested: `ApiService` → `ApiServiceTests`
- Add suffix `Tests` to indicate test class

### Test Organization (AAA Pattern)
```csharp
[Fact]
public async Task MethodName_Scenario_ExpectedBehavior()
{
    // Arrange - Setup test data, mocks, and dependencies
    var mockHttpMessageHandler = new Mock<HttpMessageHandler>();
    var service = new ApiService(/* dependencies */);
    
    // Act - Execute the method being tested
    var result = await service.GetUsersAsync();
    
    // Assert - Verify expected outcomes
    result.Should().NotBeNull();
    result.Should().HaveCount(2);
}
```

## Mocking with Moq

### HttpClient Mocking Pattern
```csharp
private readonly Mock<HttpMessageHandler> _mockHttpMessageHandler;
private readonly HttpClient _httpClient;

public ApiServiceTests()
{
    _mockHttpMessageHandler = new Mock<HttpMessageHandler>();
    _httpClient = new HttpClient(_mockHttpMessageHandler.Object)
    {
        BaseAddress = new Uri("https://api.test.com/")
    };
}

// Setup HTTP response
_mockHttpMessageHandler.Protected()
    .Setup<Task<HttpResponseMessage>>(
        "SendAsync",
        ItExpr.Is<HttpRequestMessage>(req =>
            req.Method == HttpMethod.Post &&
            req.RequestUri.ToString().Contains("token")),
        ItExpr.IsAny<CancellationToken>())
    .ReturnsAsync(new HttpResponseMessage
    {
        StatusCode = HttpStatusCode.OK,
        Content = new StringContent(JsonSerializer.Serialize(response))
    });
```

### Interface Mocking
```csharp
private readonly Mock<IApiService> _mockApiService;

public ApiServiceTests()
{
    _mockApiService = new Mock<IApiService>();
}

// Setup method return value
_mockApiService
    .Setup(api => api.GetUsersAsync())
    .ReturnsAsync(users);

// Setup with specific parameters
_mockApiService
    .Setup(api => api.GetDataAsync("user1", It.IsAny<DateTime>()))
    .ReturnsAsync(data);

// Verify method was called
_mockApiService.Verify(
    api => api.GetUsersAsync(), 
    Times.Once);
```

### Logger Mocking
```csharp
private readonly Mock<ILogger<ApiService>> _mockLogger;

public ApiServiceTests()
{
    _mockLogger = new Mock<ILogger<ApiService>>();
}

// Note: Usually don't need to verify logging, just provide mock
// If needed, can verify specific log level was called
```

### QueueClient Mocking
```csharp
private readonly Mock<QueueClient> _mockQueueClient;

public ApiServiceTests()
{
    _mockQueueClient = new Mock<QueueClient>();
}

// Setup queue operations
_mockQueueClient
    .Setup(q => q.SendMessageAsync(It.IsAny<string>(), default, default, default))
    .ReturnsAsync(Mock.Of<Response<SendReceipt>>());

// Verify message was sent
_mockQueueClient.Verify(
    q => q.SendMessageAsync(
        It.Is<string>(msg => msg.Contains("user1")),
        default, default, default),
    Times.Once);
```

## TimeProvider Testing

### FakeTimeProvider Usage
**CRITICAL**: Use `FakeTimeProvider` instead of mocking `TimeProvider`

```csharp
using Microsoft.Extensions.Time.Testing;

public class DataAnalysisTests
{
    private readonly FakeTimeProvider _timeProvider;

    public DataAnalysisTests()
    {
        // Set fake time to specific date
        _timeProvider = new FakeTimeProvider();
        _timeProvider.SetUtcNow(new DateTimeOffset(2026, 1, 15, 10, 0, 0, TimeSpan.Zero));
    }

    [Fact]
    public async Task Test_WithSpecificDate()
    {
        var function = new DataAnalysis(

            _mockLogger.Object,
            _mockApiService.Object,
            _dataAnalyzer,
            _timeProvider,  // Pass FakeTimeProvider
            _mockQueueClient.Object);

        var result = await function.RunAsync(_mockHttpRequest.Object);
        
        // Test will use the fake date consistently
    }
}
```

### Advancing Time in Tests
```csharp
// Advance time forward
_timeProvider.Advance(TimeSpan.FromHours(1));

// Set to specific time
_timeProvider.SetUtcNow(new DateTimeOffset(2026, 2, 1, 0, 0, 0, TimeSpan.Zero));
```

## FluentAssertions Best Practices

### Collection Assertions
```csharp
result.Should().NotBeNull();
result.Should().HaveCount(2);
result.Should().ContainSingle();
result.Should().BeEmpty();

users.Should().Contain(u => u.Username == "user1");
users.Should().NotContain(u => u.Employer == "ExcludedCompany");

missingDays.Should().BeInAscendingOrder();
missingDays.Should().OnlyContain(d => d.DayOfWeek != DayOfWeek.Saturday);
```

### Object Assertions
```csharp
user.Should().NotBeNull();
user.Username.Should().Be("expected");
user.Id.Should().BePositive();

result.Should().BeOfType<OkObjectResult>();
result.Should().BeEquivalentTo(expected);
```

### String Assertions
```csharp
json.Should().NotBeNullOrEmpty();
json.Should().Contain("user1");
json.Should().StartWith("{");
```

### Exception Assertions
```csharp
Func<Task> act = async () => await service.GetUsersAsync();

await act.Should().ThrowAsync<HttpRequestException>();
await act.Should().ThrowAsync<ArgumentNullException>()
    .WithMessage("*username*");
```

## Test Data Management

### Creating Test Data
```csharp
// Use descriptive variable names
var users = new List<User>
{
    new User { Id = 1, Username = "user1", FirstName = "John", LastName = "Doe", Employer = "CompanyA" },
    new User { Id = 2, Username = "user2", FirstName = "Jane", LastName = "Smith", Employer = "CompanyB" }
};

// Use current date logic for date-sensitive tests
var now = new DateTime(2026, 1, 15);
var startOfMonth = new DateTime(now.Year, now.Month, 1);

```

### Test Data Builders (Optional Pattern)
```csharp
public class UserBuilder
{
    private int _id = 1;
    private string _username = "testuser";
    private string _employer = "TestCorp";

    public UserBuilder WithUsername(string username)
    {
        _username = username;
        return this;
    }

    public UserBuilder WithEmployer(string employer)
    {
        _employer = employer;
        return this;
    }

    public User Build() => new User
    {
        Id = _id,
        Username = _username,
        Employer = _employer
    };
}

// Usage
var user = new UserBuilder()
    .WithUsername("user1")
    .WithEmployer("CompanyA")
    .Build();
```

## Testing Async Code

### Async Test Methods
```csharp
[Fact]
public async Task MethodName_Scenario_Behavior()
{
    // Arrange
    var service = CreateService();

    // Act
    var result = await service.GetUsersAsync();

    // Assert
    result.Should().NotBeNull();
}
```

### Testing Multiple Async Calls
```csharp
[Fact]
public async Task Should_MakeMultipleCalls()
{
    // Arrange
    _mockApiService.Setup(api => api.GetUsersAsync())
        .ReturnsAsync(users);

    // Act
    var result1 = await service.GetUsersAsync();
    var result2 = await service.GetUsersAsync();

    // Assert
    _mockApiService.Verify(api => api.GetUsersAsync(), Times.Exactly(2));
}
```

## Testing Specific Scenarios

### Testing Caching Behavior
```csharp
[Fact]
public async Task MultipleCalls_ShouldCacheToken_WhenCalledMultipleTimes()
{
    // Arrange
    var callCount = 0;
    _mockHttpMessageHandler.Protected()
        .Setup<Task<HttpResponseMessage>>(/* ... */)
        .ReturnsAsync(() =>
        {
            callCount++;
            return new HttpResponseMessage { /* ... */ };
        });

    // Act
    await service.GetUsersAsync();
    await service.GetUsersAsync();
    await service.GetUsersAsync();

    // Assert
    callCount.Should().Be(1, "token should be cached after first call");
}
```

### Testing Date Logic
```csharp
[Fact]
public void GetMissingDays_ShouldExcludeWeekends_WhenCalculatingMissingDays()
{
    // Arrange
    var startOfMonth = new DateTime(2026, 1, 1); // Wednesday
    var endDate = new DateTime(2026, 1, 7); // Tuesday (includes first weekend)
    var data = new DataSet { entries = new List<Entry>() };

    // Act
    var missingDays = _analyzer.GetMissingDays(data, startOfMonth, endDate);

    // Assert
    missingDays.Should().NotBeEmpty();
    missingDays.Should().OnlyContain(d => 
        d.DayOfWeek != DayOfWeek.Saturday && 
        d.DayOfWeek != DayOfWeek.Sunday);
}
```

### Testing Filtering Logic
```csharp
[Fact]
public void FilterUsersByEmployer_ShouldExcludeSpecifiedEmployers()
{
    // Arrange
    var excludedEmployers = new[] { "CompanyA", "CompanyB" };
    var analyzer = new DataAnalyzer(excludedEmployers);
    var users = new List<User>
    {
        new User { Username = "user1", Employer = "CompanyA" },
        new User { Username = "user2", Employer = "CompanyC" },
        new User { Username = "user3", Employer = "CompanyB" }
    };

    // Act
    var filtered = analyzer.FilterUsersByEmployer(users);

    // Assert
    filtered.Should().ContainSingle();
    filtered.Should().Contain(u => u.Username == "user2");
}
```

### Testing HTTP Function Responses
```csharp
[Fact]
public async Task RunAsync_ShouldReturnOkResult_WithCorrectData()
{
    // Arrange
    _mockApiService.Setup(api => api.GetUsersAsync()).ReturnsAsync(users);
    var function = new DataAnalysis(/* dependencies */);

    // Act
    var result = await function.RunAsync(_mockHttpRequest.Object);

    // Assert
    result.Should().NotBeNull();
    result.HttpResponse.Should().BeOfType<OkObjectResult>();
    
    var okResult = result.HttpResponse as OkObjectResult;
    var response = okResult.Value;
    
    // Verify response properties using reflection or dynamic
    var responseType = response.GetType();
    var enqueuedCountProp = responseType.GetProperty("EnqueuedCount");
    var enqueuedCount = (int)enqueuedCountProp.GetValue(response);
    enqueuedCount.Should().Be(2);
}
```

## Theory Tests for Multiple Scenarios

### Using [Theory] with [InlineData]
```csharp
[Theory]
[InlineData("user1", true)]
[InlineData("user2", false)]
[InlineData("", false)]
public void Method_Should_HandleDifferentInputs(string username, bool expectedResult)
{
    // Arrange & Act
    var result = _service.ValidateUsername(username);

    // Assert
    result.Should().Be(expectedResult);
}
```

### Using [MemberData] for Complex Scenarios
```csharp
public static IEnumerable<object[]> DateRangeTestData =>
    new List<object[]>
    {
        new object[] { new DateTime(2026, 1, 1), new DateTime(2026, 1, 5), 3 }, // 3 weekdays
        new object[] { new DateTime(2026, 1, 4), new DateTime(2026, 1, 5), 0 }, // Weekend only
    };

[Theory]
[MemberData(nameof(DateRangeTestData))]
public void GetMissingDays_Should_CalculateCorrectly(DateTime start, DateTime end, int expectedCount)
{
    // Test implementation
}
```

## Test Isolation & Setup

### Constructor Setup
```csharp
public class ApiServiceTests
{
    private readonly Mock<HttpMessageHandler> _mockHttpMessageHandler;
    private readonly HttpClient _httpClient;
    private readonly IMemoryCache _memoryCache;
    private readonly Mock<ILogger<ApiService>> _mockLogger;

    public ApiServiceTests()
    {
        // Initialize fresh mocks for each test
        _mockHttpMessageHandler = new Mock<HttpMessageHandler>();
        _httpClient = new HttpClient(_mockHttpMessageHandler.Object)
        {
            BaseAddress = new Uri("https://api.test.com/")
        };
        _memoryCache = new MemoryCache(new MemoryCacheOptions());
        _mockLogger = new Mock<ILogger<ApiService>>();
    }
}
```

### Helper Methods for Common Setup
```csharp
private void SetupAuthResponse(AuthResponse authResponse)
{
    _mockHttpMessageHandler.Protected()
        .Setup<Task<HttpResponseMessage>>(/* ... */)
        .ReturnsAsync(new HttpResponseMessage
        {
            StatusCode = HttpStatusCode.OK,
            Content = new StringContent(JsonSerializer.Serialize(authResponse))
        });
}

private ApiService CreateService()
{
    return new ApiService(
        _httpClient,
        TestUsername,
        TestPassword,
        _memoryCache,
        _mockLogger.Object);
}
```

## Common Testing Pitfalls

### Avoid
❌ Testing implementation details instead of behavior
❌ Overly complex test setup (indicates design issue)
❌ Tests that depend on execution order
❌ Using `Thread.Sleep` or `Task.Delay` in tests
❌ Mocking `TimeProvider` (use `FakeTimeProvider` instead)
❌ Not verifying important mock interactions
❌ Tests with unclear names

### Do
✅ Test public interfaces and observable behavior
✅ Keep tests simple and focused (one concept per test)
✅ Make tests independent and isolated
✅ Use `FakeTimeProvider` for time-based tests
✅ Verify critical interactions with mocks
✅ Use descriptive test names
✅ Test edge cases and error paths

## Running Tests

### Command Line
```bash
# Run all tests
dotnet test

# Run tests with coverage
dotnet test --collect:"XPlat Code Coverage"

# Run specific test
dotnet test --filter "FullyQualifiedName~ApiServiceTests"

# Run tests in specific class
dotnet test --filter "FullyQualifiedName~DataAnalysisTests"
```

### Visual Studio / VS Code
- Use Test Explorer for running individual tests
- Enable live test discovery for immediate feedback
- Set breakpoints in tests for debugging

## Test Documentation

### XML Documentation for Test Classes
```csharp
/// <summary>
/// Unit tests for the data analysis logic.
/// These tests focus on the pure logic without any dependencies on APIs or HTTP.
/// </summary>
public class DataAnalysisTests
```

### Comments for Complex Test Logic
```csharp
[Fact]
public void ComplexScenario_Should_Work()
{
    // Find first few weekdays of the current month to ensure we have enough for testing
    var weekdays = new List<DateTime>();
    var date = new DateTime(currentYear, currentMonth, 1);
    while (weekdays.Count < 5 && date.Month == currentMonth)
    {
        if (date.DayOfWeek != DayOfWeek.Saturday && date.DayOfWeek != DayOfWeek.Sunday)
            weekdays.Add(date);
        date = date.AddDays(1);
    }
    
    // ... rest of test
}
```

## Continuous Improvement

- **Review test failures** thoroughly before fixing code
- **Refactor tests** when they become hard to maintain
- **Update tests** when requirements change
- **Add tests** for bugs before fixing them
- **Measure coverage** but prioritize meaningful tests over percentage

## References
- [xUnit Documentation](https://xunit.net/)
- [Moq Quickstart](https://github.com/moq/moq4/wiki/Quickstart)
- [FluentAssertions Documentation](https://fluentassertions.com/introduction)
- [Testing Best Practices](https://learn.microsoft.com/dotnet/core/testing/unit-testing-best-practices)
