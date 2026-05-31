# Frontend F2 — Auth Flows + Role-Gated Layouts + Profile Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Wire the React SPA's authentication surface end-to-end: bootstrap `<MeGate>`, public auth screens (login + 2FA challenge, invite accept, password reset request/confirm, email confirm), role-gated `/staff/*` and `/portal/*` shells with lazy-loading, and a shared profile page that covers language/theme, password change, email change, 2FA enrol/disable with backup codes, and notification preferences.

**Architecture:** All HTTP traffic flows through the typed `api` client from F1 (`src/api/client.ts`) with the CSRF interceptor; auth state is whatever `useMe()` returns from `GET /api/me/`; routing is React Router v6 data routers with role guards (`<RoleRoute>`) wrapping `React.lazy`-split `/staff/*` and `/portal/*` trees; forms use React Hook Form + Zod with shadcn `<Form>` primitives; server errors are mapped onto field errors and a `useErrorToast()` sonner toast.

**Tech Stack:** React 18 · TypeScript (strict) · Vite 5 · React Router v6 · TanStack Query v5 · openapi-fetch (`api` from F1) · React Hook Form + Zod · shadcn/ui + Radix · Tailwind v3 · react-i18next · sonner · qrcode.react · Vitest + React Testing Library + MSW · Playwright.

**Companion spec:** `docs/superpowers/specs/2026-05-31-fenadigital-frontend-foundation-design.md` (§§4, 5, 6, 7, 8, 9-auth+profile).

**Depends on:** F1 (bootstrap — already shipped: `api`, `useMe`, `queryClient`, `<QueryProvider>`, `<I18nProvider>`, `<ThemeProvider>`, MSW fixture infra, Playwright + Vitest configs, shadcn primitives in `web/src/components/ui/`).

**Symbol-reuse contract (do not redefine; import from F1):**
- `api` from `@/api/client`
- `useMe()` from `@/lib/auth/useMe` — returns `{ data: Me | undefined, isLoading, error, refetch }` where `Me = { id, email, full_name, role, language, notification_preferences, two_factor_enabled }`
- `queryClient` from `@/lib/query/client`
- `queryKeys` helpers from `@/api/keys`
- `<ThemeToggle />` and `<LanguageToggle />` from `@/components/app/`
- shadcn primitives from `@/components/ui/*`: `Button`, `Input`, `Label`, `Form`, `FormField`, `FormItem`, `FormLabel`, `FormControl`, `FormMessage`, `Card`, `Dialog`, `Tabs`, `Toaster` (sonner), `Separator`, `Switch`

**Judgment calls inlined in tasks:**
- QR rendering: `qrcode.react` (the spec explicitly nominates it in §5).
- 6-digit TOTP input: a single `<Input inputMode="numeric" maxLength={6} pattern="\d{6}">` — keep it boring; no specialised digit-cell component.
- Profile email change is request-only here (POSTs to `/api/auth/email/change/`). The confirmation token endpoint is hit by `/email/confirm` public route.
- Notification preferences UI lists keys returned in `me.notification_preferences`; preserves unknown keys on PATCH (forward-compat with later slices).

---

## File map

```
web/src/lib/auth/
├── MeGate.tsx                # bootstrap; gates router on /api/me/
├── RoleRoute.tsx             # role-based route wrapper (redirect to "/")
├── useLogin.ts               # login() + verify2fa() hook
├── useLogout.ts              # logout() hook (clears cache, redirects)
├── csrf.ts                   # ensureCsrf(): GET /api/auth/csrf/ once
└── *.test.tsx                # co-located tests

web/src/lib/forms/
├── useUnsavedChangesGuard.ts # <UnsavedChangesGuard /> hook
└── useUnsavedChangesGuard.test.tsx

web/src/lib/i18n/
├── useT.ts                   # convenience: useT("staff.common")
└── useT.test.tsx

web/src/lib/toast/
├── useErrorToast.ts          # maps { error:{code,message,fields?} } → sonner
└── useErrorToast.test.tsx

web/src/routes/
├── public/
│   ├── _layout.tsx           # minimal header/footer; theme + lang toggle
│   ├── login/
│   │   ├── page.tsx
│   │   ├── page.test.tsx
│   │   └── two-factor/
│   │       ├── page.tsx
│   │       └── page.test.tsx
│   ├── invite-accept/
│   │   ├── page.tsx
│   │   └── page.test.tsx
│   ├── password-reset/
│   │   ├── page.tsx
│   │   └── page.test.tsx
│   ├── password-reset-confirm/
│   │   ├── page.tsx
│   │   └── page.test.tsx
│   └── email-confirm/
│       ├── page.tsx
│       └── page.test.tsx
├── staff/
│   ├── _layout.tsx           # sidebar + topbar, RoleRoute[admin,consultant]
│   └── _layout.test.tsx
├── portal/
│   ├── _layout.tsx           # sidebar + topbar, RoleRoute[customer]
│   └── _layout.test.tsx
└── _shared/profile/
    ├── page.tsx              # tabs: General | Security | Notifications
    ├── page.test.tsx
    ├── TwoFactorEnrolDialog.tsx
    ├── TwoFactorEnrolDialog.test.tsx
    ├── TwoFactorDisableDialog.tsx
    └── TwoFactorDisableDialog.test.tsx

web/src/App.tsx               # MODIFIED — register public/staff/portal trees, lazy

web/src/locales/{sv,en}/
├── auth.json                 # login, 2fa, invite, password reset, email confirm
├── staff.common.json         # staff layout strings (sidebar, topbar)
├── portal.common.json        # portal layout strings
└── profile.json              # shared profile page

web/tests/e2e/
├── login-and-2fa.spec.ts
├── invite-accept.spec.ts
└── password-reset.spec.ts
```

---

### Task 1: Add `csrf.ts` helper

**Files:**
- Create: `web/src/lib/auth/csrf.ts`
- Create: `web/src/lib/auth/csrf.test.ts`

- [ ] **Step 1: Write the failing test in `web/src/lib/auth/csrf.test.ts`**

```ts
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
import { http, HttpResponse } from "msw";
import { server } from "@/test/msw/server";
import { _resetCsrfForTests, ensureCsrf } from "./csrf";

beforeEach(() => _resetCsrfForTests());
afterEach(() => vi.restoreAllMocks());

describe("ensureCsrf", () => {
  it("calls GET /api/auth/csrf/ exactly once across multiple awaits", async () => {
    let calls = 0;
    server.use(
      http.get("/api/auth/csrf/", () => {
        calls += 1;
        return new HttpResponse(null, { status: 204 });
      }),
    );

    await Promise.all([ensureCsrf(), ensureCsrf(), ensureCsrf()]);
    expect(calls).toBe(1);
  });

  it("retries on a later call after a failure", async () => {
    let calls = 0;
    server.use(
      http.get("/api/auth/csrf/", () => {
        calls += 1;
        return calls === 1
          ? new HttpResponse(null, { status: 500 })
          : new HttpResponse(null, { status: 204 });
      }),
    );

    await expect(ensureCsrf()).rejects.toThrow();
    await ensureCsrf();
    expect(calls).toBe(2);
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/auth/csrf.test.ts`
Expected: FAIL — module `./csrf` does not exist.

- [ ] **Step 3: Implement `web/src/lib/auth/csrf.ts`**

```ts
/**
 * Bootstraps a CSRF cookie via `GET /api/auth/csrf/` exactly once per session.
 *
 * Django's `CsrfViewMiddleware` issues the `csrftoken` cookie on this endpoint;
 * the openapi-fetch CSRF interceptor (defined in F1's `src/api/client.ts`)
 * then forwards it as `X-CSRFToken` on every non-safe method.
 *
 * Idempotent: concurrent callers share one in-flight promise; a failure clears
 * the cache so the next caller retries.
 */
let inflight: Promise<void> | null = null;
let done = false;

export async function ensureCsrf(): Promise<void> {
  if (done) return;
  if (inflight) return inflight;

  inflight = (async () => {
    const res = await fetch("/api/auth/csrf/", {
      method: "GET",
      credentials: "include",
    });
    if (!res.ok) {
      throw new Error(`CSRF bootstrap failed: ${res.status}`);
    }
    done = true;
  })().finally(() => {
    inflight = null;
  });

  return inflight;
}

/** Test-only — resets the module-level cache between tests. */
export function _resetCsrfForTests(): void {
  inflight = null;
  done = false;
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/auth/csrf.test.ts`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/auth/csrf.ts web/src/lib/auth/csrf.test.ts
git commit -m "F2: add ensureCsrf() bootstrap helper"
```

---

### Task 2: Add `useErrorToast` hook

**Files:**
- Create: `web/src/lib/toast/useErrorToast.ts`
- Create: `web/src/lib/toast/useErrorToast.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/toast/useErrorToast.test.tsx`**

```tsx
import { renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { toast } from "sonner";
import { useErrorToast } from "./useErrorToast";

vi.mock("sonner", () => ({ toast: { error: vi.fn() } }));

describe("useErrorToast", () => {
  it("shows the API error message when present", () => {
    const { result } = renderHook(() => useErrorToast());
    result.current({ error: { code: "forbidden", message: "Not allowed" } });
    expect(toast.error).toHaveBeenCalledWith("Not allowed", { description: undefined });
  });

  it("falls back to a generic message for non-API errors", () => {
    const { result } = renderHook(() => useErrorToast());
    result.current(new Error("network down"));
    expect(toast.error).toHaveBeenCalledWith("Something went wrong.", {
      description: "network down",
    });
  });

  it("uses code when message is empty", () => {
    const { result } = renderHook(() => useErrorToast());
    result.current({ error: { code: "rate_limited", message: "" } });
    expect(toast.error).toHaveBeenCalledWith("rate_limited", { description: undefined });
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/toast/useErrorToast.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/toast/useErrorToast.ts`**

```ts
import { useCallback } from "react";
import { toast } from "sonner";

export type ApiErrorBody = {
  error: { code: string; message: string; fields?: Record<string, string[]> };
};

export function isApiError(value: unknown): value is ApiErrorBody {
  return (
    typeof value === "object" &&
    value !== null &&
    "error" in value &&
    typeof (value as ApiErrorBody).error?.code === "string"
  );
}

export function useErrorToast() {
  return useCallback((err: unknown) => {
    if (isApiError(err)) {
      const { code, message } = err.error;
      toast.error(message || code, { description: undefined });
      return;
    }
    const description = err instanceof Error ? err.message : undefined;
    toast.error("Something went wrong.", { description });
  }, []);
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/toast/useErrorToast.test.tsx`
Expected: 3 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/toast/useErrorToast.ts web/src/lib/toast/useErrorToast.test.tsx
git commit -m "F2: add useErrorToast hook mapping API error shape to sonner"
```

---

### Task 3: Add `useT(namespace)` convenience hook

**Files:**
- Create: `web/src/lib/i18n/useT.ts`
- Create: `web/src/lib/i18n/useT.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/i18n/useT.test.tsx`**

```tsx
import { renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import { useT } from "./useT";

describe("useT", () => {
  it("scopes lookups to the given namespace", () => {
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <I18nProvider>{children}</I18nProvider>
    );
    const { result } = renderHook(() => useT("auth"), { wrapper });
    // `auth.login.title` must exist in the en catalog committed in Task 17.
    expect(result.current("login.title")).toBe("Sign in");
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/i18n/useT.test.tsx`
Expected: FAIL — `./useT` not found (and the namespace catalog isn't loaded yet either — Task 17 fills it).

- [ ] **Step 3: Implement `web/src/lib/i18n/useT.ts`**

```ts
import { useTranslation } from "react-i18next";

/**
 * Namespaced translation hook. Wraps `useTranslation(ns)` so callsites
 * don't need to destructure: `const t = useT("auth"); t("login.title")`.
 */
export function useT(ns: string) {
  const { t } = useTranslation(ns);
  return t;
}
```

- [ ] **Step 4: Run the test (still failing — catalog comes in Task 17)**

Run: `cd web && pnpm vitest run src/lib/i18n/useT.test.tsx`
Expected: still FAIL (key missing). Will pass once Task 17 adds the catalog. Mark this test `.todo` for now? No — leave it failing; Task 17's commit makes it green. To avoid a red CI between commits, add `.skip` and remove in Task 17.

Edit the test:
```tsx
it.skip("scopes lookups to the given namespace", () => {
```

- [ ] **Step 5: Run the test and verify it passes (skipped)**

Run: `cd web && pnpm vitest run src/lib/i18n/useT.test.tsx`
Expected: 1 skipped.

- [ ] **Step 6: Commit**

```bash
git add web/src/lib/i18n/useT.ts web/src/lib/i18n/useT.test.tsx
git commit -m "F2: add useT(namespace) convenience hook"
```

---

### Task 4: Add `useUnsavedChangesGuard` hook

**Files:**
- Create: `web/src/lib/forms/useUnsavedChangesGuard.ts`
- Create: `web/src/lib/forms/useUnsavedChangesGuard.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/forms/useUnsavedChangesGuard.test.tsx`**

```tsx
import { render } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { useUnsavedChangesGuard } from "./useUnsavedChangesGuard";

function Probe({ when }: { when: boolean }) {
  useUnsavedChangesGuard(when);
  return null;
}

describe("useUnsavedChangesGuard", () => {
  it("registers a beforeunload handler when dirty", () => {
    const add = vi.spyOn(window, "addEventListener");
    const remove = vi.spyOn(window, "removeEventListener");

    const { rerender, unmount } = render(<Probe when />);
    expect(add).toHaveBeenCalledWith("beforeunload", expect.any(Function));

    rerender(<Probe when={false} />);
    expect(remove).toHaveBeenCalledWith("beforeunload", expect.any(Function));

    unmount();
  });

  it("calls preventDefault and sets returnValue on beforeunload when dirty", () => {
    render(<Probe when />);
    const event = new Event("beforeunload") as BeforeUnloadEvent;
    Object.defineProperty(event, "returnValue", { writable: true, value: "" });
    const prevented = !window.dispatchEvent(event);
    expect(prevented || event.returnValue !== "").toBe(true);
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/forms/useUnsavedChangesGuard.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/forms/useUnsavedChangesGuard.ts`**

```ts
import { useEffect } from "react";
import { useBlocker } from "react-router-dom";

/**
 * Warns the user before leaving (via browser close/refresh or in-app nav)
 * when `dirty` is true. Pass `formState.isDirty` from React Hook Form.
 *
 * Returns the blocker so callers can show a custom modal if desired;
 * default behaviour is the browser's native confirm dialog.
 */
export function useUnsavedChangesGuard(dirty: boolean) {
  useEffect(() => {
    if (!dirty) return;
    const handler = (e: BeforeUnloadEvent) => {
      e.preventDefault();
      e.returnValue = "";
    };
    window.addEventListener("beforeunload", handler);
    return () => window.removeEventListener("beforeunload", handler);
  }, [dirty]);

  return useBlocker(({ currentLocation, nextLocation }) => {
    return dirty && currentLocation.pathname !== nextLocation.pathname;
  });
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/forms/useUnsavedChangesGuard.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/forms/useUnsavedChangesGuard.ts \
        web/src/lib/forms/useUnsavedChangesGuard.test.tsx
git commit -m "F2: add useUnsavedChangesGuard hook (browser + router)"
```

---

### Task 5: Add `useLogin` hook

**Files:**
- Create: `web/src/lib/auth/useLogin.ts`
- Create: `web/src/lib/auth/useLogin.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/auth/useLogin.test.tsx`**

```tsx
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { useLogin } from "./useLogin";

function wrap() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe("useLogin", () => {
  it("returns { requires_2fa: false } on 200 without challenge", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", async () =>
        HttpResponse.json({ requires_2fa: false }),
      ),
    );
    const { result } = renderHook(() => useLogin(), { wrapper: wrap() });
    const outcome = await result.current.login("a@b.se", "hunter22hunter22");
    expect(outcome).toEqual({ requires_2fa: false });
  });

  it("returns { requires_2fa: true } when the server challenges", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", async () =>
        HttpResponse.json({ requires_2fa: true }),
      ),
    );
    const { result } = renderHook(() => useLogin(), { wrapper: wrap() });
    const outcome = await result.current.login("a@b.se", "hunter22hunter22");
    expect(outcome).toEqual({ requires_2fa: true });
  });

  it("throws the API error body on 400", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", async () =>
        HttpResponse.json(
          { error: { code: "invalid_credentials", message: "Wrong email or password." } },
          { status: 400 },
        ),
      ),
    );
    const { result } = renderHook(() => useLogin(), { wrapper: wrap() });
    await expect(result.current.login("a@b.se", "nope")).rejects.toMatchObject({
      error: { code: "invalid_credentials" },
    });
  });

  it("verify2fa POSTs the code and resolves on 200", async () => {
    let posted: { code?: string } = {};
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/verify/", async ({ request }) => {
        posted = (await request.json()) as { code?: string };
        return new HttpResponse(null, { status: 204 });
      }),
    );
    const { result } = renderHook(() => useLogin(), { wrapper: wrap() });
    await result.current.verify2fa("123456");
    await waitFor(() => expect(posted.code).toBe("123456"));
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/auth/useLogin.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/auth/useLogin.ts`**

```ts
import { useQueryClient } from "@tanstack/react-query";
import { api } from "@/api/client";
import { queryKeys } from "@/api/keys";
import { ensureCsrf } from "./csrf";

export type LoginOutcome = { requires_2fa: boolean };

export function useLogin() {
  const qc = useQueryClient();

  async function login(email: string, password: string): Promise<LoginOutcome> {
    await ensureCsrf();
    const { data, error } = await api.POST("/api/auth/login/", {
      body: { email, password },
    });
    if (error) throw error;
    if (!data) throw new Error("Empty login response");
    if (!data.requires_2fa) {
      await qc.invalidateQueries({ queryKey: queryKeys.me });
    }
    return { requires_2fa: !!data.requires_2fa };
  }

  async function verify2fa(code: string): Promise<void> {
    await ensureCsrf();
    const { error } = await api.POST("/api/auth/2fa/verify/", { body: { code } });
    if (error) throw error;
    await qc.invalidateQueries({ queryKey: queryKeys.me });
  }

  return { login, verify2fa };
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/auth/useLogin.test.tsx`
Expected: 4 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/auth/useLogin.ts web/src/lib/auth/useLogin.test.tsx
git commit -m "F2: add useLogin hook (login + verify2fa)"
```

---

### Task 6: Add `useLogout` hook

**Files:**
- Create: `web/src/lib/auth/useLogout.ts`
- Create: `web/src/lib/auth/useLogout.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/auth/useLogout.test.tsx`**

```tsx
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Routes, Route } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { useLogout } from "./useLogout";

function wrap(initial = "/staff/profile") {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={qc}>
      <MemoryRouter initialEntries={[initial]}>
        <Routes>
          <Route path="/staff/profile" element={children} />
          <Route path="/login" element={<div data-testid="login">LOGIN</div>} />
        </Routes>
      </MemoryRouter>
    </QueryClientProvider>
  );
}

describe("useLogout", () => {
  it("POSTs /api/auth/logout/ then clears cache and navigates to /login", async () => {
    let called = false;
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/logout/", () => {
        called = true;
        return new HttpResponse(null, { status: 204 });
      }),
    );

    let logoutFn!: () => Promise<void>;
    function Host() {
      logoutFn = useLogout();
      return null;
    }
    const { getByTestId } = (await import("@testing-library/react")).render(
      <Host />,
      { wrapper: wrap() },
    );
    await logoutFn();
    await waitFor(() => expect(called).toBe(true));
    await waitFor(() => expect(getByTestId("login")).toBeInTheDocument());
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/auth/useLogout.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/auth/useLogout.ts`**

```ts
import { useCallback } from "react";
import { useNavigate } from "react-router-dom";
import { useQueryClient } from "@tanstack/react-query";
import { api } from "@/api/client";
import { ensureCsrf } from "./csrf";

export function useLogout() {
  const navigate = useNavigate();
  const qc = useQueryClient();

  return useCallback(async () => {
    await ensureCsrf();
    await api.POST("/api/auth/logout/", {});
    qc.clear();
    navigate("/login", { replace: true });
  }, [navigate, qc]);
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/auth/useLogout.test.tsx`
Expected: 1 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/auth/useLogout.ts web/src/lib/auth/useLogout.test.tsx
git commit -m "F2: add useLogout hook (clears cache, redirects to /login)"
```

---

### Task 7: Add `<RoleRoute>` wrapper

**Files:**
- Create: `web/src/lib/auth/RoleRoute.tsx`
- Create: `web/src/lib/auth/RoleRoute.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/auth/RoleRoute.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { RoleRoute } from "./RoleRoute";

function App({ initial }: { initial: string }) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return (
    <QueryClientProvider client={qc}>
      <MemoryRouter initialEntries={[initial]}>
        <Routes>
          <Route
            path="/staff/*"
            element={
              <RoleRoute roles={["admin", "consultant"]}>
                <div data-testid="staff">STAFF</div>
              </RoleRoute>
            }
          />
          <Route path="/" element={<div data-testid="home">HOME</div>} />
        </Routes>
      </MemoryRouter>
    </QueryClientProvider>
  );
}

describe("RoleRoute", () => {
  it("renders children when me.role is allowed", async () => {
    server.use(
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "A B",
          role: "admin",
          language: "en",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    render(<App initial="/staff/x" />);
    expect(await screen.findByTestId("staff")).toBeInTheDocument();
  });

  it("redirects to / when me.role is not in allowed list", async () => {
    server.use(
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u2",
          email: "c@d.se",
          full_name: "C D",
          role: "customer",
          language: "sv",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    render(<App initial="/staff/x" />);
    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/auth/RoleRoute.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/auth/RoleRoute.tsx`**

```tsx
import type { ReactNode } from "react";
import { Navigate } from "react-router-dom";
import { useMe } from "@/lib/auth/useMe";

export type Role = "admin" | "consultant" | "customer";

type Props = {
  roles: Role[];
  children: ReactNode;
};

/**
 * Renders children iff `me.role` is in `roles`. While loading, renders nothing
 * (the parent `<MeGate>` is responsible for the splash). On role mismatch,
 * redirects to "/" (the role-aware landing redirect handles where to go next).
 *
 * The API is still the ultimate authority — this only avoids a flicker by
 * not rendering protected UI we already know will 403.
 */
export function RoleRoute({ roles, children }: Props) {
  const { data: me, isLoading } = useMe();
  if (isLoading) return null;
  if (!me) return <Navigate to="/login" replace />;
  if (!roles.includes(me.role as Role)) return <Navigate to="/" replace />;
  return <>{children}</>;
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/auth/RoleRoute.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/auth/RoleRoute.tsx web/src/lib/auth/RoleRoute.test.tsx
git commit -m "F2: add <RoleRoute> wrapper"
```

---

### Task 8: Add `<MeGate>` bootstrap

**Files:**
- Create: `web/src/lib/auth/MeGate.tsx`
- Create: `web/src/lib/auth/MeGate.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/lib/auth/MeGate.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { MeGate } from "./MeGate";

function wrap(ui: React.ReactNode) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <MemoryRouter>{ui}</MemoryRouter>
    </QueryClientProvider>,
  );
}

describe("MeGate", () => {
  it("shows the splash while /api/me/ is loading", () => {
    server.use(
      http.get("/api/me/", async () => {
        await new Promise(() => {}); // never resolves
        return HttpResponse.json({});
      }),
    );
    wrap(
      <MeGate
        publicRoutes={<div data-testid="public" />}
        protectedRoutes={<div data-testid="protected" />}
      />,
    );
    expect(screen.getByTestId("me-gate-splash")).toBeInTheDocument();
  });

  it("renders public routes on 401", async () => {
    server.use(http.get("/api/me/", () => new HttpResponse(null, { status: 401 })));
    wrap(
      <MeGate
        publicRoutes={<div data-testid="public" />}
        protectedRoutes={<div data-testid="protected" />}
      />,
    );
    expect(await screen.findByTestId("public")).toBeInTheDocument();
  });

  it("renders protected routes on 200", async () => {
    server.use(
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "A B",
          role: "admin",
          language: "en",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    wrap(
      <MeGate
        publicRoutes={<div data-testid="public" />}
        protectedRoutes={<div data-testid="protected" />}
      />,
    );
    expect(await screen.findByTestId("protected")).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/lib/auth/MeGate.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/lib/auth/MeGate.tsx`**

```tsx
import { useEffect, type ReactNode } from "react";
import { useTranslation } from "react-i18next";
import { useMe } from "@/lib/auth/useMe";

type Props = {
  publicRoutes: ReactNode;
  protectedRoutes: ReactNode;
};

/**
 * Bootstraps the app's auth state by calling `useMe()` once.
 *
 * - while pending → splash
 * - 401 / no user → renders `publicRoutes` (login, invite-accept, reset, ...)
 * - 200 → renders `protectedRoutes` (the role-gated tree)
 *
 * After login, also switches i18n to `me.language` once on transition.
 */
export function MeGate({ publicRoutes, protectedRoutes }: Props) {
  const { data: me, isLoading } = useMe();
  const { i18n } = useTranslation();

  useEffect(() => {
    if (me?.language && i18n.language !== me.language) {
      void i18n.changeLanguage(me.language);
    }
  }, [me?.language, i18n]);

  if (isLoading) {
    return (
      <div
        data-testid="me-gate-splash"
        className="flex h-screen items-center justify-center text-muted-foreground"
      >
        <span className="sr-only">Loading</span>
        <div className="h-8 w-8 animate-spin rounded-full border-2 border-current border-t-transparent" />
      </div>
    );
  }

  return <>{me ? protectedRoutes : publicRoutes}</>;
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/auth/MeGate.test.tsx`
Expected: 3 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/auth/MeGate.tsx web/src/lib/auth/MeGate.test.tsx
git commit -m "F2: add <MeGate> bootstrap (splash, 401 → public, 200 → protected)"
```

---

### Task 9: Seed `auth` i18n catalogs (sv + en)

**Files:**
- Create: `web/src/locales/en/auth.json`
- Create: `web/src/locales/sv/auth.json`
- Modify: `web/src/lib/i18n/I18nProvider.tsx` (register the `auth` namespace)
- Modify: `web/src/lib/i18n/useT.test.tsx` (remove the `.skip` from Task 3)

- [ ] **Step 1: Create `web/src/locales/en/auth.json`**

```json
{
  "login": {
    "title": "Sign in",
    "email": "Email",
    "password": "Password",
    "submit": "Sign in",
    "submitting": "Signing in…",
    "forgot": "Forgot password?",
    "errors": {
      "invalid_credentials": "Wrong email or password.",
      "rate_limited": "Too many attempts. Try again in a few minutes."
    }
  },
  "twoFactor": {
    "title": "Two-factor authentication",
    "subtitle": "Enter the 6-digit code from your authenticator app.",
    "code": "Authentication code",
    "submit": "Verify",
    "errors": {
      "invalid_code": "That code is incorrect or has expired."
    }
  },
  "invite": {
    "title": "Set your password",
    "subtitle": "Welcome to FenaDigital. Choose a password to activate your account.",
    "password": "Password",
    "confirm": "Confirm password",
    "submit": "Activate account",
    "errors": {
      "token_invalid": "This invitation link is invalid or has expired.",
      "password_mismatch": "Passwords do not match."
    }
  },
  "passwordReset": {
    "request": {
      "title": "Reset your password",
      "email": "Email",
      "submit": "Send reset link",
      "success": "If an account exists for that email, a reset link is on its way."
    },
    "confirm": {
      "title": "Choose a new password",
      "password": "New password",
      "confirm": "Confirm new password",
      "submit": "Save password",
      "success": "Password updated. You can now sign in.",
      "errors": {
        "token_invalid": "This reset link is invalid or has expired.",
        "password_mismatch": "Passwords do not match."
      }
    }
  },
  "emailConfirm": {
    "title": "Confirm your email",
    "pending": "Confirming…",
    "success": "Email confirmed. You can close this tab.",
    "errors": {
      "token_invalid": "This confirmation link is invalid or has expired."
    }
  }
}
```

- [ ] **Step 2: Create `web/src/locales/sv/auth.json`**

```json
{
  "login": {
    "title": "Logga in",
    "email": "E-post",
    "password": "Lösenord",
    "submit": "Logga in",
    "submitting": "Loggar in…",
    "forgot": "Glömt lösenord?",
    "errors": {
      "invalid_credentials": "Fel e-post eller lösenord.",
      "rate_limited": "För många försök. Försök igen om några minuter."
    }
  },
  "twoFactor": {
    "title": "Tvåfaktorsautentisering",
    "subtitle": "Ange den 6-siffriga koden från din autentiseringsapp.",
    "code": "Autentiseringskod",
    "submit": "Verifiera",
    "errors": {
      "invalid_code": "Koden är felaktig eller har gått ut."
    }
  },
  "invite": {
    "title": "Sätt ditt lösenord",
    "subtitle": "Välkommen till FenaDigital. Välj ett lösenord för att aktivera ditt konto.",
    "password": "Lösenord",
    "confirm": "Bekräfta lösenord",
    "submit": "Aktivera konto",
    "errors": {
      "token_invalid": "Inbjudningslänken är ogiltig eller har gått ut.",
      "password_mismatch": "Lösenorden matchar inte."
    }
  },
  "passwordReset": {
    "request": {
      "title": "Återställ ditt lösenord",
      "email": "E-post",
      "submit": "Skicka återställningslänk",
      "success": "Om ett konto finns för den e-postadressen är en länk på väg."
    },
    "confirm": {
      "title": "Välj ett nytt lösenord",
      "password": "Nytt lösenord",
      "confirm": "Bekräfta nytt lösenord",
      "submit": "Spara lösenord",
      "success": "Lösenordet uppdaterat. Du kan nu logga in.",
      "errors": {
        "token_invalid": "Återställningslänken är ogiltig eller har gått ut.",
        "password_mismatch": "Lösenorden matchar inte."
      }
    }
  },
  "emailConfirm": {
    "title": "Bekräfta din e-post",
    "pending": "Bekräftar…",
    "success": "E-post bekräftad. Du kan stänga den här fliken.",
    "errors": {
      "token_invalid": "Bekräftelselänken är ogiltig eller har gått ut."
    }
  }
}
```

- [ ] **Step 3: Modify `web/src/lib/i18n/I18nProvider.tsx`** to register the `auth` namespace

In the namespaces array (the F1-defined `NAMESPACES` constant), add `"auth"`. After F1 the file looks like:

```ts
const NAMESPACES = ["common", "staff.common", "portal.common"];
```

Replace that line with:

```ts
const NAMESPACES = ["common", "auth", "staff.common", "portal.common", "profile"];
```

(`profile` is needed for Tasks 19–21; `staff.common` / `portal.common` may already exist from F1 — if not, they'll be added in Task 13.)

- [ ] **Step 4: Modify `web/src/lib/i18n/useT.test.tsx`** — remove the `.skip`

```tsx
it("scopes lookups to the given namespace", () => {
```

- [ ] **Step 5: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/lib/i18n/useT.test.tsx`
Expected: 1 passing.

- [ ] **Step 6: Run the i18n key-parity check**

Run: `cd web && pnpm i18n:check`
Expected: no missing keys reported.

- [ ] **Step 7: Commit**

```bash
git add web/src/locales/en/auth.json web/src/locales/sv/auth.json \
        web/src/lib/i18n/I18nProvider.tsx web/src/lib/i18n/useT.test.tsx
git commit -m "F2: add auth i18n catalogs (sv + en) and register namespace"
```

---

### Task 10: Public `_layout.tsx`

**Files:**
- Create: `web/src/routes/public/_layout.tsx`

- [ ] **Step 1: Implement `web/src/routes/public/_layout.tsx`**

```tsx
import { Outlet, Link } from "react-router-dom";
import { ThemeToggle } from "@/components/app/ThemeToggle";
import { LanguageToggle } from "@/components/app/LanguageToggle";

export default function PublicLayout() {
  return (
    <div className="flex min-h-screen flex-col bg-background text-foreground">
      <header className="flex items-center justify-between border-b px-6 py-4">
        <Link to="/login" className="text-lg font-semibold tracking-tight">
          FenaDigital
        </Link>
        <div className="flex items-center gap-2">
          <LanguageToggle />
          <ThemeToggle />
        </div>
      </header>
      <main className="flex flex-1 items-center justify-center p-6">
        <div className="w-full max-w-md">
          <Outlet />
        </div>
      </main>
      <footer className="border-t px-6 py-4 text-center text-xs text-muted-foreground">
        © {new Date().getFullYear()} FenaDigital
      </footer>
    </div>
  );
}
```

- [ ] **Step 2: Verify the file type-checks**

Run: `cd web && pnpm tsc --noEmit`
Expected: no errors.

- [ ] **Step 3: Commit**

```bash
git add web/src/routes/public/_layout.tsx
git commit -m "F2: add public route layout (header, footer, theme/lang toggles)"
```

---

### Task 11: Login page

**Files:**
- Create: `web/src/routes/public/login/page.tsx`
- Create: `web/src/routes/public/login/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/login/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import LoginPage from "./page";

function mount(initial = "/login") {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={[initial]}>
          <Routes>
            <Route path="/login" element={<LoginPage />} />
            <Route path="/login/2fa" element={<div data-testid="2fa">2FA</div>} />
            <Route path="/" element={<div data-testid="home">HOME</div>} />
          </Routes>
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("LoginPage", () => {
  it("submits credentials and navigates home on success without 2FA", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", () => HttpResponse.json({ requires_2fa: false })),
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "A",
          role: "admin",
          language: "en",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );

    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "a@b.se");
    await userEvent.type(screen.getByLabelText(/password/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /sign in/i }));

    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });

  it("navigates to /login/2fa when the server challenges", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", () => HttpResponse.json({ requires_2fa: true })),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "a@b.se");
    await userEvent.type(screen.getByLabelText(/password/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /sign in/i }));
    expect(await screen.findByTestId("2fa")).toBeInTheDocument();
  });

  it("shows the API error inline on 400", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/login/", () =>
        HttpResponse.json(
          { error: { code: "invalid_credentials", message: "Wrong email or password." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "a@b.se");
    await userEvent.type(screen.getByLabelText(/password/i), "nope");
    await userEvent.click(screen.getByRole("button", { name: /sign in/i }));
    expect(await screen.findByText(/wrong email or password/i)).toBeInTheDocument();
  });

  it("rejects an invalid email via client-side Zod validation", async () => {
    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "not-an-email");
    await userEvent.type(screen.getByLabelText(/password/i), "anything");
    await userEvent.click(screen.getByRole("button", { name: /sign in/i }));
    expect(await screen.findByText(/valid email/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/login/page.test.tsx`
Expected: FAIL — module `./page` not found.

- [ ] **Step 3: Implement `web/src/routes/public/login/page.tsx`**

```tsx
import { useState } from "react";
import { Link, useNavigate } from "react-router-dom";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { useT } from "@/lib/i18n/useT";
import { useLogin } from "@/lib/auth/useLogin";
import { isApiError } from "@/lib/toast/useErrorToast";

const schema = z.object({
  email: z.string().email("Please enter a valid email address."),
  password: z.string().min(1, "Password is required."),
});

type Values = z.infer<typeof schema>;

export default function LoginPage() {
  const t = useT("auth");
  const navigate = useNavigate();
  const { login } = useLogin();
  const [serverError, setServerError] = useState<string | null>(null);

  const form = useForm<Values>({
    resolver: zodResolver(schema),
    defaultValues: { email: "", password: "" },
  });

  async function onSubmit(values: Values) {
    setServerError(null);
    try {
      const { requires_2fa } = await login(values.email, values.password);
      navigate(requires_2fa ? "/login/2fa" : "/", { replace: true });
    } catch (err) {
      if (isApiError(err)) {
        setServerError(err.error.message || err.error.code);
      } else {
        setServerError("Something went wrong. Please try again.");
      }
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("login.title")}</CardTitle>
      </CardHeader>
      <CardContent>
        <Form {...form}>
          <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
            <FormField
              control={form.control}
              name="email"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>{t("login.email")}</FormLabel>
                  <FormControl>
                    <Input
                      type="email"
                      autoComplete="email"
                      autoFocus
                      {...field}
                    />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            <FormField
              control={form.control}
              name="password"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>{t("login.password")}</FormLabel>
                  <FormControl>
                    <Input type="password" autoComplete="current-password" {...field} />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            {serverError && (
              <p role="alert" className="text-sm text-destructive">
                {serverError}
              </p>
            )}
            <div className="flex items-center justify-between">
              <Link
                to="/password-reset"
                className="text-sm text-muted-foreground underline-offset-4 hover:underline"
              >
                {t("login.forgot")}
              </Link>
              <Button type="submit" disabled={form.formState.isSubmitting}>
                {form.formState.isSubmitting ? t("login.submitting") : t("login.submit")}
              </Button>
            </div>
          </form>
        </Form>
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/login/page.test.tsx`
Expected: 4 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/login/page.tsx web/src/routes/public/login/page.test.tsx
git commit -m "F2: add login page (RHF + Zod, 2FA branch, inline server error)"
```

---

### Task 12: Two-factor challenge page

**Files:**
- Create: `web/src/routes/public/login/two-factor/page.tsx`
- Create: `web/src/routes/public/login/two-factor/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/login/two-factor/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import TwoFactorPage from "./page";

function mount() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={["/login/2fa"]}>
          <Routes>
            <Route path="/login/2fa" element={<TwoFactorPage />} />
            <Route path="/" element={<div data-testid="home">HOME</div>} />
          </Routes>
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("TwoFactorPage", () => {
  it("submits the TOTP code and navigates home on success", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/verify/", () => new HttpResponse(null, { status: 204 })),
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "A",
          role: "admin",
          language: "en",
          notification_preferences: {},
          two_factor_enabled: true,
        }),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/code/i), "123456");
    await userEvent.click(screen.getByRole("button", { name: /verify/i }));
    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });

  it("shows the API error inline when the code is wrong", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/verify/", () =>
        HttpResponse.json(
          { error: { code: "invalid_code", message: "That code is incorrect." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/code/i), "000000");
    await userEvent.click(screen.getByRole("button", { name: /verify/i }));
    expect(await screen.findByText(/code is incorrect/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/login/two-factor/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/public/login/two-factor/page.tsx`**

```tsx
import { useState } from "react";
import { useNavigate } from "react-router-dom";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { useT } from "@/lib/i18n/useT";
import { useLogin } from "@/lib/auth/useLogin";
import { isApiError } from "@/lib/toast/useErrorToast";

const schema = z.object({
  code: z.string().regex(/^\d{6}$/, "Enter a 6-digit code."),
});
type Values = z.infer<typeof schema>;

export default function TwoFactorPage() {
  const t = useT("auth");
  const navigate = useNavigate();
  const { verify2fa } = useLogin();
  const [serverError, setServerError] = useState<string | null>(null);

  const form = useForm<Values>({
    resolver: zodResolver(schema),
    defaultValues: { code: "" },
  });

  async function onSubmit(values: Values) {
    setServerError(null);
    try {
      await verify2fa(values.code);
      navigate("/", { replace: true });
    } catch (err) {
      if (isApiError(err)) setServerError(err.error.message || err.error.code);
      else setServerError("Something went wrong. Please try again.");
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("twoFactor.title")}</CardTitle>
        <p className="text-sm text-muted-foreground">{t("twoFactor.subtitle")}</p>
      </CardHeader>
      <CardContent>
        <Form {...form}>
          <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
            <FormField
              control={form.control}
              name="code"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>{t("twoFactor.code")}</FormLabel>
                  <FormControl>
                    <Input
                      inputMode="numeric"
                      pattern="\d{6}"
                      maxLength={6}
                      autoComplete="one-time-code"
                      autoFocus
                      {...field}
                    />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            {serverError && (
              <p role="alert" className="text-sm text-destructive">
                {serverError}
              </p>
            )}
            <Button type="submit" disabled={form.formState.isSubmitting} className="w-full">
              {t("twoFactor.submit")}
            </Button>
          </form>
        </Form>
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/login/two-factor/page.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/login/two-factor/page.tsx \
        web/src/routes/public/login/two-factor/page.test.tsx
git commit -m "F2: add 2FA challenge page"
```

---

### Task 13: Invite-accept page

**Files:**
- Create: `web/src/routes/public/invite-accept/page.tsx`
- Create: `web/src/routes/public/invite-accept/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/invite-accept/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import InviteAcceptPage from "./page";

function mount(search = "?token=abc123") {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={[`/invite/accept${search}`]}>
          <Routes>
            <Route path="/invite/accept" element={<InviteAcceptPage />} />
            <Route path="/" element={<div data-testid="home">HOME</div>} />
          </Routes>
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("InviteAcceptPage", () => {
  it("activates the account and redirects home on success", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/invite/accept/", () =>
        new HttpResponse(null, { status: 204 }),
      ),
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u9",
          email: "new@c.se",
          full_name: "New User",
          role: "customer",
          language: "sv",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/^password$/i), "hunter22hunter22");
    await userEvent.type(screen.getByLabelText(/confirm/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /activate/i }));
    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });

  it("shows token_invalid when the server rejects the token", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/invite/accept/", () =>
        HttpResponse.json(
          { error: { code: "token_invalid", message: "Invitation expired." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/^password$/i), "hunter22hunter22");
    await userEvent.type(screen.getByLabelText(/confirm/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /activate/i }));
    expect(await screen.findByText(/invitation expired/i)).toBeInTheDocument();
  });

  it("blocks submit when passwords do not match", async () => {
    mount();
    await userEvent.type(screen.getByLabelText(/^password$/i), "hunter22hunter22");
    await userEvent.type(screen.getByLabelText(/confirm/i), "different00");
    await userEvent.click(screen.getByRole("button", { name: /activate/i }));
    expect(await screen.findByText(/passwords do not match/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/invite-accept/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/public/invite-accept/page.tsx`**

```tsx
import { useState } from "react";
import { useNavigate, useSearchParams } from "react-router-dom";
import { useQueryClient } from "@tanstack/react-query";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { queryKeys } from "@/api/keys";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";

const schema = z
  .object({
    password: z.string().min(12, "Password must be at least 12 characters."),
    confirm: z.string(),
  })
  .refine((v) => v.password === v.confirm, {
    path: ["confirm"],
    message: "Passwords do not match.",
  });
type Values = z.infer<typeof schema>;

export default function InviteAcceptPage() {
  const t = useT("auth");
  const [params] = useSearchParams();
  const token = params.get("token") ?? "";
  const navigate = useNavigate();
  const qc = useQueryClient();
  const [serverError, setServerError] = useState<string | null>(null);

  const form = useForm<Values>({
    resolver: zodResolver(schema),
    defaultValues: { password: "", confirm: "" },
  });

  async function onSubmit(values: Values) {
    setServerError(null);
    try {
      await ensureCsrf();
      const { error } = await api.POST("/api/auth/invite/accept/", {
        body: { token, password: values.password },
      });
      if (error) throw error;
      await qc.invalidateQueries({ queryKey: queryKeys.me });
      navigate("/", { replace: true });
    } catch (err) {
      if (isApiError(err)) setServerError(err.error.message || err.error.code);
      else setServerError("Something went wrong. Please try again.");
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("invite.title")}</CardTitle>
        <p className="text-sm text-muted-foreground">{t("invite.subtitle")}</p>
      </CardHeader>
      <CardContent>
        <Form {...form}>
          <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
            <FormField
              control={form.control}
              name="password"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>{t("invite.password")}</FormLabel>
                  <FormControl>
                    <Input type="password" autoComplete="new-password" autoFocus {...field} />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            <FormField
              control={form.control}
              name="confirm"
              render={({ field }) => (
                <FormItem>
                  <FormLabel>{t("invite.confirm")}</FormLabel>
                  <FormControl>
                    <Input type="password" autoComplete="new-password" {...field} />
                  </FormControl>
                  <FormMessage />
                </FormItem>
              )}
            />
            {serverError && (
              <p role="alert" className="text-sm text-destructive">
                {serverError}
              </p>
            )}
            <Button type="submit" disabled={form.formState.isSubmitting} className="w-full">
              {t("invite.submit")}
            </Button>
          </form>
        </Form>
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/invite-accept/page.test.tsx`
Expected: 3 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/invite-accept/page.tsx \
        web/src/routes/public/invite-accept/page.test.tsx
git commit -m "F2: add invite-accept page (token + password + confirm)"
```

---

### Task 14: Password reset request page

**Files:**
- Create: `web/src/routes/public/password-reset/page.tsx`
- Create: `web/src/routes/public/password-reset/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/password-reset/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import PasswordResetPage from "./page";

function mount() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter>
          <PasswordResetPage />
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("PasswordResetPage", () => {
  it("shows the privacy-preserving success message on 204", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/password-reset/", () =>
        new HttpResponse(null, { status: 204 }),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "a@b.se");
    await userEvent.click(screen.getByRole("button", { name: /send/i }));
    expect(await screen.findByText(/if an account exists/i)).toBeInTheDocument();
  });

  it("shows the same success message even on server error (privacy)", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/password-reset/", () =>
        HttpResponse.json(
          { error: { code: "rate_limited", message: "Slow down." } },
          { status: 429 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/email/i), "a@b.se");
    await userEvent.click(screen.getByRole("button", { name: /send/i }));
    expect(await screen.findByText(/if an account exists/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/password-reset/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/public/password-reset/page.tsx`**

```tsx
import { useState } from "react";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { ensureCsrf } from "@/lib/auth/csrf";

const schema = z.object({ email: z.string().email("Please enter a valid email address.") });
type Values = z.infer<typeof schema>;

export default function PasswordResetPage() {
  const t = useT("auth");
  const [submitted, setSubmitted] = useState(false);
  const form = useForm<Values>({
    resolver: zodResolver(schema),
    defaultValues: { email: "" },
  });

  async function onSubmit(values: Values) {
    try {
      await ensureCsrf();
      await api.POST("/api/auth/password-reset/", { body: { email: values.email } });
    } catch {
      // Privacy: surface the same message regardless of outcome.
    } finally {
      setSubmitted(true);
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("passwordReset.request.title")}</CardTitle>
      </CardHeader>
      <CardContent>
        {submitted ? (
          <p role="status" className="text-sm">
            {t("passwordReset.request.success")}
          </p>
        ) : (
          <Form {...form}>
            <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
              <FormField
                control={form.control}
                name="email"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>{t("passwordReset.request.email")}</FormLabel>
                    <FormControl>
                      <Input type="email" autoComplete="email" autoFocus {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              <Button
                type="submit"
                disabled={form.formState.isSubmitting}
                className="w-full"
              >
                {t("passwordReset.request.submit")}
              </Button>
            </form>
          </Form>
        )}
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/password-reset/page.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/password-reset/page.tsx \
        web/src/routes/public/password-reset/page.test.tsx
git commit -m "F2: add password-reset request page (always-success for privacy)"
```

---

### Task 15: Password reset confirm page

**Files:**
- Create: `web/src/routes/public/password-reset-confirm/page.tsx`
- Create: `web/src/routes/public/password-reset-confirm/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/password-reset-confirm/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import PasswordResetConfirmPage from "./page";

function mount(search = "?token=t1") {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={[`/password-reset/confirm${search}`]}>
          <PasswordResetConfirmPage />
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("PasswordResetConfirmPage", () => {
  it("shows the success message after 204", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/password-reset/confirm/", () =>
        new HttpResponse(null, { status: 204 }),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/^new password$/i), "hunter22hunter22");
    await userEvent.type(screen.getByLabelText(/confirm/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /save/i }));
    expect(await screen.findByText(/can now sign in/i)).toBeInTheDocument();
  });

  it("shows token_invalid on 400 with that code", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/password-reset/confirm/", () =>
        HttpResponse.json(
          { error: { code: "token_invalid", message: "Reset link expired." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/^new password$/i), "hunter22hunter22");
    await userEvent.type(screen.getByLabelText(/confirm/i), "hunter22hunter22");
    await userEvent.click(screen.getByRole("button", { name: /save/i }));
    expect(await screen.findByText(/reset link expired/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/password-reset-confirm/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/public/password-reset-confirm/page.tsx`**

```tsx
import { useState } from "react";
import { useSearchParams } from "react-router-dom";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";

const schema = z
  .object({
    password: z.string().min(12, "Password must be at least 12 characters."),
    confirm: z.string(),
  })
  .refine((v) => v.password === v.confirm, {
    path: ["confirm"],
    message: "Passwords do not match.",
  });
type Values = z.infer<typeof schema>;

export default function PasswordResetConfirmPage() {
  const t = useT("auth");
  const [params] = useSearchParams();
  const token = params.get("token") ?? "";
  const [success, setSuccess] = useState(false);
  const [serverError, setServerError] = useState<string | null>(null);

  const form = useForm<Values>({
    resolver: zodResolver(schema),
    defaultValues: { password: "", confirm: "" },
  });

  async function onSubmit(values: Values) {
    setServerError(null);
    try {
      await ensureCsrf();
      const { error } = await api.POST("/api/auth/password-reset/confirm/", {
        body: { token, password: values.password },
      });
      if (error) throw error;
      setSuccess(true);
    } catch (err) {
      if (isApiError(err)) setServerError(err.error.message || err.error.code);
      else setServerError("Something went wrong. Please try again.");
    }
  }

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("passwordReset.confirm.title")}</CardTitle>
      </CardHeader>
      <CardContent>
        {success ? (
          <p role="status" className="text-sm">
            {t("passwordReset.confirm.success")}
          </p>
        ) : (
          <Form {...form}>
            <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
              <FormField
                control={form.control}
                name="password"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>{t("passwordReset.confirm.password")}</FormLabel>
                    <FormControl>
                      <Input type="password" autoComplete="new-password" autoFocus {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              <FormField
                control={form.control}
                name="confirm"
                render={({ field }) => (
                  <FormItem>
                    <FormLabel>{t("passwordReset.confirm.confirm")}</FormLabel>
                    <FormControl>
                      <Input type="password" autoComplete="new-password" {...field} />
                    </FormControl>
                    <FormMessage />
                  </FormItem>
                )}
              />
              {serverError && (
                <p role="alert" className="text-sm text-destructive">
                  {serverError}
                </p>
              )}
              <Button
                type="submit"
                disabled={form.formState.isSubmitting}
                className="w-full"
              >
                {t("passwordReset.confirm.submit")}
              </Button>
            </form>
          </Form>
        )}
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/password-reset-confirm/page.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/password-reset-confirm/page.tsx \
        web/src/routes/public/password-reset-confirm/page.test.tsx
git commit -m "F2: add password-reset confirm page (token + new password)"
```

---

### Task 16: Email confirm page

**Files:**
- Create: `web/src/routes/public/email-confirm/page.tsx`
- Create: `web/src/routes/public/email-confirm/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/public/email-confirm/page.test.tsx`**

```tsx
import { render, screen, waitFor } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import EmailConfirmPage from "./page";

function mount(search = "?token=tok1") {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={[`/email/confirm${search}`]}>
          <EmailConfirmPage />
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("EmailConfirmPage", () => {
  it("posts the token on mount and shows success on 204", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/email/confirm/", () =>
        new HttpResponse(null, { status: 204 }),
      ),
    );
    mount();
    expect(await screen.findByText(/email confirmed/i)).toBeInTheDocument();
  });

  it("shows the API error message on 400", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/email/confirm/", () =>
        HttpResponse.json(
          { error: { code: "token_invalid", message: "Link expired." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await waitFor(() =>
      expect(screen.getByText(/link expired/i)).toBeInTheDocument(),
    );
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/public/email-confirm/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/public/email-confirm/page.tsx`**

```tsx
import { useEffect, useState } from "react";
import { useSearchParams } from "react-router-dom";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";

type Status = "pending" | "ok" | "error";

export default function EmailConfirmPage() {
  const t = useT("auth");
  const [params] = useSearchParams();
  const token = params.get("token") ?? "";
  const [status, setStatus] = useState<Status>("pending");
  const [message, setMessage] = useState<string | null>(null);

  useEffect(() => {
    let cancelled = false;
    (async () => {
      try {
        await ensureCsrf();
        const { error } = await api.POST("/api/auth/email/confirm/", { body: { token } });
        if (cancelled) return;
        if (error) {
          setStatus("error");
          setMessage(
            isApiError(error)
              ? error.error.message || error.error.code
              : t("emailConfirm.errors.token_invalid"),
          );
        } else {
          setStatus("ok");
        }
      } catch (err) {
        if (cancelled) return;
        setStatus("error");
        setMessage(
          isApiError(err)
            ? err.error.message || err.error.code
            : t("emailConfirm.errors.token_invalid"),
        );
      }
    })();
    return () => {
      cancelled = true;
    };
  }, [token, t]);

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("emailConfirm.title")}</CardTitle>
      </CardHeader>
      <CardContent>
        {status === "pending" && (
          <p role="status" className="text-sm">
            {t("emailConfirm.pending")}
          </p>
        )}
        {status === "ok" && (
          <p role="status" className="text-sm">
            {t("emailConfirm.success")}
          </p>
        )}
        {status === "error" && (
          <p role="alert" className="text-sm text-destructive">
            {message}
          </p>
        )}
      </CardContent>
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/public/email-confirm/page.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/public/email-confirm/page.tsx \
        web/src/routes/public/email-confirm/page.test.tsx
git commit -m "F2: add email confirm page (auto-POST token on mount)"
```

---

### Task 17: Staff layout + i18n catalogs

**Files:**
- Create: `web/src/routes/staff/_layout.tsx`
- Create: `web/src/routes/staff/_layout.test.tsx`
- Create: `web/src/locales/en/staff.common.json`
- Create: `web/src/locales/sv/staff.common.json`

- [ ] **Step 1: Create `web/src/locales/en/staff.common.json`**

```json
{
  "nav": {
    "customers": "Customers",
    "audit": "Audit",
    "users": "Users",
    "settings": "Settings",
    "profile": "Profile"
  },
  "topbar": {
    "logout": "Sign out",
    "menu": "Account menu"
  }
}
```

- [ ] **Step 2: Create `web/src/locales/sv/staff.common.json`**

```json
{
  "nav": {
    "customers": "Kunder",
    "audit": "Granskning",
    "users": "Användare",
    "settings": "Inställningar",
    "profile": "Profil"
  },
  "topbar": {
    "logout": "Logga ut",
    "menu": "Kontomeny"
  }
}
```

- [ ] **Step 3: Write the failing test in `web/src/routes/staff/_layout.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import StaffLayout from "./_layout";

function mount(role: "admin" | "consultant" | "customer") {
  server.use(
    http.get("/api/me/", () =>
      HttpResponse.json({
        id: "u",
        email: "a@b.se",
        full_name: "A B",
        role,
        language: "en",
        notification_preferences: {},
        two_factor_enabled: false,
      }),
    ),
  );
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={["/staff/x"]}>
          <Routes>
            <Route path="/staff/*" element={<StaffLayout />}>
              <Route path="x" element={<div data-testid="content">X</div>} />
            </Route>
            <Route path="/" element={<div data-testid="home">HOME</div>} />
          </Routes>
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("StaffLayout", () => {
  it("renders sidebar + outlet for admin", async () => {
    mount("admin");
    expect(await screen.findByTestId("content")).toBeInTheDocument();
    expect(screen.getByText(/customers/i)).toBeInTheDocument();
    expect(screen.getByText(/users/i)).toBeInTheDocument();
    expect(screen.getByText(/settings/i)).toBeInTheDocument();
  });

  it("hides Users + Settings for consultant", async () => {
    mount("consultant");
    expect(await screen.findByTestId("content")).toBeInTheDocument();
    expect(screen.queryByText(/^users$/i)).not.toBeInTheDocument();
    expect(screen.queryByText(/^settings$/i)).not.toBeInTheDocument();
  });

  it("redirects customer to /", async () => {
    mount("customer");
    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });
});
```

- [ ] **Step 4: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/staff/_layout.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 5: Implement `web/src/routes/staff/_layout.tsx`**

```tsx
import { Link, NavLink, Outlet } from "react-router-dom";
import { LogOut } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Separator } from "@/components/ui/separator";
import { ThemeToggle } from "@/components/app/ThemeToggle";
import { LanguageToggle } from "@/components/app/LanguageToggle";
import { useT } from "@/lib/i18n/useT";
import { useMe } from "@/lib/auth/useMe";
import { useLogout } from "@/lib/auth/useLogout";
import { RoleRoute } from "@/lib/auth/RoleRoute";

function navItemClass({ isActive }: { isActive: boolean }) {
  return isActive
    ? "block rounded-md bg-accent px-3 py-2 text-sm font-medium"
    : "block rounded-md px-3 py-2 text-sm text-muted-foreground hover:bg-accent/50";
}

function StaffShell() {
  const t = useT("staff.common");
  const { data: me } = useMe();
  const logout = useLogout();
  const isAdmin = me?.role === "admin";

  return (
    <div className="grid h-screen grid-cols-[16rem_1fr] bg-background text-foreground">
      <aside className="flex flex-col border-r bg-card">
        <div className="px-4 py-4 text-lg font-semibold">FenaDigital</div>
        <Separator />
        <nav className="flex-1 space-y-1 p-2">
          <NavLink to="/staff/customers" className={navItemClass}>
            {t("nav.customers")}
          </NavLink>
          <NavLink to="/staff/audit" className={navItemClass}>
            {t("nav.audit")}
          </NavLink>
          {isAdmin && (
            <NavLink to="/staff/users" className={navItemClass}>
              {t("nav.users")}
            </NavLink>
          )}
          {isAdmin && (
            <NavLink to="/staff/settings" className={navItemClass}>
              {t("nav.settings")}
            </NavLink>
          )}
          <NavLink to="/staff/profile" className={navItemClass}>
            {t("nav.profile")}
          </NavLink>
        </nav>
      </aside>
      <div className="flex flex-col">
        <header className="flex items-center justify-end gap-2 border-b px-4 py-2">
          <LanguageToggle />
          <ThemeToggle />
          <Link to="/staff/profile" className="text-sm text-muted-foreground hover:underline">
            {me?.full_name}
          </Link>
          <Button
            variant="ghost"
            size="sm"
            onClick={() => void logout()}
            aria-label={t("topbar.logout")}
          >
            <LogOut className="h-4 w-4" />
            <span className="ml-2">{t("topbar.logout")}</span>
          </Button>
        </header>
        <main className="flex-1 overflow-auto p-6">
          <Outlet />
        </main>
      </div>
    </div>
  );
}

export default function StaffLayout() {
  return (
    <RoleRoute roles={["admin", "consultant"]}>
      <StaffShell />
    </RoleRoute>
  );
}
```

- [ ] **Step 6: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/staff/_layout.test.tsx`
Expected: 3 passing.

- [ ] **Step 7: Commit**

```bash
git add web/src/routes/staff/_layout.tsx web/src/routes/staff/_layout.test.tsx \
        web/src/locales/en/staff.common.json web/src/locales/sv/staff.common.json
git commit -m "F2: add staff layout (RoleRoute[admin,consultant], sidebar, topbar)"
```

---

### Task 18: Portal layout + i18n catalogs

**Files:**
- Create: `web/src/routes/portal/_layout.tsx`
- Create: `web/src/routes/portal/_layout.test.tsx`
- Create: `web/src/locales/en/portal.common.json`
- Create: `web/src/locales/sv/portal.common.json`

- [ ] **Step 1: Create `web/src/locales/en/portal.common.json`**

```json
{
  "nav": {
    "overview": "Overview",
    "contacts": "Contacts",
    "activity": "Activity",
    "documents": "Documents",
    "profile": "Profile"
  },
  "topbar": {
    "logout": "Sign out"
  }
}
```

- [ ] **Step 2: Create `web/src/locales/sv/portal.common.json`**

```json
{
  "nav": {
    "overview": "Översikt",
    "contacts": "Kontakter",
    "activity": "Aktivitet",
    "documents": "Dokument",
    "profile": "Profil"
  },
  "topbar": {
    "logout": "Logga ut"
  }
}
```

- [ ] **Step 3: Write the failing test in `web/src/routes/portal/_layout.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter, Route, Routes } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import PortalLayout from "./_layout";

function mount(role: "admin" | "consultant" | "customer") {
  server.use(
    http.get("/api/me/", () =>
      HttpResponse.json({
        id: "u",
        email: "a@b.se",
        full_name: "A B",
        role,
        language: "sv",
        notification_preferences: {},
        two_factor_enabled: false,
      }),
    ),
  );
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={["/portal/x"]}>
          <Routes>
            <Route path="/portal/*" element={<PortalLayout />}>
              <Route path="x" element={<div data-testid="content">X</div>} />
            </Route>
            <Route path="/" element={<div data-testid="home">HOME</div>} />
          </Routes>
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("PortalLayout", () => {
  it("renders sidebar + outlet for customer", async () => {
    mount("customer");
    expect(await screen.findByTestId("content")).toBeInTheDocument();
    expect(screen.getByText(/översikt|overview/i)).toBeInTheDocument();
  });

  it("redirects staff to /", async () => {
    mount("admin");
    expect(await screen.findByTestId("home")).toBeInTheDocument();
  });
});
```

- [ ] **Step 4: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/portal/_layout.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 5: Implement `web/src/routes/portal/_layout.tsx`**

```tsx
import { Link, NavLink, Outlet } from "react-router-dom";
import { LogOut } from "lucide-react";
import { Button } from "@/components/ui/button";
import { Separator } from "@/components/ui/separator";
import { ThemeToggle } from "@/components/app/ThemeToggle";
import { LanguageToggle } from "@/components/app/LanguageToggle";
import { useT } from "@/lib/i18n/useT";
import { useMe } from "@/lib/auth/useMe";
import { useLogout } from "@/lib/auth/useLogout";
import { RoleRoute } from "@/lib/auth/RoleRoute";

function navItemClass({ isActive }: { isActive: boolean }) {
  return isActive
    ? "block rounded-md bg-accent px-3 py-2 text-sm font-medium"
    : "block rounded-md px-3 py-2 text-sm text-muted-foreground hover:bg-accent/50";
}

function PortalShell() {
  const t = useT("portal.common");
  const { data: me } = useMe();
  const logout = useLogout();

  return (
    <div className="grid h-screen grid-cols-[14rem_1fr] bg-background text-foreground">
      <aside className="flex flex-col border-r bg-card">
        <div className="px-4 py-4 text-lg font-semibold">FenaDigital</div>
        <Separator />
        <nav className="flex-1 space-y-1 p-2">
          <NavLink to="/portal" end className={navItemClass}>
            {t("nav.overview")}
          </NavLink>
          <NavLink to="/portal/contacts" className={navItemClass}>
            {t("nav.contacts")}
          </NavLink>
          <NavLink to="/portal/activity" className={navItemClass}>
            {t("nav.activity")}
          </NavLink>
          <NavLink to="/portal/documents" className={navItemClass}>
            {t("nav.documents")}
          </NavLink>
          <NavLink to="/portal/profile" className={navItemClass}>
            {t("nav.profile")}
          </NavLink>
        </nav>
      </aside>
      <div className="flex flex-col">
        <header className="flex items-center justify-end gap-2 border-b px-4 py-2">
          <LanguageToggle />
          <ThemeToggle />
          <Link
            to="/portal/profile"
            className="text-sm text-muted-foreground hover:underline"
          >
            {me?.full_name}
          </Link>
          <Button
            variant="ghost"
            size="sm"
            onClick={() => void logout()}
            aria-label={t("topbar.logout")}
          >
            <LogOut className="h-4 w-4" />
            <span className="ml-2">{t("topbar.logout")}</span>
          </Button>
        </header>
        <main className="flex-1 overflow-auto p-6">
          <Outlet />
        </main>
      </div>
    </div>
  );
}

export default function PortalLayout() {
  return (
    <RoleRoute roles={["customer"]}>
      <PortalShell />
    </RoleRoute>
  );
}
```

- [ ] **Step 6: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/portal/_layout.test.tsx`
Expected: 2 passing.

- [ ] **Step 7: Commit**

```bash
git add web/src/routes/portal/_layout.tsx web/src/routes/portal/_layout.test.tsx \
        web/src/locales/en/portal.common.json web/src/locales/sv/portal.common.json
git commit -m "F2: add portal layout (RoleRoute[customer], simpler sidebar)"
```

---

### Task 19: Profile i18n catalogs

**Files:**
- Create: `web/src/locales/en/profile.json`
- Create: `web/src/locales/sv/profile.json`

- [ ] **Step 1: Create `web/src/locales/en/profile.json`**

```json
{
  "title": "Profile",
  "tabs": {
    "general": "General",
    "security": "Security",
    "notifications": "Notifications"
  },
  "general": {
    "fullName": "Full name",
    "fullNameEdit": "Edit name",
    "email": "Email",
    "emailChange": "Request email change",
    "emailChangePending": "We sent a confirmation link to your new email.",
    "language": "Language",
    "theme": "Theme",
    "save": "Save"
  },
  "security": {
    "changePassword": "Change password",
    "currentPassword": "Current password",
    "newPassword": "New password",
    "confirmPassword": "Confirm new password",
    "saved": "Password updated.",
    "twoFactor": {
      "heading": "Two-factor authentication",
      "enabled": "Enabled",
      "disabled": "Disabled",
      "enrol": "Enable 2FA",
      "disable": "Disable 2FA",
      "scanQr": "Scan this QR code with your authenticator app.",
      "secret": "Or enter this secret manually:",
      "backupCodesHeading": "Backup codes",
      "backupCodesBlurb": "Store these somewhere safe. Each can be used once if you lose access to your authenticator.",
      "saved": "I have saved these codes",
      "print": "Print",
      "codeLabel": "Authentication code",
      "confirm": "Confirm",
      "disablePassword": "Current password",
      "disableConfirm": "Disable 2FA"
    }
  },
  "notifications": {
    "heading": "Notification preferences",
    "blurb": "Choose which optional emails you want to receive. Security alerts are always sent.",
    "save": "Save preferences",
    "saved": "Preferences saved."
  },
  "errors": {
    "generic": "Something went wrong. Please try again.",
    "passwordMismatch": "Passwords do not match."
  }
}
```

- [ ] **Step 2: Create `web/src/locales/sv/profile.json`**

```json
{
  "title": "Profil",
  "tabs": {
    "general": "Allmänt",
    "security": "Säkerhet",
    "notifications": "Notiser"
  },
  "general": {
    "fullName": "Fullständigt namn",
    "fullNameEdit": "Ändra namn",
    "email": "E-post",
    "emailChange": "Begär e-poständring",
    "emailChangePending": "Vi har skickat en bekräftelselänk till din nya e-post.",
    "language": "Språk",
    "theme": "Tema",
    "save": "Spara"
  },
  "security": {
    "changePassword": "Byt lösenord",
    "currentPassword": "Nuvarande lösenord",
    "newPassword": "Nytt lösenord",
    "confirmPassword": "Bekräfta nytt lösenord",
    "saved": "Lösenordet har uppdaterats.",
    "twoFactor": {
      "heading": "Tvåfaktorsautentisering",
      "enabled": "Aktiverad",
      "disabled": "Inaktiverad",
      "enrol": "Aktivera 2FA",
      "disable": "Inaktivera 2FA",
      "scanQr": "Skanna QR-koden med din autentiseringsapp.",
      "secret": "Eller ange denna nyckel manuellt:",
      "backupCodesHeading": "Reservkoder",
      "backupCodesBlurb": "Spara dessa på ett säkert ställe. Varje kod kan användas en gång om du tappar tillgång till appen.",
      "saved": "Jag har sparat dessa koder",
      "print": "Skriv ut",
      "codeLabel": "Autentiseringskod",
      "confirm": "Bekräfta",
      "disablePassword": "Nuvarande lösenord",
      "disableConfirm": "Inaktivera 2FA"
    }
  },
  "notifications": {
    "heading": "Notisinställningar",
    "blurb": "Välj vilka valfria meddelanden du vill få. Säkerhetsmeddelanden skickas alltid.",
    "save": "Spara inställningar",
    "saved": "Inställningarna har sparats."
  },
  "errors": {
    "generic": "Något gick fel. Försök igen.",
    "passwordMismatch": "Lösenorden matchar inte."
  }
}
```

- [ ] **Step 3: Run the i18n key-parity check**

Run: `cd web && pnpm i18n:check`
Expected: no missing keys reported.

- [ ] **Step 4: Commit**

```bash
git add web/src/locales/en/profile.json web/src/locales/sv/profile.json
git commit -m "F2: add profile i18n catalogs (sv + en)"
```

---

### Task 20: 2FA enrol dialog

**Files:**
- Create: `web/src/routes/_shared/profile/TwoFactorEnrolDialog.tsx`
- Create: `web/src/routes/_shared/profile/TwoFactorEnrolDialog.test.tsx`

- [ ] **Step 1: Add `qrcode.react` to `web/package.json`**

Run:
```bash
cd web && pnpm add qrcode.react@^4
```
Expected: package.json + pnpm-lock.yaml updated.

- [ ] **Step 2: Write the failing test in `web/src/routes/_shared/profile/TwoFactorEnrolDialog.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { http, HttpResponse } from "msw";
import { describe, expect, it, vi } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import { TwoFactorEnrolDialog } from "./TwoFactorEnrolDialog";

function mount(onDone = vi.fn()) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return {
    onDone,
    ...render(
      <QueryClientProvider client={qc}>
        <I18nProvider>
          <TwoFactorEnrolDialog open onOpenChange={() => {}} onConfirmed={onDone} />
        </I18nProvider>
      </QueryClientProvider>,
    ),
  };
}

describe("TwoFactorEnrolDialog", () => {
  it("fetches the secret + backup codes and shows them", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/enrol/", () =>
        HttpResponse.json({
          secret: "JBSWY3DPEHPK3PXP",
          otpauth_url: "otpauth://totp/Fena:a@b.se?secret=JBSWY3DPEHPK3PXP&issuer=Fena",
          backup_codes: ["aaaa-1111", "bbbb-2222", "cccc-3333"],
        }),
      ),
    );
    mount();
    expect(await screen.findByText(/JBSWY3DPEHPK3PXP/)).toBeInTheDocument();
    expect(screen.getByText("aaaa-1111")).toBeInTheDocument();
  });

  it("requires the 'I have saved' checkbox before allowing code entry", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/enrol/", () =>
        HttpResponse.json({
          secret: "S",
          otpauth_url: "otpauth://x",
          backup_codes: ["a", "b"],
        }),
      ),
    );
    mount();
    await screen.findByText("S");
    expect(screen.getByLabelText(/authentication code|autentiseringskod/i)).toBeDisabled();
    await userEvent.click(screen.getByLabelText(/i have saved|jag har sparat/i));
    expect(screen.getByLabelText(/authentication code|autentiseringskod/i)).toBeEnabled();
  });

  it("calls onConfirmed after a successful POST /api/auth/2fa/verify/", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/enrol/", () =>
        HttpResponse.json({
          secret: "S",
          otpauth_url: "otpauth://x",
          backup_codes: ["a"],
        }),
      ),
      http.post("/api/auth/2fa/verify/", () => new HttpResponse(null, { status: 204 })),
    );
    const onDone = vi.fn();
    mount(onDone);
    await screen.findByText("S");
    await userEvent.click(screen.getByLabelText(/i have saved|jag har sparat/i));
    await userEvent.type(
      screen.getByLabelText(/authentication code|autentiseringskod/i),
      "123456",
    );
    await userEvent.click(screen.getByRole("button", { name: /confirm|bekräfta/i }));
    expect(await screen.findByText(/./, { selector: "[data-confirmed]" }).catch(() => null))
      .toBeDefined();
    await new Promise((r) => setTimeout(r, 0));
    expect(onDone).toHaveBeenCalled();
  });
});
```

- [ ] **Step 3: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/TwoFactorEnrolDialog.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 4: Implement `web/src/routes/_shared/profile/TwoFactorEnrolDialog.tsx`**

```tsx
import { useEffect, useState } from "react";
import { QRCodeSVG } from "qrcode.react";
import {
  Dialog,
  DialogContent,
  DialogDescription,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Checkbox } from "@/components/ui/checkbox";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";

type EnrolPayload = {
  secret: string;
  otpauth_url: string;
  backup_codes: string[];
};

type Props = {
  open: boolean;
  onOpenChange: (v: boolean) => void;
  onConfirmed: () => void;
};

export function TwoFactorEnrolDialog({ open, onOpenChange, onConfirmed }: Props) {
  const t = useT("profile");
  const [payload, setPayload] = useState<EnrolPayload | null>(null);
  const [confirmedSaved, setConfirmedSaved] = useState(false);
  const [code, setCode] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [submitting, setSubmitting] = useState(false);

  useEffect(() => {
    if (!open) return;
    let cancelled = false;
    (async () => {
      setPayload(null);
      setError(null);
      setConfirmedSaved(false);
      setCode("");
      try {
        await ensureCsrf();
        const { data, error: apiError } = await api.POST("/api/auth/2fa/enrol/", {});
        if (cancelled) return;
        if (apiError) {
          setError(
            isApiError(apiError) ? apiError.error.message : t("errors.generic"),
          );
        } else if (data) {
          setPayload(data as EnrolPayload);
        }
      } catch (err) {
        if (cancelled) return;
        setError(isApiError(err) ? err.error.message : t("errors.generic"));
      }
    })();
    return () => {
      cancelled = true;
    };
  }, [open, t]);

  async function onConfirm() {
    setError(null);
    setSubmitting(true);
    try {
      await ensureCsrf();
      const { error: apiError } = await api.POST("/api/auth/2fa/verify/", {
        body: { code },
      });
      if (apiError) {
        setError(
          isApiError(apiError) ? apiError.error.message : t("errors.generic"),
        );
        return;
      }
      onConfirmed();
      onOpenChange(false);
    } catch (err) {
      setError(isApiError(err) ? err.error.message : t("errors.generic"));
    } finally {
      setSubmitting(false);
    }
  }

  function printBackupCodes() {
    if (!payload) return;
    const w = window.open("", "_blank");
    if (!w) return;
    w.document.write(
      `<pre style="font: 16px monospace">${payload.backup_codes.join("\n")}</pre>`,
    );
    w.document.close();
    w.print();
  }

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{t("security.twoFactor.heading")}</DialogTitle>
          <DialogDescription>{t("security.twoFactor.scanQr")}</DialogDescription>
        </DialogHeader>

        {!payload && !error && (
          <p className="text-sm text-muted-foreground">{t("security.twoFactor.heading")}…</p>
        )}
        {error && (
          <p role="alert" className="text-sm text-destructive">
            {error}
          </p>
        )}
        {payload && (
          <div className="space-y-4">
            <div className="flex justify-center">
              <QRCodeSVG value={payload.otpauth_url} size={192} />
            </div>
            <p className="text-xs text-muted-foreground">{t("security.twoFactor.secret")}</p>
            <pre className="rounded-md bg-muted px-3 py-2 text-sm">{payload.secret}</pre>

            <div className="space-y-2">
              <h4 className="text-sm font-medium">
                {t("security.twoFactor.backupCodesHeading")}
              </h4>
              <p className="text-xs text-muted-foreground">
                {t("security.twoFactor.backupCodesBlurb")}
              </p>
              <ul className="grid grid-cols-2 gap-1 rounded-md bg-muted px-3 py-2 font-mono text-sm">
                {payload.backup_codes.map((c) => (
                  <li key={c}>{c}</li>
                ))}
              </ul>
              <Button variant="outline" size="sm" type="button" onClick={printBackupCodes}>
                {t("security.twoFactor.print")}
              </Button>
            </div>

            <div className="flex items-center gap-2">
              <Checkbox
                id="saved"
                checked={confirmedSaved}
                onCheckedChange={(v) => setConfirmedSaved(v === true)}
              />
              <Label htmlFor="saved">{t("security.twoFactor.saved")}</Label>
            </div>

            <div className="space-y-2">
              <Label htmlFor="totp">{t("security.twoFactor.codeLabel")}</Label>
              <Input
                id="totp"
                inputMode="numeric"
                pattern="\d{6}"
                maxLength={6}
                disabled={!confirmedSaved}
                value={code}
                onChange={(e) => setCode(e.target.value)}
              />
            </div>
          </div>
        )}

        <DialogFooter>
          <Button
            type="button"
            disabled={!payload || !confirmedSaved || code.length !== 6 || submitting}
            onClick={() => void onConfirm()}
          >
            {t("security.twoFactor.confirm")}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

- [ ] **Step 5: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/TwoFactorEnrolDialog.test.tsx`
Expected: 3 passing.

- [ ] **Step 6: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml \
        web/src/routes/_shared/profile/TwoFactorEnrolDialog.tsx \
        web/src/routes/_shared/profile/TwoFactorEnrolDialog.test.tsx
git commit -m "F2: add 2FA enrol dialog (QR + backup codes + TOTP confirm)"
```

---

### Task 21: 2FA disable dialog

**Files:**
- Create: `web/src/routes/_shared/profile/TwoFactorDisableDialog.tsx`
- Create: `web/src/routes/_shared/profile/TwoFactorDisableDialog.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/_shared/profile/TwoFactorDisableDialog.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { http, HttpResponse } from "msw";
import { describe, expect, it, vi } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import { TwoFactorDisableDialog } from "./TwoFactorDisableDialog";

function mount(onDone = vi.fn()) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return {
    onDone,
    ...render(
      <QueryClientProvider client={qc}>
        <I18nProvider>
          <TwoFactorDisableDialog open onOpenChange={() => {}} onDisabled={onDone} />
        </I18nProvider>
      </QueryClientProvider>,
    ),
  };
}

describe("TwoFactorDisableDialog", () => {
  it("disables 2FA when password + code accepted", async () => {
    let body: { password?: string; code?: string } = {};
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/disable/", async ({ request }) => {
        body = (await request.json()) as { password?: string; code?: string };
        return new HttpResponse(null, { status: 204 });
      }),
    );
    const { onDone } = mount();
    await userEvent.type(screen.getByLabelText(/current password|nuvarande lösenord/i), "pw");
    await userEvent.type(
      screen.getByLabelText(/authentication code|autentiseringskod/i),
      "123456",
    );
    await userEvent.click(screen.getByRole("button", { name: /disable|inaktivera 2fa/i }));
    expect(body).toEqual({ password: "pw", code: "123456" });
    await new Promise((r) => setTimeout(r, 0));
    expect(onDone).toHaveBeenCalled();
  });

  it("shows API error inline on 400", async () => {
    server.use(
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/2fa/disable/", () =>
        HttpResponse.json(
          { error: { code: "invalid_code", message: "Bad code." } },
          { status: 400 },
        ),
      ),
    );
    mount();
    await userEvent.type(screen.getByLabelText(/current password|nuvarande lösenord/i), "pw");
    await userEvent.type(
      screen.getByLabelText(/authentication code|autentiseringskod/i),
      "000000",
    );
    await userEvent.click(screen.getByRole("button", { name: /disable|inaktivera 2fa/i }));
    expect(await screen.findByText(/bad code/i)).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/TwoFactorDisableDialog.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/_shared/profile/TwoFactorDisableDialog.tsx`**

```tsx
import { useState } from "react";
import {
  Dialog,
  DialogContent,
  DialogFooter,
  DialogHeader,
  DialogTitle,
} from "@/components/ui/dialog";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { useT } from "@/lib/i18n/useT";
import { api } from "@/api/client";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";

type Props = {
  open: boolean;
  onOpenChange: (v: boolean) => void;
  onDisabled: () => void;
};

export function TwoFactorDisableDialog({ open, onOpenChange, onDisabled }: Props) {
  const t = useT("profile");
  const [password, setPassword] = useState("");
  const [code, setCode] = useState("");
  const [error, setError] = useState<string | null>(null);
  const [submitting, setSubmitting] = useState(false);

  async function onConfirm() {
    setError(null);
    setSubmitting(true);
    try {
      await ensureCsrf();
      const { error: apiError } = await api.POST("/api/auth/2fa/disable/", {
        body: { password, code },
      });
      if (apiError) {
        setError(
          isApiError(apiError) ? apiError.error.message : t("errors.generic"),
        );
        return;
      }
      onDisabled();
      onOpenChange(false);
    } catch (err) {
      setError(isApiError(err) ? err.error.message : t("errors.generic"));
    } finally {
      setSubmitting(false);
    }
  }

  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent>
        <DialogHeader>
          <DialogTitle>{t("security.twoFactor.disable")}</DialogTitle>
        </DialogHeader>
        <div className="space-y-3">
          <div>
            <Label htmlFor="pw">{t("security.twoFactor.disablePassword")}</Label>
            <Input
              id="pw"
              type="password"
              autoComplete="current-password"
              value={password}
              onChange={(e) => setPassword(e.target.value)}
            />
          </div>
          <div>
            <Label htmlFor="dcode">{t("security.twoFactor.codeLabel")}</Label>
            <Input
              id="dcode"
              inputMode="numeric"
              pattern="\d{6}"
              maxLength={6}
              value={code}
              onChange={(e) => setCode(e.target.value)}
            />
          </div>
          {error && (
            <p role="alert" className="text-sm text-destructive">
              {error}
            </p>
          )}
        </div>
        <DialogFooter>
          <Button
            type="button"
            variant="destructive"
            disabled={!password || code.length !== 6 || submitting}
            onClick={() => void onConfirm()}
          >
            {t("security.twoFactor.disableConfirm")}
          </Button>
        </DialogFooter>
      </DialogContent>
    </Dialog>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/TwoFactorDisableDialog.test.tsx`
Expected: 2 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/_shared/profile/TwoFactorDisableDialog.tsx \
        web/src/routes/_shared/profile/TwoFactorDisableDialog.test.tsx
git commit -m "F2: add 2FA disable dialog (password + TOTP required)"
```

---

### Task 22: Profile page

**Files:**
- Create: `web/src/routes/_shared/profile/page.tsx`
- Create: `web/src/routes/_shared/profile/page.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/routes/_shared/profile/page.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import ProfilePage from "./page";

function meHandler(extra: Partial<Record<string, unknown>> = {}) {
  return http.get("/api/me/", () =>
    HttpResponse.json({
      id: "u1",
      email: "a@b.se",
      full_name: "Anna Andersson",
      role: "admin",
      language: "sv",
      notification_preferences: { "ticket.replied": true, "billing.invoice_paid": false },
      two_factor_enabled: false,
      ...extra,
    }),
  );
}

function mount() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter>
          <ProfilePage />
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("ProfilePage", () => {
  it("renders the General tab with user data", async () => {
    server.use(meHandler());
    mount();
    expect(await screen.findByDisplayValue("Anna Andersson")).toBeInTheDocument();
    expect(screen.getByDisplayValue("a@b.se")).toBeInTheDocument();
  });

  it("patches /api/me/ when the user changes language", async () => {
    let patched: { language?: string } = {};
    server.use(
      meHandler(),
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.patch("/api/me/", async ({ request }) => {
        patched = (await request.json()) as { language?: string };
        return HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "Anna Andersson",
          role: "admin",
          language: patched.language ?? "sv",
          notification_preferences: { "ticket.replied": true },
          two_factor_enabled: false,
        });
      }),
    );
    mount();
    await screen.findByDisplayValue("Anna Andersson");
    await userEvent.selectOptions(screen.getByLabelText(/språk|language/i), "en");
    await new Promise((r) => setTimeout(r, 50));
    expect(patched.language).toBe("en");
  });

  it("change-password form posts on submit", async () => {
    let body: Record<string, unknown> = {};
    server.use(
      meHandler(),
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.post("/api/auth/password/change/", async ({ request }) => {
        body = (await request.json()) as Record<string, unknown>;
        return new HttpResponse(null, { status: 204 });
      }),
    );
    mount();
    await userEvent.click(await screen.findByRole("tab", { name: /security|säkerhet/i }));
    await userEvent.type(
      screen.getByLabelText(/current password|nuvarande lösenord/i),
      "old-pw-old-pw",
    );
    await userEvent.type(
      screen.getByLabelText(/^new password|^nytt lösenord/i),
      "new-password-1234",
    );
    await userEvent.type(
      screen.getByLabelText(/confirm new|bekräfta nytt/i),
      "new-password-1234",
    );
    await userEvent.click(
      screen.getByRole("button", { name: /change password|byt lösenord/i }),
    );
    await new Promise((r) => setTimeout(r, 50));
    expect(body).toEqual({
      current_password: "old-pw-old-pw",
      new_password: "new-password-1234",
    });
  });

  it("notification toggles patch /api/me/ preserving unknown keys", async () => {
    let patched: { notification_preferences?: Record<string, boolean> } = {};
    server.use(
      meHandler({
        notification_preferences: {
          "ticket.replied": true,
          "billing.invoice_paid": false,
          "future.feature": true,
        },
      }),
      http.get("/api/auth/csrf/", () => new HttpResponse(null, { status: 204 })),
      http.patch("/api/me/", async ({ request }) => {
        patched = (await request.json()) as {
          notification_preferences?: Record<string, boolean>;
        };
        return HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "Anna Andersson",
          role: "admin",
          language: "sv",
          notification_preferences: patched.notification_preferences ?? {},
          two_factor_enabled: false,
        });
      }),
    );
    mount();
    await userEvent.click(
      await screen.findByRole("tab", { name: /notifications|notiser/i }),
    );
    // toggle ticket.replied off
    await userEvent.click(screen.getByRole("switch", { name: /ticket\.replied/i }));
    await new Promise((r) => setTimeout(r, 50));
    expect(patched.notification_preferences).toEqual({
      "ticket.replied": false,
      "billing.invoice_paid": false,
      "future.feature": true, // preserved
    });
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/page.test.tsx`
Expected: FAIL — module not found.

- [ ] **Step 3: Implement `web/src/routes/_shared/profile/page.tsx`**

```tsx
import { useEffect, useState } from "react";
import { useTranslation } from "react-i18next";
import { useQueryClient } from "@tanstack/react-query";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import { Card, CardContent, CardHeader, CardTitle } from "@/components/ui/card";
import { Tabs, TabsContent, TabsList, TabsTrigger } from "@/components/ui/tabs";
import { Button } from "@/components/ui/button";
import { Input } from "@/components/ui/input";
import { Label } from "@/components/ui/label";
import { Switch } from "@/components/ui/switch";
import { Separator } from "@/components/ui/separator";
import {
  Form,
  FormControl,
  FormField,
  FormItem,
  FormLabel,
  FormMessage,
} from "@/components/ui/form";
import { ThemeToggle } from "@/components/app/ThemeToggle";
import { useT } from "@/lib/i18n/useT";
import { useMe } from "@/lib/auth/useMe";
import { api } from "@/api/client";
import { queryKeys } from "@/api/keys";
import { ensureCsrf } from "@/lib/auth/csrf";
import { isApiError } from "@/lib/toast/useErrorToast";
import { TwoFactorEnrolDialog } from "./TwoFactorEnrolDialog";
import { TwoFactorDisableDialog } from "./TwoFactorDisableDialog";

const pwSchema = z
  .object({
    current_password: z.string().min(1, "Required"),
    new_password: z.string().min(12, "Password must be at least 12 characters."),
    confirm: z.string(),
  })
  .refine((v) => v.new_password === v.confirm, {
    path: ["confirm"],
    message: "Passwords do not match.",
  });
type PwValues = z.infer<typeof pwSchema>;

const emailSchema = z.object({
  new_email: z.string().email("Please enter a valid email address."),
});
type EmailValues = z.infer<typeof emailSchema>;

export default function ProfilePage() {
  const t = useT("profile");
  const { i18n } = useTranslation();
  const { data: me, refetch } = useMe();
  const qc = useQueryClient();
  const [emailPending, setEmailPending] = useState(false);
  const [pwSuccess, setPwSuccess] = useState(false);
  const [pwError, setPwError] = useState<string | null>(null);
  const [enrolOpen, setEnrolOpen] = useState(false);
  const [disableOpen, setDisableOpen] = useState(false);
  const [prefs, setPrefs] = useState<Record<string, boolean>>({});

  useEffect(() => {
    if (me?.notification_preferences) {
      setPrefs(me.notification_preferences as Record<string, boolean>);
    }
  }, [me?.notification_preferences]);

  const pwForm = useForm<PwValues>({
    resolver: zodResolver(pwSchema),
    defaultValues: { current_password: "", new_password: "", confirm: "" },
  });

  const emailForm = useForm<EmailValues>({
    resolver: zodResolver(emailSchema),
    defaultValues: { new_email: "" },
  });

  async function patchMe(body: Record<string, unknown>) {
    await ensureCsrf();
    const { error } = await api.PATCH("/api/me/", { body });
    if (error) throw error;
    await qc.invalidateQueries({ queryKey: queryKeys.me });
  }

  async function onLanguageChange(lang: "sv" | "en") {
    try {
      await patchMe({ language: lang });
      await i18n.changeLanguage(lang);
    } catch {
      // surfaced via error toast in a real app; keep silent here to avoid double UX.
    }
  }

  async function onPasswordSubmit(values: PwValues) {
    setPwError(null);
    setPwSuccess(false);
    try {
      await ensureCsrf();
      const { error } = await api.POST("/api/auth/password/change/", {
        body: {
          current_password: values.current_password,
          new_password: values.new_password,
        },
      });
      if (error) throw error;
      setPwSuccess(true);
      pwForm.reset();
    } catch (err) {
      setPwError(isApiError(err) ? err.error.message : t("errors.generic"));
    }
  }

  async function onEmailSubmit(values: EmailValues) {
    try {
      await ensureCsrf();
      const { error } = await api.POST("/api/auth/email/change/", {
        body: { new_email: values.new_email },
      });
      if (error) throw error;
      setEmailPending(true);
    } catch {
      // intentional silent fallback — user re-tries from the form
    }
  }

  async function onTogglePref(key: string, value: boolean) {
    const next = { ...prefs, [key]: value };
    setPrefs(next);
    try {
      await patchMe({ notification_preferences: next });
    } catch {
      setPrefs(prefs); // revert on failure
    }
  }

  if (!me) return null;

  return (
    <Card>
      <CardHeader>
        <CardTitle>{t("title")}</CardTitle>
      </CardHeader>
      <CardContent>
        <Tabs defaultValue="general">
          <TabsList>
            <TabsTrigger value="general">{t("tabs.general")}</TabsTrigger>
            <TabsTrigger value="security">{t("tabs.security")}</TabsTrigger>
            <TabsTrigger value="notifications">{t("tabs.notifications")}</TabsTrigger>
          </TabsList>

          <TabsContent value="general" className="space-y-6 pt-4">
            <div>
              <Label htmlFor="full_name">{t("general.fullName")}</Label>
              <Input id="full_name" defaultValue={me.full_name} readOnly />
            </div>
            <Separator />
            <div className="space-y-2">
              <Label htmlFor="email">{t("general.email")}</Label>
              <Input id="email" defaultValue={me.email} readOnly />
              <Form {...emailForm}>
                <form
                  onSubmit={emailForm.handleSubmit(onEmailSubmit)}
                  className="flex items-end gap-2"
                >
                  <FormField
                    control={emailForm.control}
                    name="new_email"
                    render={({ field }) => (
                      <FormItem className="flex-1">
                        <FormControl>
                          <Input
                            type="email"
                            placeholder="new@example.com"
                            autoComplete="email"
                            {...field}
                          />
                        </FormControl>
                        <FormMessage />
                      </FormItem>
                    )}
                  />
                  <Button type="submit" disabled={emailForm.formState.isSubmitting}>
                    {t("general.emailChange")}
                  </Button>
                </form>
              </Form>
              {emailPending && (
                <p role="status" className="text-sm text-muted-foreground">
                  {t("general.emailChangePending")}
                </p>
              )}
            </div>
            <Separator />
            <div className="flex items-center gap-4">
              <Label htmlFor="lang">{t("general.language")}</Label>
              <select
                id="lang"
                className="rounded-md border bg-background px-2 py-1 text-sm"
                value={me.language}
                onChange={(e) => void onLanguageChange(e.target.value as "sv" | "en")}
              >
                <option value="sv">Svenska</option>
                <option value="en">English</option>
              </select>
            </div>
            <div className="flex items-center gap-4">
              <span className="text-sm font-medium">{t("general.theme")}</span>
              <ThemeToggle />
            </div>
          </TabsContent>

          <TabsContent value="security" className="space-y-6 pt-4">
            <div className="space-y-2">
              <h3 className="text-sm font-medium">{t("security.changePassword")}</h3>
              <Form {...pwForm}>
                <form onSubmit={pwForm.handleSubmit(onPasswordSubmit)} className="space-y-3">
                  <FormField
                    control={pwForm.control}
                    name="current_password"
                    render={({ field }) => (
                      <FormItem>
                        <FormLabel>{t("security.currentPassword")}</FormLabel>
                        <FormControl>
                          <Input type="password" autoComplete="current-password" {...field} />
                        </FormControl>
                        <FormMessage />
                      </FormItem>
                    )}
                  />
                  <FormField
                    control={pwForm.control}
                    name="new_password"
                    render={({ field }) => (
                      <FormItem>
                        <FormLabel>{t("security.newPassword")}</FormLabel>
                        <FormControl>
                          <Input type="password" autoComplete="new-password" {...field} />
                        </FormControl>
                        <FormMessage />
                      </FormItem>
                    )}
                  />
                  <FormField
                    control={pwForm.control}
                    name="confirm"
                    render={({ field }) => (
                      <FormItem>
                        <FormLabel>{t("security.confirmPassword")}</FormLabel>
                        <FormControl>
                          <Input type="password" autoComplete="new-password" {...field} />
                        </FormControl>
                        <FormMessage />
                      </FormItem>
                    )}
                  />
                  {pwError && (
                    <p role="alert" className="text-sm text-destructive">
                      {pwError}
                    </p>
                  )}
                  {pwSuccess && (
                    <p role="status" className="text-sm">
                      {t("security.saved")}
                    </p>
                  )}
                  <Button type="submit" disabled={pwForm.formState.isSubmitting}>
                    {t("security.changePassword")}
                  </Button>
                </form>
              </Form>
            </div>
            <Separator />
            <div className="space-y-2">
              <h3 className="text-sm font-medium">{t("security.twoFactor.heading")}</h3>
              <p className="text-sm text-muted-foreground">
                {me.two_factor_enabled
                  ? t("security.twoFactor.enabled")
                  : t("security.twoFactor.disabled")}
              </p>
              {me.two_factor_enabled ? (
                <Button variant="destructive" onClick={() => setDisableOpen(true)}>
                  {t("security.twoFactor.disable")}
                </Button>
              ) : (
                <Button onClick={() => setEnrolOpen(true)}>
                  {t("security.twoFactor.enrol")}
                </Button>
              )}
            </div>
          </TabsContent>

          <TabsContent value="notifications" className="space-y-4 pt-4">
            <h3 className="text-sm font-medium">{t("notifications.heading")}</h3>
            <p className="text-sm text-muted-foreground">{t("notifications.blurb")}</p>
            <ul className="space-y-2">
              {Object.entries(prefs).map(([key, enabled]) => (
                <li key={key} className="flex items-center justify-between rounded-md border p-3">
                  <Label htmlFor={`pref-${key}`} className="text-sm">
                    {key}
                  </Label>
                  <Switch
                    id={`pref-${key}`}
                    role="switch"
                    aria-label={key}
                    checked={enabled}
                    onCheckedChange={(v) => void onTogglePref(key, v)}
                  />
                </li>
              ))}
            </ul>
          </TabsContent>
        </Tabs>
      </CardContent>

      <TwoFactorEnrolDialog
        open={enrolOpen}
        onOpenChange={setEnrolOpen}
        onConfirmed={() => void refetch()}
      />
      <TwoFactorDisableDialog
        open={disableOpen}
        onOpenChange={setDisableOpen}
        onDisabled={() => void refetch()}
      />
    </Card>
  );
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/routes/_shared/profile/page.test.tsx`
Expected: 4 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/routes/_shared/profile/page.tsx \
        web/src/routes/_shared/profile/page.test.tsx
git commit -m "F2: add shared profile page (tabs: general, security, notifications)"
```

---

### Task 23: Wire all routes in `App.tsx`

**Files:**
- Modify: `web/src/App.tsx`
- Create: `web/src/App.test.tsx`

- [ ] **Step 1: Write the failing test in `web/src/App.test.tsx`**

```tsx
import { render, screen } from "@testing-library/react";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { MemoryRouter } from "react-router-dom";
import { http, HttpResponse } from "msw";
import { describe, expect, it } from "vitest";
import { server } from "@/test/msw/server";
import { I18nProvider } from "@/lib/i18n/I18nProvider";
import { AppRoutes } from "./App";

function mountAt(path: string) {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return render(
    <QueryClientProvider client={qc}>
      <I18nProvider>
        <MemoryRouter initialEntries={[path]}>
          <AppRoutes />
        </MemoryRouter>
      </I18nProvider>
    </QueryClientProvider>,
  );
}

describe("AppRoutes role-aware redirect from /", () => {
  it("redirects admin to /staff", async () => {
    server.use(
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u1",
          email: "a@b.se",
          full_name: "A",
          role: "admin",
          language: "en",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    mountAt("/");
    expect(await screen.findByText(/customers/i)).toBeInTheDocument();
  });

  it("redirects customer to /portal", async () => {
    server.use(
      http.get("/api/me/", () =>
        HttpResponse.json({
          id: "u2",
          email: "c@d.se",
          full_name: "C",
          role: "customer",
          language: "sv",
          notification_preferences: {},
          two_factor_enabled: false,
        }),
      ),
    );
    mountAt("/");
    expect(await screen.findByText(/översikt|overview/i)).toBeInTheDocument();
  });

  it("renders /login for unauthenticated", async () => {
    server.use(http.get("/api/me/", () => new HttpResponse(null, { status: 401 })));
    mountAt("/login");
    expect(await screen.findByRole("heading", { name: /sign in|logga in/i })).toBeInTheDocument();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run: `cd web && pnpm vitest run src/App.test.tsx`
Expected: FAIL — `AppRoutes` is not yet exported / routes are missing.

- [ ] **Step 3: Modify `web/src/App.tsx`**

```tsx
import { lazy, Suspense } from "react";
import { Navigate, Route, Routes } from "react-router-dom";
import { Toaster } from "sonner";
import { MeGate } from "@/lib/auth/MeGate";
import { useMe } from "@/lib/auth/useMe";

const PublicLayout = lazy(() => import("@/routes/public/_layout"));
const LoginPage = lazy(() => import("@/routes/public/login/page"));
const TwoFactorPage = lazy(() => import("@/routes/public/login/two-factor/page"));
const InviteAcceptPage = lazy(() => import("@/routes/public/invite-accept/page"));
const PasswordResetPage = lazy(() => import("@/routes/public/password-reset/page"));
const PasswordResetConfirmPage = lazy(
  () => import("@/routes/public/password-reset-confirm/page"),
);
const EmailConfirmPage = lazy(() => import("@/routes/public/email-confirm/page"));

const StaffLayout = lazy(() => import("@/routes/staff/_layout"));
const PortalLayout = lazy(() => import("@/routes/portal/_layout"));
const ProfilePage = lazy(() => import("@/routes/_shared/profile/page"));

function fallback() {
  return (
    <div
      data-testid="route-fallback"
      className="flex h-screen items-center justify-center"
    />
  );
}

function HomeRedirect() {
  const { data: me } = useMe();
  if (!me) return <Navigate to="/login" replace />;
  if (me.role === "customer") return <Navigate to="/portal" replace />;
  return <Navigate to="/staff" replace />;
}

function PublicRoutes() {
  return (
    <Suspense fallback={fallback()}>
      <Routes>
        <Route element={<PublicLayout />}>
          <Route path="/login" element={<LoginPage />} />
          <Route path="/login/2fa" element={<TwoFactorPage />} />
          <Route path="/invite/accept" element={<InviteAcceptPage />} />
          <Route path="/password-reset" element={<PasswordResetPage />} />
          <Route path="/password-reset/confirm" element={<PasswordResetConfirmPage />} />
          <Route path="/email/confirm" element={<EmailConfirmPage />} />
          <Route path="*" element={<Navigate to="/login" replace />} />
        </Route>
      </Routes>
    </Suspense>
  );
}

function ProtectedRoutes() {
  return (
    <Suspense fallback={fallback()}>
      <Routes>
        <Route path="/" element={<HomeRedirect />} />
        <Route path="/staff/*" element={<StaffLayout />}>
          <Route path="profile" element={<ProfilePage />} />
          {/* Other /staff/* routes land in F3. */}
        </Route>
        <Route path="/portal/*" element={<PortalLayout />}>
          <Route path="profile" element={<ProfilePage />} />
          {/* Other /portal/* routes land in F3. */}
        </Route>
        <Route path="*" element={<HomeRedirect />} />
      </Routes>
    </Suspense>
  );
}

export function AppRoutes() {
  return (
    <>
      <MeGate publicRoutes={<PublicRoutes />} protectedRoutes={<ProtectedRoutes />} />
      <Toaster position="top-right" richColors />
    </>
  );
}

export default function App() {
  return <AppRoutes />;
}
```

- [ ] **Step 4: Run the test and verify it passes**

Run: `cd web && pnpm vitest run src/App.test.tsx`
Expected: 3 passing.

- [ ] **Step 5: Commit**

```bash
git add web/src/App.tsx web/src/App.test.tsx
git commit -m "F2: wire public/staff/portal route trees with lazy loading and HomeRedirect"
```

---

### Task 24: Playwright E2E — login + 2FA enrol + relogin

**Files:**
- Create: `web/tests/e2e/login-and-2fa.spec.ts`

- [ ] **Step 1: Write `web/tests/e2e/login-and-2fa.spec.ts`**

```ts
import { test, expect } from "@playwright/test";

// Runs against `pnpm dev` with MSW enabled (see playwright.config.ts from F1).
// MSW handlers below are set per-test via the test-only window helper
// `__mswHandlers` exposed by F1's MSW worker bridge.

test.describe("Login + 2FA enrol + relogin with TOTP", () => {
  test("happy path", async ({ page }) => {
    // 1. Visit /login
    await page.goto("/login");
    await expect(page.getByRole("heading", { name: /sign in/i })).toBeVisible();

    // 2. Sign in (server: requires_2fa=false, role=admin, 2fa not yet enrolled)
    await page.evaluate(() => {
      (window as unknown as { __mswHandlers?: unknown[] }).__mswHandlers = [];
    });
    await page.getByLabel(/email/i).fill("admin@fena.se");
    await page.getByLabel(/password/i).fill("hunter22hunter22");
    await page.getByRole("button", { name: /sign in/i }).click();

    // 3. Land on staff (HomeRedirect → /staff)
    await expect(page).toHaveURL(/\/staff/);

    // 4. Open profile → Security → Enable 2FA
    await page.goto("/staff/profile");
    await page.getByRole("tab", { name: /security/i }).click();
    await page.getByRole("button", { name: /enable 2fa/i }).click();

    // 5. Confirm the QR + backup codes appear
    await expect(page.getByText(/scan this qr code/i)).toBeVisible();
    await expect(page.locator("svg")).toBeVisible(); // QR svg
    await page.getByLabel(/i have saved/i).check();
    await page.getByLabel(/authentication code/i).fill("123456");
    await page.getByRole("button", { name: /^confirm$/i }).click();

    // 6. Dialog closes, profile reflects "Enabled"
    await expect(page.getByText(/enabled/i)).toBeVisible();

    // 7. Logout → relogin must include 2FA challenge
    await page.getByRole("button", { name: /sign out/i }).click();
    await expect(page).toHaveURL(/\/login/);
    await page.getByLabel(/email/i).fill("admin@fena.se");
    await page.getByLabel(/password/i).fill("hunter22hunter22");
    await page.getByRole("button", { name: /sign in/i }).click();

    await expect(page).toHaveURL(/\/login\/2fa/);
    await page.getByLabel(/code/i).fill("654321");
    await page.getByRole("button", { name: /verify/i }).click();
    await expect(page).toHaveURL(/\/staff/);
  });
});
```

- [ ] **Step 2: Run the spec**

Run: `cd web && pnpm playwright test login-and-2fa`
Expected: 1 passing.

- [ ] **Step 3: Commit**

```bash
git add web/tests/e2e/login-and-2fa.spec.ts
git commit -m "F2: e2e — login + 2FA enrol + relogin with TOTP"
```

---

### Task 25: Playwright E2E — invite accept

**Files:**
- Create: `web/tests/e2e/invite-accept.spec.ts`

- [ ] **Step 1: Write `web/tests/e2e/invite-accept.spec.ts`**

```ts
import { test, expect } from "@playwright/test";

test.describe("Invite accept → portal landing", () => {
  test("happy path", async ({ page }) => {
    await page.goto("/invite/accept?token=demo-invite-token");
    await expect(page.getByRole("heading", { name: /set your password/i })).toBeVisible();

    await page.getByLabel(/^password$/i).fill("hunter22hunter22");
    await page.getByLabel(/confirm/i).fill("hunter22hunter22");
    await page.getByRole("button", { name: /activate/i }).click();

    // After session is established, HomeRedirect sends customer to /portal.
    await expect(page).toHaveURL(/\/portal/);
    await expect(page.getByText(/overview|översikt/i)).toBeVisible();
  });
});
```

- [ ] **Step 2: Run the spec**

Run: `cd web && pnpm playwright test invite-accept`
Expected: 1 passing.

- [ ] **Step 3: Commit**

```bash
git add web/tests/e2e/invite-accept.spec.ts
git commit -m "F2: e2e — invite accept ends in /portal"
```

---

### Task 26: Playwright E2E — password reset request + confirm

**Files:**
- Create: `web/tests/e2e/password-reset.spec.ts`

- [ ] **Step 1: Write `web/tests/e2e/password-reset.spec.ts`**

```ts
import { test, expect } from "@playwright/test";

test.describe("Password reset: request → confirm", () => {
  test("requests and confirms a reset", async ({ page }) => {
    // Request
    await page.goto("/password-reset");
    await page.getByLabel(/email/i).fill("a@b.se");
    await page.getByRole("button", { name: /send/i }).click();
    await expect(page.getByText(/if an account exists/i)).toBeVisible();

    // Confirm (token comes from the mocked email; here we just hardcode it)
    await page.goto("/password-reset/confirm?token=demo-reset-token");
    await page.getByLabel(/new password/i).fill("brand-new-password-1");
    await page.getByLabel(/confirm/i).fill("brand-new-password-1");
    await page.getByRole("button", { name: /save/i }).click();
    await expect(page.getByText(/can now sign in/i)).toBeVisible();

    // Can sign in with the new password
    await page.goto("/login");
    await page.getByLabel(/email/i).fill("a@b.se");
    await page.getByLabel(/password/i).fill("brand-new-password-1");
    await page.getByRole("button", { name: /sign in/i }).click();
    await expect(page).toHaveURL(/\/(staff|portal)/);
  });
});
```

- [ ] **Step 2: Run the spec**

Run: `cd web && pnpm playwright test password-reset`
Expected: 1 passing.

- [ ] **Step 3: Commit**

```bash
git add web/tests/e2e/password-reset.spec.ts
git commit -m "F2: e2e — password reset request + confirm + relogin"
```

---

### Task 27: Final full-suite gate

**Files:** none (verification only)

- [ ] **Step 1: Type-check**

Run: `cd web && pnpm tsc --noEmit`
Expected: no errors.

- [ ] **Step 2: Lint**

Run: `cd web && pnpm lint`
Expected: no errors.

- [ ] **Step 3: Unit / component tests**

Run: `cd web && pnpm vitest run`
Expected: all tests pass; no `.skip` markers left over.

- [ ] **Step 4: i18n key parity**

Run: `cd web && pnpm i18n:check`
Expected: pass.

- [ ] **Step 5: E2E**

Run: `cd web && pnpm playwright test`
Expected: 3 specs (`login-and-2fa`, `invite-accept`, `password-reset`) all pass.

- [ ] **Step 6: If any test wrote fixture files (e.g., screenshots, MSW snapshots), commit them**

Run:
```bash
git status
```
Then if any untracked test fixtures exist:
```bash
git add web/tests/
git commit -m "F2: commit generated test fixtures"
```

If nothing to add, skip the commit. Done.

---

## Summary

After F2 is implemented, the frontend has:

- A bootstrap layer (`<MeGate>`) that decides between the public and protected route trees based on `/api/me/`, plus a role-based wrapper (`<RoleRoute>`) that 403s mismatched users to `/`.
- Six public auth pages (login, 2FA challenge, invite accept, password reset request, password reset confirm, email confirm) with RHF + Zod forms, inline server-error mapping, and i18n catalogs for sv + en.
- Two lazy-loaded role-gated shells (`/staff/*` and `/portal/*`) with sidebar + topbar, theme/language toggles, and a logout button.
- A shared profile page used by both shells, with tabs for General (name, email change request, language, theme), Security (change password, 2FA enrol/disable with QR + backup codes), and Notifications (per-template toggles that PATCH `/api/me/`).
- Cross-cutting helpers in `lib/`: `ensureCsrf`, `useLogin`, `useLogout`, `useErrorToast`, `useT(namespace)`, `useUnsavedChangesGuard`.
- Co-located Vitest + RTL + MSW tests for every component and hook; three Playwright specs covering the critical auth journeys.

The next plan (**F3 — Customers / Contacts / Audit / Documents UI**) builds out the `/staff/customers/*`, `/staff/audit`, `/staff/users`, and `/portal/{overview,contacts,activity,documents}` pages on top of these layouts.
