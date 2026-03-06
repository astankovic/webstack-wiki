---
title: "Frontend Architecture"
section: "3"
slug: "frontend-architecture"
sortOrder: 4
parentSection: null
sourceFiles:
  - "frontend/src/app/layout.tsx"
  - "frontend/src/app/page.tsx"
  - "frontend/src/lib/api.ts"
  - "frontend/src/components/ui/Button.tsx"
---
## Component Architecture

The frontend follows a layered component architecture using Next.js App Router:

```mermaid
flowchart TD
    subgraph Pages["App Router Pages"]
        Layout[Root Layout]
        Dashboard[Dashboard Page]
        Settings[Settings Page]
        Inference[Inference Page]
    end

    subgraph Components["Component Library"]
        UI[UI Primitives]
        Features[Feature Components]
        Providers[Context Providers]
    end

    subgraph Data["Data Layer"]
        API[API Client]
        Store[Zustand Store]
        Query[React Query Cache]
    end

    Layout --> Providers
    Dashboard --> Features
    Features --> UI
    Features --> API
    API --> Query
    Providers --> Store
```

## Directory Structure

| Directory | Purpose |
|-----------|---------|
| `src/app/` | Next.js pages and layouts |
| `src/components/ui/` | Reusable UI primitives (Button, Input, Modal) |
| `src/components/features/` | Domain-specific components |
| `src/lib/api.ts` | Type-safe API client |
| `src/lib/store.ts` | Zustand global state |
| `src/hooks/` | Custom React hooks |

## API Client

The API client uses a type-safe wrapper around `fetch`:

```typescript
// frontend/src/lib/api.ts
export async function apiClient<T>(
  endpoint: string,
  options?: RequestInit
): Promise<T> {
  const res = await fetch(`${API_URL}${endpoint}`, {
    ...options,
    headers: {
      'Content-Type': 'application/json',
      ...getAuthHeaders(),
      ...options?.headers,
    },
  });

  if (!res.ok) {
    throw new ApiError(res.status, await res.text());
  }

  return res.json();
}
```

## State Management

Global state uses Zustand with persistence:

```typescript
// frontend/src/lib/store.ts
export const useAppStore = create<AppState>()(
  persist(
    (set) => ({
      user: null,
      theme: 'system',
      setUser: (user) => set({ user }),
      setTheme: (theme) => set({ theme }),
    }),
    { name: 'webstack-store' }
  )
);
```

See [[API Gateway]] for how requests are routed from the frontend.
