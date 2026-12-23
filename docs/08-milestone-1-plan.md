# PropertyOS — Milestone 1 Execution Plan

> **Milestone:** M1 — Project Foundation & Development Environment
> **Duration:** ~2 weeks (4–6 hrs/day) · **Branch:** `feat/m1-foundation`
> **Goal:** A clean monorepo that runs locally via Docker, with CI green and docs in place. **No business features yet** — foundation only.

---

## 1. Milestone 1 Scope

### ✅ In Scope
1. Monorepo scaffold: `apps/web` (Next.js), `apps/api` (FastAPI), `infra/`, `docs/`
2. Docker Compose: Postgres (pgvector), Redis, MinIO, API, Web, Worker stub
3. FastAPI: app factory, `/health`, settings, structlog, error envelope, CORS
4. Next.js: App Router + Tailwind + shadcn/ui init, health page, API client stub
5. Alembic init (no business tables yet — just the migration harness)
6. `.env.example`, `.gitignore`, `.gitattributes`, `README.md`
7. GitHub Actions CI: lint + build (API + Web)
8. Branch protection + PR workflow

### ❌ Out of Scope (later milestones)
- Auth/RBAC (M2), property/lead models (M3/M4), AI (M6), WhatsApp (M7)
- Production deploy, Nginx, TLS (M9)

---

## 2. Prerequisites Check (Windows 11 + PowerShell)

Run these **before** starting. Each command verifies one tool. Do not proceed if any fails.

```powershell
# --- Check tools ---
git --version              # expect: git version 2.x
docker --version           # expect: Docker version 2x.x
docker compose version     # expect: Docker Compose version v2.x
node --version             # expect: v20.x LTS or v22.x LTS
npm --version              # expect: 10.x
python --version           # expect: Python 3.12.x
```

**What each does:**
- `git` — version control (must be installed; if missing, install from https://git-scm.com)
- `docker` + `docker compose` — containers (Docker Desktop must be **running** — check the whale icon in the taskbar)
- `node`/`npm` — frontend toolchain (install Node 20 LTS from https://nodejs.org)
- `python` — backend toolchain (install Python 3.12 from https://python.org; tick "Add python.exe to PATH")

**If Docker is not running:**
```powershell
# Start Docker Desktop (or click its icon), then wait ~30s and retry:
docker ps
```

**If `python` is not found but `py` works** (Python Launcher):
```powershell
py --version   # use `py` instead of `python` in later commands
```

---

## 3. Step-by-Step Implementation

### Step 1 — Clone & Branch (5 min)

```powershell
git clone https://github.com/<you>/PropertyOS.git
cd PropertyOS
git checkout -b feat/m1-foundation
```

**What it does:** Downloads the repo and creates the M1 working branch. All M1 work happens here; `main` stays clean until the PR merges.

### Step 2 — Create `.env` from Example (5 min)

```powershell
Copy-Item .env.example .env
notepad .env
```

**What it does:** Copies the documented template to your local secrets file. Edit it:
- Set `DB_PASSWORD` and `MINIO_PASSWORD` to strong local-only passwords.
- Generate a JWT secret: `openssl rand -hex 32` (or use PowerShell below) and paste into `JWT_SECRET_KEY`.

```powershell
# Generate a 64-char hex secret (PowerShell, no openssl needed)
[Convert]::ToHexString((1..32 | ForEach-Object { Get-Random -Maximum 256 })) -replace '-','' | ForEach-Object { $_.ToLower() }
```

**⚠️ Never commit `.env`.** Verify: `git status` must NOT list `.env` (it is gitignored).

### Step 3 — Start Infrastructure (10 min)

```powershell
docker compose up -d postgres redis minio
docker compose ps
docker compose logs -f postgres
```

**What it does:** Starts only the data services (DB, cache, storage). The API/Web run natively during dev for fast reload; Docker for them comes in Step 6.

**Expected:** All three show `healthy`/`running`. Postgres on `:5432`, Redis `:6379`, MinIO `:9000` (console `:9001`).

### Step 4 — Backend Scaffold (30 min)

```powershell
cd apps/api
py -m venv .venv
.venv\Scripts\Activate.ps1
pip install --upgrade pip
pip install fastapi "uvicorn[standard]" pydantic pydantic-settings sqlalchemy asyncpg alembic structlog httpx pytest
pip freeze > requirements.txt
```

**What it does:** Creates a Python virtual environment (isolated deps), installs the M1 stack, and pins versions to `requirements.txt`.

Then create (or verify) these files:
```
apps/api/
├── app/
│   ├── main.py          # FastAPI factory + /health + CORS + error handler
│   ├── core/config.py   # Settings from .env
│   ├── core/logging.py  # structlog JSON setup
│   ├── core/errors.py   # Standard error envelope
│   ├── db/base.py       # SQLAlchemy DeclarativeBase
│   └── db/session.py    # Async engine + session factory
├── alembic/             # Alembic init (alembic init alembic)
├── tests/test_health.py # GET /health → 200
├── pyproject.toml       # ruff config
├── Dockerfile           # python:3.12-slim + uvicorn
└── requirements.txt
```

**Verify:**
```powershell
uvicorn app.main:app --reload --port 8000
# Open http://localhost:8000/health → {"status":"ok",...}
# Open http://localhost:8000/docs → Swagger UI
```

### Step 5 — Frontend Scaffold (30 min)

```powershell
cd apps/web
npx create-next-app@latest . --typescript --tailwind --app --src-dir=false --import-alias "@/*"
npm install
npx shadcn@latest init
```

**What it does:** Scaffolds Next.js + TypeScript + Tailwind + shadcn/ui. Answer prompts: style = New York, base color = slate, CSS variables = yes.

Then create:
```
apps/web/
├── app/
│   ├── layout.tsx       # Root layout + fonts (Inter)
│   ├── page.tsx         # Landing placeholder ("PropertyOS — coming soon")
│   └── globals.css      # Tailwind + design tokens (navy/blue/gold)
├── components/ui/       # shadcn primitives (button, card, etc.)
├── lib/api-client.ts    # Typed fetch wrapper → NEXT_PUBLIC_API_URL
├── Dockerfile           # node:20-alpine + npm run start
└── package.json
```

**Verify:**
```powershell
npm run dev
# Open http://localhost:3000 → placeholder page
```

### Step 6 — Dockerfiles + Full Compose (20 min)

Create `apps/api/Dockerfile`, `apps/web/Dockerfile`, and update `docker-compose.yml` to include `api`, `web`, `worker` services (see [05-env-and-docker.md](./05-env-and-docker.md) §2.2).

```powershell
cd ..
docker compose up -d --build
docker compose ps
docker compose logs -f api
```

**What it does:** Builds images and starts the full stack in containers. Web `:3000` → API `:8000` → Postgres/Redis.

**Expected:** Both `api` and `web` healthy; `http://localhost:3000` and `http://localhost:8000/health` respond.

### Step 7 — Alembic Harness (15 min)

```powershell
cd apps/api
alembic init alembic
# Edit alembic/env.py → use DATABASE_URL_SYNC from settings
alembic revision --autogenerate -m "m1 initial (no tables yet)"
alembic upgrade head
```

**What it does:** Initialises migrations. M1 creates an empty baseline revision so M2 can autogenerate real tables. No business tables in M1.

### Step 8 — CI Workflow (20 min)

Create `.github/workflows/ci.yml`:
- `lint`: `ruff check`, `ruff format --check`, `npm run lint`, `tsc --noEmit`
- `test-api`: Postgres + Redis services, `alembic upgrade head`, `pytest`
- `test-web`: `npm ci`, `npm run build`
- `build`: Docker build for both images

```powershell
git add .github/workflows/ci.yml
git commit -m "ci: add lint, test and build workflow"
git push -u origin feat/m1-foundation
```

**What it does:** Pushes the branch; GitHub Actions runs CI. Watch: `gh run watch` (or the Actions tab).

### Step 9 — Branch Protection (5 min, GitHub UI)

Settings → Branches → Add rule for `main`:
- ☑ Require pull request before merging (1 approval)
- ☑ Require status checks to pass (select CI jobs)
- ☑ Require branches to be up to date
- ☑ Do not allow force pushes

### Step 10 — PR & Merge (10 min)

```powershell
gh pr create --title "feat: Milestone 1 foundation" --body "Monorepo scaffold, Docker Compose, FastAPI + Next.js hello-world, Alembic harness, CI."
gh pr checks --watch
gh pr merge --squash
git checkout main
git pull
```

**What it does:** Opens a PR, waits for CI, merges, and syncs local `main`. Tag the milestone:
```powershell
git tag v0.1.0-m1
git push origin v0.1.0-m1
```

---

## 4. Acceptance Criteria (M1 Done When…)

- [ ] `docker compose up -d --build` starts all services without errors
- [ ] `http://localhost:3000` shows the PropertyOS placeholder page
- [ ] `http://localhost:8000/health` returns `{"status":"ok"}`
- [ ] `http://localhost:8000/docs` shows Swagger UI
- [ ] `alembic upgrade head` succeeds against Compose Postgres
- [ ] CI is green on the M1 PR (lint + tests + build)
- [ ] `.env` is NOT in git history (`git log --all -- .env` is empty)
- [ ] `main` contains the M1 merge + `v0.1.0-m1` tag

---

## 5. File Checklist (M1 Deliverables)

| File | Purpose |
|------|---------|
| `docker-compose.yml` | Local dev stack |
| `.env.example` | All env vars documented |
| `.gitignore` / `.gitattributes` | Secrets + line endings |
| `apps/api/app/main.py` | FastAPI factory + `/health` |
| `apps/api/app/core/{config,logging,errors}.py` | Settings, logs, errors |
| `apps/api/alembic/` | Migration harness |
| `apps/api/Dockerfile` + `requirements.txt` | Backend image + deps |
| `apps/web/app/{layout,page}.tsx` | Next.js shell + placeholder |
| `apps/web/Dockerfile` | Frontend image |
| `.github/workflows/ci.yml` | CI pipeline |
| `docs/*.md` | Architecture (this folder) |
| `README.md` | Project overview + quickstart |

---

## 6. Risks & Rollback

| Risk | Mitigation |
|------|------------|
| Docker Desktop not running / WSL2 issues | Reinstall Docker Desktop with WSL2 backend; `docker system prune` |
| Port conflicts (5432/3000/8000 in use) | `netstat -ano | findstr :5432` → stop the other service or change ports in Compose |
| `npx create-next-app` prompts hang | Answer all prompts; use defaults; `--yes` flag for non-interactive |
| CI fails on Windows-only paths | Use LF endings (`.gitattributes`); test CI on the PR before merging |

**Rollback:** M1 is additive only. `git revert` the merge commit or reset the branch — no data migrations to undo.

---

## 7. Approval Gate

> **⏸ STOP — Do not start Milestone 2 until this plan is approved.**
>
> Review the architecture docs (`docs/01`–`07`) and this plan. Reply with approval or requested changes. On approval, I will scaffold the M1 files exactly as specified above.

---

*Back to: [00-README.md](./00-README.md) — docs index.*
