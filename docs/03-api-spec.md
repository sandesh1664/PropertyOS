# PropertyOS — API Specification

> Base URL: `/api/v1` · Format: JSON · Auth: `Authorization: Bearer <JWT>` (except public)
> Docs: FastAPI auto-generates OpenAPI at `/docs` (dev only) and `/openapi.json`

---

## 1. Global Conventions

### 1.1 Versioning & Base
- All endpoints under `/api/v1`. Breaking changes → `/api/v2` (v1 kept 6 months).
- Health: `GET /health` (no auth) → `{ "status": "ok", "version": "1.0.0" }`

### 1.2 Pagination
```
GET /properties?page=1&page_size=20&status=active
→ { "items": [...], "total": 142, "page": 1, "page_size": 20, "pages": 8 }
```
- `page_size` max 100. Default 20.

### 1.3 Error Envelope (all errors)
```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid request",
    "details": [{ "field": "price_aed", "issue": "must be > 0" }],
    "request_id": "req_01H..."
  }
}
```
| HTTP | code | When |
|------|------|------|
| 400 | `VALIDATION_ERROR` | Pydantic fails |
| 401 | `UNAUTHORIZED` | Missing/expired JWT |
| 403 | `FORBIDDEN` | Authenticated but lacks permission/scope |
| 404 | `NOT_FOUND` | Resource doesn't exist (or not in scope — don't leak) |
| 409 | `CONFLICT` | Duplicate email/ref, optimistic-lock failure |
| 422 | `UNPROCESSABLE` | Business rule (e.g. RERA permit required) |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `INTERNAL` | Unexpected (logged with request_id) |

### 1.4 Filtering / Sorting / Search
- Filters as query params: `?listing_type=sale&community=Dubai Marina&min_price=1000000&max_price=2500000&beds=2`
- Sort: `?sort=price_asc|price_desc|newest|area_desc`
- Full-text: `?q=marina+sea+view`

### 1.5 Money & Dates
- Money: JSON number in AED (e.g. `1500000.00`), always `Decimal` server-side.
- Dates: ISO 8601 UTC (`2026-12-23T10:00:00Z`). Display in `Asia/Dubai` on frontend.

---

## 2. Endpoint Catalogue

### 2.1 Auth — `/api/v1/auth`
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/auth/login` | Public | Email + password → JWT access + refresh cookie |
| POST | `/auth/refresh` | Refresh cookie | Rotate refresh token → new access |
| POST | `/auth/logout` | Bearer | Revoke refresh token |
| GET | `/auth/me` | Bearer | Current user + roles + permissions |
| POST | `/auth/forgot-password` | Public | Send reset email (rate-limited) |
| POST | `/auth/reset-password` | Public + token | Set new password |

### 2.2 Users & Roles (Admin) — `/api/v1/users`, `/api/v1/roles`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/users` | `users:manage` | List users (paginated, filter by role/status) |
| POST | `/users` | `users:manage` | Invite/create user |
| GET | `/users/{id}` | `users:manage` or self | User detail |
| PATCH | `/users/{id}` | `users:manage` | Update profile/status |
| POST | `/users/{id}/roles` | `users:manage` | Assign role(s) |
| DELETE | `/users/{id}/roles/{role_id}` | `users:manage` | Remove role |
| GET | `/roles` | `users:manage` | List roles + permissions |
| GET | `/audit-logs` | `audit:read` | Filtered audit trail (admin only) |

### 2.3 Properties — `/api/v1/properties`
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| GET | `/properties` | Public (active only) / Auth (all) | List with filters, search, sort, pagination |
| GET | `/properties/{id}` | Public / Auth | Detail + images + amenities |
| POST | `/properties` | `properties:write` | Create (draft) |
| PATCH | `/properties/{id}` | `properties:write` + owner/manager | Update (validates RERA rule) |
| DELETE | `/properties/{id}` | `properties:delete` | Soft delete |
| POST | `/properties/{id}/images` | `properties:write` | Presigned upload URL → confirm |
| POST | `/properties/{id}/publish` | `properties:write` | draft → active (checks RERA permit) |
| POST | `/properties/{id}/reserve` | `properties:write` | active → reserved |
| GET | `/properties/similar/{id}` | Public | Same community/type, active only |

### 2.4 Customers — `/api/v1/customers`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/customers` | `customers:read` | Scoped: agents see own; managers see team |
| POST | `/customers` | `customers:write` | Create |
| GET | `/customers/{id}` | `customers:read` | Detail + consent status + timeline |
| PATCH | `/customers/{id}` | `customers:write` | Update |
| POST | `/customers/{id}/consent` | `customers:write` | Record/revoke consent (append-only) |
| GET | `/customers/{id}/consent` | `customers:read` | Consent history |

### 2.5 Leads — `/api/v1/leads`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/leads` | `leads:read` | Filter by status/agent/source; scoped |
| POST | `/leads` | `leads:write` | Create (manual or from website form) |
| POST | `/leads/public` | Public | Website lead capture (captcha + rate-limit) |
| GET | `/leads/{id}` | `leads:read` | Detail + activities + matched properties |
| PATCH | `/leads/{id}` | `leads:write` | Update status/budget/assignment |
| POST | `/leads/{id}/assign` | `leads:assign` | Assign to agent (manager) |
| POST | `/leads/{id}/activities` | `leads:write` | Log call/email/meeting/note |
| GET | `/leads/{id}/matches` | `leads:read` | AI-matched properties (DB-grounded) |

### 2.6 Viewings — `/api/v1/viewings`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/viewings` | `viewings:read` | Calendar feed (agent: own; manager: team) |
| POST | `/viewings` | `viewings:write` | Schedule (checks agent + property availability) |
| PATCH | `/viewings/{id}` | `viewings:write` | Reschedule / complete / cancel + feedback |
| DELETE | `/viewings/{id}` | `viewings:write` | Cancel (soft) |

### 2.7 Deals & Commissions — `/api/v1/deals`, `/api/v1/commissions`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/deals` | `deals:read` | Pipeline view |
| POST | `/deals` | `deals:write` | Create from won lead |
| PATCH | `/deals/{id}` | `deals:write` | Update status/amount |
| POST | `/deals/{id}/close` | `deals:write` | Mark closed → creates commission |
| GET | `/commissions` | `commissions:read` | Agent: own; manager/admin: all |
| PATCH | `/commissions/{id}` | `commissions:write` | Approve / mark paid |

### 2.8 Campaigns — `/api/v1/campaigns`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/campaigns` | `campaigns:read` | List + lead counts |
| POST | `/campaigns` | `campaigns:write` | Create |
| PATCH | `/campaigns/{id}` | `campaigns:write` | Update status/budget |
| GET | `/campaigns/{id}/stats` | `campaigns:read` | Leads, cost/lead, conversion |

### 2.9 AI Assistant — `/api/v1/ai`
| Method | Path | Auth | Description |
|--------|------|------|-------------|
| POST | `/ai/chat` | Bearer (or public w/ limits) | Conversational assistant; returns text + property IDs |
| POST | `/ai/recommend` | Bearer | Structured: constraints → ranked property list |
| POST | `/ai/match-lead/{lead_id}` | `leads:read` | Match a lead to properties |
| GET | `/ai/knowledge` | `ai:use` | List approved knowledge docs |
| POST | `/ai/knowledge/upload` | `ai:use` | Upload doc → chunk + embed (async) |

> **AI guardrail:** `/ai/chat` and `/ai/recommend` validate that every returned `property_id` exists in the filtered DB result set. If the LLM hallucinates an ID, it is dropped and the structured list is returned instead.

### 2.10 WhatsApp — `/api/v1/whatsapp`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| POST | `/whatsapp/send` | `whatsapp:send` | Send template/free message (consent-checked) |
| POST | `/whatsapp/webhook` | Meta signature | Inbound messages + delivery receipts |
| GET | `/whatsapp/messages` | `whatsapp:send` | Message history per lead/customer |

### 2.11 Analytics — `/api/v1/analytics`
| Method | Path | Permission | Description |
|--------|------|------------|-------------|
| GET | `/analytics/overview` | `analytics:read` | KPIs: leads, viewings, deals, revenue, conversion |
| GET | `/analytics/funnel` | `analytics:read` | Lead → viewing → deal funnel |
| GET | `/analytics/agents` | `analytics:read` | Per-agent performance |
| GET | `/analytics/properties` | `analytics:read` | Inventory by community/type/status |

### 2.12 Files — `/api/v1/files`
| Method | Path | Description |
|--------|------|-------------|
| POST | `/files/presigned-url` | Get S3 presigned PUT URL (auth, validated MIME/size) |
| POST | `/files/confirm` | Confirm upload → returns public URL |

---

## 3. Example: List Properties

**Request**
```
GET /api/v1/properties?listing_type=sale&community=Dubai%20Marina&beds=2&max_price=2500000&page=1&page_size=12
```

**Response 200**
```json
{
  "items": [
    {
      "id": "0193e1a2-...",
      "reference_no": "DXB-MAR-000123",
      "title": "2BR Marina Gate with Sea View",
      "listing_type": "sale",
      "property_type": "apartment",
      "status": "active",
      "price_aed": 1850000.00,
      "bedrooms": 2,
      "bathrooms": 3,
      "area_sqft": 1280.00,
      "community": "Dubai Marina",
      "sub_community": "Marina Gate",
      "rera_permit_no": "RERA-12345",
      "images": [{ "url": "https://...", "is_primary": true }],
      "amenities": ["sea_view", "gym", "pool"]
    }
  ],
  "total": 34, "page": 1, "page_size": 12, "pages": 3
}
```

---

## 4. Example: Create Lead (Public Form)

**Request**
```json
POST /api/v1/leads/public
{
  "full_name": "Ahmed Al Mansoori",
  "phone": "+971501234567",
  "email": "ahmed@example.com",
  "interest_type": "buy",
  "budget_max_aed": 2000000,
  "preferred_area": "Dubai Marina",
  "consent_marketing": true,
  "source": "website"
}
```
**Response 201** → `{ "id": "...", "status": "new", "assigned_agent_id": null }`
> Server creates customer + consent record + lead atomically. Phone normalised to E.164.

---

## 5. Rate Limits (Redis)

| Bucket | Limit | Key |
|--------|-------|-----|
| Public listings | 120/min | IP |
| Public lead form | 5/hour | IP + phone |
| Auth login | 10/min | IP |
| AI chat | 20/min | user_id (or IP if anon) |
| WhatsApp send | 100/min | user_id |

429 responses include `Retry-After` header.

---

## 6. OpenAPI & Contract Testing

- FastAPI generates `/openapi.json`; frontend types generated via `openapi-typescript` (Milestone 5).
- Contract tests: `pytest` asserts response shapes match Pydantic schemas.
- Breaking-change check in CI: `openapi-diff` fails PR if a field is removed without version bump.

---

*Next: [04-auth-rbac.md](./04-auth-rbac.md) — authentication & RBAC strategy.*
