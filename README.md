# PropertyOS

**AI-Powered Real Estate Management & Growth Platform — Dubai, UAE**

Centralised platform for a Dubai agency: public listings, property inventory, CRM, leads, viewings, deals, marketing, AI property assistant, WhatsApp automation, and management analytics.

---

## Status

| | |
|---|---|
| **Version** | 1.0 (architecture complete) |
| **Milestone** | M1 — Foundation (planning) |
| **Branch** | `feat/m1-foundation` (after approval) |

> ⏸ **Approval gate:** Architecture + Milestone 1 plan are in [`docs/`](./docs/00-README.md). Review and approve before M1 scaffold begins.

---

## Documentation

Start at [`docs/00-README.md`](./docs/00-README.md):

1. [Technical Architecture](./docs/01-architecture.md)
2. [Database Design](./docs/02-database.md)
3. [API Specification](./docs/03-api-spec.md)
4. [Auth & RBAC](./docs/04-auth-rbac.md)
5. [Env & Docker](./docs/05-env-and-docker.md)
6. [GitHub Setup](./docs/06-github-setup.md)
7. [Roadmap & Costs (AED)](./docs/07-roadmap-costs.md)
8. [Milestone 1 Execution Plan](./docs/08-milestone-1-plan.md)

---

## Planned Stack

- **Frontend:** Next.js + TypeScript + Tailwind CSS + shadcn/ui
- **Backend:** Python + FastAPI + Pydantic v2
- **Database:** PostgreSQL 16 + pgvector, SQLAlchemy 2.0, Alembic
- **Infra:** Docker Compose, Redis, ARQ workers, GitHub Actions
- **AI:** Provider-independent layer (OpenAI first), DB-grounded recommendations only
- **Automation:** n8n + WhatsApp Business Cloud API (Meta)

---

## Quickstart (After M1 Approval)

```powershell
# 1. Prerequisites: Git, Docker Desktop (WSL2), Node 20 LTS, Python 3.12
git --version; docker --version; node --version; python --version

# 2. Setup
Copy-Item .env.example .env   # then edit .env with strong secrets
docker compose up -d --build

# 3. Verify
# Web: http://localhost:3000
# API health: http://localhost:8000/health
# API docs: http://localhost:8000/docs
```

See [`docs/08-milestone-1-plan.md`](./docs/08-milestone-1-plan.md) for the full step-by-step.

---

## Roles

Super Admin · Company Admin · Sales Manager · Real Estate Agent · Marketing Manager · Customer — enforced via RBAC + row-level scoping.

---

## License

Private — © PropertyOS. All rights reserved.
