# 12 - Workflow Orchestration in the OOH Manager Stack

Workflow orchestration is how you make multi-step business processes reliable when process restarts, retries, and external failures are normal.

In OOH Manager, orchestration is not optional: reservation state transitions, outbox delivery, export generation, and integration syncs all rely on it.

---

## 1) What "Workflow Orchestration" Means Here

A workflow is a multi-step process with:

- explicit states
- durable progress tracking
- retry behavior
- idempotency controls
- failure and compensation rules

If a worker crashes at step 3 of 5, your system must resume safely without duplicated external side effects.

---

## 2) Acronyms You Should Know

| Acronym | Meaning | Why it matters |
|---|---|---|
| **DAG** | Directed Acyclic Graph | workflow steps with dependencies |
| **TTL** | Time To Live | expiry for temporary holds/events |
| **DLQ** | Dead Letter Queue | failed tasks after max retries |
| **SLA/SLO** | Service Level Agreement/Objectives | operational reliability targets |
| **Idempotency** | safe repeated execution | crucial for retryable side effects |
| **Outbox** | post-commit event table | prevents event loss after DB commit |

---

## 3) OOH Manager Workflow Boundaries

### API-side orchestration (synchronous)

- validate request + permissions
- open DB transaction
- mutate domain state (offers/reservations)
- insert outbox events
- commit transaction

### Worker-side orchestration (asynchronous)

- claim work from queue/outbox
- call external dependencies (CRM/Slack/email/AI)
- retry transient failures
- persist status and audit trail

Hard separation rule: API handles immediate user-path correctness; worker handles eventual side effects.

---

## 4) Reservation State Machine (Core Domain Example)

```text
free -> option -> reserved -> sold
```

Rules:

- transitions are server-side only
- transitions use row lock + transaction
- temporary option holds use TTL/expiry cleanup

Why this matters: without lock-safe transitions, two users can reserve the same media simultaneously.

---

## 5) Durable Workflow Storage Pattern

Even when using BullMQ, you still need domain durability in PostgreSQL.

Typical tables:

- `reservations` / `offers` domain tables
- `outbox_events` for guaranteed delivery after commit
- optional `workflow_runs` table for complex custom orchestration metadata

Outbox example:

```sql
CREATE TABLE outbox_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  event_type TEXT NOT NULL,
  aggregate_type TEXT NOT NULL,
  aggregate_id UUID NOT NULL,
  payload_json JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',
  attempts INTEGER NOT NULL DEFAULT 0,
  available_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 6) Transaction + Outbox Pattern (No Event Loss)

### Problem without outbox

1. API updates DB
2. API crashes before sending external event
3. state changed, event lost

### Solution with outbox

1. same DB transaction writes domain change + outbox row
2. worker later reads outbox row and delivers side effect
3. status updated to delivered/failed/retry

This guarantees: if domain commit happened, delivery intent is persisted.

---

## 7) BullMQ Orchestration Model

In this stack, BullMQ is execution infrastructure:

- queue stores pending jobs
- worker executes jobs
- retry/backoff is configurable per job
- queue separation isolates workloads

Recommended queue groups:

- `exports`
- `notifications`
- `crm-sync`
- `ai`
- `reservations`
- `outbox`

Do not run all job types in one queue with same concurrency policy.

---

## 8) Retry Strategy and Failure Classification

Retry only transient failures:

- timeout/network issues
- upstream `429` / `503`
- temporary dependency outage

Do not endlessly retry:

- schema validation errors
- permission/auth failures
- irrecoverable domain errors

Policy baseline:

- exponential backoff with jitter
- max attempts capped
- move to DLQ/failed state + alert after exhaustion

---

## 9) Idempotency for Side Effects

At-least-once execution means duplicates can happen. Side effects must be idempotent.

Pattern:

1. derive deterministic idempotency key from business identity
2. record key in dedupe table with unique constraint
3. skip/replay safely if key already processed

```sql
CREATE TABLE external_call_dedupe (
  idempotency_key TEXT PRIMARY KEY,
  provider TEXT NOT NULL,
  response_json JSONB,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 10) Scheduling and Time-Based Work

Common scheduled tasks:

- option hold expiry cleanup
- reminders and notifications
- integration sync batches
- export generation retries

Use delayed/repeat jobs where timing is approximate.
Use DB-driven scheduler logic where timing must reflect transactional truth.

---

## 11) Compensation (When Partial Success Happened)

In real workflows, step 3 can fail after step 1 and 2 succeeded.

Compensation pattern:

1. define compensating action per irreversible step where possible
2. emit compensation event and audit status
3. surface partial-failure state explicitly

Example:

- reservation changed -> external CRM sync failed permanently
- reservation remains valid
- CRM sync marked failed, retried, then escalated for manual action

Compensation is controlled damage management, not perfect rollback.

---

## 12) Observability for Workflows

Minimum instrumentation:

- correlation IDs linking HTTP request -> outbox event -> queue job
- queue lag metrics (oldest waiting job age)
- success/failure/retry counters per job type
- processing duration histograms
- DLQ growth alerts

Without this, you cannot debug production workflow incidents quickly.

---

## 13) Runbooks You Should Have

1. replay outbox events safely
2. drain/stop workers during deploy
3. investigate queue backlog
4. classify and process DLQ items
5. disable specific integration temporarily (feature flag/circuit breaker)

If a workflow issue happens at 3 AM, runbook quality matters more than architecture diagrams.

---

## 14) Common Pitfalls

1. **No idempotency keys** -> duplicate emails/CRM updates/payments.
2. **Outbox missing** -> events lost between DB commit and external call.
3. **Single queue for all workloads** -> starvation and high latency variance.
4. **Retrying everything** -> endless poison-message loops.
5. **No correlation IDs** -> impossible cross-service debugging.
6. **No compensation path** -> partial failures become silent data drift.

---

## 15) Flutter/Dart Mental Mapping

| Workflow concept | Flutter analogy |
|---|---|
| explicit workflow states | Cubit/BLoC state machine |
| retry/backoff | HTTP retry interceptor policy |
| persisted workflow state | storing state beyond app process lifecycle |
| queue worker | background isolate/task runner |
| compensation flow | explicit error recovery path |

Analogy is useful, but backend orchestration must survive process crashes and distributed retries.

---

## 16) Practice Tasks

1. Implement DB transaction + outbox insert for one mutation endpoint.
2. Build `outbox` worker that claims pending events and sends external notification.
3. Add idempotency dedupe table and enforce it in worker processing.
4. Configure retry/backoff policy and validate transient vs permanent error handling.
5. Add queue lag and DLQ alerts for one critical workflow.

---

**Previous:** [11-observability-basics.md](./11-observability-basics.md) - Observability Basics  
**Next:** [13-redis-bullmq.md](./13-redis-bullmq.md) - Redis & BullMQ
