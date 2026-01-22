# Contributing to SentinelAPI

Thank you for your interest in contributing to SentinelAPI! This document provides guidelines and instructions for contributing.

## 📋 Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Commit Guidelines](#commit-guidelines)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Requirements](#testing-requirements)

---

## 🤝 Code of Conduct

This project follows a professional code of conduct. Please be respectful and constructive in all interactions.

---

## 🚀 Getting Started

### 1. Fork and Clone

```bash
# Fork the repository on GitHub
# Clone your fork
git clone https://github.com/YOUR_USERNAME/Sentinel-api.git
cd Sentinel-api
```

### 2. Setup Development Environment

```bash
# Restore dependencies
dotnet restore

# Run tests to ensure everything works
dotnet test
```

### 3. Create a Branch

```bash
# Create a feature branch
git checkout -b feature/your-feature-name

# Or a fix branch
git checkout -b fix/issue-description
```

---

## 🔄 Development Workflow

### Branch Naming Conventions

- `feature/description` - New features
- `fix/description` - Bug fixes
- `refactor/description` - Code refactoring
- `docs/description` - Documentation updates
- `test/description` - Test additions or modifications
- `chore/description` - Maintenance tasks

### Example:
```bash
feature/add-oauth2-support
fix/rate-limiting-redis-connection
refactor/clean-architecture-improvements
docs/update-api-examples
test/add-security-tests
chore/update-dependencies
```

---

## 📝 Commit Guidelines

We follow **Conventional Commits** specification for clear and semantic commit history.

### Commit Message Format

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Types

- **feat**: New feature
- **fix**: Bug fix
- **refactor**: Code refactoring (no functional changes)
- **test**: Adding or updating tests
- **docs**: Documentation changes
- **chore**: Maintenance tasks (dependencies, configs, etc.)
- **perf**: Performance improvements
- **style**: Code style changes (formatting, missing semicolons, etc.)
- **ci**: CI/CD pipeline changes

### Scopes (optional but recommended)

- `api` - API layer changes
- `domain` - Domain layer changes
- `application` - Application layer changes
- `infrastructure` - Infrastructure layer changes
- `security` - Security-related changes
- `auth` - Authentication/Authorization
- `rate-limiting` - Rate limiting features
- `ai` - AI/LLM integration
- `tests` - Test-related changes
- `docs` - Documentation

### Examples

```bash
# Good commits
feat(auth): add JWT refresh token support
fix(rate-limiting): resolve Redis connection pool exhaustion
refactor(domain): extract value objects from entities
test(security): add OWASP Top 10 vulnerability tests
docs(api): update authentication endpoint examples
chore(deps): update .NET dependencies to latest versions

# Bad commits
update code
fix bug
WIP
asdfasdf
```

### Commit Message Rules

1. **Subject line**:
   - Use imperative mood ("add" not "added" or "adds")
   - Don't capitalize first letter
   - No period at the end
   - Max 50 characters

2. **Body** (optional):
   - Explain what and why, not how
   - Wrap at 72 characters
   - Separate from subject with blank line

3. **Footer** (optional):
   - Reference issues: `Closes #123` or `Fixes #456`
   - Breaking changes: `BREAKING CHANGE: description`

### Complete Example

```
feat(auth): add OAuth2 client credentials flow

Implement OAuth2 client credentials grant type to support
machine-to-machine authentication. This allows backend services
to authenticate without user interaction.

Changes:
- Add OAuth2 token endpoint
- Implement client validation
- Add scope-based authorization
- Update authentication middleware

Closes #45
```

---

## 🔀 Pull Request Process

### Before Creating a PR

1. **Update your branch**:
   ```bash
   git checkout main
   git pull origin main
   git checkout your-branch
   git rebase main
   ```

2. **Run all tests**:
   ```bash
   dotnet test
   ```

3. **Check code quality**:
   ```bash
   dotnet format
   ```

4. **Ensure coverage** (minimum 70%):
   ```bash
   dotnet test /p:CollectCoverage=true
   ```

### Creating the PR

1. **Title**: Follow conventional commit format
   ```
   feat(auth): add OAuth2 support
   ```

2. **Description**: Use this template

   ```markdown
   ## Description
   Brief description of changes

   ## Type of Change
   - [ ] Bug fix
   - [ ] New feature
   - [ ] Breaking change
   - [ ] Documentation update

   ## Changes Made
   - List specific changes
   - Be detailed but concise

   ## Testing
   - [ ] Unit tests pass
   - [ ] Integration tests pass
   - [ ] Manual testing completed

   ## Checklist
   - [ ] Code follows project style guidelines
   - [ ] Self-review completed
   - [ ] Comments added for complex code
   - [ ] Documentation updated
   - [ ] No new warnings generated
   - [ ] Tests added/updated
   - [ ] All tests passing

   ## Related Issues
   Closes #123
   ```

3. **Request Review**: Assign reviewers and wait for approval

### PR Review Process

- All PRs require at least one approval
- Address all review comments
- Keep discussions focused and professional
- Be open to feedback and suggestions

---

## 💻 Coding Standards

### General Principles

- **SOLID principles**
- **Clean Code** (meaningful names, small functions, single responsibility)
- **DRY** (Don't Repeat Yourself)
- **KISS** (Keep It Simple, Stupid)
- **YAGNI** (You Aren't Gonna Need It)

### C# Specific

1. **Naming Conventions**:
   ```csharp
   // Classes, methods, properties: PascalCase
   public class ApiKeyValidator { }
   public string ClientId { get; set; }
   public void ValidateRequest() { }

   // Interfaces: I prefix
   public interface IAuthService { }

   // Private fields: _camelCase
   private readonly ILogger _logger;

   // Parameters, local variables: camelCase
   public void ProcessRequest(string requestId) { }
   ```

2. **File Organization**:
   - One class per file
   - File name matches class name
   - Organize using statements (System first)

3. **Code Style**:
   ```csharp
   // Use file-scoped namespaces (.NET 6+)
   namespace SentinelAPI.Domain.Entities;

   // Use expression-bodied members when appropriate
   public string FullName => $"{FirstName} {LastName}";

   // Use var when type is obvious
   var service = new AuthService();

   // Use explicit type when not obvious
   IAuthService service = GetAuthService();
   ```

4. **Async/Await**:
   - Always use async/await for I/O operations
   - Add `Async` suffix to async methods
   - Use `ConfigureAwait(false)` in library code

   ```csharp
   public async Task<User> GetUserAsync(string id)
   {
       return await _repository.FindAsync(id).ConfigureAwait(false);
   }
   ```

5. **Error Handling**:
   ```csharp
   // Use specific exceptions
   throw new ArgumentNullException(nameof(userId));

   // Create domain exceptions
   throw new InvalidApiKeyException("API key is expired");

   // Don't swallow exceptions
   // Bad
   catch (Exception) { }

   // Good
   catch (Exception ex)
   {
       _logger.LogError(ex, "Failed to process request");
       throw;
   }
   ```

---

## 🧪 Testing Requirements

### Test Coverage

- **Minimum coverage**: 70%
- **Unit tests**: All business logic
- **Integration tests**: API endpoints, database operations
- **Security tests**: Authentication, authorization, input validation

### Test Structure

```csharp
// Use AAA pattern: Arrange, Act, Assert
[Fact]
public async Task AuthenticateUser_WithValidCredentials_ReturnsToken()
{
    // Arrange
    var service = new AuthService(_mockRepository.Object);
    var credentials = new LoginRequest { /* ... */ };

    // Act
    var result = await service.AuthenticateAsync(credentials);

    // Assert
    Assert.NotNull(result.AccessToken);
    Assert.True(result.ExpiresIn > 0);
}
```

### Test Naming

```
MethodName_Scenario_ExpectedBehavior
```

Examples:
```csharp
ValidateApiKey_WithExpiredKey_ThrowsException()
RateLimiter_WhenLimitExceeded_ReturnsTrue()
CreateUser_WithValidData_SavesToDatabase()
```

---

## 🔍 Code Review Checklist

### For Authors

- [ ] Code is self-explanatory
- [ ] Complex logic has comments
- [ ] No hardcoded values (use configuration)
- [ ] No commented-out code
- [ ] Error messages are clear and actionable
- [ ] Security considerations addressed
- [ ] Performance implications considered

### For Reviewers

- [ ] Code follows project architecture
- [ ] Business logic in appropriate layer
- [ ] Tests cover new functionality
- [ ] No security vulnerabilities introduced
- [ ] Error handling is appropriate
- [ ] Performance is acceptable
- [ ] Documentation is updated

---

## 🆘 Getting Help

- **Questions**: Open a GitHub Discussion
- **Bugs**: Create a GitHub Issue
- **Features**: Create a GitHub Issue with feature template

---

## 📄 License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to SentinelAPI! 🎉
