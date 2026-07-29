# Flow OverStack

**Flow OverStack** is a modular, microservice-based Q&A platform inspired by Stack Overflow. It is built with **C# / .NET**, follows **Clean Architecture** and **SOLID** principles, and lets each service be developed, tested, and deployed independently. A single **Apollo Federation v2** gateway stitches the individual GraphQL subgraphs into one unified API for clients.

### Quality Gates

**UserService**
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_UserService&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_UserService)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_UserService&metric=coverage)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_UserService)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_UserService&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_UserService)

**QuestionService**
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_QuestionService&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_QuestionService)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_QuestionService&metric=coverage)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_QuestionService)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_QuestionService&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_QuestionService)

**AnswerService**
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_AnswerService&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_AnswerService)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_AnswerService&metric=coverage)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_AnswerService)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_AnswerService&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_AnswerService)

**NotificationService**
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_NotificationService&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_NotificationService)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_NotificationService&metric=coverage)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_NotificationService)
[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=flow-OverStack_NotificationService&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=flow-OverStack_NotificationService)

---

## Table of Contents

- [Overview](#overview)
- [Services](#services)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [🚀 Quick Start a ready-made API](#-quick-start-a-ready-made-api)
- [Development](#development)
- [API Endpoints](#api-endpoints)
- [Testing](#testing)
- [Observability](#observability)
- [License](#license)

---

## Overview

The platform is split into focused microservices, each owning its data and business logic, plus a federated gateway that exposes a single GraphQL endpoint. Services communicate synchronously over **gRPC** for direct queries and asynchronously over **Kafka + MassTransit** (with the **Outbox pattern**) for reliable, exactly-once event delivery. **NotificationService** consumes these domain events and pushes real-time notifications to clients over **SignalR**. **Keycloak** provides OAuth2 / OIDC authentication and role management, and **Redis** is used as a caching layer across services.

Full system design on Miro: [Application Structure Board](https://miro.com/app/board/uXjVLx6YYx4=/?share_link_id=993967197754).

---

## Services

| Service | Responsibility | Stack | Repository |
|---------|----------------|-------|------------|
| **UserService** | User accounts, authentication, roles and identity management via Keycloak. | .NET 10, REST, GraphQL, gRPC | [UserService](https://github.com/flow-OverStack/UserService) |
| **QuestionService** | Questions, tags, views and votes; creation, editing, retrieval and moderation. | .NET 10, REST, GraphQL, gRPC | [QuestionService](https://github.com/flow-OverStack/QuestionService) |
| **AnswerService** | Answers to questions: creation, editing, deletion, acceptance and voting. | .NET 10, REST, GraphQL, gRPC clients | [AnswerService](https://github.com/flow-OverStack/AnswerService) |
| **NotificationService** | Consumes domain events (votes, answers, comments, …) from the other services and delivers real-time notifications, plus notification history. | .NET 10, REST, SignalR | [NotificationService](https://github.com/flow-OverStack/NotificationService) |
| **Apollo Gateway** | Unified GraphQL API gateway; composes subgraph schemas into one federated supergraph. | Node.js, TypeScript, Apollo Federation v2 | [ApolloGateway](https://github.com/flow-OverStack/ApolloGateway) |

---

## Architecture

```mermaid
flowchart LR
    Client[Web Client / React] --> GW[Apollo Federation v2 Gateway]
    Client <-->|SignalR| NS[NotificationService]

    GW --> US[UserService]
    GW --> QS[QuestionService]
    GW --> AS[AnswerService]

    US <--> KC[Keycloak\nOAuth2 / OIDC]
    QS -.->|JWT validation| KC
    AS -.->|JWT validation| KC
    NS -.->|JWT validation| KC

    US <-->|Kafka + MassTransit\nOutbox pattern| QS
    QS <-->|Kafka + MassTransit\nOutbox pattern| AS
    US <-->|Kafka + MassTransit\nOutbox pattern| AS

    US -->|Kafka events| NS
    QS -->|Kafka events| NS
    AS -->|Kafka events| NS

    AS -->|gRPC| US
    AS -->|gRPC| QS
    QS -->|gRPC| US

    US --> PG[(PostgreSQL)]
    QS --> PG2[(PostgreSQL)]
    AS --> PG3[(PostgreSQL)]
    NS --> PG4[(PostgreSQL)]

    US --> RD[(Redis)]
    QS --> RD2[(Redis)]
    AS --> RD3[(Redis)]
    NS --> RD4[(Redis)]
```

Each service is built around **Clean Architecture** with four layers — **Domain**, **Application**, **Infrastructure**, and **Presentation** — allowing independent deployment and clear separation of concerns.

---

## Tech Stack

**Core**
- **.NET 10 & C#** — core framework and language
- **ASP.NET Core** — HTTP APIs

**Data & Messaging**
- **Entity Framework Core + PostgreSQL** — data access (Repository & Unit of Work patterns)
- **Kafka + MassTransit** — asynchronous, fault-tolerant inter-service messaging
- **Outbox pattern** — reliable, exactly-once event delivery with ACID guarantees
- **Redis** — a dedicated caching instance per service, with short-lived entity caching and negative (null) caching

**APIs**
- **REST** (ASP.NET Core + Swagger)
- **GraphQL** (Hot Chocolate) with pagination, filtering and sorting
- **gRPC** — high-performance inter-service RPC
- **SignalR** — real-time notification push (NotificationService)
- **Apollo Federation v2** — unified supergraph

**Auth**
- **Keycloak** — OAuth2 / OpenID Connect identity provider, JWT and role management

**Patterns & Practices**
- Clean Architecture, SOLID, Clean Code
- Decorator (caching), Outbox, Repository, Unit of Work, CQRS

**Background Jobs & Resilience**
- **Hangfire** and ASP.NET Core hosted services
- Standard .NET resilience handlers — retries, circuit breaker, timeout, kill switch

**Observability**
- **OpenTelemetry + Logstash** — traces, logs and metrics
- **Jaeger, Prometheus, ELK (Elasticsearch, Logstash, Kibana), Grafana, Aspire** dashboards
- Health checks

**Quality & CI/CD**
- **xUnit & Coverlet** — unit and functional tests (~90% coverage)
- **SonarQube / SonarCloud & Qodana** — static analysis and coverage
- **Docker** and **GitHub Actions** — containerization and CI/CD

---

## 🚀 Quick Start a ready-made API

This spins up the whole platform locally with Docker. Services must be started **in order**, because each one depends on the common infrastructure (Kafka, Keycloak, etc.) brought up by UserService and on the services before it.

### Prerequisites

- [Docker Desktop](https://www.docker.com/)
- [Node.js and npm](https://nodejs.org/) and the [Rover CLI](https://www.apollographql.com/docs/rover/getting-started) (for the gateway)

### 1. UserService (starts common infrastructure)

1. Copy [`docker-compose.yml`](https://github.com/flow-OverStack/UserService/blob/master/docker-compose.yml) and [`docker-compose.common.yml`](https://github.com/flow-OverStack/UserService/blob/master/docker-compose.common.yml) into one directory.
2. Copy (and reconfigure if needed) [`logstash.conf`](https://github.com/flow-OverStack/UserService/blob/master/logstash.conf) and [`prometheus.yml`](https://github.com/flow-OverStack/UserService/blob/master/prometheus.yml) into the same directory.
3. Create a `.env` file:
   ```env
   USERS_DB_PASSWORD=db_password
   PGADMIN_EMAIL=pg_email@email.com
   PGADMIN_PASSWORD=pg_password
   KC_BOOTSTRAP_ADMIN_USERNAME=kc_admin_username
   KC_BOOTSTRAP_ADMIN_PASSWORD=kc_admin_password
   KC_DB_USERNAME=kc_username
   KC_DB_PASSWORD=kc_password
   KC_ADMIN_TOKEN=kc_token
   GF_SECURITY_ADMIN_USER=gf_user
   GF_SECURITY_ADMIN_PASSWORD=gf_password
   REDIS_PASSWORD=redis_password
   ```
4. Apply EF Core migrations on first run (or after updating migrations):

   **Option A — Automatic ✅ Recommended for Quick Start**
   Temporarily add `ASPNETCORE_ENVIRONMENT: Development` to the `user-service` environment in `docker-compose.yml`; migrations are applied automatically on startup.
   > ⚠️ After the first run, remove `ASPNETCORE_ENVIRONMENT: Development` and restart the container.

   **Option B — Manual SQL script (Production)**
   Generate a SQL script with `dotnet ef migrations script` and apply it to the database manually ([production approach](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/applying?tabs=dotnet-core-cli#sql-scripts)).
5. Start the services:
   ```bash
   docker-compose -p flowoverstack -f docker-compose.common.yml up -d
   docker-compose -p userservice -f docker-compose.yml up -d
   ```
6. Configure Keycloak with the provided [configuration](https://docs.google.com/document/d/1LTFL4mZwN1-Y8lZyZLealjHX2HKZkry9yW52EQIAQcg/edit?usp=sharing), pass the admin token into `.env`, and restart the `user-service` container.

### 2. QuestionService

1. Copy [`docker-compose.yml`](https://github.com/flow-OverStack/QuestionService/blob/master/docker-compose.yml) and (if needed) [`logstash.conf`](https://github.com/flow-OverStack/QuestionService/blob/master/logstash.conf) into a directory.
2. Create a `.env` file:
   ```env
   QUESTION_DB_PASSWORD=db_password
   REDIS_PASSWORD=redis_password
   ```
3. Apply migrations (same Option A / Option B approach as above, for the `question-service` container).
4. Start the service:
   ```bash
   docker-compose -p questionservice -f docker-compose.yml up -d
   ```

### 3. AnswerService

1. Copy [`docker-compose.yaml`](https://github.com/flow-OverStack/AnswerService/blob/master/docker-compose.yaml) and (if needed) [`logstash.conf`](https://github.com/flow-OverStack/AnswerService/blob/master/logstash.conf) into a directory.
2. Create a `.env` file:
   ```env
   ANSWER_DB_PASSWORD=db_password
   REDIS_PASSWORD=redis_password
   ```
3. Apply migrations (same Option A / Option B approach as above, for the `answer-service` container).
4. Start the service:
   ```bash
   docker-compose -p answerservice -f docker-compose.yaml up -d
   ```

### 4. NotificationService

1. Copy [`docker-compose.yaml`](https://github.com/flow-OverStack/NotificationService/blob/master/docker-compose.yaml) and (if needed) [`logstash.conf`](https://github.com/flow-OverStack/NotificationService/blob/master/logstash.conf) into a directory.
2. Create a `.env` file:
   ```env
   NOTIFICATION_DB_PASSWORD=db_password
   REDIS_PASSWORD=redis_password
   ```
3. Apply migrations (same Option A / Option B approach as above, for the `notification-service` container).
4. Start the service:
   ```bash
   docker-compose -p notificationservice -f docker-compose.yaml up -d
   ```

### 5. Apollo Gateway

1. Clone the repo and install dependencies:
   ```bash
   npm install
   ```
2. Configure the URLs of the federated services in `supergraph.yaml`.
3. Accept the Federation 2 ELV2 license and compose the supergraph:
   ```bash
   export APOLLO_ELV2_LICENSE=accept
   rover supergraph compose --config supergraph.yaml > supergraph.graphql
   ```
4. Start the gateway:
   ```bash
   npm start
   ```

The unified GraphQL endpoint is then available at **http://localhost:5000/graphql**.

---

## Development

Each service can also be run directly from source. See the per-service "Getting Started for developers" sections for `appsettings.json` / .NET User Secrets configuration (connection strings, Redis, Keycloak, gRPC hosts):

- [UserService — developer setup](https://github.com/flow-OverStack/UserService#getting-started-for-developers)
- [QuestionService — developer setup](https://github.com/flow-OverStack/QuestionService#getting-started-for-developers)
- [AnswerService — developer setup](https://github.com/flow-OverStack/AnswerService#getting-started-for-developers)
- [NotificationService — developer setup](https://github.com/flow-OverStack/NotificationService#getting-started-for-developers)
- [Apollo Gateway — getting started](https://github.com/flow-OverStack/ApolloGateway#getting-started)

Typical flow: start UserService first (it brings up the shared infrastructure), then QuestionService, then AnswerService, then NotificationService, then the gateway.

```bash
cd <Service>.Api
dotnet run
```

---

## API Endpoints

Default local endpoints:

| Service | REST API & Swagger | GraphQL | gRPC |
|---------|--------------------|---------|------|
| **UserService** | https://localhost:7163/swagger/v1/swagger.json | https://localhost:7163/graphql | https://localhost:7163 · http://localhost:5044 |
| **QuestionService** | https://localhost:7067/swagger/v1/swagger.json | https://localhost:7067/graphql | — |
| **AnswerService** | https://localhost:7216/swagger/v1/swagger.json | https://localhost:7216/graphql | — |
| **NotificationService** | https://localhost:7233/swagger/v1/swagger.json | — | — |
| **Apollo Gateway** | — | http://localhost:5000/graphql | — |

NotificationService's SignalR hub is at `https://localhost:7233/hubs/notifications`.

Clients should target the **Apollo Gateway** endpoint, which federates the individual subgraphs.

---

## Testing

Each .NET service ships with unit and functional tests:

```bash
cd <Service>.Tests
dotnet test --filter Category=Functional
dotnet test --filter Category=Unit
```

Quality gates are enforced with **SonarCloud** and **Qodana**, with a maintained coverage of ~90%.

---

## Observability

The platform emits traces, logs, and metrics via **OpenTelemetry** and **Logstash**, exported to the **Aspire dashboard**, **Jaeger**, **Elasticsearch**, and **Prometheus**, with dashboards in **Grafana**, **Kibana**, and **Aspire**. Every service also exposes **health check** endpoints for availability and dependency monitoring.

---

## License

All services are licensed under the **MIT License**. See each repository's `LICENSE` file for details.

## Contact

For questions or suggestions, open an issue in the relevant repository.
- GitHub: [flow-OverStack](https://github.com/flow-OverStack)
- Author: [Marat Kovalenko](https://www.linkedin.com/in/marat-kovalenko)
