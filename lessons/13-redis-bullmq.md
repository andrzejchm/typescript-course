# 13 - Redis & BullMQ for OOH Manager

Redis and BullMQ are the async backbone of the stack.

In OOH Manager, anything slow, retryable, or integration-heavy goes through queues so API latency stays predictable.

---

## 1) How Redis and BullMQ Are Used in This Stack

Redis roles:

- BullMQ queue storage (jobs, states, retries)
- Distributed rate limiting (`@nestjs/throttler` Redis backend)
- Short-lived state with TTL (for temporary holds, counters, dedupe windows)

BullMQ roles:

- Background jobs (exports, notifications, CRM sync, AI tasks)
- Retry/backoff policies for transient failures
- Concurrency control per queue
- Delayed/scheduled jobs

Architecture summary:

- API enqueues jobs
- Worker consumes jobs from Redis-backed queues
- PostgreSQL remains the source of truth for business state

---

## 2) Acronyms You Need

| Acronym | Meaning | Why it matters |
|---|---|---|
| **TTL** | Time To Live | Redis key expiration (auto-delete) |
| **DLQ** | Dead Letter Queue | Jobs that exhausted retries |
| **SLO** | Service Level Objective | Reliability target (latency/error budget) |
| **HPA** | Horizontal Pod Autoscaler | General autoscaling concept (more replicas) |
| **QoS** | Quality of Service | Throughput/latency/retry behavior for queues |
| **At-least-once** | Delivery guarantee | A job can run more than once; handlers must be idempotent |

---

## 3) Redis Fundamentals (What Matters in Production)

Redis is an in-memory key-value server with atomic operations.

What makes it useful for backend infrastructure:

- very low-latency reads/writes
- built-in structures (string/hash/list/set/sorted set)
- key expiration (`EXPIRE`, TTL)
- atomic counters (`INCR`)

What Redis is not:

- not your main relational database
- not for complex joins/ad-hoc analytics
- not for large permanent blobs

Flutter analogy: Redis is like a fast app-wide shared cache service, not like your durable SQLite/Drift database.

---

## 4) Basic Redis Setup and Usage

```bash
# local
docker run --name redis -p 6379:6379 -d redis:7

# verify
redis-cli ping
```

```bash
pnpm add ioredis
```

```typescript
import Redis from "ioredis";

export const redis = new Redis(process.env.REDIS_URL ?? "redis://localhost:6379");

await redis.set("health:redis", "ok", "EX", 30);
const value = await redis.get("health:redis");
```

Always set TTL for cache-like keys unless permanence is required.

---

## 5) Caching Pattern You Will Actually Use

Use cache-aside for expensive reads.

```typescript
async function getOfferById(id: string) {
  const key = `offer:${id}`;
  const cached = await redis.get(key);
  if (cached) {
    return JSON.parse(cached);
  }

  const offer = await dbQueryOfferById(id); // PostgreSQL read
  if (!offer) {
    return null;
  }

  await redis.set(key, JSON.stringify(offer), "EX", 300);
  return offer;
}

async function updateOffer(id: string, patch: Record<string, unknown>) {
  const updated = await dbUpdateOffer(id, patch);
  await redis.del(`offer:${id}`); // explicit invalidation
  return updated;
}
```

Important: cache invalidation is part of your write path design, not an afterthought.

---

## 6) Distributed Rate Limiting in NestJS

For multi-instance APIs, memory-only rate limiting is not enough. Use Redis-backed throttling.

```bash
pnpm add @nestjs/throttler @nest-lab/throttler-storage-redis
```

```typescript
import { Module } from "@nestjs/common";
import { APP_GUARD } from "@nestjs/core";
import { ThrottlerGuard, ThrottlerModule } from "@nestjs/throttler";
import { ThrottlerStorageRedisService } from "@nest-lab/throttler-storage-redis";

@Module({
  imports: [
    ThrottlerModule.forRoot({
      throttlers: [{ ttl: 60_000, limit: 120 }],
      storage: new ThrottlerStorageRedisService(process.env.REDIS_URL!),
    }),
  ],
  providers: [{ provide: APP_GUARD, useClass: ThrottlerGuard }],
})
export class AppModule {}
```

Tune limits by endpoint risk:

- tighter on login/acceptance endpoints
- looser on read-heavy endpoints

---

## 7) BullMQ Core Mental Model

BullMQ separates producers and consumers:

- **Queue/producer**: adds jobs
- **Worker/consumer**: processes jobs
- **Redis**: stores job state and scheduling metadata

At-least-once semantics means duplicates are possible. Processors must be idempotent.

---

## 8) NestJS + BullMQ Integration

```bash
pnpm add @nestjs/bullmq bullmq
```

### Queue registration

```typescript
// queues.module.ts
import { Module } from "@nestjs/common";
import { BullModule } from "@nestjs/bullmq";

@Module({
  imports: [
    BullModule.forRoot({
      connection: {
        url: process.env.REDIS_URL,
      },
    }),
    BullModule.registerQueue(
      { name: "exports" },
      { name: "notifications" },
      { name: "crm-sync" },
      { name: "ai" },
      { name: "outbox" },
    ),
  ],
  exports: [BullModule],
})
export class QueuesModule {}
```

### Producer example (API side)

```typescript
import { InjectQueue } from "@nestjs/bullmq";
import { Injectable } from "@nestjs/common";
import { Queue } from "bullmq";

@Injectable()
export class ExportService {
  constructor(@InjectQueue("exports") private readonly exportsQueue: Queue) {}

  async enqueueOfferExport(offerId: string, userId: string) {
    await this.exportsQueue.add(
      "generate-offer-pdf",
      { offerId, userId },
      {
        attempts: 5,
        backoff: { type: "exponential", delay: 1000 },
        removeOnComplete: 1000,
        removeOnFail: 5000,
      },
    );
  }
}
```

### Worker processor example

```typescript
import { Processor, WorkerHost } from "@nestjs/bullmq";
import { Job } from "bullmq";

@Processor("exports")
export class ExportsProcessor extends WorkerHost {
  async process(job: Job<{ offerId: string; userId: string }>) {
    if (job.name !== "generate-offer-pdf") {
      return;
    }

    await job.updateProgress(10);

    // 1) read offer snapshot from PostgreSQL
    // 2) render PDF
    // 3) upload to R2
    // 4) update DB with file reference

    await job.updateProgress(100);
  }
}
```

---

## 9) Queue Topology (Recommended)

Use domain queues, not one giant queue:

- `exports` - heavy document generation
- `notifications` - email/slack notifications
- `crm-sync` - external CRM integration jobs
- `ai` - AI enrichment/drafting jobs
- `reservations` - reservation-side async tasks
- `outbox` - guaranteed delivery of post-commit events

Why split:

- different concurrency and retry needs
- failures in one queue do not starve others
- clearer observability and on-call debugging

---

## 10) Idempotency Rules for Job Processors

Because jobs may run more than once:

1. Build deterministic idempotency keys (example: `offer:{id}:export:{version}`)
2. Store "already processed" markers in PostgreSQL/Redis
3. Make external API calls idempotent when provider supports idempotency keys
4. Keep side effects behind transactional guards where possible

Example dedupe table:

```sql
CREATE TABLE job_dedupe (
  idempotency_key TEXT PRIMARY KEY,
  job_name TEXT NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## 11) Retries, Backoff, and DLQ Strategy

Not all failures should be retried.

Retry these:

- network timeouts
- transient upstream `429` / `503`
- short-lived dependency outages

Do not retry forever:

- validation errors
- malformed payloads
- authorization failures

Typical policy:

- `attempts: 3-8`
- exponential backoff
- failed-after-max -> DLQ or failed state + alert

Add jitter to avoid retry storms when many jobs fail at once.

---

## 12) Outbox + BullMQ (Reliable Integration Delivery)

Pattern:

1. API transaction updates business data and inserts outbox row
2. outbox poller claims pending rows
3. poller enqueues queue jobs (`outbox` queue)
4. worker performs external call (CRM/email/slack)
5. marks outbox row delivered or schedules retry

This gives exactly what you want operationally:

- no event loss after DB commit
- retryability without blocking user request
- auditable integration state

---

## 13) Monitoring and Operations

Track at least:

- queue depth (waiting jobs)
- job latency (enqueue -> complete)
- failure rate per job type
- retry count distribution
- worker concurrency saturation
- Redis memory usage

Useful tooling:

- Bull Board for queue UI
- structured logs (`jobId`, `queue`, `attempt`, `correlationId`)
- alerts on queue lag spikes and DLQ growth

---

## 14) Production Checklist

- Separate Redis connections where required (pub/sub or blocked connections)
- Graceful shutdown (`worker.close()` on SIGTERM)
- Timeouts on all external calls from workers
- Queue-specific concurrency and limiter settings
- Explicit failure handling and alerting
- TTL policy for temporary Redis keys
- Memory cap and eviction policy tuned (`allkeys-lru` for cache workloads)

Graceful shutdown example:

```typescript
process.on("SIGTERM", async () => {
  await worker.close();
  await redis.quit();
  process.exit(0);
});
```

---

## 15) Common Pitfalls

1. **Assuming exactly-once processing**: BullMQ is at-least-once, so duplicates happen.
2. **Putting huge payloads in jobs**: keep payload small, store heavy data in DB/object storage.
3. **Single mega-queue**: mixed workloads starve each other.
4. **No idempotency keys**: retries create duplicate side effects.
5. **No backpressure strategy**: queue lag grows silently until users notice.
6. **Using Redis as primary DB**: breaks durability and queryability expectations.

---

## 16) Flutter/Dart Mental Mapping

| Flutter/Dart | Redis/BullMQ equivalent |
|---|---|
| `shared_preferences` | Redis key-value cache |
| `Stream<T>` events | Redis pub/sub (non-durable) |
| `WorkManager` / `BGTaskScheduler` | BullMQ worker |
| retry policy in Dio | BullMQ attempts + backoff |
| isolate-heavy background task | dedicated worker process |

The important difference: backend workers must survive restarts, duplicates, and distributed concurrency.

---

## 17) Practice Tasks

1. Build a Redis-backed rate limiter in NestJS and verify behavior under concurrent load.
2. Create `exports` and `notifications` queues with different retry/concurrency configs.
3. Implement one idempotent export processor with dedupe table.
4. Add Bull Board and verify you can inspect failed jobs and retries.
5. Implement outbox-to-queue flow: DB commit -> outbox row -> enqueue -> worker delivery.

---

**Previous:** [12-workflow-orchestration.md](./12-workflow-orchestration.md) - Workflow Orchestration  
**Next:** [14-microservices-devops.md](./14-microservices-devops.md) - Service Architecture and DevOps
