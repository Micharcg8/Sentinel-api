# 🛡️ SentinelAPI - Secure API Gateway

> A production-ready, intelligent API Gateway built with .NET 7, designed for security, scalability, and observability in cloud environments.

[![.NET](https://img.shields.io/badge/.NET-7.0-512BD4?logo=dotnet)](https://dotnet.microsoft.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![CI](https://github.com/Micharcg8/Sentinel-api/workflows/CI/badge.svg)](https://github.com/Micharcg8/Sentinel-api/actions)

---

## 🎯 Overview

**SentinelAPI** is a sophisticated **Secure API Gateway** that acts as an intelligent proxy layer for protecting backend microservices. It provides:

- 🔐 **Authentication & Authorization** (JWT, OAuth2, API Keys)
- ⚡ **Advanced Rate Limiting** (per IP, API Key, endpoint)
- 🤖 **AI-Powered Threat Detection** (LLM-based request analysis)
- 📊 **Real-time Observability** (structured logging, metrics, correlation IDs)
- 🛡️ **OWASP Top 10 Mitigations**
- ☁️ **Cloud-Native Design** (AWS ECS, Terraform, Docker)

---

## 🏗️ Architecture

SentinelAPI follows **Clean Architecture** principles with clear separation of concerns:

```
┌─────────────────────────────────────────────────────┐
│               Presentation Layer (API)              │
│  Controllers │ Middlewares │ Filters │ Health      │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│            Application Layer (Use Cases)            │
│  Authentication │ Authorization │ Request Analysis │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│              Domain Layer (Business Logic)          │
│  Entities │ Value Objects │ Business Rules         │
└─────────────────────┬───────────────────────────────┘
                      │
┌─────────────────────▼───────────────────────────────┐
│           Infrastructure Layer                      │
│  PostgreSQL │ Redis │ JWT │ LLM Client │ Metrics   │
└─────────────────────────────────────────────────────┘
```

### Key Design Decisions

- **Hexagonal Architecture**: Domain-centric with ports & adapters
- **CQRS-ready**: Separated read/write concerns
- **Dependency Injection**: Constructor injection with IoC container
- **Strategy Pattern**: Pluggable request analyzers
- **Repository Pattern**: Data access abstraction

---

## 🚀 Features

### 🔐 Security

- **Multi-layer Authentication**
  - JWT (Access + Refresh tokens)
  - OAuth2 Client Credentials flow
  - Rotatable API Keys with scopes
- **Rate Limiting**
  - Configurable per endpoint, IP, or API Key
  - Distributed rate limiting with Redis
- **Request Validation**
  - Payload schema validation
  - Header inspection
  - SQL/NoSQL injection detection

### 🤖 AI-Powered Analysis

- **Intelligent Request Classification**
  - Normal | Suspicious | Malicious
  - Pattern recognition (frequency, anomalies)
  - LLM-based contextual analysis
- **Automated Alerting**
  - Real-time threat notifications
  - Configurable severity levels

### 📊 Observability

- **Structured Logging** (Serilog)
- **Correlation IDs** for distributed tracing
- **Metrics** (requests/sec, errors, blocks)
- **Health Checks** (liveness & readiness probes)

---

## 🛠️ Tech Stack

| Category          | Technology                          |
|-------------------|-------------------------------------|
| **Runtime**       | .NET 7                              |
| **Framework**     | ASP.NET Core                        |
| **Database**      | PostgreSQL 16                       |
| **Cache**         | Redis 7                             |
| **AI/LLM**        | OpenAI-compatible APIs              |
| **Cloud**         | AWS (ECS Fargate, ALB, RDS, ElastiCache) |
| **IaC**           | Terraform                           |
| **CI/CD**         | GitHub Actions                      |
| **Testing**       | xUnit, Moq, FluentAssertions        |
| **Monitoring**    | Serilog, Prometheus-ready metrics   |

---

## 📦 Project Structure

```
src/
├── SentinelAPI.API/              # Web API (entry point)
├── SentinelAPI.Application/       # Use cases & orchestration
├── SentinelAPI.Domain/            # Business logic (framework-agnostic)
└── SentinelAPI.Infrastructure/    # External concerns (DB, cache, AI)

tests/
├── SentinelAPI.UnitTests/         # Unit tests (70%+ coverage)
├── SentinelAPI.IntegrationTests/  # Integration tests
└── SentinelAPI.SecurityTests/     # Security-focused tests

deployment/
├── terraform/                     # Infrastructure as Code
└── docker/                        # Containerization
```

---

## 🚦 Getting Started

### Prerequisites

- .NET 7 SDK
- Docker & Docker Compose
- PostgreSQL 16
- Redis 7

### Local Development

```bash
# Clone the repository
git clone https://github.com/Micharcg8/Sentinel-api.git
cd Sentinel-api

# Restore dependencies
dotnet restore

# Start infrastructure (PostgreSQL + Redis)
docker-compose up -d

# Run migrations
dotnet ef database update --project src/SentinelAPI.Infrastructure

# Run the API
dotnet run --project src/SentinelAPI.API

# The API will be available at https://localhost:5001
```

### Running Tests

```bash
# Run all tests
dotnet test

# Run with coverage
dotnet test /p:CollectCoverage=true /p:CoverletOutputFormat=opencover
```

---

## 📡 API Usage Examples

### 1. Authenticate (Get JWT)

```bash
POST /api/v1/auth/login
Content-Type: application/json

{
  "clientId": "your-client-id",
  "clientSecret": "your-client-secret"
}
```

**Response:**
```json
{
  "accessToken": "eyJhbGc...",
  "refreshToken": "eyJhbGc...",
  "expiresIn": 3600
}
```

### 2. Protected Request with API Key

```bash
GET /api/v1/protected/resource
X-API-Key: your-api-key
```

### 3. Request Analysis

```bash
POST /api/v1/analyze
Authorization: Bearer {token}
Content-Type: application/json

{
  "requestData": {
    "method": "POST",
    "path": "/api/users",
    "headers": { "User-Agent": "..." },
    "body": "{...}"
  }
}
```

**Response:**
```json
{
  "classification": "normal",
  "confidence": 0.95,
  "reason": "Request matches expected patterns",
  "correlationId": "abc-123-def"
}
```

---

## 🌩️ Deployment

### AWS ECS (Fargate)

```bash
cd deployment/terraform/environments/prod
terraform init
terraform plan
terraform apply
```

### Docker

```bash
docker build -t sentinel-api:latest -f deployment/docker/Dockerfile .
docker run -p 8080:80 sentinel-api:latest
```

---

## 🔒 Security Considerations

### Threats Mitigated

| Threat                  | Mitigation                          |
|-------------------------|-------------------------------------|
| **Injection**           | Input validation, parameterized queries |
| **Broken Auth**         | JWT with short expiry, refresh tokens |
| **Sensitive Data**      | Encryption at rest & in transit    |
| **XXE**                 | Disabled XML external entities     |
| **Broken Access Ctrl**  | Scope-based authorization          |
| **Security Misconfig**  | Secure defaults, principle of least privilege |
| **XSS**                 | Content-Type enforcement, output encoding |
| **Insecure Deserialization** | Schema validation before deserializing |
| **Components with Known Vulns** | Automated dependency scanning |
| **Insufficient Logging** | Structured logging with correlation IDs |

### Secrets Management

- Environment variables for local development
- AWS Secrets Manager for production
- Never commit secrets to git (enforced by pre-commit hooks)

---

## 📈 Performance & Scalability

- **Horizontal Scaling**: Stateless design, auto-scaling groups
- **Caching Strategy**: Redis for rate limiting and frequently accessed data
- **Connection Pooling**: Optimized database connections
- **Async/Await**: Non-blocking I/O throughout

---

## 🧪 Testing Strategy

- **Unit Tests**: Domain logic, use cases (70%+ coverage)
- **Integration Tests**: API endpoints, database interactions
- **Security Tests**: OWASP ZAP, penetration testing scenarios
- **Load Tests**: k6 scripts for performance benchmarking

---

## 📚 Documentation

- [Architecture Decisions](docs/architecture/decisions.md)
- [Threat Model](docs/architecture/threat-model.md)
- [API Specification](docs/api/openapi.yaml)
- [Contributing Guide](CONTRIBUTING.md)

---

## 🤝 Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on:

- Conventional Commits format
- Branch naming conventions
- PR guidelines
- Code review process

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👤 Author

**Michael Castro**  
Staff Backend Cloud Engineer  
🐙 [GitHub](https://github.com/Micharcg8)

---

## 🙏 Acknowledgments

- Clean Architecture by Robert C. Martin
- OWASP guidelines
- .NET community best practices

---

**⚡ Built with .NET 7 for production-grade cloud environments**
