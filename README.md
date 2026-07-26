# Bank Monorepo

A Go monorepo for a banking platform. The system consists of an HTTP API, two
gRPC services, and shared Protocol Buffers contracts. PostgreSQL, Redis, and
Kafka provide the local infrastructure.

## Monorepo Components

| Directory | Purpose | Interface |
|---|---|---|
| [`Bank-backend`](./Bank-backend) | Public API and banking operation orchestration | HTTP/REST, Docker port `18080` |
| [`Bank-repository-service`](./Bank-repository-service) | Users, accounts, cards, credits, deposits, and currencies | gRPC, port `50052` |
| [`Bank-exhange-rate-service`](./Bank-exhange-rate-service) | Exchange-rate retrieval and caching | gRPC, port `50053` in the shared stack |
| [`Bank-proto`](./Bank-proto) | `.proto` contracts and generated Go code | Go module |

> The directory name `Bank-exhange-rate-service` uses `exhange` instead of
> `exchange`. This is the current module name. Do not rename it without also
> updating every related configuration and source-code path.

## Architecture

```text
Client
   |
   | HTTP/JSON
   v
Bank-backend
   |
   +---- gRPC ----> Bank-repository-service
   |                    |
   |                    +---- PostgreSQL
   |                    +---- Redis
   |                    `---- Kafka (domain events)
   |
   +---- gRPC ----> Bank-exhange-rate-service
   |                    |
   |                    +---- Monobank API
   |                    +---- Redis
   |                    `---- Kafka
   |
   `---- Kafka (HTTP audit events)
```

Synchronous client requests enter through the backend REST API. The backend
delegates persistence and exchange-rate operations to the corresponding gRPC
services. Kafka carries asynchronous audit and domain events.

## Technology Stack

- Go `1.25.5` (`Bank-proto` declares Go `1.25.0`);
- Gin and Swagger/OpenAPI;
- gRPC and Protocol Buffers;
- PostgreSQL 16;
- Redis 7;
- Apache Kafka in KRaft mode;
- Docker, Docker Compose, and Kubernetes;
- GoMock, Testify, Postman, and Newman.

## Requirements

The complete environment requires:

- Git;
- Docker Engine or Docker Desktop;
- Docker Compose v2.

Local development without Docker also requires:

- Go 1.25.5 or a compatible newer version;
- GNU Make, optionally;
- `protoc` and its Go plugins only when regenerating protobuf code;
- Node.js and `npx` only for the Postman/Newman tests.

## Getting the Project

All services must be obtained together with this monorepo. Do not copy code
between services manually or reference local files from another service through
direct imports. External code must come from a separately downloaded repository
and be consumed through its Go module.

```bash
git clone <MONOREPO_URL>
cd Bank-monorepo
```

After cloning, the repository root must contain all four directories listed in
the Monorepo Components section.

## Quick Start with Docker

The complete local stack is defined in
`Bank-backend/docker/docker-compose.yml`. Run the following command from the
monorepo root:

```bash
docker compose -f Bank-backend/docker/docker-compose.yml up -d --build --wait
```

Check the container status:

```bash
docker compose -f Bank-backend/docker/docker-compose.yml ps
```

Follow the logs:

```bash
docker compose -f Bank-backend/docker/docker-compose.yml logs -f
```

Stop the stack while preserving data in Docker volumes:

```bash
docker compose -f Bank-backend/docker/docker-compose.yml down
```

Stop the stack and delete its volumes:

```bash
docker compose -f Bank-backend/docker/docker-compose.yml down -v
```

The command with `-v` deletes the local PostgreSQL, Redis, and Kafka data that
belongs to this Compose project.

## Available Endpoints

After starting the complete Docker stack:

| Component | Address |
|---|---|
| REST API | `http://localhost:18080` |
| Health check | `http://localhost:18080/health` |
| Swagger UI | `http://localhost:18080/swagger/index.html` |
| Kafka broker 1 | `localhost:39092` |
| Kafka broker 2 | `localhost:39093` |
| Kafka broker 3 | `localhost:39094` |

The business API base path is:

```text
/api/v1
```

The API covers users, accounts, cards, credits, deposits, currencies, and
exchange rates. The complete route list is available through Swagger UI.

## Configuration

Each executable service provides its own environment template:

- `Bank-backend/.env.example`;
- `Bank-repository-service/.env.example`;
- `Bank-exhange-rate-service/.env.example`.

For local execution, copy the required template to `.env` inside the
corresponding service directory.

PowerShell:

```powershell
Copy-Item Bank-backend\.env.example Bank-backend\.env
Copy-Item Bank-repository-service\.env.example Bank-repository-service\.env
Copy-Item Bank-exhange-rate-service\.env.example Bank-exhange-rate-service\.env
```

Bash:

```bash
cp Bank-backend/.env.example Bank-backend/.env
cp Bank-repository-service/.env.example Bank-repository-service/.env
cp Bank-exhange-rate-service/.env.example Bank-exhange-rate-service/.env
```

Never commit `.env` files, passwords, tokens, or other secrets. Process
environment variables take precedence over values in local `.env` files.

## Running Services Locally

Each service directory is an independent Go module. Run Go commands from the
directory of the service being developed.

Repository service:

```powershell
Set-Location Bank-repository-service
docker compose -f docker\docker-compose.yml up -d postgres redis
go run .\cmd\app
```

Exchange-rate service:

```powershell
Set-Location Bank-exhange-rate-service
docker compose -f docker\docker-compose.yml up -d
```

Backend:

```powershell
Set-Location Bank-backend
go run .\cmd\app
```

When running services locally, ensure that the gRPC, PostgreSQL, Redis, and
Kafka addresses in each `.env` file match the infrastructure ports currently in
use.

## Validation and Tests

Run the test suite for every Go module from the repository root in PowerShell:

```powershell
$modules = @(
    "Bank-proto",
    "Bank-repository-service",
    "Bank-exhange-rate-service",
    "Bank-backend"
)

foreach ($module in $modules) {
    Push-Location $module
    try {
        go test ./...
    }
    finally {
        Pop-Location
    }
}
```

Run static analysis for an individual module:

```powershell
Set-Location Bank-backend
go vet ./...
```

Each service also includes a `Makefile`:

```bash
make test
make vet
make check
```

Some integration tests require running PostgreSQL, Redis, Kafka, or
Docker/Testcontainers. See the README of the relevant service for its exact
requirements.

Run the backend Postman suite:

```powershell
.\Bank-backend\test\postman\run.ps1
```

## Kubernetes

Kubernetes manifests are stored separately under `docker/kubernetes` in each
executable service. Apply the shared backend infrastructure first, followed by
the dependent services:

```bash
kubectl apply -f Bank-backend/docker/kubernetes
kubectl apply -f Bank-repository-service/docker/kubernetes
kubectl apply -f Bank-exhange-rate-service/docker/kubernetes
```

Check the deployment and forward the API port:

```bash
kubectl get pods,services -n bank
kubectl port-forward -n bank service/bank-backend 18080:8080
```

Before a production deployment, replace local image tags with immutable
registry tags and configure Secrets, StorageClass, NetworkPolicy, and Kafka
TLS/SASL.

## Component Documentation

Detailed configuration, environment variables, commands, and APIs:

- [Bank Backend](./Bank-backend/README.md);
- [Bank Repository Service](./Bank-repository-service/README.md);
- [Bank Exchange Rate Service](./Bank-exhange-rate-service/README.md);
- [Bank Proto](./Bank-proto/README.md);
- [Kafka integration](./Bank-backend/docs/kafka-integration.md);
- [Postman tests](./Bank-backend/test/postman/README.md).

## Module Development Rules

- Start protobuf contract changes in `Bank-proto`.
- After changing a `.proto` file, regenerate the Go code before adapting the
  servers and clients.
- Do not create direct filesystem imports between service directories.
- Do not copy internal packages from one service into another.
- Consume shared external code as a separately downloaded and versioned
  repository/Go module.
- Run `go test ./...` in every changed module before committing.

## Verified Development Workflow

The full workflow was last verified from a clean set of Docker volumes:

1. build and wait for the shared stack with the command in **Quick Start**;
2. confirm that all seven shared-stack containers are healthy;
3. start the repository test dependencies with
   `docker compose -f Bank-repository-service/docker/docker-compose.yml up -d --wait postgres redis`;
4. run `go test ./...` in all four Go modules;
5. run `.\Bank-backend\test\postman\run.ps1`.

The repository test Compose project is separate from the shared application
stack. It publishes PostgreSQL and Redis on `localhost:5432` and
`localhost:6379`, creates `bank_test`, and loads the test schema.

Windows checkouts are supported. The backend image normalizes the shell
entrypoint to Unix line endings during the image build, so a global Git CRLF
setting does not prevent the container from starting.

## CI/CD

Each executable service repository contains `.github/workflows/ci-cd.yml`.
Pull requests run Go formatting, module consistency, static analysis, and
tests. The repository service additionally starts PostgreSQL and Redis; the
exchange-rate service builds its Docker image; the backend assembles the full
multi-repository stack and runs the Postman/Newman workflow. `Bank-proto` is
intentionally excluded from this CI/CD setup.

To make successful CI mandatory, enable branch protection for `dev` and `main`
in each GitHub repository and select the workflow job names documented in the
component README files as required status checks.
