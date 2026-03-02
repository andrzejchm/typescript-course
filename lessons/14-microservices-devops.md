# 14 - Service Architecture and DevOps for OOH Manager

This lesson translates generic microservices advice into the architecture you are actually working with:

- Vite SPA (`apps/web`)
- NestJS API (`apps/api`)
- NestJS workers (`apps/worker`)
- PostgreSQL/PostGIS + Redis + object storage

It focuses on production behavior, not theory.

---

## 1) Architecture Decision: Modular Services, Not Service Sprawl

OOH Manager is not a giant microservice mesh. It uses a pragmatic split:

- **web** service for UI delivery
- **api** service for synchronous business logic
- **worker** service for asynchronous jobs

Why this split works:

- API latency path is isolated from background load
- workers can scale independently by queue pressure
- team complexity stays manageable for a small engineering group

Avoid premature split into many tiny services until domain ownership and scaling pressure clearly require it.

---

## 2) Responsibility Boundaries

### `apps/web` (Vite SPA)

- route rendering and UX
- form state and client behavior
- typed API calls via shared contracts

### `apps/api` (NestJS)

- business invariants (reservation transitions, permissions)
- transactional state changes
- auth and authorization
- outbox event creation

### `apps/worker` (NestJS + BullMQ)

- external side effects (CRM, Slack, email)
- export generation
- retries/backoff orchestration

Hard boundary rule: if it affects money, permissions, availability, or audit, it belongs in backend service code, never only in frontend.

---

## 3) Acronyms You Should Be Comfortable With

| Acronym | Meaning | Why it matters |
|---|---|---|
| **SLO** | Service Level Objective | target for latency/error reliability |
| **SLI** | Service Level Indicator | measured value used to check SLO |
| **DLQ** | Dead Letter Queue | retry-exhausted jobs requiring handling |
| **RBAC** | Role-Based Access Control | backend authorization model |
| **RCA** | Root Cause Analysis | post-incident learning artifact |
| **MTTR** | Mean Time To Recovery | incident recovery speed metric |

---

## 4) API and Worker Runtime Patterns

### API runtime priorities

- low and predictable p95 latency
- strict request validation
- transactional correctness
- quick response (defer heavy side effects)

### Worker runtime priorities

- throughput and retry safety
- idempotent side effects
- queue backlog control
- resilience to dependency flakiness

A request path should do only what is required for immediate user correctness; everything else should be queued.

---

## 5) Queue-Driven Side Effects (Operational Pattern)

Use outbox + BullMQ:

1. API transaction mutates domain data and inserts outbox event
2. worker claims event and enqueues/executes side effect
3. retry transient failures with backoff
4. move exhausted failures to inspectable failed channel

This pattern prevents event loss after DB commit and keeps API endpoints responsive.

---

## 6) Deployment Strategy (Preview -> Production)

### Preview environments per PR

- preview SPA URL
- preview API/worker deployment
- isolated env vars and test data

### Production deployment

- merge to `main` triggers deploy pipelines
- API and worker deployed as separate services
- post-deploy health checks gate completion

Safe rollout rules:

1. deploy backward-compatible schema first
2. deploy app code using new schema
3. remove old schema path later (expand/contract)

---

## 7) CI/CD Pipeline Requirements

Minimum required pipeline stages:

1. lint + typecheck
2. unit/integration tests
3. build artifacts
4. migration checks
5. preview deploy and smoke checks
6. production deploy with post-deploy verification

Block deployment when:

- required checks fail
- migration is unsafe
- critical security issues are unresolved

Attach release metadata:

- commit SHA
- migration version
- changed queues/features
- rollback/runbook link

---

## 8) Observability and On-Call Readiness

Every service should emit:

- structured logs with request/correlation IDs
- latency/error/throughput metrics
- queue lag and retry metrics (worker)
- health/readiness endpoints

Alert on:

- API latency SLO breach
- elevated 5xx error rates
- queue lag growth
- DLQ spike
- DB connection saturation

If alerting is noisy or missing, incidents will either be ignored or discovered by users first.

---

## 9) Reliability Controls (Must-Have)

1. Timeouts on outbound calls
2. Retry only transient failures
3. Circuit breaker for unstable dependencies
4. Idempotency keys for side effects
5. Graceful shutdown for deploy/scale events
6. DLQ/failure-channel runbook

Graceful shutdown matters because deploys and autoscaling are normal, not exceptional.

---

## 10) Security Controls

Application layer:

- JWT validation
- RBAC policies in guards/services
- audit logging for critical actions
- rate limiting for sensitive endpoints

Platform layer:

- secrets outside source code
- least privilege service credentials
- environment isolation
- secure file access with signed URLs

Security posture is additive: platform controls do not replace backend policy enforcement.

---

## 11) Cost and Scaling Discipline

Practical scaling order:

1. optimize query/index/queue configuration
2. scale worker replicas for queue lag
3. scale API replicas for latency pressure
4. scale DB tier when query and pool tuning no longer sufficient

Track:

- cost per API request
- cost per processed job
- idle capacity percentage
- logging/metrics volume growth

Tie cost regressions to release metadata to find causes quickly.

---

## 12) Incident and Rollback Playbook

When SLO regression occurs:

1. detect (alert)
2. stabilize (pause rollout / reduce load)
3. rollback to last known good deploy if needed
4. validate recovery with dashboards + smoke tests
5. document RCA and preventive actions

For migrations:

- avoid destructive schema changes in same release as major app behavior changes
- prefer expand/contract migrations

Rollback should be rehearsed, not improvised.

---

## 13) Common Anti-Patterns

1. **Too many services too early**: operational overhead without business value.
2. **Shared DB ownership without boundaries**: unclear ownership and unsafe coupling.
3. **Synchronous dependency chains in hot paths**: high latency and cascading failures.
4. **No idempotency for external calls**: duplicates during retries.
5. **No queue isolation**: one workload starves all others.
6. **No runbooks**: incidents depend on tribal knowledge.

---

## 14) Flutter/Dart Mental Mapping

| Backend operations concept | Flutter analogy |
|---|---|
| API/worker split | separate UI and background processing concerns |
| queue lag scaling | scaling isolate workers for heavy task backlog |
| gradual rollout with health checks | staged release with observability gates |
| runbook-based incident response | production release checklist + hotfix flow |

The key shift is shared state and multi-user concurrency: failures affect everyone, not one device session.

---

## 15) Practice Tasks

1. Draw boundary contracts for web/api/worker and list forbidden cross-boundary shortcuts.
2. Implement one outbox-driven side effect and verify retry behavior under simulated dependency failures.
3. Add SLO alerts for API latency, 5xx rate, and queue lag.
4. Write and test a rollback runbook for a bad worker deploy.
5. Add release metadata artifact to CI/CD and include migration + rollback references.

---

**Previous:** [13-redis-bullmq.md](./13-redis-bullmq.md) - Redis & BullMQ  
**Next:** [15-essential-libraries.md](./15-essential-libraries.md) - Essential Libraries
