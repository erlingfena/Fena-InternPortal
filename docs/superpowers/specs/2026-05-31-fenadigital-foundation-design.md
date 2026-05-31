# FenaDigital Backend — Foundation Slice Design

**Date:** 2026-05-31
**Scope:** Foundation slice only — architecture, deployment, auth/users/roles, customers/contacts, and the cross-cutting services (audit log, document storage, notifications, background jobs) that every later module will rely on.
**Out of scope (later slices, each with their own spec):** contracts, projects, tasks, time tracking, ticketing, invoicing, expenses, reporting/dashboards.
**Source spec:** `fenadigital-backend-spec.md`

---

## 1. Decisions locked in this session

| Decision | Choice | Notes |
|---|---|---|
| Tenancy | Single-tenant (FenaDigital only) | No tenant_id column needed |
| Tech stack | Django 5 + DRF + PostgreSQL 16 + Celery + Redis 7 + Python 3.12 | |
| Hosting | Managed PaaS in EU — default **Fly.io Frankfurt** | Render Frankfurt as one-line swap |
| Object storage | **Cloudflare R2** (S3-compatible, EU) | django-storages; B2 as alternative |
| Email | **Postmark EU** | via django-anymail; SES as alternative |
| API style | REST (DRF) | |
| Auth | Session cookies (HttpOnly, Secure, SameSite=Lax) | No JWT in v1 |
| 2FA | Required for admin, optional for consultant, off for customer | TOTP via django-two-factor-auth |
| Customer onboarding | Invite-only (staff invites a Contact) | No public signup |
| Language | English only | i18n framework not enabled in v1 |
| GDPR ↔ Bokföringslagen | Invoices snapshot billing data and are retained 7y; other PII anonymizable | `anonymized_at` on Customer/Contact |
| Audit log | Hybrid: `django-simple-history` per model + `SecurityEvent` action log | |

---

## 2. High-level architecture

```
┌──────────────────┐      ┌─────────────────────┐
│ Admin (Django    │      │ Customer portal SPA │
│  admin) — staff  │      │  (later, optional)  │
└────────┬─────────┘      └──────────┬──────────┘
         │ same-origin cookies        │ same-origin cookies
         ▼                            ▼
   ┌──────────────────────────────────────────┐
   │  Django + DRF API (Gunicorn)             │
   │  Apps: common, accounts, customers,      │
   │        audit, documents, notifications   │
   └────────────┬───────────────┬─────────────┘
                │               │
        ┌───────▼──────┐ ┌──────▼──────┐ ┌───────────────┐
        │  PostgreSQL  │ │   Redis     │ │ Cloudflare R2 │
        │  (managed)   │ │ (Celery+    │ │ (documents)   │
        │              │ │  cache)     │ │               │
        └──────────────┘ └─────────────┘ └───────────────┘
                                │
                         ┌──────▼──────┐    ┌──────────────────┐
                         │  Celery     │───▶│ Postmark EU      │
                         │  workers +  │    │ (transactional   │
                         │  beat       │    │  email)          │
                         └─────────────┘    └──────────────────┘
```

### Processes (single container image, different `CMD`)

- `web` — Gunicorn serving Django/DRF and Django admin
- `worker` — Celery worker (one queue in v1: `default`; `high`/`low` reserved)
- `beat` — Celery beat scheduler
- Release command on every deploy: `python manage.py migrate --noinput`

### Environments

- **local** — Docker Compose: postgres, redis, mailhog, minio (S3 emulator)
- **staging** — separate Fly app with seeded data
- **production**

### Secrets

PaaS env vars only. `.env.example` documents every variable.

---

## 3. Auth, users & roles

### 3.1 User model

```
User (apps/accounts/models.py)
├── id (UUID PK)
├── email (unique; login identifier)
├── full_name
├── role: 'admin' | 'consultant' | 'customer'
├── is_active (bool)
├── hourly_rate (Decimal(8,2), nullable; consultants only)
├── contact (OneToOne Contact, nullable; required iff role='customer')
├── language: 'en'    # reserved field for future i18n
├── notification_preferences (jsonb, default {})
├── password (hashed; Argon2id chain)
├── date_joined, last_login
└── 2FA fields (provided by django-otp)
```

Constraint: `role='customer' ⇔ contact_id IS NOT NULL` (DB CHECK). The relationship is owned on `User` (one OneToOne field, no duplicate on `Contact`); reverse access from `Contact` is `contact.user`.

### 3.2 Auth mechanics

| Concern | Choice |
|---|---|
| Session cookies | HttpOnly, Secure, SameSite=Lax, signed |
| Password hashing | Argon2id first in Django's PASSWORD_HASHERS chain |
| Password rules | min 12 chars, common-password blocklist, no reuse of last 5 |
| Brute-force | django-axes — 5 failures / 15 min → lock |
| Session idle timeout | staff 2h, customer 24h |
| Session absolute timeout | staff 12h, customer 7d |
| CSRF | enabled on all unsafe methods |
| Rate limiting | DRF throttling: anon 30/min, user 300/min, login 10/min/IP |

### 3.3 Two-factor

- TOTP via `django-otp` + `django-two-factor-auth`
- **admin**: enrolment required to complete login; cannot dismiss
- **consultant**: optional, banner nags
- **customer**: off in v1
- Backup codes generated on enrol

### 3.4 Invite-only customer onboarding

1. Staff opens a Contact in admin → toggles "portal access" → assigns role=customer
2. System creates `User(is_active=False, role='customer', contact=<that contact>)` + `Invitation(token, expires_at=now+24h)`
3. Email goes out with one-time link `https://app/invite/<token>`
4. Customer opens link → sets password → User activates → logs in
5. Re-invite invalidates the previous token
6. `cleanup_expired_invitations` periodic task deletes expired rows

### 3.5 Authorization & data isolation

- Every viewset declares one of three policies via base class:
  - `StaffOnlyViewSet` — admin or consultant; customer = 403
  - `CustomerScopedViewSet` — filters queryset by `request.user.contact.customer` for role=customer; staff sees all
  - `OwnRecordViewSet` — user-owned objects (e.g. their own user record), filtered to `request.user`
- **Default-deny:** the base `ViewSet` rejects any request from role=customer that didn't opt into a scoping policy. No silent leakage if a developer forgets to filter.
- Per-endpoint integration test confirms cross-tenant denial for every customer-scoped resource (enforced by `tests/test_customer_isolation.py`).

### 3.6 Account flows

| Flow | Endpoint | Notes |
|---|---|---|
| Login | `POST /api/auth/login/` | username+password, then 2FA challenge if enrolled |
| Logout | `POST /api/auth/logout/` | invalidates session |
| Password reset request | `POST /api/auth/password-reset/` | always 204; email sent if user exists |
| Password reset confirm | `POST /api/auth/password-reset/confirm/` | token + new password |
| Change password | `POST /api/auth/password/change/` | requires current password |
| Change email | `POST /api/auth/email/change/` | sends verification to new email |
| Enrol 2FA | `POST /api/auth/2fa/enrol/` | returns QR + secret + backup codes |
| Verify 2FA | `POST /api/auth/2fa/verify/` | TOTP code |
| Disable 2FA | `POST /api/auth/2fa/disable/` | requires password + TOTP |
| Accept invite | `POST /api/auth/invite/accept/` | token + password |

Every sensitive flow writes a `SecurityEvent` row.

---

## 4. Customers & contacts

### 4.1 Schema

```
Customer (apps/customers/models.py)
├── id (UUID PK)
├── name                          # display name
├── legal_name                    # appears on invoices; defaults = name
├── org_nr (unique)               # validated XXXXXX-XXXX with Luhn check
├── vat_nr (nullable)             # e.g. SE556677889901
├── billing_email
├── billing_address (jsonb)       # {line1, line2, postal, city, country}
├── status: 'prospect'|'active'|'paused'|'churned'
├── default_currency = 'SEK'      # future-proofing; v1 always SEK
├── default_vat_rate = 25         # percent; overridable per invoice line later
├── notes                         # internal-only free text
├── anonymized_at (nullable)
├── created_at, updated_at
└── (HistoricalCustomer via django-simple-history)

Contact (apps/customers/models.py)
├── id (UUID PK)
├── customer (FK)
├── full_name
├── email                         # unique within customer
├── phone (nullable)
├── role_label                    # free text e.g. "CTO", "Accounts"
├── is_primary (bool)
├── anonymized_at (nullable)
├── created_at, updated_at

Activity (apps/customers/models.py)
├── id (UUID PK)
├── customer (FK)
├── actor (FK User, nullable)     # null = system-generated
├── kind: 'note'|'call'|'email'|'meeting'|'system'
├── body (text)
├── occurred_at
└── created_at
```

### 4.2 Constraints & invariants

- `org_nr` unique + Luhn-valid (validator)
- `Contact.is_primary`: partial unique index `WHERE is_primary` per customer ⇒ exactly one primary
- Cannot hard-delete a Customer that has any Contract / Project / Invoice / TimeEntry / Ticket. Must anonymize.
- **Anonymization on Customer**: name → `[Erased]`, billing fields cleared, notes purged, all Activity bodies redacted; row remains for FK integrity with retained accounting records.
- **Anonymization on Contact**: full_name → `[Erased]`, email/phone nulled; linked portal user (`contact.user`, if any) deactivated.

### 4.3 API (staff)

```
GET    /api/customers/                  list, full-text search via ?q=
POST   /api/customers/                  create (admin only)
GET    /api/customers/{id}/             retrieve
PATCH  /api/customers/{id}/             update
DELETE /api/customers/{id}/             anonymize (admin only)
POST   /api/customers/{id}/anonymize/   explicit GDPR erasure (admin, requires reason)

GET    /api/customers/{id}/contacts/    list
POST   /api/customers/{id}/contacts/    create
PATCH  /api/contacts/{id}/              update
DELETE /api/contacts/{id}/              anonymize
POST   /api/contacts/{id}/invite/       send portal invite (staff)

GET    /api/customers/{id}/activity/    list timeline
POST   /api/customers/{id}/activity/    add note
```

### 4.4 API (customer portal)

A customer user never reaches `/api/customers/`. Their endpoints:

```
GET    /api/me/                         user + their Customer summary
GET    /api/me/contacts/                their Customer's contacts (excluding deactivated)
GET    /api/me/activity/                their Customer's activity, kind != 'note' or visibility=customer
```

### 4.5 Search

Postgres `tsvector` column on Customer covering `name`, `legal_name`, `org_nr`, plus the customer's contacts' `full_name` and `email` (refreshed via trigger). One query, GIN index. Sufficient at expected scale (low thousands of customers); no Elasticsearch.

---

## 5. Cross-cutting services

### 5.1 Audit log (hybrid)

**Per-model history** via `django-simple-history` on:
`Customer`, `Contact`, `Contract`, `Project`, `Task`, `TimeEntry`, `Ticket`, `TicketMessage`, `Invoice`, `InvoiceLine`.
(Models from later slices listed here so they're added as those slices land.)
Each generates a `Historical<Model>` table — field-level diffs queryable per object.

**SecurityEvent** for non-model events:

```
SecurityEvent (apps/audit/models.py)
├── id (UUID)
├── actor_id (FK User, nullable)
├── ip (inet)
├── user_agent
├── kind                          # see enum below
├── target_type (nullable)
├── target_id (nullable UUID)
├── metadata (jsonb)
├── occurred_at
```

`kind` enum: `login_success`, `login_failure`, `logout`, `password_reset_requested`, `password_changed`, `2fa_enrolled`, `2fa_disabled`, `role_changed`, `customer_anonymized`, `contact_anonymized`, `data_export_requested`, `invite_sent`, `invite_accepted`, `session_revoked`, `task_failed`.

Both feed a single read-only "audit" admin view, joined by target.

### 5.2 Document storage

```
Document (apps/documents/models.py)
├── id (UUID PK)
├── owner_type: 'customer'|'contract'|'project'|'ticket'|'invoice'
├── owner_id (UUID)
├── uploaded_by (FK User)
├── original_filename
├── content_type
├── byte_size
├── storage_key                   # opaque key into the R2 bucket
├── checksum_sha256
├── created_at
```

**Upload flow**

1. `POST /api/uploads/` with `{filename, content_type, byte_size, owner_type, owner_id}` → backend authorizes write on owner, returns `{upload_url, storage_key, expires_at}` (pre-signed PUT, 15 min TTL)
2. Client uploads directly to R2
3. Client `POST /api/documents/` with `{storage_key, owner_type, owner_id, ...}` → backend HEADs the object, verifies size & content type, MIME-sniffs first bytes, creates `Document` row

**Download flow**

`GET /api/documents/{id}/download/` → authorize → `302` to pre-signed GET URL (5 min TTL).

**Limits**

- Max 25 MB per file (configurable per env)
- Allowed types: `application/pdf`, common image types, Office docs (`.docx`, `.xlsx`), plain text, CSV
- MIME-sniff before registering (don't trust the extension or the declared `content_type`)

**Authorization**

Customer-role users can only `GET` documents whose `(owner_type, owner_id)` resolves to their Customer (per-owner-type resolver registry in `apps/documents/access.py`).

### 5.3 Notifications

Single entry point:

```python
notify(user, template_name, context)
  → enqueue Celery task
  → render HTML + text from template
  → send via Anymail/Postmark
  → write NotificationLog row
```

```
NotificationLog (apps/notifications/models.py)
├── id (UUID PK)
├── recipient_user (FK User)
├── recipient_email
├── template_name
├── status: 'queued'|'sent'|'delivered'|'bounced'|'complained'|'failed'
├── provider_message_id (nullable)
├── error (nullable text)
├── created_at
├── sent_at (nullable)
├── delivered_at (nullable)
```

**Preferences:** `User.notification_preferences` (jsonb): per-template boolean opt-out. Security-related templates are non-suppressible (`security.password_changed`, `security.login_from_new_device`, `security.2fa_disabled`).

**Webhook:** `POST /api/webhooks/postmark/` accepts Postmark events → updates NotificationLog status, flags bouncing addresses on User.

### 5.4 Background jobs (Celery + beat)

- Single queue (`default`) in v1. `high`/`low` reserved for later.
- All tasks idempotent; retries with exponential backoff (max 5 attempts); final failure writes `SecurityEvent(kind=task_failed)` with traceback.
- **Periodic jobs in this slice:**
  - `cleanup_expired_invitations` — hourly
  - `cleanup_expired_sessions` — daily
  - `dispatch_pending_notifications` — every 5 min (retry stuck sends)

### 5.5 Errors, logging, observability

- **Structured logging** (JSON) via `structlog`: one line per request with `request_id`, `user_id`, `route`, `status`, `duration_ms`
- **Sentry** (EU project) for exception capture
- **Healthchecks:** `GET /healthz` (process up), `GET /readyz` (DB + Redis + R2 reachable)
- **Request correlation:** `X-Request-Id` middleware (accept inbound or generate); included in logs and error responses
- **Error response shape:** `{ "error": { "code": "...", "message": "...", "fields": {...} } }`, applied via custom DRF exception handler

### 5.6 Common conventions

- `BaseModel`: abstract Django model providing UUID primary key, `created_at`, `updated_at`. Every concrete model inherits.
- Money as `Decimal(12, 2)` — never float
- All datetimes UTC in DB; serialized as ISO-8601 with `Z`
- Pagination: `?page=&page_size=` (default 25, max 100); cursor pagination reserved for high-volume modules later
- Filtering via `django-filter`; ordering via `?ordering=`
- All write endpoints return the full mutated object

---

## 6. Repo layout

```
fenabackend/
├── pyproject.toml                # uv; ruff + mypy config
├── Dockerfile                    # multi-stage; same image runs web/worker/beat via CMD
├── docker-compose.yml            # local: postgres, redis, mailhog, minio
├── fly.toml
├── .env.example
├── manage.py
├── config/
│   ├── settings/{base,local,staging,production}.py
│   ├── urls.py
│   ├── celery.py
│   ├── asgi.py
│   └── wsgi.py
├── apps/
│   ├── common/                   # base models, mixins, pagination, error shape
│   ├── accounts/                 # User, role, 2FA, invites, sessions, SecurityEvent emitters
│   ├── customers/                # Customer, Contact, Activity
│   ├── audit/                    # SecurityEvent, history wiring helpers, audit admin view
│   ├── documents/                # Document, R2 upload/download, access registry
│   └── notifications/            # email templates, NotificationLog, Postmark webhook
│   # later slices add: contracts, projects, time, tickets, invoicing, expenses, reporting
└── tests/                        # mirrors apps/ tree + cross-cutting suites
```

## 7. Module-boundary rules

- An app may import from `common` and `accounts` freely
- Otherwise apps talk through `services.py` facades — no reaching into another app's models from views/serializers
- Cross-app foreign keys are fine in models; cross-app model imports in views/serializers are not
- Each app owns: `models.py`, `serializers.py`, `views.py`, `urls.py`, `services.py`, `tasks.py`, `admin.py`, `tests/`
- The `tests/` top-level holds cross-cutting suites: `test_customer_isolation.py`, `test_audit_log_coverage.py`

## 8. Testing

- `pytest` + `pytest-django` + `factory_boy`
- Per app: `tests/test_models.py`, `tests/test_api.py`, `tests/test_services.py`
- Coverage gate starts at 70%, ratchet upward
- CI: ruff + mypy + pytest

## 9. Seed data

`python manage.py seed_demo` creates:
- 1 admin, 2 consultants
- 5 Swedish-named customers, 2–3 contacts each, one with portal access
- ~12 months of Activity entries
- 3–5 sample documents

Designed so later-slice specs (projects, time, tickets, invoicing) can be demonstrated against realistic data the moment they land.

## 10. What this slice does NOT include

Contracts, projects, tasks, time tracking, ticketing, invoicing, expenses, reporting, dashboards. Each gets its own spec → plan → implementation cycle, building on the foundation defined here.

## 11. Open items to revisit when later slices land

- **Invoicing slice:** invoice numbering (Bokföringslagen — sequential, no gaps), credit notes, OCR reference / Bankgiro on PDF, SIE-4 export, late-payment interest, reverse VAT for EU B2B
- **Time slice:** live timer vs manual entries; lock policy after invoicing; rate resolution order (entry > project > user)
- **Tickets slice:** email-to-ticket pipeline; SLA tiers per contract type
- **Reporting slice:** CSV/Excel export; pre-computed vs on-demand
- **Portal frontend:** whether to build, framework, hosted on which subdomain
