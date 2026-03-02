# 16 - NestJS for the OOH Manager Architecture

NestJS is the backbone of both the API and worker apps in OOH Manager.

If Express gives you primitives, NestJS gives you a full architecture system: modules, dependency injection, guards, interceptors, and predictable structure across teams.

For a senior Flutter developer, the fastest way to learn NestJS is to map it to patterns you already use (GetIt, GoRouter guards, Dio interceptors, feature modules).

---

## 1) Where NestJS Sits in This Stack

OOH Manager monorepo:

```text
apps/web      -> Vite + React SPA
apps/api      -> NestJS API (sync request/response business logic)
apps/worker   -> NestJS worker (async BullMQ job processors)

packages/contracts -> shared Zod schemas + typed client
packages/db        -> Drizzle schemas + query functions + migrations
```

NestJS responsibilities:

- enforce business invariants (reservation transitions, offer version rules)
- enforce security boundaries (auth, RBAC)
- orchestrate DB + queue interactions
- expose API docs and health endpoints
- host worker processors for async integrations

Hard rule from architecture: if behavior affects money, availability, permissions, audit, or external side effects, it belongs in backend service code, not frontend UI code.

---

## 2) Acronyms and Terms You Will See Often

| Term | Meaning | Why it matters |
|---|---|---|
| **DI** | Dependency Injection | NestJS core mechanism for wiring classes |
| **DTO** | Data Transfer Object | Typed input/output boundary shape |
| **RBAC** | Role-Based Access Control | Permissions by role |
| **JWT** | JSON Web Token | Signed token sent in `Authorization` header |
| **SSO** | Single Sign-On | Azure AD / Microsoft 365 login flow |
| **IOC container** | Inversion of Control container | Runtime registry that creates/injects providers |
| **Guard** | Authorization gate | Allows/blocks request before handler runs |
| **Pipe** | Validation/transformation stage | Ensures input is safe/typed |
| **Interceptor** | Around-handler wrapper | Logging, timing, response shaping |

---

## 3) Flutter-to-NestJS Mapping

| NestJS | Flutter/Dart equivalent | Purpose |
|---|---|---|
| `@Module()` | feature DI module (GetIt registrations) | groups providers/controllers |
| `@Controller()` + decorators | route table (`GoRoute`) | binds HTTP paths to handlers |
| `@Injectable()` service | repository/use-case class | domain logic |
| constructor injection | GetIt constructor injection | dependency wiring |
| Guard (`CanActivate`) | route redirect/auth guard | access control |
| Interceptor | Dio interceptor | cross-cutting behavior |
| Pipe | input parser/validator before use-case | boundary safety |
| Exception filter | global error handler | consistent error output |

If you already architect Flutter by feature + DI + guarded routing, NestJS will feel familiar.

---

## 4) Bootstrapping a NestJS App

```bash
pnpm add @nestjs/common @nestjs/core @nestjs/platform-express reflect-metadata rxjs
pnpm add @nestjs/config @nestjs/swagger
pnpm add zod nestjs-zod
pnpm add pino nestjs-pino
```

`main.ts` with production-safe defaults:

```typescript
import { NestFactory } from "@nestjs/core";
import { Logger } from "nestjs-pino";
import { ZodValidationPipe } from "nestjs-zod";
import { AppModule } from "./app.module";

async function bootstrap() {
  const app = await NestFactory.create(AppModule, { bufferLogs: true });

  app.useLogger(app.get(Logger));
  app.useGlobalPipes(new ZodValidationPipe());
  app.enableCors({
    origin: ["https://app.example.com"],
    credentials: true,
  });
  app.enableShutdownHooks();

  await app.listen(process.env.PORT ? Number(process.env.PORT) : 4000);
}

bootstrap();
```

---

## 5) Core Building Blocks (Controller -> Service -> Query)

### Controller: HTTP boundary only

```typescript
import { Body, Controller, Get, Param, Post } from "@nestjs/common";
import { OffersService } from "./offers.service";
import { CreateOfferDto } from "./offers.dto";

@Controller("offers")
export class OffersController {
  constructor(private readonly offersService: OffersService) {}

  @Get(":id")
  findById(@Param("id") id: string) {
    return this.offersService.findById(id);
  }

  @Post()
  create(@Body() dto: CreateOfferDto) {
    return this.offersService.create(dto);
  }
}
```

### Service: business logic + invariants

```typescript
import { Injectable, NotFoundException } from "@nestjs/common";
import { createOffer, findOfferById } from "@ooh/db";
import { DB } from "../db/db.types";
import { CreateOfferDto } from "./offers.dto";

@Injectable()
export class OffersService {
  constructor(private readonly db: DB) {}

  async findById(id: string) {
    const offer = await findOfferById(this.db, id);
    if (!offer) {
      throw new NotFoundException(`Offer ${id} not found`);
    }
    return offer;
  }

  async create(dto: CreateOfferDto) {
    // business rules go here, not in controller
    return createOffer(this.db, dto);
  }
}
```

### Module: wiring

```typescript
import { Module } from "@nestjs/common";
import { OffersController } from "./offers.controller";
import { OffersService } from "./offers.service";
import { DbModule } from "../db/db.module";

@Module({
  imports: [DbModule],
  controllers: [OffersController],
  providers: [OffersService],
  exports: [OffersService],
})
export class OffersModule {}
```

---

## 6) Zod-First Validation (Shared Contracts)

OOH Manager uses shared Zod schemas in `packages/contracts`.

Example schema:

```typescript
import { z } from "zod";

export const createOfferSchema = z.object({
  clientId: z.string().uuid(),
  title: z.string().min(1).max(200),
  budgetCents: z.number().int().positive(),
});
```

Use it as NestJS DTO via `nestjs-zod`:

```typescript
import { createZodDto } from "nestjs-zod";
import { createOfferSchema } from "@ooh/contracts";

export class CreateOfferDto extends createZodDto(createOfferSchema) {}
```

Why this matters:

- same schema validates frontend forms, API input, and typed client responses
- fewer "works in one layer, fails in another" bugs
- refactors fail at compile time when contracts drift

---

## 7) Dependency Injection Deep Dive

NestJS IOC container resolves dependencies by token (class or custom token).

### Standard provider

```typescript
@Injectable()
export class ReservationService {}
```

### Custom provider (factory)

```typescript
{
  provide: "REQUEST_ID_GENERATOR",
  useFactory: () => () => crypto.randomUUID(),
}
```

### Scope options

| Scope | Behavior | Use when |
|---|---|---|
| `DEFAULT` (singleton) | one instance app-wide | almost always |
| `TRANSIENT` | new instance per injection | stateless helper needing isolation |
| `REQUEST` | new instance per HTTP request | request context propagation |

Use singleton by default. Request scope can cascade and hurt performance.

---

## 8) Request Lifecycle (Exactly Where Logic Runs)

NestJS pipeline:

```text
Request
  -> Middleware
  -> Guards
  -> Interceptors (before)
  -> Pipes
  -> Controller
  -> Service
  -> Interceptors (after)
  -> Exception filters
Response
```

### Practical rule of thumb

- Middleware: request IDs, low-level request shaping
- Guards: auth + permissions checks
- Pipes: validation/coercion
- Services: business rules and side effects orchestration
- Interceptors: logs/metrics/timing/response wrapping
- Filters: final error shaping

---

## 9) Authentication and Authorization Flow

Architecture-level auth pattern:

1. User logs in via Better Auth + Azure AD/Microsoft 365 SSO
2. Client stores/uses JWT
3. SPA sends `Authorization: Bearer <token>`
4. NestJS guard validates token signature and expiry
5. Guard attaches user context (id, roles, permissions)
6. RBAC guards/policies gate endpoint access

### JWT guard sketch

```typescript
import { CanActivate, ExecutionContext, Injectable, UnauthorizedException } from "@nestjs/common";
import { JwtService } from "@nestjs/jwt";

@Injectable()
export class JwtAuthGuard implements CanActivate {
  constructor(private readonly jwt: JwtService) {}

  async canActivate(context: ExecutionContext): Promise<boolean> {
    const req = context.switchToHttp().getRequest();
    const header = req.headers.authorization as string | undefined;
    const token = header?.startsWith("Bearer ") ? header.slice(7) : null;

    if (!token) {
      throw new UnauthorizedException("Missing bearer token");
    }

    try {
      req.user = await this.jwt.verifyAsync(token);
      return true;
    } catch {
      throw new UnauthorizedException("Invalid token");
    }
  }
}
```

### RBAC guard sketch

```typescript
import { CanActivate, ExecutionContext, ForbiddenException, Injectable } from "@nestjs/common";

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private readonly allowedRoles: readonly string[]) {}

  canActivate(context: ExecutionContext): boolean {
    const req = context.switchToHttp().getRequest();
    const roles = (req.user?.roles ?? []) as string[];

    const allowed = this.allowedRoles.some((role) => roles.includes(role));
    if (!allowed) {
      throw new ForbiddenException("Insufficient role");
    }

    return true;
  }
}
```

---

## 10) Data Access Pattern: NestJS + `@ooh/db`

Keep DB query code in `packages/db`, not in controllers.

Recommended layering:

- `packages/db/schema/*` - Drizzle table definitions
- `packages/db/queries/*` - reusable query functions
- NestJS service calls query functions and enforces business rules

Benefits:

- query logic reusable across API and worker
- clear separation of HTTP concerns vs data concerns
- easier testing in isolation

---

## 11) Async Jobs in NestJS Worker (`@nestjs/bullmq`)

API app enqueues work. Worker app processes jobs.

```typescript
// API side: enqueue
await this.notificationsQueue.add("send-reservation-email", {
  reservationId,
  userId,
});
```

```typescript
// Worker side: process
@Processor("notifications")
export class NotificationsProcessor extends WorkerHost {
  async process(job: Job<{ reservationId: string; userId: string }>) {
    // idempotency-safe external call
  }
}
```

Why separate app (`apps/worker`):

- independent scaling from API
- async load does not block request handlers
- cleaner operational isolation

---

## 12) Observability in NestJS

Minimum production baseline:

- structured logs (JSON) with request/job correlation IDs
- latency and error metrics per endpoint/job
- distributed traces across API -> DB -> worker
- health/readiness endpoints

`nestjs-pino` is commonly used for low-overhead structured logging.

Example log fields to include:

- `requestId`
- `userId` (if available)
- `route`
- `statusCode`
- `latencyMs`
- `jobId` / `queue` for worker logs

---

## 13) Configuration (`@nestjs/config`)

Load env once, fail fast for missing required config.

```typescript
import { Module } from "@nestjs/common";
import { ConfigModule } from "@nestjs/config";

@Module({
  imports: [
    ConfigModule.forRoot({
      isGlobal: true,
    }),
  ],
})
export class AppModule {}
```

Use `getOrThrow` for required values:

```typescript
const redisUrl = this.config.getOrThrow<string>("REDIS_URL");
```

---

## 14) Testing Strategy

### Unit tests (service logic)

Use `Test.createTestingModule` and override dependencies with mocks.

### Integration tests (HTTP + DB)

- supertest for endpoint calls
- testcontainers for real Postgres/Redis where needed

### Worker tests

- test processor behavior with deterministic job payloads
- verify retry/idempotency behavior

Core principle: business rules should be in testable service/query code, not hidden in controller decorators.

---

## 15) Production Patterns You Should Use Early

1. Global validation pipe (Zod)
2. Global exception filter for consistent error shape
3. Request ID middleware
4. JWT + RBAC guards
5. Rate limiter (`@nestjs/throttler`)
6. Graceful shutdown hooks
7. OpenAPI docs via `@nestjs/swagger`

Graceful shutdown pattern:

```typescript
import { Injectable, OnModuleDestroy } from "@nestjs/common";

@Injectable()
export class DatabaseService implements OnModuleDestroy {
  async onModuleDestroy() {
    await this.dbClient.end();
  }
}
```

---

## 16) Suggested Production Project Structure

```text
apps/api/src/
  main.ts
  app.module.ts
  common/
    guards/
    filters/
    interceptors/
    middleware/
  auth/
  offers/
  reservations/
  integrations/

apps/worker/src/
  main.ts
  app.module.ts
  processors/
    exports.processor.ts
    notifications.processor.ts
    crm-sync.processor.ts
    outbox.processor.ts
```

Keep modules aligned with business domains, not technical layers only.

---

## 17) Common Pitfalls

1. **Putting business logic in controllers**: makes testing and reuse painful.
2. **Not sharing schemas**: frontend/backend drift and contract bugs grow.
3. **Skipping guards for sensitive routes**: permission bugs become security issues.
4. **Overusing request-scoped providers**: performance degradation from scope cascade.
5. **No idempotency in worker side effects**: retries trigger duplicates.
6. **Treating NestJS as magic**: it is still Node.js and you still own operational behavior.

---

## 18) Practice Tasks

1. Build one NestJS module (`offers`) with controller + service + shared Zod DTO from `packages/contracts`.
2. Add a JWT auth guard and role guard, then protect a write endpoint.
3. Integrate one query from `packages/db` into service logic and add unit tests.
4. Register one BullMQ queue in API and implement matching processor in worker app.
5. Add structured request logging with correlation ID and verify logs for one request + one job.

---

**Previous:** [15-essential-libraries.md](./15-essential-libraries.md) - Essential Libraries  
**Next:** [17-cloud-gcp.md](./17-cloud-gcp.md) - Cloud Deployment Fundamentals
