# PropertyOS — Development Roadmap & Costs (AED)

---

## 1. Roadmap Overview

```mermaid
gantt
    title PropertyOS Milestones (solo dev, part-time to full-time)
    dateFormat YYYY-MM-DD
    section Foundation
    M1 Foundation & env          :m1, 2026-12-23, 14d
    M2 Auth, DB & RBAC           :m2, after m1, 21d
    section Core CRM
    M3 Property inventory        :m3, after m2, 21d
    M4 CRM & leads               :m4, after m3, 21d
    M5 Agent dashboard           :m5, after m4, 21d
    section Intelligence
    M6 AI assistant & matching   :m6, after m5, 28d
    M7 WhatsApp & automation     :m7, after m6, 21d
    section Scale
    M8 Analytics dashboard       :m8, after m7, 14d
    M9 Security & production     :m9, after m8, 21d
```

> Durations assume **~4–6 focused hours/day** solo. Full-time (≈8h/day) roughly halves calendar time. Each milestone ends with a demo + approval gate before the next begins.

---

## 2. Milestone Breakdown

### Milestone 1 — Foundation & Dev Environment (2 weeks)
**Goal:** Repo runs locally with Docker; CI green; docs in place.
- Monorepo scaffold (`apps/web`, `apps/api`), Docker Compose, `.env.example`
- FastAPI hello-world + health check, Next.js hello-world
- Postgres + Redis + MinIO via Compose, Alembic init, structlog
- GitHub Actions CI (lint + build), branch protection, `.gitignore`
- **Acceptance:** `docker compose up` → web :3000 + api :8000 + `/health` OK; CI passes on PR.

### Milestone 2 — Auth, Database & RBAC (3 weeks)
**Goal:** Secure login + role-based access + audit trail.
- `users/roles/permissions` models + Alembic migrations + seed
- JWT access + refresh cookie, Argon2id, login/logout/me, password reset
- RBAC dependencies + row scoping + audit log middleware
- Login page + protected dashboard shell (Next.js)
- **Acceptance:** Agent cannot access another agent's data (tests pass); audit log records logins.

### Milestone 3 — Property Inventory (3 weeks)
**Goal:** Full property CRUD with images, RERA compliance, public listings.
- Property models, images (S3 presigned), amenities, search/filter/sort
- Publish flow (RERA permit check), soft delete, similar properties
- Public listing pages + property detail + cards (premium UI)
- **Acceptance:** Publish without RERA permit → 422; public search returns only `active`.

### Milestone 4 — CRM & Lead Management (3 weeks)
**Goal:** Customers, consent, leads, activities, assignment.
- Customer CRUD + consent records (PDPL), lead CRUD + public capture form
- Lead activities timeline, assignment (manager), status pipeline
- **Acceptance:** Public form creates customer+consent+lead atomically; consent revoke blocks marketing.

### Milestone 5 — Agent Dashboard (3 weeks)
**Goal:** Daily agent workflow in one screen.
- My listings, my leads (kanban), calendar, deal pipeline
- OpenAPI-generated TS types, reusable tables/cards, loading/empty/error states
- **Acceptance:** Agent sees only own data; dashboard loads < 2s on seed data.

### Milestone 6 — AI Assistant & Recommendation Engine (4 weeks)
**Goal:** DB-grounded AI that never invents properties.
- `AIProvider` interface + OpenAI implementation, constraint parser, ranker
- `/ai/chat`, `/ai/recommend`, `/ai/match-lead`, knowledge RAG (pgvector)
- Hallucination guard (ID validation) + human handover CTA
- **Acceptance:** 50 test queries → 100% of recommended IDs exist in DB; no fabricated prices.

### Milestone 7 — WhatsApp & Automation (3 weeks)
**Goal:** Official WhatsApp + n8n workflows.
- Meta Cloud API send/webhook, consent checks, delivery tracking
- n8n: new lead → notify agent, viewing reminder, follow-up sequence
- **Acceptance:** Message to non-consented customer blocked; webhook processes inbound.

### Milestone 8 — Analytics & Management Dashboard (2 weeks)
**Goal:** Agency performance visibility.
- Overview KPIs, funnel, per-agent stats, inventory breakdown
- Charts (Recharts), date ranges, CSV export
- **Acceptance:** Numbers reconcile with raw DB counts (spot-checked).

### Milestone 9 — Security, Testing & Production (3 weeks)
**Goal:** Production-hardened, deployed, documented.
- 2FA (TOTP) for admins, rate limits, security headers, backup/restore drill
- E2E tests (Playwright), load test, penetration checklist
- Production deploy (VPS + Nginx + TLS), monitoring, runbook
- **Acceptance:** Restore-from-backup verified; security checklist signed off.

**Total:** ~26 weeks part-time (~13 weeks full-time) to production v1.

---

## 3. Cost Estimates (AED)

> Rates: 1 USD ≈ 3.67 AED. Prices are 2026 estimates; verify before purchase. **Paid APIs are marked 💰.**

### 3.1 One-Time / Development Costs

| Item | Cost (AED) | Notes |
|------|------------|-------|
| Solo dev time (26 wks part-time) | 0 (own time) | Opportunity cost only; agency dev via freelancer would be AED 60k–150k |
| Domain (`.ae` or `.com`) | AED 150–400/yr | `.ae` needs local presence docs |
| SSL certificate | 0 | Let's Encrypt (free) |
| WhatsApp Business setup | 0 | Meta Cloud API free tier; per-message fees below |
| OpenAI account | 0 to start | Pay-as-you-go below |

### 3.2 Monthly Operational Costs (Production)

| Item | Low (AED/mo) | Typical (AED/mo) | Notes |
|------|-------------|------------------|-------|
| VPS (4 vCPU, 8 GB RAM) | 150 | 300 | Hetzner / DigitalOcean / AWS Lightsail. UAE latency: Bahrain `me-central-1` or Frankfurt |
| Managed Postgres (if not on VPS) | 0 (on VPS) | 200 | Or keep Postgres on VPS for v1 |
| Object storage (S3) | 20 | 80 | Property images; grows with inventory |
| 💰 OpenAI API | 50 | 300 | `gpt-4o-mini` + embeddings; ~1k chats/mo typical. Cap with rate limits |
| 💰 WhatsApp messages | 100 | 500 | Meta per-conversation fees (~AED 0.15–0.50/msg by region/type). Templates cost more than free-entry |
| 💰 Email (Resend/SES) | 0 | 50 | Free tier covers v1 volume |
| Backups (S3 snapshots) | 20 | 50 | Nightly dumps + WAL |
| Monitoring (UptimeRobot etc.) | 0 | 30 | Free tier OK for v1 |
| **Total / month** | **~340** | **~1,500** | |

### 3.3 First-Year Total (Typical)

| | AED |
|--|-----|
| Domain + infra + APIs (12 mo typical) | ~18,000 |
| Domain + infra + APIs (12 mo low) | ~4,100 |
| Dev time (own) | 0 |
| **Year 1 cash outlay** | **AED 4k–18k** |

### 3.4 Cost Control Levers

- **AI:** Use `gpt-4o-mini` (10× cheaper than flagship), cache recommendations, cap tokens, disable AI for anonymous abuse.
- **WhatsApp:** Templates only when needed; free-entry window (24h) is cheaper; batch non-urgent messages.
- **Infra:** Start on a single VPS (app + DB + Redis); split only when load demands it.
- **Images:** Resize/compress on upload (WebP, max 1600px) — cuts storage + bandwidth.

---

## 4. Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Solo-dev burnout / scope creep | Milestone gates; v1 scope frozen; defer nice-to-haves to v1.1 |
| AI hallucination | DB-grounded IDs only + guard + human handover (M6) |
| WhatsApp approval delays | Apply early (M1); use templates; fallback to email/SMS |
| RERA/PDPL non-compliance | RERA permit gate + consent records from M3/M4 |
| Data loss | Nightly backups + restore drill (M9) |

---

*Next: [08-milestone-1-plan.md](./08-milestone-1-plan.md) — Milestone 1 execution plan.*
