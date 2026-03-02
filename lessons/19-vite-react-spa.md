# 19 - Vite + React SPA for OOH Manager

OOH Manager frontend is a Vite + React Single-Page Application (SPA), hosted on Cloudflare Pages.

This lesson explains not only how to use the tools, but why this architecture fits an internal business platform and how it connects to NestJS, shared contracts, and auth.

---

## 1) Why This Frontend Stack Was Chosen

For OOH Manager, requirements are:

- internal app (SEO is not a major requirement)
- API-first backend (NestJS owns business logic)
- fast local developer feedback
- simple and cheap static hosting

That makes Vite + React SPA a strong fit:

- Vite dev server is very fast
- build output is static files (`dist/`)
- no Node runtime required to serve frontend
- clean integration with typed API client and TanStack Query

---

## 2) Acronym Mini-Glossary

| Acronym | Meaning | Why it matters |
|---|---|---|
| **SPA** | Single-Page Application | Browser handles route changes without full page reload |
| **CSR** | Client-Side Rendering | React renders in browser (not server) |
| **SSR** | Server-Side Rendering | Not required for this internal app |
| **HMR** | Hot Module Replacement | Vite updates changed modules instantly in dev |
| **CDN** | Content Delivery Network | Cloudflare Pages serves static files globally |
| **DX** | Developer Experience | Speed and clarity of daily work |

---

## 3) Monorepo Context

Frontend is one app in a Turborepo workspace:

```text
apps/
  web/      # Vite + React SPA
  api/      # NestJS API
  worker/   # NestJS worker
packages/
  contracts/ # shared Zod schemas + typed API client
  ui/        # shared design system components
  db/        # backend-only DB layer
```

Frontend should import contracts, not backend internals.

---

## 4) Setup and Base Structure

```bash
pnpm create vite@latest apps/web -- --template react-ts
```

Typical structure:

```text
apps/web/
  index.html
  src/
    main.tsx
    router.tsx
    routes/
    components/
    features/
    lib/
    vite-env.d.ts
  public/
  vite.config.ts
  package.json
```

Flutter mapping:

| Vite/React | Flutter |
|---|---|
| `src/main.tsx` | `lib/main.dart` |
| `router.tsx` | `GoRouter` setup |
| route components | pages/screens |
| hooks/query client | repositories + state layer wiring |

---

## 5) `vite.config.ts` You Actually Need

```typescript
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  server: {
    port: 3000,
    proxy: {
      "/api": {
        target: "http://localhost:4000",
        changeOrigin: true,
      },
    },
  },
  build: {
    outDir: "dist",
    sourcemap: true,
  },
});
```

Important notes:

- `server.proxy` is dev-only
- path alias improves readability in large codebases
- keep sourcemaps in prod when using error tracking

---

## 6) Environment Variables (`VITE_` Prefix Rule)

Only variables prefixed with `VITE_` are exposed to browser code.

```bash
# .env
VITE_API_URL=/api
VITE_APP_NAME=OOH Manager

# .env.production
VITE_API_URL=https://api.example.com
```

```typescript
const apiUrl = import.meta.env.VITE_API_URL;
const isDev = import.meta.env.DEV;
```

Typed env declarations:

```typescript
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string;
  readonly VITE_APP_NAME: string;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

Pitfall: env values are baked at build time. Changing them requires rebuild.

---

## 7) Routing with TanStack Router (Type-Safe)

OOH Manager uses `@tanstack/react-router`.

```bash
pnpm add @tanstack/react-router
```

Why this router for this stack:

- typed params/search params
- strong integration with TanStack Query
- route trees scale well for dashboard apps

Minimal setup:

```typescript
import { createRouter, createRootRoute, createRoute } from "@tanstack/react-router";

const rootRoute = createRootRoute();

const inventoryRoute = createRoute({
  getParentRoute: () => rootRoute,
  path: "/inventory",
  component: InventoryPage,
});

const routeTree = rootRoute.addChildren([inventoryRoute]);

export const router = createRouter({ routeTree });
```

```tsx
import { RouterProvider } from "@tanstack/react-router";
import { router } from "./router";

export function App() {
  return <RouterProvider router={router} />;
}
```

---

## 8) Data Fetching: Typed API Client + TanStack Query

The frontend should not handcraft endpoint URLs in random places.

Pattern used:

1. endpoint schemas in `packages/contracts`
2. typed API client generated/wrapped there
3. frontend calls typed client through TanStack Query hooks

```typescript
import { useQuery } from "@tanstack/react-query";
import { apiClient } from "@ooh/contracts";

export function useOffer(id: string) {
  return useQuery({
    queryKey: ["offers", id],
    queryFn: () => apiClient.offers.getById({ id }),
    staleTime: 30_000,
  });
}
```

Benefits:

- compile-time breakage when contracts change
- no duplicated request/response parsing logic
- consistent caching and loading/error states

---

## 9) Auth Flow in the SPA (Better Auth + JWT)

High-level flow:

1. user signs in via Better Auth (Azure AD/Microsoft 365)
2. client receives session/JWT context
3. API calls include bearer token
4. NestJS validates token in guard

Frontend responsibilities:

- keep auth state and refresh behavior transparent to pages
- protect routes that require authentication
- handle unauthorized responses consistently (redirect/login refresh)

Do not implement business authorization in frontend only; backend guards are source of truth.

---

## 10) UI Stack and Forms

OOH Manager UI stack:

- `tailwindcss` v4 for styling
- `shadcn/ui` + Radix primitives for accessible building blocks
- `react-hook-form` + Zod resolver for forms
- `@tanstack/react-table` for data-heavy grid screens

Form pattern:

```typescript
const form = useForm<CreateOfferInput>({
  resolver: zodResolver(createOfferSchema),
  defaultValues: {
    title: "",
    budgetCents: 0,
  },
});
```

Schema reuse between form and API payload massively reduces bugs.

---

## 11) Map Features (MapLibre + PostGIS API)

Frontend map rendering:

- `maplibre-gl`
- `react-map-gl`

Backend computes spatial logic via PostGIS; frontend visualizes returned geometry/points.

Remember to import CSS:

```typescript
import "maplibre-gl/dist/maplibre-gl.css";
```

---

## 12) Dev Workflow Scripts

```json
{
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview",
    "typecheck": "tsc --noEmit",
    "lint": "eslint src"
  }
}
```

Critical point: Vite does not typecheck during dev. Run `tsc` in CI and/or parallel locally.

---

## 13) Deployment on Cloudflare Pages

Vite outputs static files:

```bash
pnpm build
# dist/
```

Cloudflare Pages serves `dist/` globally.

### SPA routing fallback

Because routes are client-side, configure fallback to `index.html` for unknown paths.

Common approach: `_redirects` file in `public/`:

```text
/*    /index.html   200
```

This prevents 404 on browser refresh for nested routes.

---

## 14) Performance Basics That Matter

1. Route-level code splitting (`lazy` / route-based chunks)
2. Keep query cache boundaries explicit (avoid over-fetching)
3. Track bundle size growth over time
4. Prefer server-side filtering/pagination for large tables
5. Use hashed asset caching (Vite does this by default)

---

## 15) Common Pitfalls

1. **Manual fetch sprawl**: inconsistent URLs and parsing logic everywhere.
2. **No SPA fallback config**: refresh on `/offers/123` returns 404.
3. **Missing typecheck in CI**: build passes while TS errors accumulate.
4. **Auth-only in UI**: hidden buttons are not security.
5. **Large all-in-one bundles**: route split too late.
6. **Proxy confusion**: Vite proxy works only in dev, not production.

---

## 16) Flutter/Dart Mental Mapping

| React/Vite concept | Flutter equivalent |
|---|---|
| Vite HMR | hot reload |
| TanStack Router route tree | GoRouter route tree |
| TanStack Query | repository + cached async state layer |
| React Hook Form + Zod | form state + validator model |
| static CDN deploy | web build hosted as static assets |

The biggest mindset shift: browser app security and business invariants are always backend-enforced.

---

## 17) Practice Tasks

1. Build `apps/web` with Vite + React + TypeScript and set up `@` path alias.
2. Add TanStack Router with 3 feature routes and a protected layout route.
3. Integrate one typed endpoint call from `packages/contracts` via TanStack Query.
4. Add one form using shared Zod schema and React Hook Form resolver.
5. Configure Cloudflare Pages SPA fallback and verify refresh works on nested route.

---

**Previous:** [18-infrastructure-as-code.md](./18-infrastructure-as-code.md) - Infrastructure as Code
**Next:** [20-exercises.md](./20-exercises.md) - Production Exercises
