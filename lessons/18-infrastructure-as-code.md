# 18 - Infrastructure as Code for the OOH Manager Stack

Clicking through dashboards is fine for experiments. It is not fine for reproducible production systems.

Infrastructure as Code (IaC) means infrastructure changes are version-controlled, reviewed, and repeatable, just like application code.

For OOH Manager, this includes cloud resources (Cloudflare), deployment automation (GitHub Actions + platform config), and schema evolution (Drizzle migrations).

In this course, IaC is taught as a layered practice (infra resources + deployment automation + migration discipline), not only as Terraform syntax.

---

## 1) What "Infrastructure as Code" Means in Practice

IaC is not only "Terraform files." In real teams it is a combination of:

1. **Provisioning as code** (Terraform/OpenTofu)
2. **Deployment pipeline as code** (GitHub Actions workflows)
3. **Platform/service config as code** (service manifests, Dockerfiles)
4. **Database schema as code** (migrations in git)

All four matter. If one is manual-only, that layer still has drift risk.

---

## 2) Acronyms You Should Know

| Acronym | Meaning | Why it matters |
|---|---|---|
| **IaC** | Infrastructure as Code | reproducible infra changes |
| **DRY** | Don't Repeat Yourself | avoid copy-paste infra definitions |
| **TTL** | Time To Live | DNS/cache expiration behavior |
| **DNS** | Domain Name System | routing domain names to services |
| **CI/CD** | Continuous Integration/Delivery | automate plan/apply/deploy checks |
| **Drift** | infra state != code state | hidden production risk |
| **State file** | IaC resource tracking file | links code resources to real cloud IDs |

---

## 3) Why IaC Matters for This Architecture

OOH Manager has multiple providers:

- Railway (API/worker/Redis)
- PlanetScale Postgres
- Cloudflare Pages + R2 + DNS

Without code-driven infrastructure:

- previews become inconsistent
- production changes are hard to audit
- teammate onboarding is slow and error-prone
- incidents are harder to recover from

IaC gives:

- repeatability
- code review trail
- safer rollback strategy
- easier environment cloning (preview/staging/prod)

---

## 4) Terraform/OpenTofu Fundamentals

You declare desired resources. Tool computes and applies diff.

Core workflow:

```bash
terraform init
terraform plan
terraform apply
```

Read plan output like a git diff:

- `+` create
- `~` update
- `-` destroy

Never skip `plan` review, especially for production.

---

## 5) Suggested Repo Structure for IaC

```text
infra/
  modules/
    cloudflare-pages/
    cloudflare-r2/
    dns/
  environments/
    preview/
    production/
  README.md

.github/
  workflows/
    ci.yml
    deploy.yml
    infra-plan.yml
```

Keep environment-specific values in `environments/*` and shared logic in modules.

---

## 6) Example: Cloudflare Resources with Terraform

Below is an example style for Cloudflare-managed resources.

```hcl
terraform {
  required_version = ">= 1.7"

  required_providers {
    cloudflare = {
      source  = "cloudflare/cloudflare"
      version = "~> 5.0"
    }
  }
}

provider "cloudflare" {
  api_token = var.cloudflare_api_token
}

variable "cloudflare_account_id" {
  type = string
}

variable "domain" {
  type = string
}
```

R2 bucket (object storage):

```hcl
resource "cloudflare_r2_bucket" "assets" {
  account_id = var.cloudflare_account_id
  name       = "ooh-assets-prod"
  location   = "WEUR"
}
```

DNS records:

```hcl
resource "cloudflare_dns_record" "app" {
  zone_id = var.cloudflare_zone_id
  name    = "app"
  type    = "CNAME"
  content = "ooh-manager.pages.dev"
  proxied = true
  ttl     = 1
}
```

If your exact provider/resource names differ by version, keep the pattern the same: provider pinned, variables explicit, plan reviewed.

---

## 7) Railway and PlanetScale: Config-as-Code Strategy

Not every platform has equally mature Terraform support in all teams/workflows.

For these services, a practical "as code" approach is:

1. Keep Dockerfiles and runtime command config in repo
2. Keep required env var contract documented and validated at app startup
3. Keep deployment automation in GitHub Actions
4. Keep DB schema changes in Drizzle migrations

This still gives deterministic, reviewable behavior even if resource provisioning is partially platform-managed.

---

## 8) Database Schema Is Infrastructure Too

In this stack, DB schema evolution is managed by Drizzle migrations.

```bash
pnpm drizzle-kit generate
pnpm drizzle-kit migrate
```

Rules:

- migrations live in git
- never edit old applied migrations
- use expand/contract for risky changes
- test migration + rollback strategy in staging

Treat migration review with same seriousness as API code review.

---

## 9) State Management and Remote Backends

Terraform state tracks resource identity.

Team-safe requirements:

- remote backend (not local `terraform.tfstate` only)
- state locking
- versioning/backup
- restricted access

If two engineers apply with separate local state, your infrastructure will drift and break.

---

## 10) Secrets Handling

Never hardcode secrets in `.tf` files or commit them.

Use one of:

- CI secrets (GitHub encrypted secrets)
- provider secret manager
- runtime platform env vars (Railway/Cloudflare) managed outside source files

For Terraform variables:

```hcl
variable "cloudflare_api_token" {
  type      = string
  sensitive = true
}
```

`sensitive = true` hides output logs; it does not encrypt state by itself.

---

## 11) CI/CD Integration Pattern

Recommended workflow:

1. Pull request touching `infra/**` -> run `terraform fmt` + `terraform validate` + `terraform plan`
2. Comment plan result in PR
3. Merge to `main` -> apply with protected environment approval

Pseudo GitHub Actions shape:

```yaml
on:
  pull_request:
    paths:
      - "infra/**"

jobs:
  plan:
    steps:
      - checkout
      - terraform init
      - terraform validate
      - terraform plan
```

For app deployment workflow, keep separate pipeline from infra pipeline.

---

## 12) Drift Detection and Recovery

Drift = manual dashboard change not reflected in code.

Detect with:

```bash
terraform plan
```

If plan shows unexpected updates/destroys, investigate before apply.

Recovery options:

1. Apply code to overwrite manual drift
2. Update code to match intentional manual change
3. Import externally-created resource into state

After adopting IaC, enforce "no manual production edits without code follow-up."

---

## 13) Operational Safety Rules

1. Protect stateful resources from accidental deletion.
2. Separate preview and production environments clearly.
3. Pin provider versions.
4. Require plan review in PR.
5. Keep rollback instructions with each major infra change.

For destructive changes (DB, DNS cutovers), require explicit manual approval.

---

## 14) Common Pitfalls

1. **Treating IaC as optional docs**: if dashboard changes continue, code becomes stale.
2. **Single huge root config**: hard to reason about; use modules.
3. **No remote state**: team collisions and lost history.
4. **Unpinned providers**: unexpected breaking updates.
5. **Secrets leaked in logs/state**: security incident risk.
6. **Combining infra and app deploy changes blindly**: hard to isolate failures.

---

## 15) Flutter/Dart Mental Mapping

| IaC concept | Flutter analogy |
|---|---|
| Terraform module | reusable widget/class |
| environment variables | flavor/build config |
| `terraform plan` | dry-run before release |
| state file | framework memory of built tree |
| drift detection | unexpected manual edits in native project files |

Main mindset shift: infrastructure is long-lived shared state; mistakes have broad blast radius.

---

## 16) Practice Tasks

1. Create `infra/` skeleton with `modules/` and `environments/production` layout.
2. Add one Cloudflare resource (for example DNS record or R2 bucket) via Terraform and run `plan`.
3. Configure remote Terraform state backend and verify team-safe locking.
4. Add `infra-plan` GitHub Actions workflow that runs on `infra/**` PR changes.
5. Write a short runbook: "how to rollback a bad DNS or bucket policy change."

---

**Previous:** [17-cloud-gcp.md](./17-cloud-gcp.md) - Cloud Deployment Fundamentals
**Next:** [19-vite-react-spa.md](./19-vite-react-spa.md) - Vite + React SPA
