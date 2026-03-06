---
title: "Overview"
section: "1"
slug: "overview"
sortOrder: 0
parentSection: null
sourceFiles:
  - "README.md"
  - "package.json"
  - "docker-compose.yml"
---
## Purpose and Scope

Webstack is a full-stack web application framework that combines a **TypeScript frontend**, a **Python ML backend**, and a **Go API gateway** into a single, cohesive developer experience. It is designed for teams building data-driven products that need real-time inference alongside traditional web UIs.

The project follows a monorepo structure with shared configuration, unified CI/CD, and a single Docker Compose setup for local development.

```mermaid
flowchart TD
    Client[Browser Client] --> Gateway[Go API Gateway :8080]
    Gateway --> Frontend[Next.js Frontend :3000]
    Gateway --> API[Python ML API :5000]
    API --> Model[ML Model Server]
    API --> DB[(PostgreSQL)]
    Frontend --> API
    Gateway --> Auth[Auth Service]
```

## Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Frontend Framework | Next.js 15 | App Router, RSC, excellent DX |
| ML Backend | FastAPI + PyTorch | Async, typed, GPU support |
| API Gateway | Go + Chi router | Low latency, high throughput |
| Database | PostgreSQL 16 | JSONB, full-text search, vectors |
| Auth | JWT + OAuth2 | Stateless, social login support |
| Deployment | Docker Compose / K8s | Local dev parity with prod |

## Architecture Overview

The system is organized into three main layers:

1. **Presentation Layer** - Next.js frontend with server components for SEO and client components for interactivity
2. **Service Layer** - Go gateway handles routing, rate limiting, auth verification; Python API handles business logic and ML inference
3. **Data Layer** - PostgreSQL for persistent storage, Redis for caching and pub/sub

> [!NOTE]
> The Go gateway is optional in development. The frontend can connect directly to the Python API using the `DIRECT_API=true` environment variable.

See [[Getting Started]] for setup instructions and [[API Gateway]] for the routing architecture.
