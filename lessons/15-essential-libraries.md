# 15 - Essential Libraries for the OOH Manager Stack

This lesson is a practical map of the libraries used in OOH Manager and why they were chosen.

The target reader is a senior Flutter developer who is new to fullstack web/backend work, so this lesson explains core acronyms and the role of each tool in production.

---

## 1) System Map (What Runs Where)

OOH Manager uses a monorepo with three apps and shared packages:

```text
apps/web      -> Vite + React SPA (browser UI)
apps/api      -> NestJS API (business logic, auth, permissions)
apps/worker   -> NestJS worker + BullMQ (async jobs)

packages/contracts -> shared Zod schemas + typed API client
packages/db        -> Drizzle schema + query functions + migrations
packages/ui        -> design system components
```

If you remember just one thing: the stack is optimized for **shared contracts**, **explicit backend rules**, and **simple operations for a small team**.

---

## 2) Core Acronyms You Will See Everywhere

| Acronym | Meaning | Why it matters here |
|---|---|---|
| **SPA** | Single-Page Application | Web app served as static files; routing happens in browser |
| **API** | Application Programming Interface | NestJS backend endpoints called by SPA |
| **DTO** | Data Transfer Object | Typed request/response shape between layers |
| **ORM** | Object-Relational Mapper | Drizzle provides type-safe DB access |
| **RBAC** | Role-Based Access Control | Permissions by role (admin/sales/planner/etc.) |
| **JWT** | JSON Web Token | Signed auth token validated on backend |
| **SSO** | Single Sign-On | Azure AD/Microsoft 365 login for internal users |
| **TTL** | Time To Live | Expiration for Redis keys and temporary holds |
| **DLQ** | Dead Letter Queue | Failed jobs after retries, stored for inspection |
| **CI/CD** | Continuous Integration / Delivery | GitHub Actions checks + automated deploys |

---

## 3) Foundation Layer

### Runtime and workspace

- **Node.js 24 LTS**: backend runtime
- **TypeScript (strict mode)**: compile-time safety in all apps/packages
- **pnpm**: package manager with strict dependency resolution
- **Turborepo**: monorepo task orchestration and caching

Why this combo:

- Fast local iteration across apps
- Shared packages without copy-paste
- Strong safety for refactors (types + contracts)

Flutter analogy: this is like a multi-package Flutter workspace with shared core modules and strict analyzer rules, but for web/backend.

---

## 4) Contracts and Validation

- **Zod** (`zod`): runtime schema validation + TypeScript inference
- **nestjs-zod**: integrates Zod with NestJS request validation

Why Zod is central in this stack:

- One schema can validate API input and generate frontend types
- Contracts can live in `packages/contracts` and be reused by both frontend and backend
- Contract changes fail fast at compile time and runtime

Pattern used:

1. Define schema in `packages/contracts`
2. Reuse schema in NestJS route validation
3. Reuse schema in frontend typed client response parsing

This removes "backend says one thing, frontend expects another" drift.

---

## 5) Backend Libraries (NestJS API + Worker)

### Framework and platform

- **`@nestjs/common`, `@nestjs/core`**: app structure (modules/controllers/services)
- **`@nestjs/config`**: typed env/config access
- **`@nestjs/swagger`**: OpenAPI docs generation

### Security and auth

- **`@azure/msal-node`**: Microsoft identity/SSO integration
- **`@nestjs/jwt`**: JWT validation in guards
- **`@nestjs/passport` + `passport-local`**: local/dev auth fallback
- **`better-auth`** (frontend + server integration): auth flow orchestration

### Async processing and reliability

- **`@nestjs/bullmq` + `bullmq`**: queues, retries, delayed jobs, concurrency control
- **`@nestjs/throttler`**: rate limiting (Redis-backed for distributed apps)

### Logging and observability

- **`pino` + `nestjs-pino`**: structured logs
- **OpenTelemetry SDK**: traces + metrics pipeline
- **Sentry**: error tracking

---

## 6) Database Libraries (PostgreSQL + PostGIS)

### Data layer

- **`drizzle-orm`**: SQL-first type-safe query layer
- **`drizzle-kit`**: migration generation and execution
- **`drizzle-zod`**: Zod schemas generated from table definitions
- **`postgres` (porsager/postgres)**: low-level DB driver used by Drizzle

### Why this setup

- SQL stays explicit (important for complex business rules)
- Strong type safety from schema to queries
- Easy "escape hatch" with raw SQL via `sql\`...\``
- Great fit for PostGIS queries (`ST_DWithin`, `ST_MakePoint`, `ST_AsGeoJSON`)

### Geospatial

- **PostGIS** extension on PostgreSQL
- Used for map/inventory spatial features

Flutter analogy: `drizzle-orm` here is closer to Drift than to a heavy "magic" ORM. You still think in SQL and schema constraints.

---

## 7) Frontend Libraries (Vite + React SPA)

### App shell and routing

- **`vite`**: dev server + production bundler
- **`react` / `react-dom`**: UI runtime
- **`@tanstack/react-router`**: type-safe client-side routing

### Data and forms

- **`@tanstack/react-query`**: server-state fetching/caching/sync
- **`react-hook-form`**: form state and validation flow
- **`@hookform/resolvers/zod`**: Zod schema reuse in forms

### UI and styling

- **`tailwindcss` v4**: utility-first styling
- **`shadcn/ui` + Radix primitives**: accessible base components you own
- **`@tanstack/react-table`**: table state/behavior for internal dashboards

### Maps

- **`maplibre-gl` + `react-map-gl`**: map rendering without proprietary lock-in

### Auth client

- **`better-auth`**: client session/token management flow

---

## 8) Worker and Document Generation Libraries

OOH Manager generates business documents asynchronously in workers:

- **`@react-pdf/renderer`**: PDF generation
- **`exceljs`**: XLSX spreadsheets
- **`pptxgenjs`**: PowerPoint files
- **`docx`**: Word files

Why worker-side generation:

- Document rendering can be slow/CPU-heavy
- API stays responsive (request returns quickly)
- Retries + queue visibility for failures

---

## 9) Testing and Quality Libraries

- **Vitest**: unit/integration test runner
- **Supertest**: HTTP endpoint testing
- **Testcontainers**: real Postgres/Redis in Docker for integration tests
- **Playwright**: end-to-end browser flows
- **MSW** (Mock Service Worker): deterministic API mocks in tests
- **ESLint + Prettier**: code style and quality checks

Recommended quality gate before merge:

1. Typecheck
2. Lint
3. Unit + integration tests
4. E2E smoke checks for critical flows

---

## 10) Platform and DevOps Tooling

- **Docker Compose**: local dev dependencies (Postgres/PostGIS, Redis, LocalStack)
- **GitHub Actions**: CI/CD automation
- **Railway**: API + worker + Redis hosting
- **PlanetScale Postgres**: managed PostgreSQL + PostGIS
- **Cloudflare Pages**: SPA hosting/CDN
- **Cloudflare R2**: S3-compatible object storage

Design principle: use standard protocols (Postgres, Redis, S3 API) so you can migrate providers later with minimal code changes.

---

## 11) Why These Choices Fit a Small Senior Team

This stack optimizes for:

- **High clarity**: explicit architecture boundaries
- **Low accidental complexity**: no unnecessary platform layers
- **Strong safety**: shared contracts + strict typing + runtime validation
- **Operational simplicity**: managed services where it matters
- **Cost control**: usage-based infrastructure for internal-tool traffic patterns

What it intentionally avoids at this stage:

- Heavy GraphQL federation setup
- Multi-cluster Kubernetes complexity
- Per-user feature-flag SaaS dependencies

---

## 12) Suggested Learning Order for a Flutter Senior

To become productive fast in this stack:

1. Learn Zod contract flow (`packages/contracts`)
2. Learn NestJS module/controller/service/guard pipeline
3. Learn Drizzle + Postgres transaction and lock patterns
4. Learn Redis + BullMQ retry/idempotency design
5. Learn Vite SPA + TanStack Router/Query integration
6. Learn deployment flow (Railway/PlanetScale/Cloudflare)

This order mirrors how real production incidents happen: data correctness first, infra last.

---

## 13) Practice Tasks

1. Create a tiny monorepo with `apps/api`, `apps/web`, and `packages/contracts`, then share one Zod schema across both apps.
2. Build one NestJS endpoint validated by Zod and consumed by a typed frontend client.
3. Add one PostgreSQL table via Drizzle migration and one query function in `packages/db`.
4. Add one BullMQ queue (`notifications`) and one worker with retries + exponential backoff.
5. Add one React page using TanStack Query that calls the typed API client and displays loading/error/success states.

---

**Previous:** [14-microservices-devops.md](./14-microservices-devops.md) - Service Architecture and DevOps
**Next:** [16-nestjs.md](./16-nestjs.md) - NestJS
