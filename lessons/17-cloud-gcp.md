# 17 - Cloud Deployment Fundamentals (Railway + PlanetScale + Cloudflare)

As a Flutter developer, you usually ship binaries and rely on Apple/Google runtime infrastructure.

In fullstack systems, you own uptime, scaling, and operational safety. This lesson explains the cloud model used by OOH Manager: **Railway (compute + Redis), PlanetScale Postgres (database), Cloudflare (frontend CDN + object storage)**.

Note: the filename keeps historical course numbering (`17-cloud-gcp.md`), but the lesson content reflects the current OOH Manager platform stack.

---

## 1) Architecture at a Glance

```text
Browser
  -> Cloudflare Pages (Vite SPA static files)
  -> NestJS API on Railway
  -> PlanetScale Postgres (+ PostGIS)
  -> Redis on Railway (BullMQ, rate limits)
  -> NestJS worker on Railway
  -> Cloudflare R2 (S3-compatible file storage)
```

Key idea: use best-in-class managed services per layer while keeping protocols standard (Postgres, Redis, S3 API) for portability.

---

## 2) Acronyms You Need for Cloud Work

| Acronym | Meaning | Why it matters |
|---|---|---|
| **CDN** | Content Delivery Network | Pages serves SPA globally with low latency |
| **HA** | High Availability | Database remains available across failures |
| **PITR** | Point-In-Time Recovery | Restore DB to exact time before bad change |
| **SLO** | Service Level Objective | Reliability target (latency/error budget) |
| **RPO** | Recovery Point Objective | Acceptable data loss window |
| **RTO** | Recovery Time Objective | Acceptable recovery time window |
| **CI/CD** | Continuous Integration/Delivery | automated tests and deploy pipeline |
| **IaC** | Infrastructure as Code | version-controlled infra provisioning |

---

## 3) Why This Multi-Provider Setup Was Chosen

For OOH Manager (internal business app):

- predictable low traffic with occasional bursts
- need fast iteration with small team
- keep monthly costs controlled
- avoid running own Kubernetes/platform team

Provider roles:

- **Railway**: easiest path for containerized API/worker deployments
- **PlanetScale Postgres**: managed relational durability + backups + HA options
- **Cloudflare Pages**: free/low-cost static hosting with global edge
- **Cloudflare R2**: S3-compatible storage with favorable egress pricing

Tradeoff accepted: more than one provider means more dashboards/accounts, but better cost-performance per layer.

---

## 4) Environment Strategy

Use explicit environments with isolation boundaries:

### Local

- `apps/web` dev server
- `apps/api` and `apps/worker` locally
- Docker Compose for Postgres/PostGIS + Redis + LocalStack

### Preview (per PR)

- temporary Railway preview for API/worker/Redis
- temporary Cloudflare Pages preview URL for SPA
- isolated env vars and test data

### Production

- Railway production services (API and worker as separate services)
- PlanetScale production database
- Cloudflare Pages production branch deploy
- Cloudflare R2 production bucket(s)

---

## 5) Railway Fundamentals (API + Worker + Redis)

Railway concepts:

- **Project**: grouping of services
- **Service**: one deployable unit (API, worker, Redis)
- **Environment**: prod/preview variables and service config
- **Deploy**: build + release from Git commit

Recommended service split:

- `api` service (NestJS HTTP)
- `worker` service (NestJS BullMQ consumers)
- `redis` service (queue backend)

Why split API and worker:

- independent scaling
- job spikes do not throttle HTTP requests
- clearer alerts and on-call diagnosis

Operational tips:

- configure startup probes/health checks
- set CPU/memory limits per service
- use `SIGTERM` graceful shutdown in both API and worker

---

## 6) PlanetScale Postgres Fundamentals

What you need to understand:

- managed PostgreSQL availability and backups
- PostGIS extension for geospatial queries
- connection limits and pooling behavior
- restore procedures (PITR and backups)

DB responsibilities in this architecture:

- transactional business data
- reservation and offer invariants
- audit records
- feature flags
- outbox events for external integration reliability

Connection model recommendation:

- use `postgres` driver built-in pooling (`max` option)
- scale app replicas with awareness of total connection pressure
- introduce PgBouncer only if sustained connection saturation appears

---

## 7) Cloudflare Pages (Frontend Hosting)

Why Pages fits this SPA:

- static artifact deployment (`dist/`)
- global CDN by default
- preview URLs per pull request
- no app server runtime to patch/manage

Critical SPA requirement:

- all non-asset routes should resolve to `index.html` (client-side router handles path)

Typical `_redirects` rule:

```text
/*    /index.html   200
```

---

## 8) Cloudflare R2 (Object Storage)

R2 is S3-compatible object storage used for:

- photos/media assets
- generated PDF/XLSX/PPTX/DOCX exports
- large files that should not live in Postgres/Redis

Key concepts:

- bucket = container
- object key = file identifier/path-like string
- signed URL = time-limited secure access to private files

Do not serve private files directly without signed URL controls.

---

## 9) Security and Access Control in Cloud Environments

Baseline controls:

1. Separate credentials per environment (local/preview/prod)
2. Least privilege for service tokens/keys
3. No secrets in git repo
4. Secret rotation plan
5. Audit logs for privileged actions

Backend-level security remains in NestJS:

- JWT validation
- RBAC policy enforcement
- route-level throttling
- audit logging of business-critical actions

Cloud platform does not replace application authorization.

---

## 10) CI/CD Flow (GitHub Actions + Platform Auto Deploy)

Typical pipeline:

1. PR opened -> lint/typecheck/tests
2. preview deploys generated
3. PR merged to `main`
4. Railway deploys API + worker
5. Cloudflare Pages deploys SPA
6. post-deploy health checks run

Required pipeline gates:

- no failing tests
- no broken migrations
- no missing required env vars
- no unresolved critical vulnerabilities

---

## 11) Scaling Model

### Frontend

- static assets on CDN (usually no manual scaling)

### API

- scale by replicas when p95 latency or CPU rises
- keep DB pool sizing aligned with replica count

### Worker

- scale by queue lag and job age
- tune BullMQ concurrency by queue type

### Database

- monitor connection usage, slow queries, lock contention
- optimize query/indexes before throwing hardware at problems

### Redis

- monitor memory and eviction behavior
- split heavy queues/workloads if one queue dominates resources

---

## 12) Cost Model and FinOps Basics

You need cost visibility early, not after surprise bills.

Track monthly:

- compute cost per service (API/worker)
- DB plan cost + storage growth
- Redis memory tier cost
- object storage volume + request costs
- CDN bandwidth/egress profile

Useful metrics:

- cost per API request
- cost per processed queue job
- cost per generated document

Link cost changes to release events to identify regressions.

---

## 13) Incident Readiness (Practical Runbooks)

Minimum runbooks to write and test:

1. API outage response
2. queue backlog incident
3. database restore drill
4. bad migration rollback
5. expired credential rotation

Incident basics:

- detect quickly (alerts)
- stabilize (stop bleeding)
- recover service
- document root cause and prevention

If runbooks exist only in heads, you do not have operational readiness.

---

## 14) Portability Strategy (Avoid Provider Lock-In)

OOH Manager keeps portability by:

- containerized apps
- env-var-driven config
- standard protocols (Postgres/Redis/S3)
- no provider SDKs inside core business logic

Result: moving providers is painful but feasible, not a rewrite.

---

## 15) Common Pitfalls

1. **Treating preview and prod as the same data scope**: leads to accidental real-data damage.
2. **No DB restore drills**: backup existence is not restore confidence.
3. **Scaling API without DB pool planning**: causes connection storms.
4. **Single queue for all workloads**: latency-sensitive jobs get stuck behind heavy jobs.
5. **Secrets in `.env` committed by mistake**: immediate security incident.
6. **No alert thresholds**: outages discovered by users first.

---

## 16) Flutter/Dart Mental Mapping

| Cloud/backend concept | Flutter analogy |
|---|---|
| preview environments per PR | TestFlight/internal build per branch flow |
| API + worker service split | UI isolate/service separation for heavy tasks |
| managed DB backups/PITR | release rollback capability |
| CDN static hosting | Flutter web static build hosting |
| runbook-driven incident response | production release checklist and hotfix procedure |

The big mindset shift: backend cloud systems are long-running shared systems, not user-device-local runtimes.

---

## 17) Practice Tasks

1. Draw your local/preview/prod topology and list credentials used per environment.
2. Deploy API and worker as separate services, then trigger a queue load test and observe worker-only scaling.
3. Configure Cloudflare Pages preview deployment and verify route fallback behavior.
4. Implement signed URL file download flow from R2 and verify expiration behavior.
5. Write a one-page incident runbook for "Redis outage causes queue backlog" and run a tabletop drill.

---

**Previous:** [16-nestjs.md](./16-nestjs.md) - NestJS
**Next:** [18-infrastructure-as-code.md](./18-infrastructure-as-code.md) - Infrastructure as Code
