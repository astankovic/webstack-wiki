---
title: "API Gateway"
section: "5"
slug: "api-gateway"
sortOrder: 6
parentSection: null
sourceFiles:
  - "gateway/cmd/server/main.go"
  - "gateway/internal/middleware/auth.go"
  - "gateway/internal/proxy/proxy.go"
---
## Overview

The Go API gateway sits in front of all services and handles cross-cutting concerns: authentication, rate limiting, CORS, and request routing.

```mermaid
flowchart LR
    subgraph Gateway["Go API Gateway"]
        Router[Chi Router]
        Auth[Auth Middleware]
        Rate[Rate Limiter]
        CORS[CORS Handler]
        Proxy[Reverse Proxy]
    end

    Client --> CORS
    CORS --> Rate
    Rate --> Auth
    Auth --> Router
    Router -->|/api/*| Proxy
    Proxy --> Backend[Python API]
    Router -->|/*| Frontend[Next.js]
```

## Middleware Stack

Requests pass through this middleware chain in order:

| Order | Middleware | Purpose |
|-------|-----------|---------|
| 1 | CORS | Cross-origin headers |
| 2 | Request ID | Unique ID per request |
| 3 | Logger | Structured logging |
| 4 | Rate Limiter | 100 req/min per IP |
| 5 | Auth | JWT verification |
| 6 | Router | Path-based routing |

## Routing Configuration

```go
// gateway/cmd/server/main.go
func setupRoutes(r chi.Router) {
    r.Use(middleware.CORS)
    r.Use(middleware.RequestID)
    r.Use(middleware.Logger)
    r.Use(middleware.RateLimiter(100))

    r.Group(func(r chi.Router) {
        r.Use(middleware.Auth)
        r.Handle("/api/*", proxy.NewBackendProxy())
    })

    r.Handle("/*", proxy.NewFrontendProxy())
}
```

## Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant G as Gateway
    participant A as Auth Service

    U->>G: Request with JWT
    G->>G: Extract JWT from header
    G->>G: Verify signature
    alt Valid Token
        G->>G: Inject user context
        G->>A: Forward to service
    else Invalid Token
        G-->>U: 401 Unauthorized
    end
```

See [[ML Backend]] for the services behind the gateway.
