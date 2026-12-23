# PropertyOS — Documentation Index

> AI-Powered Real Estate Management & Growth Platform — Dubai, UAE
> **Version 1.0 · 2026-12-23 · Status: Architecture approved for Milestone 1 planning**

---

## Read in Order

| # | Document | What It Covers |
|---|----------|----------------|
| 01 | [Technical Architecture](./01-architecture.md) | Stack, principles, system diagrams, monorepo structure |
| 02 | [Database Design](./02-database.md) | ER diagram, all table definitions, conventions |
| 03 | [API Specification](./03-api-spec.md) | Every endpoint, errors, pagination, examples |
| 04 | [Auth & RBAC](./04-auth-rbac.md) | JWT flow, role/permission matrix, row scoping, UAE compliance |
| 05 | [Env & Docker](./05-env-and-docker.md) | All env vars, Compose services, Windows notes |
| 06 | [GitHub Setup](./06-github-setup.md) | Branches, CI, commits, branch protection |
| 07 | [Roadmap & Costs](./07-roadmap-costs.md) | 9 milestones, AED cost estimates, risks |
| 08 | [Milestone 1 Plan](./08-milestone-1-plan.md) | Step-by-step M1 execution with PowerShell commands |

---

## Quick Decisions (TL;DR)

- **Modular monolith:** Next.js (web) + FastAPI (api) + Postgres/pgvector + Redis, Docker Compose.
- **Auth:** JWT access (15m) + rotating refresh cookie (7d), Argon2id, RBAC + row scoping.
- **AI:** Provider interface, OpenAI first, **DB-grounded only** (no invented properties).
- **Compliance:** UAE PDPL consent records, RERA permit gate on publish.
- **Year-1 cash cost:** AED 4k–18k (infra + paid APIs); dev time is your own.

---

## Next Step

> ⏸ **Approval gate:** Review docs 01–08, then approve Milestone 1 execution (or request changes). No code beyond docs will be written until you approve.
