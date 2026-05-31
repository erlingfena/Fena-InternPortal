# FenaDigital — Frontend Foundation Slice Design

**Date:** 2026-05-31
**Scope:** React + shadcn/ui SPA built on top of the backend foundation slice. Implements all UI for the entities and flows that backend foundation exposes: auth (login, 2FA, invite accept, password reset, email change), `/me/` and profile, customer & contact CRUD, contact invite, activity timeline, audit viewer, document upload/list. One application, role-based routing — replaces what would otherwise be Django admin for staff plus a customer portal as separate apps.
**Depends on:** `2026-05-31-fenadigital-backend-foundation-design.md` (the OpenAPI 3 schema this slice consumes is published by that slice).
**Out of scope (later slices, each with their own spec, alongside their backend module):** screens for contracts, projects, tasks, time tracking, ticketing, invoicing, expenses, reporting/dashboards.

---

## 1. Decisions locked

| Decision | Choice | Notes |
|---|---|---|
| Build tool | **Vite 5** | No SSR needed (auth-walled app); leaner than Next.js. |
| Language | **TypeScript** (strict mode) | |
| UI framework | **React 18** | |
| Design system | **shadcn/ui** (everywhere) | Components copied into `src/components/ui/`; we own them. |
| Primitives under shadcn | Radix UI | Accessible by default. |
| Styling | **Tailwind CSS v3** | v4 is too fresh; revisit for v2 of the app. |
| Icons | **lucide-react** | shadcn default. |
| Routing | **React Router v6** (data routers) | Mature, well-known. Bookmarkable URLs throughout. |
| Server state | **TanStack Query v5** | Caching, mutations, optimistic updates. |
| HTTP client | **openapi-fetch** | ~5kb, typed against backend's OpenAPI schema. |
| Forms | **React Hook Form + Zod** | Zod schemas mirror DRF serializer validation. |
| Client state | **React Context** (escalate to Zustand only if it bites) | Don't over-engineer for v1. |
| Tables | **TanStack Table v8** | What shadcn's table examples use. |
| Charts (later) | **Recharts** via shadcn's chart wrappers | |
| i18n | **react-i18next** + `i18next-http-backend` | Languages: sv, en. `user.language` is the source of truth. |
| Auth | Backend session cookies on `.fenadigital.com` | No JWT. Frontend just sends `credentials: "include"` and the CSRF token on mutations. |
| App count | **One React app**, role-based routing (`/staff/*`, `/portal/*`) | Single bundle, single deploy. `React.lazy` splits staff vs customer code. |
| Hosting | **Cloudflare Pages** (EU) | Free, global CDN, GitHub deploys, preview per PR. |
| Package manager | **pnpm** | Fast, strict, lockfile. |
| Linting / format | ESLint (typescript-eslint, jsx-a11y) + Prettier | |
| Unit / component tests | **Vitest + React Testing Library** | Co-located: `Component.test.tsx` next to `Component.tsx`. |
| API mocking in tests | **MSW** (Mock Service Worker) | Mocks typed against the same OpenAPI types — can't drift. |
| E2E | **Playwright** | Critical flows; runs against staging in CI cron and pre-deploy. |

---

## 2. Architecture (relative to backend)

```
   ┌──────────────────────────────────────────┐
   │  React SPA (Vite + shadcn/ui)            │
   │  app.fenadigital.com                     │
   │  Role-based routing:                     │
   │    /staff/*    (admin + consultant)      │
   │    /portal/*   (customer)                │
   │  Public routes:                          │
   │    /login, /invite/accept, /password-*   │
   └──────────────┬───────────────────────────┘
                  │ HTTPS
                  │ session cookie on .fenadigital.com
                  │ CSRF token on mutations
                  │ openapi-fetch (typed)
                  ▼
   ┌──────────────────────────────────────────┐
   │  Backend API (separate slice)            │
   │  api.fenadigital.com                     │
   │  Emits OpenAPI 3 schema we consume       │
   └──────────────────────────────────────────┘
```

Hosting:
- **Cloudflare Pages** in the EU. Build per PR (preview URL); production deploy on push to `main`.
- `_redirects` file ensures SPA fallback (`/* /index.html 200`).
- Single env var: `VITE_API_URL=https://api.fenadigital.com` (set per environment in Pages).
- No server-side rendering. Pure SPA.

Local dev:
- `pnpm dev` starts Vite on `:5173`.
- `vite.config.ts` proxies `/api → http://localhost:8000` so the browser sees same-origin requests. No CORS pain, cookies just work.

---

## 3. Typed API contract

This is how we get "shared types" between Python and TS without rewriting the backend.

1. **Backend publishes**: `drf-spectacular` introspects DRF viewsets/serializers and emits `backend/schema.yml` (OpenAPI 3.0). Committed to the backend repo per the backend foundation spec.
2. **Frontend pulls**: a script (`pnpm api:sync`) copies `../backend/schema.yml` into `web/src/api/schema.yml`, then runs `openapi-typescript schema.yml -o types.ts`. Output is also committed.
3. **Frontend uses**: `openapi-fetch` is a tiny typed client built from `types.ts`:
   ```ts
   const { data, error } = await api.GET("/api/customers/{id}/", {
     params: { path: { id: customerId } },
   });
   // data is fully typed: Customer | undefined
   // error is fully typed: { error: { code, message, fields? } } | undefined
   ```
   The path string is autocompleted. The request body, query params, and response body are all typed from the source schema.
4. **CI gate**: re-run `pnpm api:sync`, fail the build if `types.ts` differs from what's committed. A PR that consumes a new endpoint must include the regenerated types in the same commit.

This pattern gives us 90% of "TypeScript end-to-end" with 10% of the cost.

---

## 4. Routing & role guards

```
/login                                public
/invite/accept                        public (token-bearing)
/password-reset                       public
/password-reset/confirm               public
/email/confirm                        public (token-bearing)

/                                     redirect by role:
                                          admin|consultant → /staff
                                          customer         → /portal

/staff/*                              requires role in {admin, consultant}
  /staff/                             dashboard (placeholder in this slice)
  /staff/customers                    list + search
  /staff/customers/new                create (admin only)
  /staff/customers/:id                detail (tabs: overview, contacts, activity, documents)
  /staff/customers/:id/edit
  /staff/customers/:id/contacts/new
  /staff/customers/:id/contacts/:cid/edit
  /staff/audit                        SecurityEvent + history viewer
  /staff/users                        list (admin only)
  /staff/users/:id                    edit role, deactivate, reset 2FA (admin only)
  /staff/settings                     (admin only — placeholder in this slice)
  /staff/profile                      own user profile, language, theme, 2FA enrol/disable

/portal/*                             requires role = customer
  /portal/                            their Customer overview
  /portal/contacts                    their Customer's contacts (read-only)
  /portal/activity                    their Customer's activity (customer-visible items only)
  /portal/documents                   their Customer's documents (filtered to customer-visible)
  /portal/profile                     own profile, language, theme
```

**Role guard**: `<RoleRoute roles={["admin","consultant"]}>` wraps protected routes. The API is the ultimate authority — guard exists only for UX (fast redirect instead of waiting for a 403).

**Code splitting**: `React.lazy` splits the `/staff/*` and `/portal/*` trees so customers don't download staff code and vice versa.

**Bookmarkable URLs** everywhere; no modal-as-route anti-patterns.

---

## 5. Auth integration

### Bootstrap

On app load, `<App>` renders a `<MeGate>` that calls `GET /api/me/` once via TanStack Query.
- 200 → store user in context, render the router. Initial redirect resolves by role.
- 401 → render the public routes only; redirect any protected nav to `/login`.

### Login flow

```
POST /api/auth/csrf/                  → fetch CSRF token (set cookie)
POST /api/auth/login/  body: email, password, csrf
  ├── 200 + 2fa_required=false       → invalidate /api/me/ → redirect by role
  ├── 200 + 2fa_required=true        → push /login/2fa, expect TOTP
  ├── 400 (invalid creds)            → inline error
  └── 429 (rate limit)               → show "too many attempts" message
POST /api/auth/2fa/verify/            (if challenged)
```

### Mutations

`openapi-fetch` has a single request middleware: read the CSRF token from cookie, attach `X-CSRFToken` header. Applied to all non-safe methods.

### Logout

`POST /api/auth/logout/` → `queryClient.clear()` → router push `/login`.

### Other flows

`/invite/accept`, `/password-reset`, `/password-reset/confirm`, `/email/confirm` — each is a single-screen form posting to its backend endpoint, then redirecting to `/login` (or the app shell if the action established a session).

### 2FA enrolment (in profile)

Enrol → POST returns `{ secret, otpauth_url, backup_codes }`. UI shows QR (via `qrcode.react`) + backup codes (printable). User enters TOTP to confirm. Disable requires password + TOTP.

---

## 6. i18n on the client

- `react-i18next` with two namespace groups:
  - `common` — shared phrases (labels, buttons, validation, errors)
  - `<route-area>` — e.g. `staff.customers`, `portal.activity`, `auth.login`
- Catalogs at `web/src/locales/<sv|en>/<namespace>.json`
- **Language resolution**: `user.language` from `/api/me/` is the source of truth. On change in profile: `PATCH /api/me/`, then `i18n.changeLanguage()`, then refetch queries that depend on language.
- Public routes (no user yet): use `navigator.language` (falling back to `en`); after login, switch to user's preference.
- Server-rendered content (DRF error messages, email bodies) is already localized by the backend; the frontend just displays what the server returned.
- **CI gate**: `i18next-parser` extracts keys; a check script fails the build if either language is missing a key the other has, or if any key referenced in code is missing entirely.

---

## 7. Styling, theming, accessibility

- Tailwind config extends shadcn's default tokens.
- Brand color tokens live in `web/src/styles/tokens.css` as CSS variables (light + dark themes). One place to change colors when brand guidelines land.
- Dark mode via Tailwind's `class` strategy; user toggle persisted to `localStorage` and to the backend on `User.notification_preferences.theme` (jsonb — no schema change needed).
- Every shadcn component used as-shipped initially. Any deviation lands in `web/src/components/ui/` with a one-line comment explaining why.
- **Accessibility**:
  - shadcn/Radix primitives are accessible by default
  - `eslint-plugin-jsx-a11y` on; CI gate
  - All forms support keyboard navigation; focus rings preserved
  - Color contrast: tokens chosen against WCAG AA

---

## 8. Forms & data fetching

### Forms

- **React Hook Form** for state management
- **Zod** for schemas. Where the backend has serializer validation, the Zod schema mirrors it. Mismatches caught when the API returns a 400 with field-level errors — frontend maps them onto RHF field errors and shows them inline.
- Use shadcn's `<Form>` + `<FormField>` (RHF integrations shadcn ships)
- All forms have an **unsaved changes** guard on navigation (custom hook in `web/src/lib/forms/`)

### Data fetching

- TanStack Query keys are tuples derived from the OpenAPI path: `["customers", { params }]`, `["customers", id]`, etc. A `queryKeys` helper file enforces consistency.
- Mutations invalidate by prefix: editing a customer invalidates `["customers"]` (list) and `["customers", id]` (detail).
- Optimistic updates only where the operation is safely reversible (e.g., toggle is_primary on a contact). Avoid for create/destroy.
- Errors from the typed client carry the backend's structured shape `{ error: { code, message, fields? } }`. A small `<ErrorBoundary>` + `useErrorToast()` hook covers the common cases.

---

## 9. Pages built in this slice

The frontend foundation slice ships exactly the pages needed to drive the backend foundation. Module-specific pages (invoices, time sheets, tickets, etc.) ship alongside their respective backend slices.

**Public**
- `/login` (+ `/login/2fa`)
- `/invite/accept`
- `/password-reset`, `/password-reset/confirm`
- `/email/confirm`

**Staff**
- `/staff/` — landing/dashboard placeholder (real dashboard arrives with the reporting slice)
- `/staff/customers` — list + Postgres full-text search + filters by status
- `/staff/customers/new` (admin only)
- `/staff/customers/:id` — tabbed: Overview, Contacts, Activity, Documents
- `/staff/customers/:id/edit`
- Contact create/edit dialogs
- Contact "send invite" button → calls invite endpoint
- `/staff/customers/:id/anonymize` confirm dialog
- `/staff/audit` — table of `SecurityEvent` + filterable per-model history view
- `/staff/users` (admin only) — table; per-row: edit role, deactivate, reset 2FA
- `/staff/profile` — language, theme, password change, email change, 2FA enrol/disable, backup codes
- `/staff/settings` — placeholder

**Portal (customer)**
- `/portal/` — their Customer overview
- `/portal/contacts` — read-only
- `/portal/activity` — only `kind != note` or items explicitly customer-visible
- `/portal/documents` — only documents authorized for the customer
- `/portal/profile` — language, theme, password change, email change

---

## 10. Repo layout

```
web/
├── package.json                  # pnpm
├── pnpm-lock.yaml
├── tsconfig.json                 # strict
├── vite.config.ts                # /api proxy → http://localhost:8000 in dev
├── tailwind.config.ts
├── postcss.config.cjs
├── components.json               # shadcn config
├── playwright.config.ts
├── eslint.config.js              # typescript-eslint + jsx-a11y
├── .prettierrc
├── index.html
├── public/                       # static assets, favicons
├── _redirects                    # Cloudflare Pages SPA fallback
├── src/
│   ├── main.tsx                  # bootstrap; Query/i18n/Router/Theme providers
│   ├── App.tsx                   # router root + <MeGate>
│   ├── api/
│   │   ├── schema.yml            # synced from ../backend/schema.yml
│   │   ├── types.ts              # generated from schema.yml; committed
│   │   ├── client.ts             # openapi-fetch + CSRF interceptor
│   │   └── keys.ts               # TanStack Query key helpers
│   ├── routes/
│   │   ├── public/
│   │   │   ├── login/
│   │   │   ├── invite-accept/
│   │   │   ├── password-reset/
│   │   │   └── email-confirm/
│   │   ├── staff/
│   │   │   ├── _layout.tsx       # sidebar, top bar, role guard
│   │   │   ├── customers/
│   │   │   ├── audit/
│   │   │   ├── users/
│   │   │   ├── profile/
│   │   │   └── settings/
│   │   └── portal/
│   │       ├── _layout.tsx
│   │       ├── overview/
│   │       ├── contacts/
│   │       ├── activity/
│   │       ├── documents/
│   │       └── profile/
│   ├── components/
│   │   ├── ui/                   # shadcn primitives (we own these)
│   │   └── app/                  # FenaDigital-specific composites
│   ├── lib/
│   │   ├── auth/                 # useMe, RoleRoute, csrf, login flow
│   │   ├── forms/                # unsaved-changes hook, common resolvers
│   │   ├── i18n/                 # i18next setup + language hook
│   │   ├── theme/                # dark mode toggle, token CSS
│   │   └── utils/
│   ├── styles/
│   │   ├── globals.css
│   │   └── tokens.css            # brand colors (CSS variables)
│   └── locales/
│       ├── sv/
│       │   ├── common.json
│       │   └── ...one per route-area...
│       └── en/
│           ├── common.json
│           └── ...
└── tests/
    └── e2e/                      # Playwright; unit tests are co-located in src/
```

---

## 11. Module-boundary rules (front-end version)

- **`api/`** is the only thing that imports `openapi-fetch` or talks HTTP. Routes and components never call `fetch` directly.
- **`lib/`** holds cross-cutting helpers (auth, forms, i18n, theme). May be imported anywhere.
- **`components/ui/`** holds shadcn primitives. Don't add app-specific logic here.
- **`components/app/`** holds FenaDigital-specific composites. May import from `ui/` and `lib/`.
- **`routes/<area>/`** owns its own components, hooks, and forms. May import from `components/`, `lib/`, `api/`. **No cross-route imports** — if two routes share a component, move it to `components/app/`.
- Locales mirror the route-area structure so translators can scope work.

---

## 12. Testing

**Unit / component**: Vitest + React Testing Library. Co-located: `Component.test.tsx` next to `Component.tsx`.

**API mocks**: MSW handlers, typed against the same OpenAPI types as the runtime client. Mocks can't drift from the contract.

**E2E**: Playwright. One scenario per critical flow:
- Login + 2FA enrol + login again with TOTP
- Invite accept → set password → land in portal
- Password reset request + confirm
- Create customer → add contact → send invite (email goes to MailHog in staging)
- Anonymize customer → verify it's redacted in API responses
- Document upload (pre-signed URL → register → download)
- Language switch (sv ↔ en) → verify a sample of strings

Playwright runs:
- Against staging on a CI cron (catch drift)
- Pre-deploy against a freshly-built preview URL

**CI gate**: `tsc --noEmit` + ESLint + Vitest + Playwright (cached browsers) + i18n key check + schema sync check.

**Coverage gate**: start at 70%, ratchet upward.

---

## 13. Deploy

- Cloudflare Pages connected to the GitHub repo, watching the `web/` directory.
- Build command: `pnpm install --frozen-lockfile && pnpm build`
- Output directory: `dist`
- Per environment:
  - **production** — branch `main`, env `VITE_API_URL=https://api.fenadigital.com`, custom domain `app.fenadigital.com`
  - **staging** — branch `staging`, env `VITE_API_URL=https://staging-api.fenadigital.com`, custom domain `staging.app.fenadigital.com` (or Pages-provided preview URL)
  - **preview** — every PR, env points at backend staging
- `_redirects` file: `/*    /index.html   200`

---

## 14. What this slice does NOT include

- Pages for any business module not in the backend foundation slice (contracts, projects, time, tickets, invoicing, expenses, dashboards). These ship with their respective backend slices.
- A native mobile app or PWA.
- Internationalization beyond sv/en.
- A design tokens system beyond what shadcn ships + a single brand-color CSS variable file.

---

## 15. Open items to revisit when later slices land

- **Dashboards / reporting slice**: shadcn chart wrappers + Recharts; CSV/Excel export buttons
- **Invoicing slice**: invoice editor UI (heavy form), PDF preview, payment status views
- **Time slice**: timesheet UI (does a live timer feel right?); approval queue
- **Tickets slice**: ticket inbox UI, internal-vs-customer reply distinction, attachment handling
- **Brand**: swap `tokens.css` when FenaDigital brand guidelines land
- **Mobile**: the app is responsive but not a PWA; revisit if a native-feeling mobile experience matters
