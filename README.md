# Platform & Commands Microservices
 
A .NET 10 microservices reference project demonstrating **synchronous (gRPC/HTTP) and asynchronous (RabbitMQ) inter-service communication**, containerization, and Kubernetes deployment using the modern **Gateway API**.
 
The system models a simple domain: **Platforms** (e.g. tech platforms/courses) that own many **Commands** (e.g. CLI commands related to that platform). Two independently deployable services own and serve this data, staying in sync through an event-driven message bus and a gRPC data-seeding channel.
 
## Architecture
 
```
                        ┌─────────────────────────┐
                        │   Kubernetes Gateway     │
                        │   (Gateway API / nginx)  │
                        └────────────┬─────────────┘
                 /api/platforms      │      /api/c/platforms
                 ┌───────────────────┴───────────────────┐
                 ▼                                        ▼
      ┌────────────────────┐                  ┌────────────────────────┐
      │   PlatformService   │  ── gRPC ──────▶ │    CommandsService      │
      │  (SQL Server / EF)  │  (data seed)     │   (In-Memory / EF)      │
      │                      │ ── RabbitMQ ───▶ │                          │
      └──────────┬───────────┘  (new events)   └────────────┬─────────────┘
                 │                                            │
                 ▼                                            ▼
         SQL Server (prod)                            In-Memory DB
         In-Memory (dev)                          + local Command entities
```
 
- **PlatformService** owns Platform data, persists it (SQL Server in production, EF Core InMemory in development), and is the source of truth.
- **CommandsService** owns Command data, keyed to a Platform, and maintains its own local read copy of Platforms.
- On startup, **CommandsService** calls **PlatformService** over **gRPC** to seed its existing Platforms.
- Whenever a new Platform is created, **PlatformService** publishes an event to **RabbitMQ**, which **CommandsService** consumes asynchronously via a background hosted service to stay eventually consistent — no synchronous coupling for ongoing updates.
## Services
 
### PlatformService
- Owns and persists `Platform` entities (REST API, CRUD)
- Publishes `PlatformPublished` events to RabbitMQ on creation
- Exposes a gRPC endpoint (`GrpcPlatformService`) so consumers can pull the full current platform list
- Calls CommandsService over HTTP (`HttpCommandDataClient`) when needed
- Uses SQL Server in production, EF Core InMemory in development
### CommandsService
- Owns and persists `Command` entities, each linked to a `Platform` (REST API, CRUD)
- Consumes Platform data on startup via a gRPC client (`PlatformDataClient`)
- Subscribes to RabbitMQ (`MessageBusSubscriber` + `EventProcessor`) to receive newly published platforms in real time
- Uses EF Core InMemory for storage
## Tech Stack
 
| Concern | Technology |
|---|---|
| Runtime / Framework | .NET 10, ASP.NET Core Web API |
| Data access | Entity Framework Core (SQL Server + InMemory providers) |
| Sync service-to-service comms | gRPC (`Grpc.AspNetCore` / `Grpc.Net.Client`), HTTP |
| Async service-to-service comms | RabbitMQ (`RabbitMQ.Client`) |
| Object mapping | AutoMapper |
| API docs | Swagger / Swashbuckle + OpenAPI |
| Containerization | Docker (per-service Dockerfiles) |
| Orchestration | Kubernetes, using the **Gateway API** (`Gateway` + `HTTPRoute`) instead of a legacy Ingress |
 
## Project Structure
 
```
PlatformCommands-.Net-Microservices-
├── PlatformService/
│   └── PlatformService/
│       ├── Controllers/           # Platforms REST API
│       ├── Data/                  # DbContext, repo, seed data
│       ├── Dtos/                  # Create/Read/Published DTOs
│       ├── Models/                # Platform entity
│       ├── Profiles/              # AutoMapper profiles
│       ├── Protos/                # platforms.proto (gRPC server)
│       ├── SyncDataServices/      # gRPC server + HTTP client to CommandsService
│       ├── AsyncDataServices/     # RabbitMQ publisher
│       └── Dockerfile
├── CommandsService/
│   └── CommandsService/
│       ├── Controllers/           # Commands + Platforms REST API
│       ├── Data/                  # DbContext, repo, seed data
│       ├── Dtos/
│       ├── Models/                # Command + Platform entities
│       ├── Profiles/
│       ├── Protos/                # platforms.proto (gRPC client)
│       ├── SyncDataServices/      # gRPC client to PlatformService
│       ├── AsyncDataServices/     # RabbitMQ subscriber
│       ├── EventProcessing/       # Inbound event handling
│       └── Dockerfile
└── K8S/
    ├── gateway.yaml               # Gateway API listener
    ├── gateway-api-routes.yaml    # HTTPRoutes for both services
    ├── platforms-depl.yaml        # PlatformService Deployment + ClusterIP
    ├── commands-depl.yaml         # CommandsService Deployment + ClusterIP
    ├── mssql-plat-depl.yaml       # SQL Server Deployment for PlatformService
    ├── rabbitmq-depl.yaml         # RabbitMQ Deployment
    └── local-pvc.yaml             # Persistent volume claim for SQL Server
```
 
## Getting Started
 
### Prerequisites
- .NET 10 SDK
- Docker Desktop
- (Optional, for full K8s deployment) A local Kubernetes cluster (Docker Desktop, Kind, or Minikube) with the Gateway API and an NGINX Gateway controller installed
### Run locally (without containers)
```bash
# Terminal 1 — PlatformService
cd PlatformService/PlatformService
dotnet run
 
# Terminal 2 — CommandsService
cd CommandsService/CommandsService
dotnet run
```
Both services default to EF Core InMemory in Development, so no database setup is required to run locally. You'll need a local RabbitMQ instance (or update `RabbitMQHost`/`RabbitMQPort` in `appsettings.Development.json`) for the event bus to connect.
 
### Run with Docker
```bash
docker build -t platformservice ./PlatformService/PlatformService
docker build -t commandsservice ./CommandsService/CommandsService
```
 
### Deploy to Kubernetes
```bash
kubectl apply -f K8S/
```
This provisions RabbitMQ, SQL Server (for PlatformService), both service Deployments/ClusterIP Services, and the Gateway API routes:
- `/api/platforms` → PlatformService
- `/api/c/platforms` → CommandsService
## API Overview
 
**PlatformService** (`/api/platforms`)
- `GET /api/platforms` — list all platforms
- `GET /api/platforms/{id}` — get a platform by id
- `POST /api/platforms` — create a platform (publishes a RabbitMQ event)
**CommandsService** (`/api/c/platforms/{platformId}/commands`)
- `GET .../commands` — list commands for a platform
- `GET .../commands/{id}` — get a command by id
- `POST .../commands` — create a command for a platform
Swagger UI is available at `/swagger` on each service in Development.
 
## Notes
 
This project is primarily a learning/reference implementation for microservices patterns in .NET — combining a synchronous gRPC pull for initial consistency with an asynchronous RabbitMQ event feed for ongoing updates, all fronted by the Kubernetes Gateway API. It's a solid base for extending with an API Gateway/BFF, authentication, resilience policies (Polly), and observability (OpenTelemetry).
