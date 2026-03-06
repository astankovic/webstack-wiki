---
title: "Getting Started"
section: "2"
slug: "getting-started"
sortOrder: 1
parentSection: null
sourceFiles:
  - "README.md"
  - "Makefile"
  - "docker-compose.yml"
  - ".env.example"
---
## Prerequisites

| Requirement | Version | Purpose |
|-------------|---------|---------|
| Node.js | >= 20.0 | Frontend build and dev server |
| Python | >= 3.11 | ML backend |
| Go | >= 1.22 | API gateway |
| Docker | >= 24.0 | Container orchestration |
| PostgreSQL | >= 16.0 | Database (or use Docker) |

## Quick Start

The fastest way to get running is with Docker Compose:

```bash
# Clone the repository
git clone https://github.com/acme/webstack.git
cd webstack

# Copy environment file
cp .env.example .env

# Start all services
docker compose up -d

# Run database migrations
make migrate

# Open the app
open http://localhost:3000
```

```mermaid
flowchart LR
    A[Clone Repo] --> B[Copy .env]
    B --> C[docker compose up]
    C --> D[make migrate]
    D --> E[Open localhost:3000]
```

## Manual Setup

If you prefer running services individually:

```bash
# Frontend
cd frontend && npm install && npm run dev

# Backend
cd backend && pip install -e ".[dev]" && uvicorn app.main:app --reload

# Gateway
cd gateway && go run ./cmd/server
```

> [!TIP]
> Use `make dev` to start all three services simultaneously with a single command using `concurrently`.

See [[Configuration]] for all available environment variables.
