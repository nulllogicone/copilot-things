# General Copilot Instructions

This file contains **high-level project guidelines** that apply across the entire codebase. For detailed instructions on specific areas, refer to the specialized instruction files in `.github/instructions/`.

## Specialized Instruction Files

- **[Infrastructure & CI/CD](instructions/infrastructure.instructions.md)** - Bicep templates, Azure resources, GitHub Actions workflows
- **[Application Code](instructions/application.instructions.md)** - Azure Functions, service layer, DI patterns, storage integration
- **[Testing](instructions/testing.instructions.md)** - xUnit, Moq, FluentAssertions, test patterns, mocking strategies
- **[Logging & Observability](instructions/observability.instructions.md)** - Structured logging, log levels, Application Insights, OpenTelemetry

## Project Overview

### Technology Stack
- **.NET 10.0** with isolated worker process model
- **Azure Functions v4** with Durable Functions for orchestration
- **Azure Storage** (Blobs and Queues) for state management
- **OpenTelemetry** with Azure Monitor for observability
- **Bicep** for Infrastructure as Code
- **GitHub Actions or Azure DevOps pipelines** for CI/CD automation

### Architecture Principles
- **Serverless-first**: Leverage Azure Functions for scalable, cost-effective compute
- **Dependency Injection**: All services use DI following patterns in Program.cs
- **Async by default**: All I/O operations use async/await
- **Testability**: Design with testing in mind using interfaces and abstractions
- **Observability**: Comprehensive structured logging and distributed tracing
- **Security**: Managed identities, Key Vault secrets, HTTPS only

## Code Quality Standards

### General Guidelines
- Follow **Azure Functions best practices** for serverless applications
- Ensure code is **robust for long-running tasks** and handles failures gracefully
- Implement **async/await** consistently for all I/O operations
- Enable **nullable reference types** (`<Nullable>enable</Nullable>`) and handle null cases explicitly
- Keep code **DRY** (Don't Repeat Yourself) - extract reusable logic into services
- Use **meaningful names** for variables, methods, and classes

### Code Organization
```
src/
├── ApplicationName/              # Specific application code 


infra/
├── main.bicep          # Main infrastructure orchestration
├── main.bicepparam     # Environment parameters
└── modules/            # Reusable Bicep modules

src/ApplicationName.Tests/
└── *Tests.cs           # Test files matching source structure
```

### Design Patterns
- **Function handlers**: Keep thin - delegate to service classes
- **Service layer**: Contains business logic, API clients, analyzers
- **Models**: Simple data structures in `Models/` directory
- **Dependency Injection**: Use primary constructors where appropriate
- **Interfaces**: Define for all services to enable testing and mocking

## Logging (Summary)

> **Detailed logging instructions**: See [observability.instructions.md](instructions/observability.instructions.md)

- Use **structured logging** with `ILogger<T>` and named placeholders
- Always inject loggers via DI, never create manually
- Use appropriate **log levels**: Information (normal flow), Warning (unexpected), Error (failures)
- Include **context** in all logs: user IDs, counts, operation names
- Log **function entry**, **API calls**, and **operation results**

```csharp
// Good example
_logger.LogInformation("Processed {Count} users, {FailedCount} failed", successCount, failedCount);
```

## Testing (Summary)

> **Detailed testing instructions**: See [testing.instructions.md](instructions/testing.instructions.md)

- **Every new feature requires tests** - preferably written alongside implementation (TDD)
- Use **xUnit** for test framework, **Moq** for mocking, **FluentAssertions** for assertions
- Use **FakeTimeProvider** for time-based tests (never mock TimeProvider)
- Follow **AAA pattern**: Arrange, Act, Assert
- Name tests: `MethodName_Scenario_ExpectedBehavior`
- Design services with **interfaces** for testability

## Azure Functions (Summary)

> **Detailed function patterns**: See [application.instructions.md](instructions/application.instructions.md)

### Key Rules
- **HTTP Functions**: Return proper status codes, validate input, use IActionResult
- **Queue Functions**: Idempotent processing, handle poison messages, sub-5-minute execution
- **Durable Functions**: Deterministic orchestrators, replay-safe, use context.CreateReplaySafeLogger
- **Storage**: Use keyed services for multiple clients, register as singletons

### Critical Patterns
- Use **TimeProvider** for dates/times (never `DateTime.Now` directly)
- Register **HttpClient** via typed client pattern
- Use **keyed services** for multiple storage clients: `[FromKeyedServices("queue-name")]`

## Error Handling

- Wrap **external API calls** in try-catch blocks with logging
- Use **specific exception types** for domain errors
- Provide **actionable error messages** for troubleshooting
- Implement **retry logic** with exponential backoff for transient failures
- Always log exceptions with context: `_logger.LogError(ex, "Failed to process user {UserId}", userId)`

## Configuration Management

- **Never commit secrets** to source control
- Store sensitive values in **Azure Key Vault** (production) or **User Secrets** (local)
- Use **environment variables** for runtime configuration
- Define config in `local.settings.json` for local development
- Document required keys in `local.settings.json.template`
- Reference Key Vault in Function App settings: `@Microsoft.KeyVault(VaultName=...;SecretName=...)`

## Documentation Requirements

### Code Documentation
- Add **XML comments** for public APIs and complex logic
- Document **business rules** and **assumptions** in code
- Include **examples** for non-obvious usage

### Project Documentation
- **Update README.md** when adding features or changing functionality
- Keep **Recent Updates** section current with significant changes
- Document **API endpoints**, **queue names**, **storage containers**, and **blob paths**
- Update **workflow documentation** when CI/CD changes

## Dependency Management

- Keep **NuGet packages up to date** with security patches
- Review **dependabot** alerts and update promptly
- Prefer **exact versions** over ranges for stability
- Test package updates thoroughly before merging
- Document **package purpose** when adding new dependencies

## Infrastructure (Summary)

> **Detailed infrastructure instructions**: See [infrastructure.instructions.md](instructions/infrastructure.instructions.md)

- Use **Bicep** for all Azure resources
- Follow **Azure naming conventions**: `{project}-{env}-{location}-func`, `{project}{env}{location}{sa}`
- Organize modules in `infra/modules/` directory
- Use **OIDC** for GitHub Actions authentication (no stored credentials)
- Use Service Connections in Azure DevOps with workload identity (no service principal secrets)
- Separate **validation** and **deployment** jobs in workflows
- Enable **diagnostics** and **HTTPS only** on all resources

## CI/CD Workflow

- **Two workflows**: Infrastructure (`deploy-infrastructure.yml`) and Application (`deploy-functionapp.yml`)
- **Path-based triggers**: `infra/**` for infrastructure, `src/**` for application
- **Test before deploy**: All tests must pass before deployment
- **Validate Bicep** before deployment: `az deployment group validate`
- Keep infrastructure and code changes in **separate PRs** when possible
- Use **environment-specific** parameters files for multi-environment support

## Security Principles

- Use **Managed Identities** for Azure resource authentication (no connection strings in code)
- Implement **RBAC** over access keys (Key Vault Secrets User role)
- Enable **HTTPS only** on all web-facing resources
- Set **minimum TLS 1.2** on storage and other services
- **Disable public access** on storage containers
- Store all secrets in **Key Vault** with appropriate access policies
- Use **OIDC/Workload Identity** for CI/CD (no service principal secrets)

## Specialized Agents

For focused tasks, use these custom agents:
- `@readme-specialist` - Documentation updates
- `@test-specialist` - Test coverage and quality
- `@implementation-planner` - Technical planning and specs

## When in Doubt

1. **Check the specialized instruction files** for detailed guidance
2. **Look at existing code** for patterns and conventions
3. **Prioritize testability** - if it's hard to test, refactor the design
4. **Log important operations** - future you will thank you during troubleshooting
5. **Ask before breaking changes** - discuss architecture changes before implementing

## Getting Help

- **Project README**: [README.md](../README.md) - Setup, architecture, features
- **GitHub/DevOps Issues**: Check existing issues or create new ones for bugs/features
- **Recent Updates**: [updates.md](../updates.md) - Recent changes and decisions
- **Application Insights**: Production logs and telemetry for troubleshooting