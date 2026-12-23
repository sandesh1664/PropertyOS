# PropertyOS — Technical Architecture

> **Version:** 1.0 · **Date:** 2026-12-23 · **Status:** Approved for Milestone 1 planning
> **Audience:** Solo developer (Windows 11 + VS Code), future agency stakeholders

---

## 1. Product Summary

PropertyOS is a **modular monolith** that centralises a Dubai agency's operations:

- Public property discovery & lead capture
- Property inventory, CRM, leads, viewings, deals & commissions
- Agent productivity dashboard
- AI property assistant + recommendation engine (DB-grounded only)
- WhatsApp + n8n automation
- Management analytics & audit-grade security

**Non-goals (v1):** microservices, native mobile apps, online payments/escrow, RERA portal integration (manual compliance workflow instead).

---

## 2. Architecture Principles

| # | Principle | Decision |
|---|-----------|----------|
| P1 | Modular monolith first | One FastAPI backend, one Next.js frontend, one Postgres. Split only when a module has independent scaling/compliance needs. |
| P2 | DB is the source of truth | AI, search, and recommendations read **only** from verified Postgres rows. No fabricated prices/availability. |
| P3 | Provider-independent AI | All LLM calls go through `AIProvider` interface. OpenAI is the first implementation; swap without touching business logic. |
| P4 | Security by default | JWT + RBAC on every route, Pydantic validation, audit logs, secrets via env only. |
| P5 | Solo-dev friendly | Docker Compose for local dev, Alembic for schema, pytest + Playwright for tests, GitHub Actions CI. |
| P6 | UAE-first | PDPL consent, RERA advertising fields, AED pricing, GST-ready commission records, Dubai timezone (Asia/Dubai). |

---

## 3. System Architecture Diagram

```mermaid
flowchart TB
    subgraph Client["Clients"]
        PUB["Public Website<br/>(Next.js)"]
        AGENT["Agent Dashboard<br/>(Next.js, authenticated)"]
        ADMIN["Admin / Manager<br/>(Next.js, authenticated)"]
        WA["WhatsApp<br/>(Customer)"]
    end

    subgraph Edge["Edge / Infra"]
        NGINX["Reverse Proxy<br/>(Nginx, prod)"]
        GH["GitHub Actions<br/>(CI/CD)"]
    end

    subgraph App["Application (Docker Compose)"]
        WEB["Next.js Frontend<br/>apps/web"]
        API["FastAPI Backend<br/>apps/api"]
        WORKER["Background Worker<br/>ARQ / Celery + Redis"]
        N8N["n8n Automation<br/>(optional, M7)"]
    end

    subgraph Data["Data Layer"]
        PG[("PostgreSQL 16<br/>+ pgvector")]
        REDIS[("Redis 7<br/>cache · queue · rate-limit")]
        S3[("Object Storage<br/>S3 / MinIO<br/>property images")]
    end

    subgraph AI["AI Layer"]
        AIL["AI Service Layer<br/>Provider Interface"]
        OPENAI["OpenAI API<br/>(when configured)"]
        EMB["Embeddings<br/>knowledge_documents"]
    end

    subgraph Ext["External Services"]
        WABA["WhatsApp Business<br/>Cloud API (Meta)"]
        MAIL["Email / SMTP<br/>(Resend / SES)"]
    end

    PUB --> WEB
    AGENT --> WEB
    ADMIN --> WEB
    WEB -->|"HTTPS / REST /api/v1"| API
    API --> PG
    API --> REDIS
    API --> S3
    API --> AIL
    AIL --> OPENAI
    AIL --> EMB
    API --> WORKER
    WORKER --> REDIS
    WORKER --> PG
    WORKER --> WABA
    WORKER --> MAIL
    N8N <-->|"webhooks"| API
    WA <-->|"Cloud API"| WABA
    NGINX --> WEB
    NGINX --> API
    GH -->|"build & deploy"| NGINX
```

### Request Flow (Authenticated)

```mermaid
sequenceDiagram
    participant U as User (Browser)
    participant W as Next.js (apps/web)
    participant A as FastAPI (apps/api)
    participant DB as PostgreSQL
    participant R as Redis

    U->>W: Login (email + password)
    W->>A: POST /api/v1/auth/login
    A->>DB: Verify user + Argon2 hash
    A->>A: Issue JWT access (15m) + refresh (httpOnly cookie, 7d)
    A-->>W: { access_token, user, roles }
    W->>A: GET /api/v1/properties (Bearer JWT)
    A->>A: RBAC check (role → permission)
    A->>DB: Query with row-level scoping (agent_id)
    A->>R: Cache public listings (60s TTL)
    A-->>W: Paginated JSON
    W-->>U: Render property cards
```

### AI Recommendation Flow (DB-grounded)

```mermaid
flowchart LR
    Q["Customer query<br/>'2BR in Marina under 2M'"] --> PARSE["Parse constraints<br/>(beds, area, budget, type)"]
    PARSE --> SQL["SQL filter on<br/>properties (verified rows only)"]
    SQL --> RANK["Rank: budget fit, area match,<br/>recency, agent coverage"]
    RANK --> LLM["LLM generates explanation<br/>(property IDs only)"]
    LLM --> GUARD{"All IDs exist<br/>in result set?"}
    GUARD -- No --> FALLBACK["Return structured<br/>list without LLM text"]
    GUARD -- Yes --> OUT["Recommendations +<br/>human handover CTA"]
```

---

## 4. Technology Stack (Pinned)

| Layer | Choice | Version (target) | Why |
|-------|--------|------------------|-----|
| Frontend | Next.js (App Router) + TypeScript | Next 15.x, TS 5.x | SSR for SEO on public listings, RSC for dashboards |
| Styling | Tailwind CSS | 3.x/4.x | Premium enterprise UI, design tokens |
| UI kit | shadcn/ui + Radix + Lucide | latest | Accessible, customisable, no generic look |
| Backend | FastAPI + Pydantic v2 | FastAPI 0.115+, Pydantic 2.x | Async, auto OpenAPI docs, type-safe |
| ORM | SQLAlchemy 2.0 (async) | 2.0.x | Explicit models, Alembic integration |
| Migrations | Alembic | 1.14+ | Versioned schema, reviewable diffs |
| DB | PostgreSQL + pgvector | PG 16, pgvector 0.7+ | Relational + vector search in one DB |
| Cache/Queue | Redis | 7.x | Sessions, rate-limit, ARQ queue |
| Worker | ARQ (async Redis queue) | 0.26+ | Lightweight, fits FastAPI async; Celery only if needed later |
| Auth | JWT (access) + Refresh cookie | — | Stateless API, httpOnly refresh |
| Passwords | Argon2id (argon2-cffi) | — | OWASP-recommended |
| Storage | S3-compatible (AWS S3 / MinIO local) | — | Property images, docs |
| Automation | n8n | latest | Lead routing, notifications, CRM sync |
| WhatsApp | Meta WhatsApp Cloud API | — | Official, no unofficial bots |
| AI | OpenAI API via provider interface | gpt-4o-mini / embeddings | Cost-effective, swappable |
| Containers | Docker + Compose | — | Reproducible dev + prod |
| CI | GitHub Actions | — | Lint, test, build, image push |
| Testing | pytest + httpx, Playwright | — | API + E2E |
| Logging | structlog (JSON) | — | Structured, searchable |
| Docs | FastAPI OpenAPI + this repo docs | — | /docs endpoint in dev only |

---

## 5. Monorepo Folder Structure

```text
PropertyOS/
├── apps/
│   ├── web/                          # Next.js frontend
│   │   ├── app/
│   │   │   ├── (public)/             # /, /properties, /property/[id]
│   │   │   ├── (dashboard)/          # /dashboard, /leads, /viewings...
│   │   │   ├── (admin)/              # /admin/users, /admin/audit...
│   │   │   ├── api/                  # Next.js route handlers (BFF proxy only)
│   │   │   └── layout.tsx
│   │   ├── components/
│   │   │   ├── ui/                   # shadcn/ui primitives
│   │   │   ├── property/             # PropertyCard, Gallery, Filters
│   │   │   ├── dashboard/            # StatCard, Charts, Tables
│   │   │   └── layout/               # Sidebar, Topbar, AppShell
│   │   ├── lib/
│   │   │   ├── api-client.ts         # Typed fetch wrapper → FastAPI
│   │   │   ├── auth.ts               # Session helpers
│   │   │   └── utils.ts
│   │   ├── hooks/
│   │   ├── public/
│   │   ├── package.json
│   │   ├── next.config.ts
│   │   └── tailwind.config.ts
│   └── api/                          # FastAPI backend
│       ├── app/
│       │   ├── main.py               # FastAPI factory, middleware, routers
│       │   ├── core/
│       │   │   ├── config.py         # Settings (pydantic-settings)
│       │   │   ├── security.py       # JWT, password hashing
│       │   │   ├── deps.py           # get_db, get_current_user, RBAC
│       │   │   ├── logging.py        # structlog setup
│       │   │   └── errors.py         # Standard error envelope
│       │   ├── db/
│       │   │   ├── base.py           # DeclarativeBase
│       │   │   ├── session.py        # Async engine + session factory
│       │   │   └── models/           # One file per domain (see §7)
│       │   │       ├── user.py
│       │   │       ├── property.py
│       │   │       ├── customer.py
│       │   │       ├── lead.py
│       │   │       ├── viewing.py
│       │   │       ├── deal.py
│       │   │       ├── campaign.py
│       │   │       ├── message.py
│       │   │       ├── audit.py
│       │   │       └── knowledge.py
│       │   ├── schemas/              # Pydantic request/response per domain
│       │   ├── routers/              # One router per domain → /api/v1/*
│       │   ├── services/             # Business logic (no HTTP)
│       │   │   ├── property_service.py
│       │   │   ├── lead_service.py
│       │   │   ├── matching_service.py   # Recommendation engine
│       │   │   └── ai/
│       │   │       ├── provider.py       # AIProvider protocol
│       │   │       ├── openai_provider.py
│       │   │       └── rag_service.py
│       │   ├── workers/              # ARQ tasks (email, WhatsApp, AI jobs)
│       │   └── utils/
│       ├── alembic/
│       │   ├── versions/
│       │   └── env.py
│       ├── tests/
│       │   ├── conftest.py
│       │   ├── test_auth.py
│       │   └── test_properties.py
│       ├── pyproject.toml
│       ├── Dockerfile
│       └── requirements.txt
├── packages/
│   ├── config/                       # Shared TS config, eslint
│   └── types/                        # Shared OpenAPI-generated types (optional)
├── infra/
│   ├── docker/
│   │   ├── Dockerfile.web
│   │   ├── Dockerfile.api
│   │   └── nginx.conf
│   └── scripts/
│       ├── seed.py                   # Demo data (dev only)
│       └── backup.sh
├── docs/                             # This folder
├── docker-compose.yml                # Local dev (postgres, redis, api, web, minio)
├── docker-compose.prod.yml           # Production overrides
├── .env.example                      # All vars documented (never commit .env)
├── .gitignore
├── README.md
└── package.json                      # Root workspace (pnpm/turborepo optional)
```

**Module boundaries:** Each domain = `models/<domain>.py` + `schemas/<domain>.py` + `routers/<domain>.py` + `services/<domain>_service.py`. No cross-domain imports except via services. This keeps the monolith modular and testable.

---

## 6. Environments

| Env | Purpose | Data |
|-----|---------|------|
| `local` | Dev on Windows (Docker Compose) | Seed/demo only |
| `staging` | Pre-prod mirror, agency UAT | Anonymised copy |
| `production` | Live agency use | Real customer data |

- Config via `.env` → `pydantic-settings`. **Never** commit `.env`.
- `APP_ENV` gates: OpenAPI docs, seed routes, debug logging.

---

## 7. Cross-Cutting Concerns

| Concern | Approach |
|---------|----------|
| **Validation** | Pydantic v2 on every endpoint; `extra="forbid"`; money as `Decimal`, never float. |
| **Errors** | Single envelope: `{ error: { code, message, details } }` + HTTP status. No stack traces to clients. |
| **Pagination** | Cursor or offset `?page=&page_size=` (max 100). Consistent `items/total/page` shape. |
| **Logging** | structlog JSON: `request_id`, `user_id`, `route`, `duration_ms`. No PII in logs. |
| **Audit** | `audit_logs` table: who/what/when/before/after for auth, property, deal, permission changes. |
| **Rate limiting** | Redis token bucket: public 60/min/IP, auth 10/min/IP, AI 20/min/user. |
| **File uploads** | Direct-to-S3 presigned URLs; validate MIME + size (10 MB); store `storage_key` only. |
| **Search** | Postgres full-text + structured filters; pgvector for semantic/knowledge search. |
| **Caching** | Public listings cached 60s in Redis; invalidate on property write. |
| **Backups** | Nightly `pg_dump` + WAL to S3; test restore monthly. |

---

## 8. Design System Direction

- **Palette:** Deep navy `#0A1628` / `#0F1F3D` foundation, white surfaces, refined blue accent `#2563EB` → `#3B82F6`, gold `#C9A86A` sparingly for premium highlights (Dubai luxury).
- **Type:** Inter (UI) + serif display for hero headlines (e.g. Playfair Display) — elegant, not generic.
- **Components:** Property cards with gallery, price in AED, beds/baths/area, RERA permit badge; dashboards with KPI cards, funnel charts, lead tables.
- **States:** Every list/detail has loading skeleton, empty state, and error state. No blank screens.
- **Responsive:** Mobile-first; agent dashboard usable on tablet at viewings.

---

## 9. What This Architecture Deliberately Avoids

- ❌ Microservices (premature complexity for a solo dev)
- ❌ GraphQL (REST + OpenAPI is enough for v1)
- ❌ Unofficial WhatsApp bots (Meta Cloud API only)
- ❌ LLM-generated property data (DB-grounded or nothing)
- ❌ Secrets in code, `.env` in git, or PII in logs

---

*Next: [02-database.md](./02-database.md) — ER diagram & table definitions.*
