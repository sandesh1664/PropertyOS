# PropertyOS — Database Design

> PostgreSQL 16 + pgvector · SQLAlchemy 2.0 (async) · Alembic migrations
> Timezone: `Asia/Dubai` · Money: `NUMERIC(14,2)` AED · IDs: UUID v7 (time-ordered)

---

## 1. ER Diagram

```mermaid
erDiagram
    USERS ||--o{ USER_ROLES : has
    ROLES ||--o{ USER_ROLES : granted
    ROLES ||--o{ ROLE_PERMISSIONS : includes
    PERMISSIONS ||--o{ ROLE_PERMISSIONS : mapped

    USERS ||--o{ PROPERTIES : lists
    USERS ||--o{ CUSTOMERS : owns
    USERS ||--o{ LEADS : assigned
    USERS ||--o{ VIEWINGS : conducts
    USERS ||--o{ DEALS : closes
    USERS ||--o{ AUDIT_LOGS : performs

    PROPERTIES ||--o{ PROPERTY_IMAGES : has
    PROPERTIES ||--o{ PROPERTY_AMENITIES : has
    AMENITIES ||--o{ PROPERTY_AMENITIES : included_in
    PROPERTIES ||--o{ VIEWINGS : scheduled_for
    PROPERTIES ||--o{ DEALS : transacted_as
    PROPERTIES ||--o{ LEAD_PROPERTIES : matched_to

    CUSTOMERS ||--o{ LEADS : generates
    CUSTOMERS ||--o{ CONSENT_RECORDS : gives
    CUSTOMERS ||--o{ VIEWINGS : attends
    CUSTOMERS ||--o{ DEALS : buys_or_rents
    CUSTOMERS ||--o{ MESSAGES : receives

    LEADS ||--o{ LEAD_ACTIVITIES : tracked_by
    LEADS ||--o{ VIEWINGS : converts_to
    LEADS ||--o{ LEAD_PROPERTIES : interested_in
    LEADS ||--o{ MESSAGES : communicated_via
    LEADS ||--o{ CAMPAIGNS : sourced_from

    CAMPAIGNS ||--o{ LEADS : sources
    DEALS ||--o{ COMMISSIONS : earns
    DEALS ||--o{ AUDIT_LOGS : audited_in

    KNOWLEDGE_DOCUMENTS ||--o{ KNOWLEDGE_CHUNKS : split_into

    USERS {
        uuid id PK
        varchar email UK
        varchar password_hash
        varchar full_name
        varchar phone
        varchar status
        timestamptz created_at
        timestamptz updated_at
    }
    ROLES {
        uuid id PK
        varchar name UK
        varchar description
    }
    PERMISSIONS {
        uuid id PK
        varchar code UK
        varchar description
    }
    USER_ROLES {
        uuid user_id FK
        uuid role_id FK
    }
    ROLE_PERMISSIONS {
        uuid role_id FK
        uuid permission_id FK
    }
    PROPERTIES {
        uuid id PK
        uuid agent_id FK
        varchar reference_no UK
        varchar title
        varchar listing_type
        varchar property_type
        varchar status
        numeric price_aed
        int bedrooms
        int bathrooms
        numeric area_sqft
        varchar community
        varchar sub_community
        varchar city
        varchar rera_permit_no
        text description
        timestamptz created_at
        timestamptz updated_at
    }
    PROPERTY_IMAGES {
        uuid id PK
        uuid property_id FK
        varchar storage_key
        varchar url
        int sort_order
        boolean is_primary
    }
    AMENITIES {
        uuid id PK
        varchar name UK
        varchar category
    }
    PROPERTY_AMENITIES {
        uuid property_id FK
        uuid amenity_id FK
    }
    CUSTOMERS {
        uuid id PK
        uuid owner_agent_id FK
        varchar full_name
        varchar email
        varchar phone
        varchar nationality
        varchar status
        text notes
        timestamptz created_at
        timestamptz updated_at
    }
    CONSENT_RECORDS {
        uuid id PK
        uuid customer_id FK
        varchar purpose
        boolean granted
        timestamptz granted_at
        timestamptz revoked_at
        varchar source
        text policy_version
    }
    LEADS {
        uuid id PK
        uuid customer_id FK
        uuid assigned_agent_id FK
        uuid campaign_id FK
        varchar source
        varchar status
        varchar interest_type
        numeric budget_min_aed
        numeric budget_max_aed
        int beds_min
        int beds_max
        varchar preferred_area
        timestamptz created_at
        timestamptz updated_at
    }
    LEAD_ACTIVITIES {
        uuid id PK
        uuid lead_id FK
        uuid user_id FK
        varchar activity_type
        text notes
        timestamptz created_at
    }
    LEAD_PROPERTIES {
        uuid lead_id FK
        uuid property_id FK
        varchar match_reason
        numeric match_score
    }
    VIEWINGS {
        uuid id PK
        uuid lead_id FK
        uuid property_id FK
        uuid customer_id FK
        uuid agent_id FK
        timestamptz scheduled_at
        varchar status
        text feedback
        timestamptz created_at
    }
    DEALS {
        uuid id PK
        uuid property_id FK
        uuid customer_id FK
        uuid agent_id FK
        varchar deal_type
        numeric amount_aed
        numeric commission_aed
        varchar status
        date expected_close_date
        timestamptz created_at
        timestamptz updated_at
    }
    COMMISSIONS {
        uuid id PK
        uuid deal_id FK
        uuid agent_id FK
        numeric amount_aed
        numeric rate_pct
        varchar status
        timestamptz paid_at
    }
    CAMPAIGNS {
        uuid id PK
        varchar name
        varchar channel
        varchar status
        date start_date
        date end_date
        numeric budget_aed
        timestamptz created_at
    }
    MESSAGES {
        uuid id PK
        uuid lead_id FK
        uuid customer_id FK
        varchar channel
        varchar direction
        text body
        varchar provider_msg_id
        varchar status
        timestamptz created_at
    }
    AUDIT_LOGS {
        uuid id PK
        uuid user_id FK
        varchar action
        varchar entity_type
        uuid entity_id
        jsonb before
        jsonb after
        varchar ip_address
        timestamptz created_at
    }
    KNOWLEDGE_DOCUMENTS {
        uuid id PK
        varchar title
        varchar source
        varchar status
        timestamptz created_at
    }
    KNOWLEDGE_CHUNKS {
        uuid id PK
        uuid document_id FK
        int chunk_index
        text content
        vector embedding
    }
```

---

## 2. Conventions

| Convention | Rule |
|------------|------|
| Primary keys | `UUID` (uuid7), `id` |
| Foreign keys | `ON DELETE RESTRICT` by default; `CASCADE` only for images/chunks |
| Timestamps | `TIMESTAMPTZ`, `created_at` + `updated_at` on all business tables; `updated_at` auto-set |
| Money | `NUMERIC(14,2)` in AED; never `FLOAT` |
| Enums | Postgres `ENUM` types (e.g. `listing_type`, `lead_status`) — explicit, reviewable |
| Soft delete | `deleted_at TIMESTAMPTZ NULL` on properties/customers/leads; hard delete only via admin + audit |
| Indexes | FK columns, status columns, `properties(community, status)`, `leads(assigned_agent_id, status)`, GIN on `properties.search_tsv` |
| Vector | `knowledge_chunks.embedding vector(1536)` + HNSW index (pgvector) |
| Full-text | `properties.search_tsv` generated from title + community + description |

---

## 3. Table Definitions

### 3.1 Identity & Access

**`users`**
| Column | Type | Constraints / Notes |
|--------|------|---------------------|
| id | UUID PK | uuid7 |
| email | VARCHAR(255) | UNIQUE, NOT NULL, lowercased |
| password_hash | VARCHAR(255) | Argon2id, NOT NULL |
| full_name | VARCHAR(200) | NOT NULL |
| phone | VARCHAR(30) | E.164, nullable |
| status | user_status ENUM | `active`, `suspended`, `invited` |
| last_login_at | TIMESTAMPTZ | nullable |
| created_at / updated_at | TIMESTAMPTZ | NOT NULL |

**`roles`** — `id, name UNIQUE, description, created_at`
Seeded: `super_admin`, `company_admin`, `sales_manager`, `agent`, `marketing_manager`, `customer`

**`permissions`** — `id, code UNIQUE, description`
Codes: `properties:read/write/delete`, `leads:read/write/assign`, `customers:read/write`, `viewings:read/write`, `deals:read/write`, `commissions:read/write`, `campaigns:read/write`, `users:manage`, `audit:read`, `ai:use`, `whatsapp:send`, `analytics:read`

**`user_roles`** — `(user_id FK, role_id FK, PK(user_id, role_id))`
**`role_permissions`** — `(role_id FK, permission_id FK, PK(role_id, permission_id))`

### 3.2 Properties

**`properties`**
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| reference_no | VARCHAR(50) UNIQUE | e.g. `DXB-MAR-000123` (agency ref) |
| agent_id | UUID FK → users | Listing agent (row-level scoping) |
| title | VARCHAR(300) | |
| listing_type | ENUM | `sale`, `rent` |
| property_type | ENUM | `apartment`, `villa`, `townhouse`, `penthouse`, `office`, `retail`, `plot`, `other` |
| status | ENUM | `draft`, `active`, `reserved`, `sold`, `rented`, `archived` |
| price_aed | NUMERIC(14,2) | NOT NULL, > 0 |
| price_period | ENUM | `total`, `yearly` (rent) |
| bedrooms / bathrooms | INT | ≥ 0 |
| area_sqft | NUMERIC(10,2) | |
| community / sub_community | VARCHAR(120) | e.g. `Dubai Marina` / `Marina Gate` |
| city | VARCHAR(120) | default `Dubai` |
| latitude / longitude | NUMERIC(9,6) | nullable |
| rera_permit_no | VARCHAR(50) | Required when `status=active` (RERA compliance) |
| description | TEXT | |
| search_tsv | TSVECTOR | generated |
| deleted_at | TIMESTAMPTZ | soft delete |
| created_at / updated_at | TIMESTAMPTZ | |

**`property_images`** — `id, property_id FK CASCADE, storage_key, url, sort_order, is_primary, created_at`
**`amenities`** — `id, name UNIQUE, category` (e.g. `pool`, `gym`, `sea_view`, `parking`, `maid_room`)
**`property_amenities`** — `(property_id, amenity_id)` composite PK

### 3.3 Customers & Consent (UAE PDPL)

**`customers`**
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| owner_agent_id | UUID FK → users | Agent who owns the relationship |
| full_name | VARCHAR(200) | NOT NULL |
| email | VARCHAR(255) | nullable, unique per owner |
| phone | VARCHAR(30) | E.164, required for WhatsApp |
| nationality | VARCHAR(80) | nullable |
| status | ENUM | `new`, `active`, `inactive`, `archived` |
| notes | TEXT | internal only |
| created_at / updated_at | TIMESTAMPTZ | |

**`consent_records`** — `id, customer_id FK, purpose (marketing/whatsapp/viewing), granted BOOL, granted_at, revoked_at, source (web/whatsapp/in_person), policy_version, created_at`
> Every marketing/WhatsApp send checks the latest `granted=true` row. Revocation is a new row, never an update (append-only evidence).

### 3.4 Leads

**`leads`**
| Column | Type | Notes |
|--------|------|-------|
| id | UUID PK | |
| customer_id | UUID FK | |
| assigned_agent_id | UUID FK → users | nullable until assigned |
| campaign_id | UUID FK | nullable (source tracking) |
| source | ENUM | `website`, `whatsapp`, `portal`, `referral`, `campaign`, `walk_in`, `other` |
| status | ENUM | `new`, `contacted`, `qualified`, `viewing`, `negotiating`, `won`, `lost`, `nurture` |
| interest_type | ENUM | `buy`, `rent`, `sell`, `invest` |
| budget_min_aed / budget_max_aed | NUMERIC(14,2) | |
| beds_min / beds_max | INT | |
| preferred_area | VARCHAR(120) | e.g. `Dubai Marina` |
| created_at / updated_at | TIMESTAMPTZ | |

**`lead_activities`** — `id, lead_id FK, user_id FK, activity_type (call/email/whatsapp/meeting/note), notes, created_at`
**`lead_properties`** — `(lead_id, property_id) PK, match_reason, match_score NUMERIC(5,2)` — AI match history

### 3.5 Viewings

**`viewings`** — `id, lead_id FK, property_id FK, customer_id FK, agent_id FK, scheduled_at TIMESTAMPTZ, status ENUM (scheduled/completed/cancelled/no_show), feedback TEXT, created_at`
Index: `(agent_id, scheduled_at)` for calendar queries.

### 3.6 Deals & Commissions

**`deals`** — `id, property_id FK, customer_id FK, agent_id FK, deal_type ENUM (sale/rent), amount_aed NUMERIC(14,2), commission_aed NUMERIC(14,2), status ENUM (draft/pending_approval/closed/cancelled), expected_close_date DATE, created_at/updated_at`
**`commissions`** — `id, deal_id FK, agent_id FK, amount_aed, rate_pct NUMERIC(5,2), status ENUM (pending/approved/paid), paid_at TIMESTAMPTZ`

### 3.7 Marketing

**`campaigns`** — `id, name, channel (portal/social/email/whatsapp), status (draft/active/paused/ended), start_date, end_date, budget_aed, created_at`

### 3.8 Messaging

**`messages`** — `id, lead_id FK, customer_id FK, channel ENUM (whatsapp/email/sms), direction ENUM (inbound/outbound), body TEXT, provider_msg_id VARCHAR(100), status ENUM (queued/sent/delivered/read/failed), created_at`
> Store provider IDs for idempotency and delivery tracking. Never store raw API keys here.

### 3.9 Audit & Knowledge

**`audit_logs`** — `id, user_id FK, action VARCHAR(100) (e.g. property.updated), entity_type, entity_id UUID, before JSONB, after JSONB, ip_address INET, user_agent, created_at`
Append-only. No UPDATE/DELETE grants for app role.

**`knowledge_documents`** — `id, title, source (upload/url), status (draft/approved/archived), created_by FK, created_at`
**`knowledge_chunks`** — `id, document_id FK CASCADE, chunk_index INT, content TEXT, embedding vector(1536), created_at`
> Only `approved` documents are used by RAG. Chunk size ~500 tokens, overlap 50.

---

## 4. Seed Data (Dev Only)

- 6 roles + permissions matrix
- 1 super admin (`admin@propertyos.local`)
- 3 agents, 20 properties (Marina, Downtown, JVC, Business Bay), 10 customers, 15 leads
- Script: `apps/api/app/db/seed.py` — idempotent, never runs in production

---

## 5. Migration Strategy

- Alembic autogenerate → **manual review** → commit → CI applies to ephemeral DB → tests run.
- Every PR with a model change includes a migration file.
- Rollback tested: `alembic downgrade -1` on staging before prod.

---

*Next: [03-api-spec.md](./03-api-spec.md) — endpoint specification.*
