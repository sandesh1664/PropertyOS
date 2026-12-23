# PropertyOS — GitHub Repository Setup

---

## 1. Repository Settings

| Setting | Value |
|---------|-------|
| Name | `PropertyOS` (private) |
| Visibility | **Private** (contains business logic + agency data model) |
| Default branch | `main` |
| Topics | `real-estate`, `fastapi`, `nextjs`, `postgresql`, `dubai` |

### 1.1 Branch Protection (`main`)

- Require pull request before merging: **ON** (1 approval — solo dev: self-approve allowed, but PR still required for CI gate)
- Require status checks to pass: **ON** (`lint`, `test-api`, `test-web`, `build`)
- Require branches to be up to date: **ON**
- Do not allow force pushes / deletions: **ON**
- Restrict who can push: only you (solo dev)

### 1.2 Secrets (Settings → Secrets and variables → Actions)

| Secret | Used by |
|--------|---------|
| `DB_PASSWORD` | CI Postgres service |
| `JWT_SECRET_KEY` | CI tests |
| `DOCKER_REGISTRY_USER` / `DOCKER_REGISTRY_PASSWORD` | Image push (GHCR) |
| `DEPLOY_SSH_KEY` / `DEPLOY_HOST` | Production deploy (M9) |

> Never store `.env` contents as a single secret blob — list each var separately.

---

## 2. Branching Strategy (Git Flow Lite)

```mermaid
flowchart LR
    MAIN["main<br/>(always deployable)"] --> FEAT["feat/m1-foundation"]
    MAIN --> FEAT2["feat/m2-auth-rbac"]
    FEAT --> MAIN
    FEAT2 --> MAIN
    MAIN --> REL["release/v1.0"]
    REL --> MAIN
```

| Branch | Purpose | Lifetime |
|--------|---------|----------|
| `main` | Deployable, tagged releases | Permanent |
| `feat/m<N>-<slug>` | One milestone/feature | Until merged |
| `fix/<slug>` | Bugfix | Until merged |
| `chore/<slug>` | Docs, CI, deps | Until merged |

**Rules:**
- One milestone = one branch (e.g. `feat/m1-foundation`).
- Small, meaningful commits (see §4). No giant "everything" commits.
- Merge via PR → CI green → merge → tag → deploy.

---

## 3. GitHub Actions CI (`.github/workflows/ci.yml`)

```mermaid
flowchart LR
    PUSH["push / PR"] --> LINT["lint<br/>(ruff + eslint)"]
    LINT --> TESTAPI["test-api<br/>(pytest + Postgres)"]
    TESTAPI --> TESTWEB["test-web<br/>(vitest + build)"]
    TESTWEB --> BUILD["build<br/>(docker images)"]
    BUILD --> DONE["✓ merge allowed"]
```

**Jobs:**
1. `lint` — `ruff check`, `ruff format --check`, `eslint`, `tsc --noEmit`
2. `test-api` — Spin up Postgres (service container) + Redis, run `alembic upgrade head`, `pytest`
3. `test-web` — `npm ci`, `npm run build` (catches TS/Next errors)
4. `build` — Build Docker images, push to GHCR on `main` only

**Security jobs (M9):** `gitleaks` (secret scan), `pip-audit`, `npm audit`.

---

## 4. Commit Convention (Conventional Commits)

```
<type>(<scope>): <description>

Types: feat, fix, docs, chore, refactor, test, ci
Scopes: api, web, db, auth, properties, leads, ai, infra, docs
```

Examples:
```
feat(api): add property listing endpoints with RBAC scoping
feat(web): add property card component with gallery
fix(auth): rotate refresh token on each use
docs: add architecture and Milestone 1 plan
chore(infra): add docker-compose for local dev
```

---

## 5. First-Time Setup (Windows PowerShell)

```powershell
# 1. Verify Git
git --version

# 2. Clone (replace with your repo URL)
git clone https://github.com/<you>/PropertyOS.git
cd PropertyOS

# 3. Configure identity (once per PC)
git config --global user.name "Your Name"
git config --global user.email "you@example.com"

# 4. Create Milestone 1 branch
git checkout -b feat/m1-foundation

# 5. Verify remotes
git remote -v
```

### `.gitignore` Essentials

```gitignore
# Env & secrets
.env
.env.*
!.env.example

# Python
__pycache__/
*.pyc
.venv/
.pytest_cache/

# Node
node_modules/
.next/
dist/

# Docker
*.log

# OS / editor
.DS_Store
.vscode/settings.json
.idea/
```

### `.gitattributes`

```gitattributes
* text=auto eol=lf
*.ps1 text eol=crlf
*.bat text eol=crlf
```

---

## 6. Release Process

1. Merge milestone PR to `main` (CI green).
2. Tag: `git tag v0.1.0-m1 && git push origin v0.1.0-m1`
3. GitHub Release with notes (what shipped, migration notes, rollback).
4. Deploy to staging → UAT → production (M9).

---

*Next: [07-roadmap-costs.md](./07-roadmap-costs.md) — roadmap & AED costs.*
