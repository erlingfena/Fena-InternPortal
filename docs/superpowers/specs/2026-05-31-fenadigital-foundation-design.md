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
| Backend stack | Django 5 + DRF + PostgreSQL 16 + Celery + Redis 7 + Python 3.12 | |
| Frontend stack | **Vite + React 18 + TypeScript + Tailwind v3 + shadcn/ui** | Single React app, role-based routing; replaces Django admin |
| Backend hosting | Managed PaaS in EU — default **Fly.io Frankfurt** | Render Frankfurt as one-line swap |
| Frontend hosting | **Cloudflare Pages** (EU) | Free, global CDN, GitHub-deploy |
| Object storage | **Cloudflare R2** (S3-compatible, EU) | django-storages; B2 as alternative |
| Email | **Postmark EU** | via django-anymail; SES as alternative |
| API style | REST (DRF) | OpenAPI 3 schema via drf-spectacular → typed TS client |
| Design system | **shadcn/ui** (everywhere we build UI) | Tailwind v3, Radix primitives, lucide-react icons |
| Auth | Session cookies (HttpOnly, Secure, SameSite=Lax) | Shared parent domain so frontend and API exchange cookies |
| 2FA | Required for admin, optional for consultant, off for customer | TOTP via django-two-factor-auth |
| Customer onboarding | Invite-only (staff invites a Contact) | No public signup |
| Language | Swedish + English in v1 | Django i18n on backend; react-i18next on frontend; per-user and per-customer preference |
| GDPR ↔ Bokföringslagen | Invoices snapshot billing data and are retained 7y; other PII anonymizable | `anonymized_at` on Customer/Contact |
| Audit log | Hybrid: `django-simple-history` per model + `SecurityEvent` action log | |

---

## 2. High-level architecture

```
                ┌──────────────────────────────────────────┐
                │  React SPA (Vite + shadcn/ui)            │
                │  app.fenadigital.com                     │
                │  Role-based routing:                     │
                │    /staff/*    (admin + consultant)      │
                │    /portal/*   (customer)                │
                └──────────────┬───────────────────────────┘
                               │ cookies on .fenadigital.com
                               │ HTTPS, typed openapi-fetch client
                               ▼
   ┌──────────────────────────────────────────┐
   │  Django + DRF API (Gunicorn)             │
   │  api.fenadigital.com                     │
   │  Apps: common, accounts, customers,      │
   │        audit, documents, notifications   │
   │  (drf-spectacular emits OpenAPI 3 schema)│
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

   React SPA hosted on Cloudflare Pages (EU). Django runs on Fly.io
   Frankfurt. Both under .fenadigital.com so session cookies are
   shared without CORS/preflight pain.
```

### Processes

**Backend (single container image on Fly.io, different `CMD` per process)**
- `web` — Gunicorn serving Django/DRF (API only; Django admin disabled at URL level)
- `worker` — Celery worker (one queue in v1: `default`; `high`/`low` reserved)
- `beat` — Celery beat scheduler
- Release command on every deploy: `python manage.py migrate --noinput && python manage.py spectacular --file schema.yml`

**Frontend (Cloudflare Pages)**
- Built from `web/` on every push to main; preview deploys per PR
- Static assets served from Cloudflare's EU edge
- No SSR; pure SPA

### Environments

- **local** — Docker Compose: postgres, redis, mailhog, minio (S3 emulator). Django runs on `:8000`; Vite dev server on `:5173` with proxy `/api → http://localhost:8000`. Same origin in dev, no CORS.
- **staging** — separate Fly app for API + Cloudflare Pages preview branch for frontend, seeded data
- **production** — Fly app for API + Cloudflare Pages main branch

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
├── language: 'sv' | 'en'   # UI + outgoing email language for this user; default 'en' for staff, 'sv' for customer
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

1. Staff opens a Contact in the staff UI → toggles "portal access" → assigns role=customer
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
├── preferred_language: 'sv'|'en' # default 'sv'; used for invoice PDFs and customer-facing emails when no per-contact override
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

Both feed a single read-only audit view in the staff UI (joined by target).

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

### 5.7 Internationalization (sv / en)

Django i18n is enabled in v1. Two languages are supported: Swedish (`sv`) and English (`en`).

**Settings**

```python
USE_I18N = True
LANGUAGE_CODE = "en"                       # fallback when no preference resolved
LANGUAGES = [("sv", "Svenska"), ("en", "English")]
LOCALE_PATHS = [BASE_DIR / "locale"]       # one shared message catalog
MIDDLEWARE = [..., "django.middleware.locale.LocaleMiddleware", ...]
```

**Language resolution order** (per request, evaluated top-down, first match wins):

1. Explicit `?lang=sv|en` query param (for one-off overrides; not persisted)
2. Authenticated `request.user.language`
3. `Accept-Language` request header
4. `LANGUAGE_CODE` fallback (`en`)

**For background tasks (Celery — no request context)**: the caller passes the language explicitly. The `notify(user, template, context)` helper resolves to `user.language` automatically. Customer-facing renders (invoice PDFs, ticket notifications) resolve to `customer.preferred_language` unless overridden.

**Translation workflow**

- All user-facing strings in Python wrapped in `gettext` / `gettext_lazy`: `from django.utils.translation import gettext_lazy as _`
- All template strings use `{% load i18n %}` + `{% trans %}` / `{% blocktrans %}`
- One catalog per language at `locale/<sv|en>/LC_MESSAGES/django.po`
- `python manage.py makemessages -l sv -l en` to extract; `compilemessages` runs on container build
- **CI gate:** `makemessages --check` fails the build if any string is missing a translation (prevents accidental English-only deploys)

**Email templates**

Email subjects + bodies live as Django templates and use `{% trans %}`. One template per channel; translations come from the .po files. Rendered HTML+text is then sent via Postmark as raw content (we do not use Postmark's hosted templates — keeping templates in the repo lets us version, test, and translate them in one place).

**Invoice PDFs (referenced here so the invoicing slice inherits the convention)**

WeasyPrint renders a Django template; locale is activated via `with translation.override(language):` around the render call. Currency formatting uses `babel` to produce Swedish-locale-formatted numbers (`1 234,56 kr`) when language is `sv`, and `1,234.56 SEK` when `en`.

**What is NOT translated**

- Django admin is disabled in this app (the React UI replaces it), so it does not need translation work
- The React staff UI is translated alongside the portal — same i18n catalogs, same languages
- Database-stored content (customer notes, ticket bodies, etc.) is stored as authored; no on-the-fly translation
- Log messages and Sentry events stay in English (for operator readability)

**Testing**

- `tests/test_i18n.py`: renders every email template in both `sv` and `en`, asserts no untranslated strings (`xgettext` leaves a marker), asserts critical fields (greeting, CTA, footer) differ between languages
- Customer-facing API endpoints have one test per language confirming response messages localize correctly

---

## 6. Frontend (React + shadcn/ui)

The React SPA replaces Django admin as the staff UI and serves as the customer portal. One application, role-based routing.

### 6.1 Stack

| Concern | Choice |
|---|---|
| Build tool | Vite 5 |
| Language | TypeScript (strict mode) |
| UI framework | React 18 |
| Component library | shadcn/ui (copied into `web/src/components/ui/`) |
| Primitives | Radix UI (under shadcn) |
| Styling | Tailwind CSS v3 |
| Icons | lucide-react |
| Routing | React Router v6 (data routers) |
| Server state | TanStack Query v5 |
| Forms | React Hook Form + Zod resolvers |
| Client state | React Context; escalate to Zustand only if it's needed |
| HTTP client | openapi-fetch (typed against the OpenAPI schema) |
| Tables | TanStack Table v8 |
| Charts (future dashboards) | Recharts (via shadcn's chart wrappers) |
| i18n | react-i18next + i18next-http-backend |
| Testing | Vitest + React Testing Library; Playwright for E2E |
| Linting | ESLint (typescript-eslint) + Prettier |
| Package manager | pnpm |

### 6.2 Typed API contract

This is how we get "shared types" without a TS backend.

1. Backend: `drf-spectacular` introspects DRF viewsets/serializers and emits `schema.yml` (OpenAPI 3.0). Generated on every backend container build and committed to `web/src/api/schema.yml` for the frontend.
2. Frontend: `openapi-typescript` consumes `schema.yml` and emits `web/src/api/types.ts` (every endpoint, request body, response body fully typed).
3. Frontend: `openapi-fetch` is a tiny (~5kb) client that uses those types: `const { data, error } = await api.GET("/api/customers/{id}/", { params: { path: { id } } })`. The path string is autocompleted; the response is fully typed.
4. CI gate: regenerate the schema, diff against committed copy, fail the build if drifted. Forces backend authors to refresh the frontend's view of the API in the same PR.

### 6.3 Routing & role guards

```
/login                           public
/invite/accept                   public (token-bearing)
/password-reset, /password-reset/confirm    public

/                                redirect by role: staff → /staff, customer → /portal

/staff/*                         requires role in {admin, consultant}
  /staff/customers
  /staff/customers/:id
  /staff/audit
  /staff/documents
  /staff/users          (admin only)
  /staff/settings       (admin only)

/portal/*                        requires role = customer
  /portal/                       (overview of their Customer)
  /portal/contacts
  /portal/activity
```

- **Single React app**: one bundle, one deploy. Routes are split with `React.lazy` so customers don't download staff code (and vice versa). The role guard is a `<RoleRoute roles={["admin","consultant"]}>` wrapper used in route definitions; the API is the ultimate authority — guard exists only for UX.
- **Bookmarkable URLs** everywhere; no modal-as-route anti-patterns.

### 6.4 Auth integration

- Backend sets a session cookie with `Domain=.fenadigital.com`, `Secure`, `HttpOnly`, `SameSite=Lax`
- Frontend bootstrap: `GET /api/me/` on load → if 401, redirect to `/login`
- Login flow: `POST /api/auth/login/` (with CSRF token) → if 2FA required, transition to 2FA screen → on success, refetch `/api/me/`
- All mutations include the CSRF token via an Axios-style interceptor on openapi-fetch
- Logout: `POST /api/auth/logout/` → clear TanStack Query cache → redirect to `/login`

### 6.5 i18n on the client

- `react-i18next` with two namespaces: `common` (shared) and `<route>` (per page)
- Catalogs at `web/src/locales/<sv|en>/<namespace>.json`
- Language resolution: `user.language` (from `/api/me/`) is the source of truth; user can change it in profile, which `PATCH /api/me/` and re-mounts the i18n provider
- Server-rendered content (DRF error messages, email bodies) is already localized by the backend per §5.7; the frontend just displays what the server returned
- CI gate: missing keys in either language fail the build (i18next-parser + check script)

### 6.6 Styling, theming, accessibility

- Tailwind config: extends shadcn's default tokens. Brand color tokens live in `web/src/styles/tokens.css` (CSS variables, light + dark). One place to change colors.
- Dark mode supported via `class` strategy; user preference stored in localStorage + `User.theme_preference` (jsonb on `User.notification_preferences` is fine; or add a separate `User.theme` field — defer the decision)
- Every shadcn component used as-shipped initially; deviations land in `web/src/components/ui/` with a comment explaining the reason
- Accessibility: shadcn/Radix primitives are accessible by default. Lint rule (`eslint-plugin-jsx-a11y`) on; CI gate.

### 6.7 Forms

- React Hook Form for state management
- Zod schemas for validation. Where backend has serializer validation, the frontend Zod schema mirrors it; mismatches caught when API returns a 400 with field-level errors and frontend shows them inline.
- Long-form: shadcn `<Form>` + `<FormField>` wrappers (these are RHF integrations shadcn ships)
- All forms have an "unsaved changes" warning on navigation (custom hook in `web/src/lib/forms/`)

### 6.8 Testing

- **Unit/component tests:** Vitest + React Testing Library. Co-located: `Component.tsx` next to `Component.test.tsx`.
- **MSW (Mock Service Worker)** for mocking the API in tests; mocks are typed using the same OpenAPI types so they can't drift.
- **E2E:** Playwright; one suite per critical flow (login + 2FA, invite accept, create customer, anonymize customer). Runs against staging on a CI cron and pre-deploy.
- Coverage gate starts at 70%, ratchet upward.

### 6.9 Deploy

- Cloudflare Pages connected to GitHub repo. Build command: `pnpm install --frozen-lockfile && pnpm build` in `web/`.
- Preview deploy per PR; production deploy on push to `main`.
- Environment variable in Pages: `VITE_API_URL=https://api.fenadigital.com`
- `_redirects` file ensures SPA routing (`/* /index.html 200`)

---

## 7. Repo layout

Single git repo, two top-level directories: `backend/` (Django) and `web/` (React). CI builds them independently and deploys to different targets (Fly.io / Cloudflare Pages).

```
fenabackend/
├── backend/
│   ├── pyproject.toml            # uv; ruff + mypy config
│   ├── Dockerfile                # multi-stage; same image runs web/worker/beat via CMD
│   ├── docker-compose.yml        # local: postgres, redis, mailhog, minio
│   ├── fly.toml
│   ├── .env.example
│   ├── manage.py
│   ├── locale/                   # gettext catalogs
│   │   ├── sv/LC_MESSAGES/django.po
│   │   └── en/LC_MESSAGES/django.po
│   ├── config/
│   │   ├── settings/{base,local,staging,production}.py
│   │   ├── urls.py
│   │   ├── celery.py
│   │   ├── asgi.py
│   │   └── wsgi.py
│   ├── apps/
│   │   ├── common/               # base models, mixins, pagination, error shape
│   │   ├── accounts/             # User, role, 2FA, invites, sessions, SecurityEvent emitters
│   │   ├── customers/            # Customer, Contact, Activity
│   │   ├── audit/                # SecurityEvent, history wiring helpers
│   │   ├── documents/            # Document, R2 upload/download, access registry
│   │   └── notifications/        # email templates, NotificationLog, Postmark webhook
│   │   # later slices add: contracts, projects, time, tickets, invoicing, expenses, reporting
│   └── tests/                    # mirrors apps/ tree + cross-cutting suites
│
├── web/
│   ├── package.json              # pnpm
│   ├── tsconfig.json             # strict
│   ├── vite.config.ts            # proxies /api → http://localhost:8000 in dev
│   ├── tailwind.config.ts
│   ├── components.json           # shadcn config
│   ├── playwright.config.ts
│   ├── public/
│   ├── src/
│   │   ├── main.tsx              # bootstrap, providers
│   │   ├── App.tsx               # router root
│   │   ├── api/
│   │   │   ├── schema.yml        # generated from drf-spectacular
│   │   │   ├── types.ts          # generated from schema.yml
│   │   │   └── client.ts         # openapi-fetch client with CSRF interceptor
│   │   ├── routes/
│   │   │   ├── public/{login,invite-accept,password-reset}/
│   │   │   ├── staff/{customers,audit,documents,users,settings}/
│   │   │   └── portal/{overview,contacts,activity}/
│   │   ├── components/
│   │   │   ├── ui/               # shadcn primitives
│   │   │   └── app/              # FenaDigital-specific composites
│   │   ├── lib/
│   │   │   ├── auth/             # useMe, RoleRoute, CSRF
│   │   │   ├── forms/            # unsaved-changes hook, common resolvers
│   │   │   └── i18n/             # i18next setup
│   │   ├── styles/
│   │   │   ├── globals.css
│   │   │   └── tokens.css        # brand color variables
│   │   └── locales/
│   │       ├── sv/{common,...}.json
│   │       └── en/{common,...}.json
│   ├── tests/                    # e2e (Playwright); unit tests are co-located
│   └── _redirects                # SPA fallback for Cloudflare Pages
│
├── .github/workflows/            # CI: backend lint+test, frontend lint+test, schema-drift gate
└── docs/
    └── superpowers/specs/        # this design doc and future slice specs
```

## 8. Module-boundary rules

- An app may import from `common` and `accounts` freely
- Otherwise apps talk through `services.py` facades — no reaching into another app's models from views/serializers
- Cross-app foreign keys are fine in models; cross-app model imports in views/serializers are not
- Each app owns: `models.py`, `serializers.py`, `views.py`, `urls.py`, `services.py`, `tasks.py`, `tests/` (no `admin.py` — Django admin is disabled in this project)
- The `tests/` top-level holds cross-cutting suites: `test_customer_isolation.py`, `test_audit_log_coverage.py`

## 9. Testing

**Backend**
- `pytest` + `pytest-django` + `factory_boy`
- Per app: `tests/test_models.py`, `tests/test_api.py`, `tests/test_services.py`
- Coverage gate starts at 70%, ratchet upward
- CI: ruff + mypy + pytest + `manage.py makemessages --check` (fails if any user-facing string is missing from the catalog) + `manage.py spectacular --validate` (fails if OpenAPI schema is invalid)

**Frontend** (see §6.8 for full detail)
- Vitest + React Testing Library; MSW for API mocking against the generated OpenAPI types
- Playwright E2E against staging
- ESLint + Prettier + tsc --noEmit
- Coverage gate starts at 70%

**Cross-cutting CI gate**
- Schema-drift check: re-run `spectacular`, diff against `web/src/api/schema.yml`, fail if different. Forces a single PR to update both sides.

## 10. Seed data

`python manage.py seed_demo` creates:
- 1 admin, 2 consultants
- 5 Swedish-named customers, 2–3 contacts each, one with portal access; mix of `preferred_language` (3 × `sv`, 2 × `en`) so both i18n paths get exercised
- ~12 months of Activity entries
- 3–5 sample documents

Designed so later-slice specs (projects, time, tickets, invoicing) can be demonstrated against realistic data the moment they land.

## 11. What this slice does NOT include

Backend modules: contracts, projects, tasks, time tracking, ticketing, invoicing, expenses, reporting, dashboards. Each gets its own spec → plan → implementation cycle.

Frontend: only the staff and portal screens needed for the modules in this slice (auth flows, customer/contact CRUD, contact invite, activity timeline, audit log viewer, document upload/list, user/profile, theme). Module-specific screens (e.g., invoice editor, ticket inbox) are designed and built in their own slice alongside the backend module.

## 12. Open items to revisit when later slices land

- **Invoicing slice:** invoice numbering (Bokföringslagen — sequential, no gaps), credit notes, OCR reference / Bankgiro on PDF, SIE-4 export, late-payment interest, reverse VAT for EU B2B; invoice editor UI
- **Time slice:** live timer vs manual entries; lock policy after invoicing; rate resolution order (entry > project > user); timesheet UI
- **Tickets slice:** email-to-ticket pipeline; SLA tiers per contract type; ticket inbox UI
- **Reporting slice:** CSV/Excel export; pre-computed vs on-demand; dashboard layouts (shadcn charts)
- **Theming:** if/when FenaDigital brand guidelines land, swap `web/src/styles/tokens.css` accordingly
- **Mobile:** the React app is responsive but not a PWA; revisit if a native-feeling mobile experience becomes important
