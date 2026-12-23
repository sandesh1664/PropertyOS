# PropertyOS — Environment Variables & Docker Plan

---

## 1. Environment Variables

> **Rule:** `.env` is never committed. `.env.example` (this list) is committed. Copy with `cp .env.example .env` (PowerShell: `Copy-Item .env.example .env`).

### 1.1 Application

| Variable | Example | Required | Notes |
|----------|---------|----------|-------|
| `APP_ENV` | `local` / `staging` / `production` | Yes | Gates docs, seed, debug |
| `APP_NAME` | `PropertyOS` | Yes | |
| `APP_VERSION` | `1.0.0` | Yes | |
| `APP_HOST` | `0.0.0.0` | Yes | Bind address (Docker) |
| `APP_PORT` | `8000` | Yes | API port |
| `FRONTEND_URL` | `http://localhost:3000` | Yes | CORS allowlist |
| `CORS_ORIGINS` | `http://localhost:3000` | Yes | Comma-separated in prod |
| `LOG_LEVEL` | `INFO` | Yes | `DEBUG` in local only |
| `TIMEZONE` | `Asia/Dubai` | Yes | |

### 1.2 Database

| Variable | Example | Notes |
|----------|---------|-------|
| `DATABASE_URL` | `postgresql+asyncpg://propertyos:CHANGE_ME@localhost:5432/propertyos` | Async driver `asyncpg` |
| `DATABASE_URL_SYNC` | `postgresql://propertyos:CHANGE_ME@localhost:5432/propertyos` | Alembic sync URL |
| `DB_POOL_SIZE` | `10` | |
| `DB_MAX_OVERFLOW` | `20` | |

### 1.3 Redis

| Variable | Example | Notes |
|----------|---------|-------|
| `REDIS_URL` | `redis://localhost:6379/0` | Cache + queue + rate-limit |

### 1.4 Auth & Security

| Variable | Example | Notes |
|----------|---------|-------|
| `JWT_SECRET_KEY` | *(64+ random chars)* | **Generate:** `openssl rand -hex 32` — never commit |
| `JWT_ALGORITHM` | `HS256` | |
| `JWT_ACCESS_TOKEN_EXPIRE_MINUTES` | `15` | |
| `JWT_REFRESH_TOKEN_EXPIRE_DAYS` | `7` | |
| `COOKIE_SECURE` | `false` (local) / `true` (prod) | |
| `COOKIE_SAMESITE` | `lax` | |
| `PASSWORD_MIN_LENGTH` | `12` | |

### 1.5 Storage (S3 / MinIO)

| Variable | Example | Notes |
|----------|---------|-------|
| `S3_ENDPOINT_URL` | `http://localhost:9000` (MinIO) or empty (AWS) | |
| `S3_BUCKET` | `propertyos-images` | |
| `S3_REGION` | `me-central-1` | Bahrain (closest to UAE) |
| `S3_ACCESS_KEY_ID` | *(secret)* | |
| `S3_SECRET_ACCESS_KEY` | *(secret)* | |
| `S3_PUBLIC_URL` | `http://localhost:9000/propertyos-images` | |

### 1.6 AI (OpenAI — optional until M6)

| Variable | Example | Notes |
|----------|---------|-------|
| `AI_PROVIDER` | `openai` / `none` | `none` disables AI routes |
| `OPENAI_API_KEY` | `sk-...` | **Paid API — see costs doc** |
| `OPENAI_CHAT_MODEL` | `gpt-4o-mini` | Cost-effective default |
| `OPENAI_EMBEDDING_MODEL` | `text-embedding-3-small` | |
| `AI_MAX_TOKENS` | `1000` | |
| `AI_TEMPERATURE` | `0.3` | Low for factual grounding |

### 1.7 WhatsApp (Meta Cloud API — M7)

| Variable | Example | Notes |
|----------|---------|-------|
| `WHATSAPP_TOKEN` | `EAA...` | Meta access token |
| `WHATSAPP_PHONE_NUMBER_ID` | `1234567890` | |
| `WHATSAPP_BUSINESS_ACCOUNT_ID` | `...` | |
| `WHATSAPP_WEBHOOK_VERIFY_TOKEN` | *(random)* | Verify webhook subscription |
| `WHATSAPP_APP_SECRET` | *(secret)* | Signature validation |

### 1.8 Email (M7+)

| Variable | Example | Notes |
|----------|---------|-------|
| `SMTP_HOST` | `smtp.resend.com` | or SES |
| `SMTP_PORT` | `587` | |
| `SMTP_USER` | `...` | |
| `SMTP_PASSWORD` | *(secret)* | |
| `EMAIL_FROM` | `noreply@propertyos.ae` | |

### 1.9 n8n (M7, optional)

| Variable | Example | Notes |
|----------|---------|-------|
| `N8N_HOST` | `n8n` | Compose service name |
| `N8N_PORT` | `5678` | |
| `N8N_WEBHOOK_URL` | `http://localhost:5678/` | |
| `N8N_API_KEY` | *(secret)* | |

### 1.10 Frontend (Next.js)

| Variable | Example | Notes |
|----------|---------|-------|
| `NEXT_PUBLIC_API_URL` | `http://localhost:8000/api/v1` | Public (no secrets) |
| `NEXT_PUBLIC_APP_URL` | `http://localhost:3000` | |

> **Never** put `JWT_SECRET_KEY`, `OPENAI_API_KEY`, `WHATSAPP_TOKEN`, or DB passwords in `NEXT_PUBLIC_*` vars — they ship to the browser.

---

## 2. Docker Development Environment Plan

### 2.1 Services (docker-compose.yml)

```mermaid
flowchart LR
    subgraph Compose["docker compose up"]
        WEB["web<br/>Next.js :3000"]
        API["api<br/>FastAPI :8000"]
        WORKER["worker<br/>ARQ"]
        PG[("postgres<br/>:5432")]
        REDIS[("redis<br/>:6379")]
        MINIO[("minio<br/>:9000/:9001")]
        N8N["n8n :5678<br/>(profile: automation)"]
    end
    WEB -->|"NEXT_PUBLIC_API_URL"| API
    API --> PG
    API --> REDIS
    API --> MINIO
    WORKER --> REDIS
    WORKER --> PG
```

| Service | Image | Port | Volume | Notes |
|---------|-------|------|--------|-------|
| `postgres` | `pgvector/pgvector:pg16` | 5432 | `pgdata` | Healthcheck `pg_isready` |
| `redis` | `redis:7-alpine` | 6379 | `redisdata` | `appendonly yes` |
| `minio` | `minio/minio` | 9000, 9001 | `miniodata` | Local S3; bucket auto-created |
| `api` | built from `apps/api/Dockerfile` | 8000 | — | Uvicorn, reload in dev |
| `web` | built from `apps/web/Dockerfile` | 3000 | — | Next.js standalone |
| `worker` | same image as `api` | — | — | `arq app.workers.WorkerSettings` |
| `n8n` | `n8nio/n8n` | 5678 | `n8ndata` | Profile `automation` (off by default) |

### 2.2 Compose File Sketch (Milestone 1 will create the real file)

```yaml
services:
  postgres:
    image: pgvector/pgvector:pg16
    environment:
      POSTGRES_USER: propertyos
      POSTGRES_PASSWORD: ${DB_PASSWORD:-CHANGE_ME}
      POSTGRES_DB: propertyos
    ports: ["5432:5432"]
    volumes: ["pgdata:/var/lib/postgresql/data"]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U propertyos"]
      interval: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]
    volumes: ["redisdata:/data"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: propertyos
      MINIO_ROOT_PASSWORD: ${MINIO_PASSWORD:-CHANGE_ME}
    ports: ["9000:9000", "9001:9001"]
    volumes: ["miniodata:/data"]

  api:
    build: ./apps/api
    env_file: .env
    ports: ["8000:8000"]
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload

  web:
    build: ./apps/web
    env_file: .env
    ports: ["3000:3000"]
    depends_on: [api]
    command: npm run dev

  worker:
    build: ./apps/api
    env_file: .env
    depends_on: [redis, postgres]
    command: arq app.workers.WorkerSettings

  n8n:
    image: n8nio/n8n
    profiles: ["automation"]
    ports: ["5678:5678"]
    volumes: ["n8ndata:/home/node/.n8n"]

volumes:
  pgdata:
  redisdata:
  miniodata:
  n8ndata:
```

### 2.3 Windows 11 Notes (PowerShell)

```powershell
# 1. Check Docker is running (Docker Desktop must be started)
docker --version
docker compose version

# 2. Start everything
docker compose up -d

# 3. Check health
docker compose ps
docker compose logs -f api

# 4. Stop (keeps data)
docker compose down

# 5. Stop + wipe local data (dev only!)
docker compose down -v
```

- Use **WSL2 backend** for Docker Desktop (default on Windows 11) — much faster than Hyper-V.
- Bind mounts: prefer named volumes for DB/Redis; code mounts only in dev (`.:/app`).
- Line endings: `.gitattributes` with `* text=auto eol=lf` to avoid CRLF issues in containers.

### 2.4 Production (docker-compose.prod.yml)

- Same images, no `--reload`, `APP_ENV=production`, Nginx reverse proxy (TLS via Let's Encrypt), `restart: unless-stopped`, resource limits, log rotation.
- Deploy: `git pull && docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build`.

---

## 3. Local Dev Commands (Reference)

```powershell
# First-time setup (after Milestone 1 scaffold)
Copy-Item .env.example .env
# Edit .env — set strong passwords + JWT secret
docker compose up -d postgres redis minio

# Backend (outside Docker, for fast iteration)
cd apps/api
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
alembic upgrade head
uvicorn app.main:app --reload --port 8000

# Frontend
cd apps/web
npm install
npm run dev
```

---

*Next: [06-github-setup.md](./06-github-setup.md) — GitHub repository setup.*
