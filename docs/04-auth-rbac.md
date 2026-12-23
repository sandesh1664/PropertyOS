# PropertyOS — Authentication & RBAC Strategy

---

## 1. Overview

- **Identity:** Email + password (Argon2id). No social login in v1.
- **Tokens:** Short-lived JWT access token (15 min) + rotating refresh token (httpOnly, Secure, SameSite=Lax cookie, 7 days).
- **Authorisation:** Role-Based Access Control (RBAC) with fine-grained permissions + row-level scoping (agents see only their data).
- **Audit:** Every auth + permission change is logged to `audit_logs`.

---

## 2. Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant W as Next.js
    participant A as FastAPI
    participant DB as PostgreSQL

    U->>W: Submit email + password
    W->>A: POST /auth/login
    A->>DB: SELECT user by email
    A->>A: Argon2id verify (constant-time)
    alt Invalid
        A-->>W: 401 UNAUTHORIZED (generic message)
    else Valid
        A->>DB: Store refresh token hash + expiry
        A->>A: Sign JWT (HS256, 15m) with user_id + roles
        A-->>W: { access_token } + Set-Cookie: refresh_token (httpOnly)
        W->>U: Store access token in memory (not localStorage)
    end

    U->>W: Call API with Bearer token
    W->>A: GET /properties (Bearer)
    A->>A: Verify JWT signature + expiry
    A->>A: Load user + roles + permissions
    A->>A: RBAC check + row scoping
    A-->>W: Data (or 403)
```

### Token Details

| Token | Lifetime | Storage | Rotation |
|-------|----------|---------|----------|
| Access (JWT) | 15 min | Memory (JS variable) | New on refresh |
| Refresh | 7 days | httpOnly cookie + DB hash | Every use (reuse detection) |

- **JWT claims:** `sub` (user_id), `email`, `roles`, `exp`, `iat`, `jti`.
- **Refresh reuse detection:** If a used refresh token is presented again → revoke all sessions for that user + audit log + force re-login.
- **Logout:** Revoke refresh token in DB, clear cookie.
- **Password reset:** Single-use token (30 min), emailed link, hashed at rest.

### Password Policy

- Min 12 chars, must contain upper + lower + number (enforced server-side).
- Argon2id with OWASP params (`time_cost=3, memory_cost=64MB, parallelism=4`).
- Breach check via k-anonymity API (optional, M9).

---

## 3. Roles & Permissions Matrix

### 3.1 Roles

| Role | Who | Scope |
|------|-----|-------|
| `super_admin` | Platform owner / IT | All data, all permissions |
| `company_admin` | Agency owner / ops | All company data, user mgmt, audit |
| `sales_manager` | Team lead | Team data, assign leads, approve deals |
| `agent` | Sales agent | Own data only (own listings, leads, customers) |
| `marketing_manager` | Marketing | Campaigns, leads (read), analytics (marketing) |
| `customer` | End client | Own profile + own leads/viewings only |

### 3.2 Permission Matrix (✓ = allowed)

| Permission | super_admin | company_admin | sales_manager | agent | marketing_mgr | customer |
|------------|:-----------:|:-------------:|:-------------:|:-----:|:-------------:|:--------:|
| `properties:read` (active) | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (public) |
| `properties:read` (all/draft) | ✓ | ✓ | ✓ (team) | own | — | — |
| `properties:write` | ✓ | ✓ | ✓ (team) | own | — | — |
| `properties:delete` | ✓ | ✓ | — | — | — | — |
| `customers:read/write` | ✓ | ✓ | ✓ (team) | own | — | self |
| `leads:read` | ✓ | ✓ | ✓ (team) | own | ✓ (all) | self |
| `leads:write` | ✓ | ✓ | ✓ (team) | own | — | self (create) |
| `leads:assign` | ✓ | ✓ | ✓ | — | — | — |
| `viewings:read/write` | ✓ | ✓ | ✓ (team) | own | — | self |
| `deals:read/write` | ✓ | ✓ | ✓ (team) | own | — | self (read) |
| `commissions:read` | ✓ | ✓ | ✓ (team) | own | — | — |
| `commissions:write` | ✓ | ✓ | approve | — | — | — |
| `campaigns:read/write` | ✓ | ✓ | — | — | ✓ | — |
| `users:manage` | ✓ | ✓ | — | — | — | — |
| `audit:read` | ✓ | ✓ | — | — | — | — |
| `ai:use` | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ (limited) |
| `whatsapp:send` | ✓ | ✓ | ✓ (team) | own | ✓ | — |
| `analytics:read` | ✓ | ✓ | ✓ (team) | own | ✓ (mktg) | — |

### 3.3 Row-Level Scoping Rules

| Role | Properties | Customers | Leads | Viewings | Deals |
|------|------------|-----------|-------|----------|-------|
| agent | `agent_id = me` | `owner_agent_id = me` | `assigned_agent_id = me` | `agent_id = me` | `agent_id = me` |
| sales_manager | `agent_id IN (team)` | `owner_agent_id IN (team)` | `assigned_agent_id IN (team)` | `agent_id IN (team)` | `agent_id IN (team)` |
| company_admin / super_admin | all | all | all | all | all |
| marketing_manager | active only | — | all (read) | — | — |
| customer | active only | self | self | self | self |

> **Implementation:** Every service query applies the scope filter. A `Scope` object is built from `current_user` in `deps.py`. Tests verify an agent cannot read another agent's lead (403/404).

---

## 4. Enforcement Layers

```mermaid
flowchart LR
    REQ["Request"] --> JWT{"JWT valid?"}
    JWT -- No --> E401["401"]
    JWT -- Yes --> PERM{"Has permission?"}
    PERM -- No --> E403["403"]
    PERM -- Yes --> SCOPE{"In row scope?"}
    SCOPE -- No --> E404["404 (don't leak)"]
    SCOPE -- Yes --> BIZ{"Business rule?"}
    BIZ -- No --> E422["422"]
    BIZ -- Yes --> OK["200/201 + audit log"]
```

1. **Middleware:** JWT verification on every `/api/v1/*` route except public allowlist.
2. **Dependency:** `require_permission("leads:read")` — FastAPI `Depends`.
3. **Service layer:** Row scoping applied in SQLAlchemy queries.
4. **Audit:** `audit_logs` written for: login/logout, password change, role assign, property publish/delete, deal close, commission pay, consent change, WhatsApp send.

---

## 5. Security Hardening (M9, designed from M2)

| Area | Control |
|------|---------|
| Transport | HTTPS everywhere (Let's Encrypt), HSTS, secure cookies |
| Headers | CSP, X-Content-Type-Options, Referrer-Policy |
| CORS | Allowlist: `https://app.propertyos.ae` only; no `*` in prod |
| CSRF | Refresh cookie `SameSite=Lax` + CSRF token on state-changing web routes |
| Rate limit | Redis buckets (see API spec §5) |
| Input | Pydantic everywhere; SQLAlchemy parameterised queries (no string SQL) |
| Secrets | Env only; `gitleaks` in CI; rotate on leak |
| PII | Mask phone/email in logs; encrypt at rest (DB + S3) |
| Sessions | Revoke on password change; device list in profile |
| 2FA | TOTP for admin roles (M9) |

---

## 6. UAE Compliance Notes

- **UAE PDPL (Federal Decree-Law No. 45/2021):** Consent records, purpose limitation, data-subject rights (access/erasure), breach notification. Consent table is append-only evidence.
- **RERA advertising:** `rera_permit_no` required to publish; no misleading prices; property ref on all listings.
- **WhatsApp:** Only send to customers with `consent_records.granted=true` for `whatsapp` purpose. Opt-out keyword `STOP` handled by webhook.
- **Data residency:** Prefer UAE-region hosting (AWS `me-central-1` Bahrain / `ae` when available) for customer PII.

---

## 7. Test Strategy (Auth/RBAC)

- `test_auth.py`: login success/fail, token expiry, refresh rotation, reuse detection, lockout after 5 fails.
- `test_rbac.py`: parametrised matrix — each role × each endpoint → expected 200/403/404.
- `test_scoping.py`: agent A cannot read agent B's lead/customer/deal.
- All tests use ephemeral Postgres (testcontainers or Compose service).

---

*Next: [05-env-and-docker.md](./05-env-and-docker.md) — environment variables & Docker plan.*
