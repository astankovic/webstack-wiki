---
title: "Testing and CI/CD"
section: "7"
slug: "testing-and-ci"
sortOrder: 8
parentSection: null
sourceFiles:
  - ".github/workflows/ci.yml"
  - "frontend/vitest.config.ts"
  - "backend/tests/conftest.py"
  - "gateway/internal/middleware/auth_test.go"
---
## Test Strategy

```mermaid
flowchart TD
    subgraph Unit["Unit Tests"]
        FE[Frontend: Vitest + RTL]
        BE[Backend: pytest]
        GW[Gateway: go test]
    end

    subgraph Integration["Integration Tests"]
        API[API Tests: pytest + httpx]
        E2E[E2E: Playwright]
    end

    subgraph CI["CI Pipeline"]
        Lint[Lint + Format]
        Unit --> Build[Build All]
        Integration --> Build
        Build --> Deploy[Deploy Preview]
    end

    Lint --> Unit
    Lint --> Integration
```

## Running Tests

| Command | Scope | Duration |
|---------|-------|----------|
| `make test-frontend` | Frontend unit tests | ~15s |
| `make test-backend` | Backend unit + integration | ~30s |
| `make test-gateway` | Gateway unit tests | ~5s |
| `make test-e2e` | End-to-end (Playwright) | ~2min |
| `make test` | All of the above | ~3min |

## CI Pipeline

The GitHub Actions workflow runs on every pull request:

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make lint

  test:
    needs: lint
    strategy:
      matrix:
        service: [frontend, backend, gateway]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: make test-${{ matrix.service }}

  e2e:
    needs: test
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: docker compose up -d
      - run: make test-e2e
```

See [[Getting Started]] for development setup instructions.
