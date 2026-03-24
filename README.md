# Agentic Developer Environment (ADE)

> A production-grade multi-agent system that assists developers by planning tasks, generating code, and executing workflows across a codebase.

[![CI/CD](https://github.com/your-org/agentic-dev-env/actions/workflows/ci.yml/badge.svg)](https://github.com/your-org/agentic-dev-env/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Python 3.11+](https://img.shields.io/badge/python-3.11+-blue.svg)](https://www.python.org/)
[![TypeScript 5.x](https://img.shields.io/badge/typescript-5.x-blue.svg)](https://www.typescriptlang.org/)

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Service Descriptions](#service-descriptions)
- [Configuration](#configuration)
- [Testing Strategy](#testing-strategy)
- [Deployment](#deployment)
  - [Docker Compose (Local)](#docker-compose-local)
  - [AWS (EKS)](#aws-eks)
  - [GCP (GKE)](#gcp-gke)
  - [Azure (AKS)](#azure-aks)
  - [Terraform](#terraform)
  - [Kubernetes](#kubernetes)
  - [Istio Service Mesh](#istio-service-mesh)
  - [Kiali Observability](#kiali-observability)
- [Architecture Decision Records](#architecture-decision-records)
- [Contributing](#contributing)
- [License](#license)

---

## Architecture Overview

ADE uses a **multi-agent pipeline** where each agent is a standalone microservice communicating via gRPC (internal) and REST (external). The system follows an event-driven architecture with Redis Streams for async messaging and PostgreSQL for persistent state.

```
Developer Request
       |
       v
  [API Gateway] ── REST/WebSocket ──> [CLI / React UI]
       |
       v
  [Orchestrator Service]
       |
       ├──> [Planner Agent]      ── breaks task into steps
       |         |
       |         v
       ├──> [Codegen Agent]      ── writes code from plan
       |         |
       |         v
       └──> [Executor Agent]     ── runs tests in sandbox
                  |
                  v
         [Docker Sandbox] ── isolated execution
                  |
                  v
         [Results + Metrics] ── back to Orchestrator
```

### Agent Collaboration Loop

The Orchestrator manages an iterative refinement loop:

1. **Plan** -- Planner Agent decomposes the task into atomic steps
2. **Generate** -- Codegen Agent produces code for each step
3. **Execute** -- Executor Agent runs tests in a sandboxed Docker container
4. **Evaluate** -- Orchestrator checks results against acceptance criteria
5. **Iterate** -- If tests fail, context is enriched and agents re-attempt (max 3 iterations)

---

## Tech Stack

| Component            | Technology                        | Purpose                              |
|----------------------|-----------------------------------|--------------------------------------|
| **Services**         | Python 3.11+ / TypeScript 5.x    | Agent logic and API gateway          |
| **Agent Orchestration** | LangGraph                      | Stateful agent workflow graphs       |
| **LLM Integration**  | OpenAI API / Claude API          | Code generation, planning, analysis  |
| **State Management** | PostgreSQL 16                     | Project state, task history, configs |
| **Caching**          | Redis 7.x (Streams + Cache)      | Pub/Sub messaging, result caching    |
| **Sandbox**          | Docker-in-Docker (DinD)          | Isolated code execution              |
| **API Layer**        | REST (FastAPI) / gRPC (protobuf) | External and internal communication  |
| **Frontend**         | React 18 + TypeScript             | Simple CLI and web dashboard         |
| **Container Orchestration** | Kubernetes (EKS/GKE/AKS)  | Production deployment                |
| **Service Mesh**     | Istio + Kiali                     | Traffic management, observability    |
| **IaC**              | Terraform 1.7+                    | Multi-cloud infrastructure           |
| **CI/CD**            | GitHub Actions                    | Build, test, deploy pipelines        |
| **Monitoring**       | Prometheus + Grafana              | Metrics and dashboards               |
| **Tracing**          | OpenTelemetry + Jaeger            | Distributed tracing                  |

---

## Project Structure

```
agentic-dev-env/
├── README.md
├── docker-compose.yml
├── docker-compose.test.yml
├── Makefile
├── .env.example
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── deploy.yml
├── proto/                          # Shared protobuf definitions
│   ├── agent.proto
│   ├── task.proto
│   └── execution.proto
├── services/
│   ├── gateway/                    # API Gateway (FastAPI)
│   │   ├── src/
│   │   │   ├── routes/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── tasks.py
│   │   │   │   ├── projects.py
│   │   │   │   └── health.py
│   │   │   ├── auth/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── jwt_handler.py
│   │   │   │   └── api_keys.py
│   │   │   ├── middleware/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── rate_limiter.py
│   │   │   │   ├── cors.py
│   │   │   │   └── logging.py
│   │   │   ├── config/
│   │   │   │   ├── __init__.py
│   │   │   │   └── settings.py
│   │   │   └── main.py
│   │   ├── tests/
│   │   │   ├── unit/
│   │   │   ├── integration/
│   │   │   └── e2e/
│   │   ├── Dockerfile
│   │   ├── pyproject.toml
│   │   └── README.md
│   ├── orchestrator/               # Agent Orchestrator (LangGraph)
│   │   ├── src/
│   │   │   ├── routing/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── graph.py
│   │   │   │   └── decisions.py
│   │   │   ├── state/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── task_state.py
│   │   │   │   └── persistence.py
│   │   │   ├── middleware/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── telemetry.py
│   │   │   │   └── retry.py
│   │   │   ├── config/
│   │   │   │   ├── __init__.py
│   │   │   │   └── settings.py
│   │   │   └── main.py
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── pyproject.toml
│   ├── planner-agent/              # Task Decomposition Agent
│   │   ├── src/
│   │   │   ├── agents/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── planner.py
│   │   │   │   └── context_retriever.py
│   │   │   ├── models/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── task.py
│   │   │   │   └── plan.py
│   │   │   ├── utils/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── codebase_analyzer.py
│   │   │   │   └── prompt_templates.py
│   │   │   ├── config/
│   │   │   │   ├── __init__.py
│   │   │   │   └── settings.py
│   │   │   └── main.py
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── pyproject.toml
│   ├── codegen-agent/              # Code Generation Agent
│   │   ├── src/
│   │   │   ├── generators/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── code_writer.py
│   │   │   │   └── test_writer.py
│   │   │   ├── templates/
│   │   │   │   ├── __init__.py
│   │   │   │   └── language_templates.py
│   │   │   ├── parsers/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── ast_parser.py
│   │   │   │   └── diff_generator.py
│   │   │   ├── config/
│   │   │   │   ├── __init__.py
│   │   │   │   └── settings.py
│   │   │   └── main.py
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── pyproject.toml
│   ├── executor-agent/             # Sandboxed Execution Agent
│   │   ├── src/
│   │   │   ├── sandbox/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── container_manager.py
│   │   │   │   └── resource_limiter.py
│   │   │   ├── runners/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── test_runner.py
│   │   │   │   └── lint_runner.py
│   │   │   ├── validators/
│   │   │   │   ├── __init__.py
│   │   │   │   ├── output_validator.py
│   │   │   │   └── security_scanner.py
│   │   │   ├── config/
│   │   │   │   ├── __init__.py
│   │   │   │   └── settings.py
│   │   │   └── main.py
│   │   ├── tests/
│   │   ├── Dockerfile
│   │   └── pyproject.toml
│   └── shared/                     # Shared libraries
│       ├── src/
│       │   ├── proto/              # Generated protobuf stubs
│       │   ├── events/
│       │   │   ├── __init__.py
│       │   │   └── redis_streams.py
│       │   ├── models/
│       │   │   ├── __init__.py
│       │   │   ├── base.py
│       │   │   └── enums.py
│       │   └── utils/
│       │       ├── __init__.py
│       │       ├── logging.py
│       │       └── telemetry.py
│       └── tests/
├── terraform/
│   ├── modules/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── gke/
│   │   ├── aks/
│   │   ├── redis/
│   │   ├── postgres/
│   │   └── docker-registry/
│   └── environments/
│       ├── dev/
│       ├── staging/
│       └── prod/
├── k8s/
│   ├── base/                       # Kustomize base manifests
│   ├── overlays/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   ├── service-mesh/               # Istio configuration
│   └── kiali/                      # Kiali dashboards
├── docker/
│   ├── sandbox.Dockerfile
│   └── base-python.Dockerfile
├── docs/
│   ├── adr/                        # Architecture Decision Records
│   │   ├── 001-langgraph-orchestration.md
│   │   ├── 002-grpc-internal-communication.md
│   │   ├── 003-redis-event-streaming.md
│   │   ├── 004-docker-sandbox-execution.md
│   │   ├── 005-postgres-state-management.md
│   │   └── 006-istio-service-mesh.md
│   └── diagrams/
│       └── session-flow.md
└── scripts/
    ├── generate-structure.sh
    ├── setup-dev.sh
    ├── run-tests.sh
    └── deploy.sh
```

---

## Getting Started

### Prerequisites

- Python 3.11+
- Node.js 20+ and npm
- Docker 24+ and Docker Compose v2
- Go 1.21+ (for protobuf generation)
- Terraform 1.7+ (for cloud deployments)
- kubectl 1.28+ (for Kubernetes)
- istioctl 1.20+ (for service mesh)

### Local Development Setup

```bash
# Clone the repository
git clone https://github.com/your-org/agentic-dev-env.git
cd agentic-dev-env

# Run the setup script
chmod +x scripts/setup-dev.sh
./scripts/setup-dev.sh

# Copy environment variables
cp .env.example .env
# Edit .env with your API keys (OPENAI_API_KEY, ANTHROPIC_API_KEY)

# Start all services
docker compose up -d

# Verify health
curl http://localhost:8000/health
```

### Quick Start with Make

```bash
make setup          # Install all dependencies
make proto          # Generate protobuf stubs
make dev            # Start development environment
make test           # Run all tests
make test-unit      # Run unit tests only
make test-integration  # Run integration tests
make lint           # Run linters
make build          # Build all Docker images
make deploy-dev     # Deploy to dev cluster
```

---

## Service Descriptions

### API Gateway (`services/gateway`)
FastAPI-based REST gateway handling external requests. Provides JWT authentication, rate limiting, CORS, request validation, and WebSocket support for real-time task streaming.

### Orchestrator (`services/orchestrator`)
LangGraph-powered workflow engine that manages the agent collaboration loop. Maintains task state in PostgreSQL and routes work between agents based on the current graph node. Implements retry logic with exponential backoff and circuit breakers.

### Planner Agent (`services/planner-agent`)
Decomposes developer tasks into atomic, executable steps. Retrieves codebase context using AST analysis and vector search to produce contextually aware plans. Each plan step includes acceptance criteria used by the Executor for validation.

### Codegen Agent (`services/codegen-agent`)
Generates code, tests, and documentation from plan steps. Uses LLM-powered generation with AST-aware diffing to produce minimal, targeted changes. Supports multiple languages via pluggable template system.

### Executor Agent (`services/executor-agent`)
Runs generated code in isolated Docker containers with resource limits (CPU, memory, network, filesystem). Executes test suites, linters, and security scanners. Reports structured results back to the Orchestrator.

### Shared Libraries (`services/shared`)
Common code including protobuf stubs, Redis Streams client, base models, structured logging, and OpenTelemetry instrumentation shared across all services.

---

## Configuration

All services use a hierarchical configuration approach:

1. **Defaults** -- Hardcoded sensible defaults in `config/settings.py`
2. **Environment files** -- `.env` files for local development
3. **Environment variables** -- Override any setting via `ADE_<SERVICE>_<KEY>`
4. **Kubernetes ConfigMaps/Secrets** -- Production configuration

### Key Environment Variables

```bash
# LLM Configuration
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
LLM_PROVIDER=openai              # openai | anthropic
LLM_MODEL=gpt-4o                 # Model identifier
LLM_TEMPERATURE=0.1              # Low temperature for code generation
LLM_MAX_TOKENS=4096

# Database
POSTGRES_HOST=localhost
POSTGRES_PORT=5432
POSTGRES_DB=ade
POSTGRES_USER=ade_user
POSTGRES_PASSWORD=<secure-password>

# Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=<secure-password>

# Service Ports
GATEWAY_PORT=8000
ORCHESTRATOR_GRPC_PORT=50051
PLANNER_GRPC_PORT=50052
CODEGEN_GRPC_PORT=50053
EXECUTOR_GRPC_PORT=50054

# Docker Sandbox
SANDBOX_IMAGE=ade-sandbox:latest
SANDBOX_CPU_LIMIT=2
SANDBOX_MEMORY_LIMIT=2g
SANDBOX_TIMEOUT_SECONDS=120
SANDBOX_NETWORK_DISABLED=true

# Observability
OTEL_EXPORTER_OTLP_ENDPOINT=http://jaeger:4317
PROMETHEUS_PORT=9090
LOG_LEVEL=INFO
LOG_FORMAT=json
```

---

## Testing Strategy

### Test Pyramid

```
         /  E2E Tests  \          -- Full pipeline integration
        / Integration    \        -- Service-to-service contracts
       / Unit Tests        \      -- Business logic isolation
      /____________________\
```

### Running Tests

```bash
# All tests
make test

# By layer
make test-unit           # Fast, isolated, mocked dependencies
make test-integration    # Requires Docker Compose test stack
make test-e2e            # Full system test against dev environment

# By service
make test-service SVC=planner-agent
make test-service SVC=codegen-agent

# With coverage
make test-coverage       # Generates HTML coverage report

# Load testing
make test-load           # k6 load tests against staging
```

### Test Environment (`docker-compose.test.yml`)

A dedicated test composition spins up isolated PostgreSQL, Redis, and mock LLM servers for integration testing. The mock LLM server returns deterministic responses for reproducible tests.

```bash
docker compose -f docker-compose.test.yml up -d
pytest services/*/tests/integration/ -v
docker compose -f docker-compose.test.yml down -v
```

---

## Deployment

### Docker Compose (Local)

```bash
# Development with hot-reload
docker compose up -d

# Production-like local run
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d

# View logs
docker compose logs -f orchestrator
```

### Terraform Multi-Cloud

Terraform modules support AWS (EKS), GCP (GKE), and Azure (AKS) with a unified interface.

```bash
cd terraform/environments/dev

# Initialize
terraform init

# Plan (choose your cloud)
terraform plan -var="cloud_provider=aws"   # AWS EKS
terraform plan -var="cloud_provider=gcp"   # GCP GKE
terraform plan -var="cloud_provider=azure" # Azure AKS

# Apply
terraform apply -var="cloud_provider=aws" -auto-approve
```

#### AWS (EKS) Deployment

```bash
# Prerequisites
aws configure
eksctl version  # Ensure eksctl is installed

# Deploy infrastructure
cd terraform/environments/prod
terraform init
terraform apply -var="cloud_provider=aws"

# Configure kubectl
aws eks update-kubeconfig --name ade-cluster --region us-east-1

# Deploy application
kubectl apply -k k8s/overlays/prod/
```

#### GCP (GKE) Deployment

```bash
# Prerequisites
gcloud auth login
gcloud config set project YOUR_PROJECT_ID

# Deploy infrastructure
cd terraform/environments/prod
terraform init
terraform apply -var="cloud_provider=gcp"

# Configure kubectl
gcloud container clusters get-credentials ade-cluster --zone us-central1-a

# Deploy application
kubectl apply -k k8s/overlays/prod/
```

#### Azure (AKS) Deployment

```bash
# Prerequisites
az login
az account set --subscription YOUR_SUBSCRIPTION_ID

# Deploy infrastructure
cd terraform/environments/prod
terraform init
terraform apply -var="cloud_provider=azure"

# Configure kubectl
az aks get-credentials --resource-group ade-rg --name ade-cluster

# Deploy application
kubectl apply -k k8s/overlays/prod/
```

### Kubernetes Deployment

The application uses Kustomize for environment-specific overlays.

```bash
# Dev environment
kubectl apply -k k8s/overlays/dev/

# Staging environment
kubectl apply -k k8s/overlays/staging/

# Production environment
kubectl apply -k k8s/overlays/prod/

# Verify deployment
kubectl get pods -n ade
kubectl get svc -n ade

# Check logs
kubectl logs -f deployment/orchestrator -n ade

# Scale a service
kubectl scale deployment codegen-agent --replicas=3 -n ade
```

### Istio Service Mesh

```bash
# Install Istio
istioctl install --set profile=production

# Enable sidecar injection for ADE namespace
kubectl label namespace ade istio-injection=enabled

# Apply Istio configurations
kubectl apply -f k8s/service-mesh/

# Verify mesh
istioctl analyze -n ade
```

### Kiali Observability Dashboard

```bash
# Install Kiali
kubectl apply -f k8s/kiali/

# Access dashboard
kubectl port-forward svc/kiali -n istio-system 20001:20001

# Open http://localhost:20001 in browser
```

Kiali provides real-time visualization of service mesh topology, traffic flow between agents, error rates per service, and latency distribution across the agent pipeline.

---

## Architecture Decision Records

All major technical decisions are documented in `docs/adr/`. Key decisions include:

| ADR | Title | Status |
|-----|-------|--------|
| [001](docs/adr/001-langgraph-orchestration.md) | LangGraph for Agent Orchestration | Accepted |
| [002](docs/adr/002-grpc-internal-communication.md) | gRPC for Internal Communication | Accepted |
| [003](docs/adr/003-redis-event-streaming.md) | Redis Streams for Event Messaging | Accepted |
| [004](docs/adr/004-docker-sandbox-execution.md) | Docker Sandboxes for Code Execution | Accepted |
| [005](docs/adr/005-postgres-state-management.md) | PostgreSQL for State Management | Accepted |
| [006](docs/adr/006-istio-service-mesh.md) | Istio Service Mesh with Kiali | Accepted |

---

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Write tests for your changes
4. Ensure all tests pass (`make test`)
5. Ensure linting passes (`make lint`)
6. Commit your changes (`git commit -m 'feat: add amazing feature'`)
7. Push to the branch (`git push origin feature/amazing-feature`)
8. Open a Pull Request

### Code Standards

- Python: Black formatter, Ruff linter, mypy type checking
- TypeScript: ESLint with strict config, Prettier formatter
- All code must have 80%+ test coverage
- All public APIs must have docstrings/JSDoc
- All gRPC services must have protobuf documentation

---

## License

MIT License. See [LICENSE](LICENSE) for details.
