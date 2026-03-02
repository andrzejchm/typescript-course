# 08 - PostgreSQL Basics for the OOH Manager Stack

PostgreSQL is the source of truth for OOH Manager. If Redis is down, jobs wait. If PostgreSQL is down, core business stops.

For this stack, you need to understand PostgreSQL + PostGIS + Drizzle + transactions/locks, not just basic CRUD.

---

## 1) Where PostgreSQL Fits in OOH Manager

In this architecture:

- **PostgreSQL** stores transactional business data (offers, reservations, audits, feature flags)
- **PostGIS** extends PostgreSQL for geospatial queries (map/inventory lookups)
- **Drizzle ORM** is the typed query layer
- **postgres.js** is the low-level DB driver
- **drizzle-kit** manages migrations
- **drizzle-zod** auto-generates validation schemas from table definitions

Quick mental model:

- PostgreSQL = durable business state
- Redis = speed layer (queue backend, counters, short-lived state)

---

## 2) Acronym Mini-Glossary

| Acronym | Meaning | Why you care |
|---|---|---|
| **SQL** | Structured Query Language | The language PostgreSQL understands |
| **CRUD** | Create, Read, Update, Delete | Basic data operations |
| **ORM** | Object-Relational Mapper | Typed API over SQL tables |
| **ACID** | Atomicity, Consistency, Isolation, Durability | Transaction correctness guarantees |
| **MVCC** | Multi-Version Concurrency Control | How Postgres handles concurrent reads/writes safely |
| **WAL** | Write-Ahead Log | Crash recovery and replication log |
| **PITR** | Point-In-Time Recovery | Restore DB to an exact past timestamp |
| **HA** | High Availability | Survives node failures with minimal downtime |
| **DDL** | Data Definition Language | Schema changes (`CREATE TABLE`, `ALTER TABLE`) |
| **DML** | Data Manipulation Language | Data changes (`INSERT`, `UPDATE`, `DELETE`) |

---

## 3) Data Modeling: Constraints First, Code Second

Senior frontend devs often rely on runtime checks. In backend systems, enforce invariants in the database itself.

```sql
CREATE TABLE offers (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  client_id UUID NOT NULL,
  version INTEGER NOT NULL CHECK (version > 0),
  status TEXT NOT NULL CHECK (status IN ('draft', 'published', 'accepted')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (client_id, version)
);

CREATE TABLE reservations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  offer_id UUID NOT NULL REFERENCES offers(id),
  media_id UUID NOT NULL,
  state TEXT NOT NULL CHECK (state IN ('free', 'option', 'reserved', 'sold')),
  hold_expires_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (offer_id, media_id)
);
```

Rules worth memorizing:

- Use `TIMESTAMPTZ` (timezone-aware timestamps)
- Use `NOT NULL`, `CHECK`, `UNIQUE`, `FOREIGN KEY` aggressively
- Use integer cents for money (`amount_cents`), never floating point
- Let DB reject impossible states, even if app code has guards

---

## 4) Drizzle Schema (Type-Safe, SQL-First)

Drizzle gives TypeScript safety without hiding SQL.

```typescript
import { pgTable, uuid, text, timestamp, integer, uniqueIndex, check } from "drizzle-orm/pg-core";
import { sql } from "drizzle-orm";

export const offers = pgTable(
  "offers",
  {
    id: uuid("id").defaultRandom().primaryKey(),
    clientId: uuid("client_id").notNull(),
    version: integer("version").notNull(),
    status: text("status").$type<"draft" | "published" | "accepted">().notNull(),
    createdAt: timestamp("created_at", { withTimezone: true }).defaultNow().notNull(),
  },
  (table) => [
    uniqueIndex("offers_client_version_uq").on(table.clientId, table.version),
    check("offers_version_positive", sql`${table.version} > 0`),
  ],
);
```

### `drizzle-zod` (no schema duplication)

```typescript
import { createInsertSchema, createSelectSchema } from "drizzle-zod";
import { offers } from "./schema/offers";

export const insertOfferSchema = createInsertSchema(offers);
export const selectOfferSchema = createSelectSchema(offers);
```

This is a big deal: one table definition drives DB schema + runtime validation + TS types.

---

## 5) Query Layer Pattern Used in OOH Manager

Keep query functions in `packages/db/src/queries/<domain>/...`.

```typescript
// packages/db/src/queries/offers/find-offer-by-id.ts
import { eq } from "drizzle-orm";
import type { DB } from "../db";
import { offers } from "../../schema/offers";

export async function findOfferById(db: DB, id: string) {
  const [row] = await db.select().from(offers).where(eq(offers.id, id)).limit(1);
  return row ?? null;
}
```

And for SQL that is easier to express directly (especially PostGIS), use `sql\`...\``.

```typescript
import { sql } from "drizzle-orm";

export async function listNearbyInventory(db: DB, lng: number, lat: number, radiusMeters: number) {
  return db.execute(sql`
    SELECT id, title,
      ST_Distance(coordinates, ST_MakePoint(${lng}, ${lat})::geography) AS distance_meters
    FROM inventory
    WHERE ST_DWithin(coordinates, ST_MakePoint(${lng}, ${lat})::geography, ${radiusMeters})
    ORDER BY distance_meters
    LIMIT 200
  `);
}
```

---

## 6) Connection Pooling: `postgres` Driver Basics

`postgres` (porsager/postgres) has built-in connection pooling.

```typescript
import postgres from "postgres";
import { drizzle } from "drizzle-orm/postgres-js";

const client = postgres(process.env.DATABASE_URL!, {
  max: 20, // max open DB connections from this app instance
  idle_timeout: 20,
  connect_timeout: 10,
});

export const db = drizzle(client);
```

How to size pool (initial rule of thumb):

- Start around `max: 20` for one API instance
- Multiply by number of replicas to estimate total DB connection pressure
- If sustained pressure grows, consider PgBouncer (transaction pooling mode)

PgBouncer note:

- Useful when many app connections contend for limited DB slots
- If using transaction pooling, validate prepared statement behavior (`prepare: false` can be required depending on setup)

---

## 7) Transactions and Locking (Anti Double-Booking)

This is one of the most important backend concepts for Flutter devs.

In UI work, race conditions are often "annoying." In booking systems, race conditions create invalid business states.

### Reservation transition with lock

```typescript
import { sql } from "drizzle-orm";

type ReservationState = "free" | "option" | "reserved" | "sold";

export async function transitionReservationState(
  db: DB,
  reservationId: string,
  from: ReservationState,
  to: ReservationState,
) {
  return db.transaction(async (tx) => {
    const rowResult = await tx.execute(sql`
      SELECT id, state
      FROM reservations
      WHERE id = ${reservationId}
      FOR UPDATE
    `);

    const row = rowResult.rows[0] as { id: string; state: ReservationState } | undefined;
    if (!row) {
      throw new Error("Reservation not found");
    }

    if (row.state !== from) {
      throw new Error(`Invalid transition: ${row.state} -> ${to}`);
    }

    await tx.execute(sql`
      UPDATE reservations
      SET state = ${to}
      WHERE id = ${reservationId}
    `);

    return { id: reservationId, from, to };
  });
}
```

Why `FOR UPDATE` matters:

- It locks the selected row for this transaction
- Another transaction trying to lock same row waits
- Prevents two requests from transitioning same reservation simultaneously

---

## 8) Indexing Strategy for Real APIs

Indexes speed reads and cost writes. Add indexes for real query patterns, not guesses.

```sql
-- lookup by offer + newest first
CREATE INDEX idx_reservations_offer_created
ON reservations (offer_id, created_at DESC);

-- frequent filtering by active options
CREATE INDEX idx_reservations_option_active
ON reservations (hold_expires_at)
WHERE state = 'option';

-- geospatial index for PostGIS point/radius queries
CREATE INDEX idx_inventory_coordinates
ON inventory
USING GIST (coordinates);
```

Use `EXPLAIN (ANALYZE, BUFFERS)` for hot paths:

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT id, state, created_at
FROM reservations
WHERE offer_id = $1
ORDER BY created_at DESC
LIMIT 50;
```

Things to watch in plans:

- unexpected `Seq Scan` on large tables
- big sort steps that should be index-driven
- high "Rows Removed by Filter"

---

## 9) PostGIS Essentials (Maps + Spatial Search)

PostGIS gives PostgreSQL spatial types + functions.

### Enable extension

```sql
CREATE EXTENSION IF NOT EXISTS postgis;
```

### Store point data

```sql
CREATE TABLE inventory (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  title TEXT NOT NULL,
  coordinates GEOGRAPHY(POINT, 4326) NOT NULL
);
```

Insert point:

```sql
INSERT INTO inventory (title, coordinates)
VALUES ('Billboard #42', ST_MakePoint(19.94498, 50.06465)::geography);
```

Important: `ST_MakePoint` uses **longitude, latitude** order.

Radius query:

```sql
SELECT id, title
FROM inventory
WHERE ST_DWithin(
  coordinates,
  ST_MakePoint($1, $2)::geography,
  $3
);
```

---

## 10) Migration Safety: Expand/Contract

Never deploy risky schema and app behavior changes in one irreversible step.

Pattern:

1. **Expand**: add nullable column/table/index (safe)
2. Deploy code that writes both old and new representation
3. Backfill data in batches
4. Switch reads to new representation
5. **Contract**: enforce constraints and remove old column later

With Drizzle:

```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

Run migrations in CI/staging before production.

---

## 11) Outbox Pattern (No Event Loss After Commit)

When DB write and side-effect (email/CRM/Slack) both matter, use outbox.

### Why

Bad flow:

1. update DB
2. call external API
3. process crashes between steps -> inconsistent state

Outbox flow:

1. same transaction writes business row + outbox event row
2. worker reads pending outbox rows and performs side effects
3. worker marks outbox event sent/retried/failed

```sql
CREATE TABLE outbox_events (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  aggregate_type TEXT NOT NULL,
  aggregate_id UUID NOT NULL,
  event_type TEXT NOT NULL,
  payload_json JSONB NOT NULL,
  status TEXT NOT NULL DEFAULT 'pending',
  attempts INTEGER NOT NULL DEFAULT 0,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

This pattern is central for reliable integrations.

---

## 12) Idempotency (Safe Retries)

In distributed systems, retries are normal. Duplicate side effects must not happen.

Use an idempotency key table:

```sql
CREATE TABLE idempotency_records (
  key TEXT PRIMARY KEY,
  response_json JSONB NOT NULL,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

Flow:

1. client sends `Idempotency-Key`
2. transaction checks/creates record
3. duplicates return stored response instead of re-running mutation

---

## 13) Operations Checklist

- Use pooled connections (never create one connection per request)
- Set statement timeouts for runaway query protection
- Monitor lock waits and deadlocks
- Track slow queries and tune top offenders first
- Run backup + restore drills (not backup-only theater)
- Validate migrations on production-like data volume

---

## 14) Common Pitfalls

1. **No DB constraints**: app logic alone will eventually drift and allow invalid data.
2. **No row-level locking on state transitions**: race conditions create double booking.
3. **Missing geospatial index**: PostGIS queries degrade to full table scans.
4. **Over-indexing**: write performance collapses from too many speculative indexes.
5. **Unsafe migrations**: destructive schema changes in one release cause outages.
6. **No idempotency on retries**: duplicate payments/emails/integrations.

---

## 15) Flutter/Dart Mental Mapping

| Flutter/Dart | PostgreSQL stack equivalent |
|---|---|
| `freezed` model + runtime parser | Zod schema + Drizzle table schema |
| Drift transaction | PostgreSQL transaction (`BEGIN/COMMIT/ROLLBACK`) |
| `synchronized` critical section | `SELECT ... FOR UPDATE` row lock |
| `LatLng(lat, lng)` | `ST_MakePoint(lng, lat)` (order reversed) |
| local cache stale issue | stale DB read without transaction/lock strategy |

Analogy helps onboarding, but backend correctness is stricter because many users/processes mutate the same data concurrently.

---

## 16) Practice Tasks

1. Create `offers`, `reservations`, and `outbox_events` tables with proper constraints and indexes.
2. Implement `findOfferById` and `listReservationsByOffer` query functions in `packages/db` style.
3. Implement a transaction-safe reservation state transition using `FOR UPDATE` and test race behavior.
4. Add PostGIS `GEOGRAPHY(POINT, 4326)` to inventory and implement radius search query.
5. Add an idempotent create endpoint using `Idempotency-Key` table and verify duplicate request behavior.

---

**Previous:** [07-express-basics.md](./07-express-basics.md) - Express Basics  
**Next:** [09-backend-concepts.md](./09-backend-concepts.md) - Backend Concepts
