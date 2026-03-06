---
title: "Deployment"
section: "8"
slug: "deployment"
sortOrder: 9
parentSection: null
sourceFiles:
  - "Dockerfile"
  - "docker-compose.prod.yml"
  - "k8s/deployment.yaml"
  - "Makefile"
---
## Deployment Architecture

```mermaid
flowchart TD
    subgraph Cloud["Production (AWS)"]
        ALB[Application Load Balancer]
        subgraph ECS["ECS Cluster"]
            GW[Gateway x3]
            FE[Frontend x2]
            BE[Backend x2]
        end
        RDS[(RDS PostgreSQL)]
        Redis[(ElastiCache Redis)]
        S3[S3 Model Storage]
    end

    Users --> ALB
    ALB --> GW
    GW --> FE
    GW --> BE
    BE --> RDS
    BE --> Redis
    BE --> S3
```

## Docker Production Build

```dockerfile
# Multi-stage build for the frontend
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:20-alpine AS runner
WORKDIR /app
COPY --from=builder /app/.next/standalone ./
COPY --from=builder /app/.next/static ./.next/static
EXPOSE 3000
CMD ["node", "server.js"]
```

## Deploy Commands

| Command | Action |
|---------|--------|
| `make deploy-staging` | Deploy to staging environment |
| `make deploy-prod` | Deploy to production (requires approval) |
| `make rollback` | Rollback to previous version |
| `make logs` | Tail production logs |

> [!WARNING]
> Production deployments require two approvals. Run `make deploy-prod` and follow the prompts.

See [[Testing and CI/CD]] for the pipeline that gates deployments.
