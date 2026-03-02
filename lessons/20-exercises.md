# Lesson 20: Production Exercises for the OOH Manager Stack

Build this sequence as one progressive fullstack project. Each phase mirrors the actual architecture you just learned: NestJS API + worker, PostgreSQL/PostGIS, Redis/BullMQ, and Vite SPA with shared contracts.

---

## How to Work Through This Lesson

1. Start from a clean branch.
2. Complete phases in order.
3. Keep each phase releasable (tests green, no critical TODO stubs).
4. Treat acceptance criteria as required behavior.

Suggested commands (adapt to your scripts):

```bash
pnpm typecheck
pnpm lint
pnpm test
```

---

## Quality Gates (Apply to Every Phase)

- **Type safety**: strict TypeScript passes with no ignored errors.
- **Contract safety**: shared schemas validate runtime inputs/outputs.
- **Error consistency**: stable API error shape with request IDs.
- **Observability**: structured logs include correlation/request identifiers.
- **Verification evidence**: include commands run and outcomes.

Do not move to next phase until all gates pass.

---

## Exercise Progression

| Phase | Focus | Main Deliverable |
|---|---|---|
| 01 | Monorepo foundation | `apps/web`, `apps/api`, `apps/worker`, `packages/contracts` skeleton |
| 02 | NestJS boundaries | Zod-validated API endpoints with guards and consistent errors |
| 03 | PostgreSQL + Drizzle | Migrations, constraints, query functions, and indexes |
| 04 | Transactional workflow | Lock-safe reservation transition with rollback on failure |
| 05 | Redis resilience | Distributed rate limiting + idempotent writes |
| 06 | BullMQ async architecture | Queue-backed jobs with retry, DLQ/failure handling, outbox flow |
| 07 | Vite SPA integration | Typed API client + TanStack Query + route protection |
| 08 | Operations hardening | Graceful shutdown, health checks, deployment and incident checklist |

---

## Detailed Exercises

### 01 - Monorepo Foundation

Create base workspace structure:

- `apps/api` (NestJS)
- `apps/worker` (NestJS worker)
- `apps/web` (Vite + React)
- `packages/contracts` (shared Zod schemas + typed client)

Acceptance criteria:

- all workspaces install and run basic dev command
- one shared schema imports successfully in API and web
- root scripts can run typecheck/lint/test across workspaces

How to verify:

- run workspace-level scripts from repo root
- import a shared contract in two apps and compile

### 02 - NestJS Boundaries and Validation

Build one feature module (`offers` or `reservations`) with proper request boundary validation.

Acceptance criteria:

- input validated with Zod/nestjs-zod
- protected endpoint guarded by JWT + role check
- invalid payload returns stable `400/422` error contract

How to verify:

- send invalid payloads and assert error shape
- call protected route with/without valid token

### 03 - PostgreSQL + Drizzle Layer

Add persistent schema and query layer.

Acceptance criteria:

- migration creates tables with constraints (`NOT NULL`, `UNIQUE`, `CHECK`, `FK`)
- query functions live in domain folders (`queries/<domain>/...`)
- at least one hot-path query has supporting index

How to verify:

- run migrations on a clean DB
- run integration tests against real Postgres
- attach one `EXPLAIN ANALYZE` for list/read path

### 04 - Transactional Reservation Workflow

Implement lock-safe state transition flow (example: `free -> option -> reserved -> sold`).

Acceptance criteria:

- uses transaction boundary
- uses row lock (`FOR UPDATE`) or equivalent lock-safe pattern
- conflicting update path returns explicit domain error (`409` or equivalent)

How to verify:

- run concurrent transition test and prove no double-booking
- inject failure mid-transaction and prove rollback

### 05 - Redis Resilience Controls

Add distributed runtime protections.

Acceptance criteria:

- route-level rate limiting returns `429` with retry hint
- create/update mutation supports `Idempotency-Key`
- cache-aside pattern used for one read endpoint with TTL

How to verify:

- run repeated requests and observe throttling
- send duplicate idempotent requests and confirm single logical write
- verify cache hit/miss behavior and invalidation on writes

### 06 - BullMQ + Outbox Flow

Move slow side effects to worker queue processing.

Acceptance criteria:

- API enqueues job and returns quickly
- worker processes with retry/backoff
- retry-exhausted jobs are inspectable (DLQ or failed-state strategy)
- outbox pattern ensures no event loss after DB commit

How to verify:

- simulate transient failure and observe retry behavior
- simulate permanent failure and observe failure channel
- verify outbox row lifecycle (`pending -> processing -> delivered/failed`)

### 07 - Vite SPA + Typed API Integration

Connect frontend to backend with shared contracts.

Acceptance criteria:

- frontend uses typed client from `packages/contracts`
- TanStack Query manages server-state lifecycle
- protected routes enforce auth-aware behavior in UI
- form validation reuses shared Zod schema

How to verify:

- break a contract intentionally and observe compile/runtime failure
- confirm loading/error/success UI states for one feature page
- refresh nested route and confirm SPA fallback works

### 08 - Operational Hardening

Finish with runtime and release safety.

Acceptance criteria:

- graceful shutdown drains requests/jobs and closes DB/Redis handles
- readiness endpoint reflects dependency health
- structured logs and core metrics are emitted
- deploy checklist for preview/prod is documented

How to verify:

- send `SIGTERM` during active request/job and confirm graceful behavior
- break one dependency and assert readiness fails
- run deployment dry run checklist with rollback steps

---

## Delivery Checklist for Each Phase

- tests added/updated and passing
- typecheck and lint passing
- schema/migration changes documented
- rollback strategy documented for risky changes
- short note on trade-offs made

Goal: not just code that works locally, but code that can run safely in production.

---

**Previous:** [19-vite-react-spa.md](./19-vite-react-spa.md) - Vite + React SPA
