---
title: "Database Schema"
section: "6"
slug: "database-schema"
sortOrder: 7
parentSection: null
sourceFiles:
  - "backend/app/models/schema.py"
  - "backend/alembic/versions/001_initial.py"
---
## Entity Relationship Diagram

```mermaid
erDiagram
    users ||--o{ predictions : makes
    users ||--o{ api_keys : owns
    users {
        uuid id PK
        string email
        string name
        string password_hash
        timestamp created_at
    }
    predictions {
        uuid id PK
        uuid user_id FK
        jsonb input_data
        jsonb output_data
        float latency_ms
        timestamp created_at
    }
    models ||--o{ predictions : generates
    models {
        uuid id PK
        string name
        string version
        string path
        jsonb metrics
        boolean active
    }
    api_keys {
        uuid id PK
        uuid user_id FK
        string key_hash
        timestamp expires_at
        boolean revoked
    }
```

## Key Tables

| Table | Rows (est.) | Purpose |
|-------|-------------|---------|
| `users` | ~10K | User accounts |
| `predictions` | ~5M | Inference log |
| `models` | ~20 | ML model registry |
| `api_keys` | ~2K | API authentication |

## Migrations

Migrations are managed with Alembic:

```bash
# Create a new migration
alembic revision --autogenerate -m "add_predictions_index"

# Run pending migrations
alembic upgrade head

# Rollback one step
alembic downgrade -1
```

> [!NOTE]
> The `predictions` table is partitioned by month using PostgreSQL declarative partitioning for query performance. [backend/app/models/schema.py:L45-62]
