# Frontend F1 — Bootstrap + shadcn + API client Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Stand up the React SPA skeleton so subsequent plans (F2 auth flows + layouts + profile, F3 customers/contacts/audit/documents UI) can build features on a working foundation: Vite + React 18 + TypeScript (strict) project, Tailwind v3 + shadcn/ui primitives, typed openapi-fetch client with CSRF middleware, TanStack Query, React Router data router, react-i18next (sv/en), MSW for mocks, Vitest + Playwright, ESLint + Prettier, GitHub Actions CI, and a Cloudflare-Pages-ready build.

**Architecture:** Single SPA in `web/` that talks to the Django + DRF backend (B1/B2/B3) over same-origin requests (dev: Vite proxy; prod: shared parent domain `*.fenadigital.com` with session cookies). shadcn/ui components are copied into `src/components/ui/` (we own them). Types flow from the backend's `schema.yml` through `openapi-typescript` into `src/api/types.ts`, then through `openapi-fetch` at the call site — autocomplete + compile-time errors when the contract drifts. Role-based routing, auth flows, and business pages all land in F2/F3.

**Tech Stack:** Vite 5 · React 18 · TypeScript 5 (strict) · Tailwind CSS 3 · shadcn/ui (Radix) · lucide-react · React Router v6 (data router) · TanStack Query 5 · openapi-fetch · openapi-typescript · react-i18next + i18next-http-backend · MSW 2 · Vitest + React Testing Library · Playwright · ESLint (typescript-eslint + jsx-a11y) · Prettier · pnpm 9 · GitHub Actions · Cloudflare Pages.

**Companion spec:** `docs/superpowers/specs/2026-05-31-fenadigital-frontend-foundation-design.md`

**Judgment calls baked into this plan:**
- **Toaster:** `sonner` (shadcn's recommended modern toast — single `<Toaster />` mount, imperative API, fewer moving parts than `toast`).
- **Forms:** add `react-hook-form` + `zod` + `@hookform/resolvers` here (shadcn's `form` primitive requires them at install time) even though F2 is the first plan that builds actual forms.
- **Dark-mode persistence to backend:** F1 only persists theme to `localStorage`. The `PATCH /api/me/` write-through arrives in F2 with the profile page; F1's `ThemeProvider` is structured to make adding that one line trivial.
- **Schema bootstrap before backend B1 lands:** the sync script tolerates `../backend/schema.yml` missing — it falls back to a checked-in **stub** `web/src/api/schema.yml` so F1 is self-sufficient. Once B1 ships, the script overwrites the stub on first run and CI catches drift.
- **Tailwind v3** per spec §1 (v4 too fresh).
- **MSW in dev:** disabled by default (real API via Vite proxy). Set `VITE_USE_MOCKS=1` to enable. Tests always use MSW.

---

### Task 1: Create `web/` directory and pnpm project skeleton

**Files:**
- Create: `web/package.json`
- Create: `web/pnpm-workspace.yaml`
- Create: `web/.npmrc`
- Create: `web/.gitignore`
- Create: `web/.nvmrc`

- [ ] **Step 1: Create the web directory**

Run:
```bash
mkdir -p web
```

- [ ] **Step 2: Write `web/.nvmrc`**

```
20
```

- [ ] **Step 3: Write `web/.npmrc`**

```
engine-strict=true
strict-peer-dependencies=true
auto-install-peers=true
shamefully-hoist=false
save-exact=false
```

- [ ] **Step 4: Write `web/pnpm-workspace.yaml`**

```yaml
packages:
  - "."
```

(Single-package workspace — gives us pnpm's strictness/scripts without a multi-package monorepo.)

- [ ] **Step 5: Write `web/package.json`**

```json
{
  "name": "fenadigital-web",
  "version": "0.1.0",
  "private": true,
  "type": "module",
  "engines": {
    "node": ">=20.0.0",
    "pnpm": ">=9.0.0"
  },
  "scripts": {
    "dev": "vite",
    "build": "tsc -b && vite build",
    "preview": "vite preview --port 5173",
    "typecheck": "tsc --noEmit",
    "lint": "eslint .",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:e2e": "playwright test",
    "test:e2e:install": "playwright install --with-deps chromium",
    "api:sync": "node scripts/sync-api.mjs"
  },
  "dependencies": {},
  "devDependencies": {}
}
```

(Empty deps blocks — every later task adds exact versions via `pnpm add`.)

- [ ] **Step 6: Write `web/.gitignore`**

```gitignore
node_modules/
dist/
dist-ssr/
.vite/
*.log
.env
.env.local
.env.*.local
coverage/
.nyc_output/
playwright-report/
playwright/.cache/
test-results/
.DS_Store
*.tsbuildinfo
.eslintcache
```

- [ ] **Step 7: Verify pnpm is available**

Run:
```bash
cd web && pnpm --version
```
Expected: a version string `>=9.0.0`.

- [ ] **Step 8: Commit**

```bash
git add web/package.json web/pnpm-workspace.yaml web/.npmrc web/.gitignore web/.nvmrc
git commit -m "F1: scaffold web/ pnpm project skeleton"
```

---

### Task 2: Install Vite + React 18 + TypeScript and add `tsconfig.json`

**Files:**
- Modify: `web/package.json` (deps via `pnpm add`)
- Create: `web/tsconfig.json`
- Create: `web/tsconfig.node.json`
- Create: `web/index.html`
- Create: `web/src/main.tsx`
- Create: `web/src/App.tsx`
- Create: `web/src/vite-env.d.ts`

- [ ] **Step 1: Install runtime deps**

Run:
```bash
cd web && pnpm add react@^18.3.1 react-dom@^18.3.1
```
Expected: `react` and `react-dom` appear under `dependencies` in `package.json`.

- [ ] **Step 2: Install dev deps**

Run:
```bash
cd web && pnpm add -D \
  typescript@~5.6.0 \
  @types/react@^18.3.12 \
  @types/react-dom@^18.3.1 \
  @types/node@^20.16.0 \
  vite@^5.4.10 \
  @vitejs/plugin-react@^4.3.3
```
Expected: all packages appear under `devDependencies`.

- [ ] **Step 3: Write `web/tsconfig.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "useDefineForClassFields": true,
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "skipLibCheck": true,

    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "moduleDetection": "force",
    "noEmit": true,
    "jsx": "react-jsx",

    "strict": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": false,

    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    },

    "types": ["vite/client", "vitest/globals"]
  },
  "include": ["src", "tests"],
  "references": [{ "path": "./tsconfig.node.json" }]
}
```

- [ ] **Step 4: Write `web/tsconfig.node.json`**

```json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2023"],
    "module": "ESNext",
    "skipLibCheck": true,
    "moduleResolution": "bundler",
    "allowSyntheticDefaultImports": true,
    "strict": true,
    "noEmit": true,
    "types": ["node"]
  },
  "include": [
    "vite.config.ts",
    "vitest.config.ts",
    "playwright.config.ts",
    "tailwind.config.ts",
    "postcss.config.cjs",
    "eslint.config.js",
    "scripts/**/*.mjs"
  ]
}
```

- [ ] **Step 5: Write `web/index.html`**

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>FenaDigital</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

- [ ] **Step 6: Write `web/src/vite-env.d.ts`**

```ts
/// <reference types="vite/client" />

interface ImportMetaEnv {
  readonly VITE_API_URL: string | undefined;
  readonly VITE_USE_MOCKS: string | undefined;
}

interface ImportMeta {
  readonly env: ImportMetaEnv;
}
```

- [ ] **Step 7: Write `web/src/App.tsx` (placeholder — Task 11 replaces with router)**

```tsx
export default function App() {
  return <div>FenaDigital boot</div>;
}
```

- [ ] **Step 8: Write `web/src/main.tsx` (placeholder — later tasks wrap with providers)**

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";

const rootEl = document.getElementById("root");
if (!rootEl) throw new Error("#root not found in index.html");

ReactDOM.createRoot(rootEl).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```

- [ ] **Step 9: Run typecheck to verify config is sane**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0 with no output.

- [ ] **Step 10: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/tsconfig.json web/tsconfig.node.json \
        web/index.html web/src/main.tsx web/src/App.tsx web/src/vite-env.d.ts
git commit -m "F1: install Vite + React 18 + TypeScript strict mode"
```

---

### Task 3: Add `vite.config.ts` with `/api` proxy and smoke-test `pnpm dev`

**Files:**
- Create: `web/vite.config.ts`

- [ ] **Step 1: Write `web/vite.config.ts`**

```ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: {
      "@": path.resolve(__dirname, "./src"),
    },
  },
  server: {
    port: 5173,
    strictPort: true,
    proxy: {
      "/api": {
        target: "http://localhost:8000",
        changeOrigin: false,
        secure: false,
      },
    },
  },
  build: {
    outDir: "dist",
    sourcemap: true,
    target: "es2022",
  },
});
```

- [ ] **Step 2: Smoke-test that `pnpm dev` boots and serves `index.html`**

Run (in one shell):
```bash
cd web && pnpm dev &
DEV_PID=$!
sleep 4
curl -sS -o /tmp/fena-index.html -w "%{http_code}\n" http://localhost:5173/
kill $DEV_PID 2>/dev/null
```
Expected: `200` printed, and `/tmp/fena-index.html` contains `<div id="root"></div>` and `<script type="module" src="/src/main.tsx"></script>`.

- [ ] **Step 3: Commit**

```bash
git add web/vite.config.ts
git commit -m "F1: vite config with /api → :8000 dev proxy and @/* alias"
```

---

### Task 4: Install Tailwind v3, PostCSS, and write `globals.css` + `tokens.css`

**Files:**
- Create: `web/tailwind.config.ts`
- Create: `web/postcss.config.cjs`
- Create: `web/src/styles/globals.css`
- Create: `web/src/styles/tokens.css`
- Modify: `web/src/main.tsx` (import stylesheet)

- [ ] **Step 1: Install Tailwind v3 and friends**

Run:
```bash
cd web && pnpm add -D \
  tailwindcss@^3.4.14 \
  postcss@^8.4.47 \
  autoprefixer@^10.4.20 \
  tailwindcss-animate@^1.0.7
```
Expected: all four appear under `devDependencies`.

- [ ] **Step 2: Write `web/postcss.config.cjs`**

```js
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};
```

- [ ] **Step 3: Write `web/tailwind.config.ts`** (shadcn token aliases included now so adding shadcn components in Task 6 just works)

```ts
import type { Config } from "tailwindcss";
import animate from "tailwindcss-animate";

const config: Config = {
  darkMode: ["class"],
  content: [
    "./index.html",
    "./src/**/*.{ts,tsx}",
  ],
  theme: {
    container: {
      center: true,
      padding: "2rem",
      screens: { "2xl": "1400px" },
    },
    extend: {
      colors: {
        border: "hsl(var(--border))",
        input: "hsl(var(--input))",
        ring: "hsl(var(--ring))",
        background: "hsl(var(--background))",
        foreground: "hsl(var(--foreground))",
        primary: {
          DEFAULT: "hsl(var(--primary))",
          foreground: "hsl(var(--primary-foreground))",
        },
        secondary: {
          DEFAULT: "hsl(var(--secondary))",
          foreground: "hsl(var(--secondary-foreground))",
        },
        destructive: {
          DEFAULT: "hsl(var(--destructive))",
          foreground: "hsl(var(--destructive-foreground))",
        },
        muted: {
          DEFAULT: "hsl(var(--muted))",
          foreground: "hsl(var(--muted-foreground))",
        },
        accent: {
          DEFAULT: "hsl(var(--accent))",
          foreground: "hsl(var(--accent-foreground))",
        },
        popover: {
          DEFAULT: "hsl(var(--popover))",
          foreground: "hsl(var(--popover-foreground))",
        },
        card: {
          DEFAULT: "hsl(var(--card))",
          foreground: "hsl(var(--card-foreground))",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      keyframes: {
        "accordion-down": {
          from: { height: "0" },
          to: { height: "var(--radix-accordion-content-height)" },
        },
        "accordion-up": {
          from: { height: "var(--radix-accordion-content-height)" },
          to: { height: "0" },
        },
      },
      animation: {
        "accordion-down": "accordion-down 0.2s ease-out",
        "accordion-up": "accordion-up 0.2s ease-out",
      },
    },
  },
  plugins: [animate],
};

export default config;
```

- [ ] **Step 4: Write `web/src/styles/tokens.css`** (light + dark; neutral defaults — brand colors swapped in later)

```css
@layer base {
  :root {
    --background: 0 0% 100%;
    --foreground: 222.2 47.4% 11.2%;

    --card: 0 0% 100%;
    --card-foreground: 222.2 47.4% 11.2%;

    --popover: 0 0% 100%;
    --popover-foreground: 222.2 47.4% 11.2%;

    --primary: 222.2 47.4% 11.2%;
    --primary-foreground: 210 40% 98%;

    --secondary: 210 40% 96.1%;
    --secondary-foreground: 222.2 47.4% 11.2%;

    --muted: 210 40% 96.1%;
    --muted-foreground: 215.4 16.3% 46.9%;

    --accent: 210 40% 96.1%;
    --accent-foreground: 222.2 47.4% 11.2%;

    --destructive: 0 84.2% 60.2%;
    --destructive-foreground: 210 40% 98%;

    --border: 214.3 31.8% 91.4%;
    --input: 214.3 31.8% 91.4%;
    --ring: 222.2 84% 4.9%;

    --radius: 0.5rem;
  }

  .dark {
    --background: 222.2 84% 4.9%;
    --foreground: 210 40% 98%;

    --card: 222.2 84% 4.9%;
    --card-foreground: 210 40% 98%;

    --popover: 222.2 84% 4.9%;
    --popover-foreground: 210 40% 98%;

    --primary: 210 40% 98%;
    --primary-foreground: 222.2 47.4% 11.2%;

    --secondary: 217.2 32.6% 17.5%;
    --secondary-foreground: 210 40% 98%;

    --muted: 217.2 32.6% 17.5%;
    --muted-foreground: 215 20.2% 65.1%;

    --accent: 217.2 32.6% 17.5%;
    --accent-foreground: 210 40% 98%;

    --destructive: 0 62.8% 30.6%;
    --destructive-foreground: 210 40% 98%;

    --border: 217.2 32.6% 17.5%;
    --input: 217.2 32.6% 17.5%;
    --ring: 212.7 26.8% 83.9%;
  }
}
```

- [ ] **Step 5: Write `web/src/styles/globals.css`**

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@import "./tokens.css";

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground antialiased;
    font-feature-settings: "rlig" 1, "calt" 1;
  }
  html {
    color-scheme: light dark;
  }
}
```

- [ ] **Step 6: Modify `web/src/main.tsx`** to import the stylesheet

Replace the file with:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import App from "./App";
import "./styles/globals.css";

const rootEl = document.getElementById("root");
if (!rootEl) throw new Error("#root not found in index.html");

ReactDOM.createRoot(rootEl).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>,
);
```

- [ ] **Step 7: Verify the build emits CSS containing Tailwind output**

Run:
```bash
cd web && pnpm build && grep -c "tailwind" dist/assets/*.css || true
ls dist/assets/*.css
```
Expected: `pnpm build` exits 0 and at least one CSS file exists in `dist/assets/`. (The `grep` is informational — Tailwind's name need not appear in the output.)

- [ ] **Step 8: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/postcss.config.cjs web/tailwind.config.ts \
        web/src/styles/globals.css web/src/styles/tokens.css web/src/main.tsx
git commit -m "F1: Tailwind v3 + tokens.css (light/dark CSS variables)"
```

---

### Task 5: Add `components.json` (shadcn config) and a small `cn()` util

**Files:**
- Create: `web/components.json`
- Create: `web/src/lib/utils/cn.ts`

- [ ] **Step 1: Install the two runtime helpers shadcn primitives need**

Run:
```bash
cd web && pnpm add clsx@^2.1.1 tailwind-merge@^2.5.4
```
Expected: both appear under `dependencies`.

- [ ] **Step 2: Write `web/src/lib/utils/cn.ts`**

```ts
import { type ClassValue, clsx } from "clsx";
import { twMerge } from "tailwind-merge";

/** Conditionally join Tailwind classes, deduping conflicting utilities. */
export function cn(...inputs: ClassValue[]): string {
  return twMerge(clsx(inputs));
}
```

- [ ] **Step 3: Write `web/components.json`** (this is what `pnpm dlx shadcn add` reads to know where files land)

```json
{
  "$schema": "https://ui.shadcn.com/schema.json",
  "style": "default",
  "rsc": false,
  "tsx": true,
  "tailwind": {
    "config": "tailwind.config.ts",
    "css": "src/styles/globals.css",
    "baseColor": "slate",
    "cssVariables": true,
    "prefix": ""
  },
  "aliases": {
    "components": "@/components",
    "utils": "@/lib/utils/cn",
    "ui": "@/components/ui",
    "lib": "@/lib",
    "hooks": "@/lib/hooks"
  },
  "iconLibrary": "lucide"
}
```

- [ ] **Step 4: Typecheck**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 5: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/components.json web/src/lib/utils/cn.ts
git commit -m "F1: add components.json (shadcn config) and cn() util"
```

---

### Task 6: Install lucide-react + RHF/Zod, then add shadcn primitives via CLI

**Files (created by the shadcn CLI):**
- Create: `web/src/components/ui/button.tsx`
- Create: `web/src/components/ui/input.tsx`
- Create: `web/src/components/ui/label.tsx`
- Create: `web/src/components/ui/form.tsx`
- Create: `web/src/components/ui/dialog.tsx`
- Create: `web/src/components/ui/sonner.tsx`
- Create: `web/src/components/ui/select.tsx`
- Create: `web/src/components/ui/card.tsx`
- Create: `web/src/components/ui/tabs.tsx`
- Create: `web/src/components/ui/dropdown-menu.tsx`

- [ ] **Step 1: Install lucide-react and form deps (form primitive requires RHF + Zod resolver)**

Run:
```bash
cd web && pnpm add \
  lucide-react@^0.453.0 \
  react-hook-form@^7.53.1 \
  zod@^3.23.8 \
  @hookform/resolvers@^3.9.1 \
  sonner@^1.7.0 \
  next-themes@^0.3.0
```
Expected: all six appear under `dependencies`. (`next-themes` is what shadcn's `sonner` primitive imports to detect dark mode — it's framework-agnostic despite the name.)

- [ ] **Step 2: Add shadcn primitives — pinned CLI version, non-interactive**

Run each command separately (the CLI installs Radix peer deps automatically and writes a file under `src/components/ui/`):

```bash
cd web
pnpm dlx shadcn@2.1.3 add button --yes --overwrite
pnpm dlx shadcn@2.1.3 add input --yes --overwrite
pnpm dlx shadcn@2.1.3 add label --yes --overwrite
pnpm dlx shadcn@2.1.3 add form --yes --overwrite
pnpm dlx shadcn@2.1.3 add dialog --yes --overwrite
pnpm dlx shadcn@2.1.3 add sonner --yes --overwrite
pnpm dlx shadcn@2.1.3 add select --yes --overwrite
pnpm dlx shadcn@2.1.3 add card --yes --overwrite
pnpm dlx shadcn@2.1.3 add tabs --yes --overwrite
pnpm dlx shadcn@2.1.3 add dropdown-menu --yes --overwrite
```

Expected per command: lines like `✔ Created components/ui/<name>.tsx` and Radix peer deps (`@radix-ui/react-*`) appear under `dependencies` in `package.json`.

- [ ] **Step 3: Verify all ten primitive files exist**

Run:
```bash
cd web && ls -1 src/components/ui/
```
Expected output (alphabetical):
```
button.tsx
card.tsx
dialog.tsx
dropdown-menu.tsx
form.tsx
input.tsx
label.tsx
select.tsx
sonner.tsx
tabs.tsx
```

- [ ] **Step 4: Typecheck (catches version drift between shadcn templates and our setup early)**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 5: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/src/components/ui/
git commit -m "F1: add shadcn primitives (button, input, label, form, dialog, sonner, select, card, tabs, dropdown-menu)"
```

---

### Task 7: Write the OpenAPI sync script + checked-in stub schema

**Files:**
- Create: `web/scripts/sync-api.mjs`
- Create: `web/src/api/schema.yml` (stub — overwritten once B1 ships `backend/schema.yml`)

- [ ] **Step 1: Install `openapi-typescript` (dev) and `openapi-fetch` (runtime)**

Run:
```bash
cd web && pnpm add openapi-fetch@^0.13.0 && pnpm add -D openapi-typescript@^7.4.2
```
Expected: `openapi-fetch` under `dependencies`, `openapi-typescript` under `devDependencies`.

- [ ] **Step 2: Write `web/src/api/schema.yml`** (minimum-viable stub that types `/api/me/` until backend B1+B2 commit a real one)

```yaml
openapi: 3.0.3
info:
  title: FenaDigital API (stub)
  version: 0.0.0-stub
  description: |
    Placeholder OpenAPI document so the frontend can boot before the
    backend has published its real schema. Replaced on the first run of
    `pnpm api:sync` once `../backend/schema.yml` exists.
paths:
  /api/me/:
    get:
      operationId: getMe
      summary: Current authenticated user
      tags: [auth]
      responses:
        "200":
          description: OK
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Me"
        "401":
          description: Not authenticated
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/Error"
components:
  schemas:
    Me:
      type: object
      required: [id, email, role, language, theme]
      properties:
        id:
          type: string
          format: uuid
        email:
          type: string
          format: email
        full_name:
          type: string
        role:
          type: string
          enum: [admin, consultant, customer]
        language:
          type: string
          enum: [en, sv]
        theme:
          type: string
          enum: [light, dark, system]
    Error:
      type: object
      required: [error]
      properties:
        error:
          type: object
          required: [code, message]
          properties:
            code:
              type: string
            message:
              type: string
            fields:
              type: object
              additionalProperties:
                type: array
                items:
                  type: string
```

- [ ] **Step 3: Write `web/scripts/sync-api.mjs`**

```js
#!/usr/bin/env node
/**
 * Sync the backend OpenAPI schema into the frontend and regenerate TS types.
 *
 * If ../backend/schema.yml exists, it's copied into src/api/schema.yml.
 * Otherwise, the checked-in stub schema.yml is reused (so the frontend can
 * boot in isolation while the backend is still under construction).
 *
 * Either way, src/api/types.ts is regenerated and both files should be
 * committed. CI re-runs this script and fails on diff (drift gate).
 */
import { existsSync, copyFileSync } from "node:fs";
import { resolve, dirname } from "node:path";
import { fileURLToPath } from "node:url";
import { spawnSync } from "node:child_process";

const __dirname = dirname(fileURLToPath(import.meta.url));
const webRoot = resolve(__dirname, "..");
const backendSchema = resolve(webRoot, "../backend/schema.yml");
const localSchema = resolve(webRoot, "src/api/schema.yml");
const typesOut = resolve(webRoot, "src/api/types.ts");

if (existsSync(backendSchema)) {
  copyFileSync(backendSchema, localSchema);
  console.log(`sync-api: copied ${backendSchema} → ${localSchema}`);
} else {
  console.log(
    `sync-api: ${backendSchema} not found; reusing existing stub ${localSchema}`,
  );
}

const result = spawnSync(
  "pnpm",
  ["exec", "openapi-typescript", localSchema, "-o", typesOut],
  { stdio: "inherit", cwd: webRoot },
);

if (result.status !== 0) {
  console.error("sync-api: openapi-typescript failed");
  process.exit(result.status ?? 1);
}

console.log(`sync-api: wrote ${typesOut}`);
```

- [ ] **Step 4: Run the script and verify it generates `types.ts`**

Run:
```bash
cd web && pnpm api:sync
```
Expected:
```
sync-api: ../backend/schema.yml not found; reusing existing stub web/src/api/schema.yml
... openapi-typescript output ...
sync-api: wrote web/src/api/types.ts
```
And `web/src/api/types.ts` exists.

- [ ] **Step 5: Typecheck against the freshly generated types**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 6: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/scripts/sync-api.mjs \
        web/src/api/schema.yml web/src/api/types.ts
git commit -m "F1: api:sync script + stub schema + generated types"
```

---

### Task 8: Build the typed `openapi-fetch` client + CSRF middleware (TDD)

**Files:**
- Create: `web/src/api/client.ts`
- Create: `web/src/api/client.test.ts`

- [ ] **Step 1: Write the failing test in `web/src/api/client.test.ts`**

```ts
import { describe, expect, it, beforeEach, afterEach } from "vitest";
import { csrfMiddleware } from "./client";

/**
 * Tests for the CSRF middleware in isolation.
 *
 * The middleware reads the CSRF token from document.cookie (key `csrftoken`)
 * and adds it as `X-CSRFToken` on unsafe methods (anything other than
 * GET/HEAD/OPTIONS/TRACE). Safe methods get no header.
 *
 * We invoke the middleware's `onRequest` hook directly with a synthesized
 * Request — that's the contract openapi-fetch uses internally, and testing
 * the hook means we don't have to wedge a request through the typed client
 * for a path that isn't in the schema.
 */

function setCookie(name: string, value: string) {
  document.cookie = `${name}=${value}; path=/`;
}

function clearCookies() {
  for (const c of document.cookie.split(";")) {
    const [name] = c.split("=");
    document.cookie = `${name?.trim()}=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/`;
  }
}

async function runOnRequest(method: string): Promise<Request> {
  const request = new Request("http://localhost/api/anything/", { method });
  const onRequest = csrfMiddleware.onRequest!;
  const result = await onRequest({
    request,
    schemaPath: "/api/anything/",
    params: {},
    options: {} as never,
  } as never);
  // Middleware may mutate the request in place and return it, or return a new one.
  return (result as Request | undefined) ?? request;
}

describe("CSRF middleware", () => {
  beforeEach(() => clearCookies());
  afterEach(() => clearCookies());

  it("does NOT add X-CSRFToken on GET (even with cookie present)", async () => {
    setCookie("csrftoken", "abc123");
    const out = await runOnRequest("GET");
    expect(out.headers.get("X-CSRFToken")).toBeNull();
  });

  it("does NOT add X-CSRFToken on HEAD/OPTIONS", async () => {
    setCookie("csrftoken", "abc123");
    expect((await runOnRequest("HEAD")).headers.get("X-CSRFToken")).toBeNull();
    expect((await runOnRequest("OPTIONS")).headers.get("X-CSRFToken")).toBeNull();
  });

  it("adds X-CSRFToken on POST/PUT/PATCH/DELETE when cookie is present", async () => {
    setCookie("csrftoken", "tok-xyz");
    for (const method of ["POST", "PUT", "PATCH", "DELETE"]) {
      const out = await runOnRequest(method);
      expect(out.headers.get("X-CSRFToken"), `${method} header`).toBe("tok-xyz");
    }
  });

  it("omits X-CSRFToken on unsafe methods when no cookie is set", async () => {
    const out = await runOnRequest("POST");
    expect(out.headers.get("X-CSRFToken")).toBeNull();
  });
});
```

- [ ] **Step 2: Run the test and verify it fails**

Run:
```bash
cd web && pnpm test src/api/client.test.ts
```
Expected: error like `Failed to resolve import "./client"` or `Cannot find module './client'`. (Vitest is wired in Task 14 — it's fine if this command itself errors with "vitest: not found" at this point. If so, defer this step until after Task 14 and run it then; the test code stays as-is.)

- [ ] **Step 3: Implement `web/src/api/client.ts`**

```ts
import createClient, { type Middleware } from "openapi-fetch";
import type { paths } from "./types";

const SAFE_METHODS = new Set(["GET", "HEAD", "OPTIONS", "TRACE"]);

function readCookie(name: string): string | null {
  if (typeof document === "undefined") return null;
  const prefix = `${name}=`;
  for (const part of document.cookie.split(";")) {
    const c = part.trim();
    if (c.startsWith(prefix)) {
      return decodeURIComponent(c.slice(prefix.length));
    }
  }
  return null;
}

/**
 * Attach `X-CSRFToken` from the `csrftoken` cookie on every unsafe-method
 * request. Exported so unit tests can drive `onRequest` directly without
 * having to round-trip through the typed client.
 */
export const csrfMiddleware: Middleware = {
  async onRequest({ request }) {
    if (SAFE_METHODS.has(request.method.toUpperCase())) return request;
    const token = readCookie("csrftoken");
    if (token) {
      request.headers.set("X-CSRFToken", token);
    }
    return request;
  },
};

/**
 * The single typed HTTP client. Only `src/api/*` and `src/mocks/*` import this.
 * Routes/components call hooks built on top of it (e.g. useMe).
 *
 * `credentials: "include"` ensures the session cookie is sent to the API
 * (same-origin in dev via Vite proxy; cross-subdomain in prod via the
 * `.fenadigital.com` cookie scope).
 */
export const api = createClient<paths>({
  baseUrl: import.meta.env.VITE_API_URL ?? "",
  credentials: "include",
  headers: {
    Accept: "application/json",
    "Content-Type": "application/json",
  },
});

api.use(csrfMiddleware);
```

- [ ] **Step 4: Run the test and verify it passes (after Vitest is wired in Task 14)**

Run:
```bash
cd web && pnpm test src/api/client.test.ts
```
Expected: 3 tests pass.
(If this step is being executed before Task 14, defer the assertion and circle back; Task 14's final step re-runs the full suite.)

- [ ] **Step 5: Commit**

```bash
git add web/src/api/client.ts web/src/api/client.test.ts
git commit -m "F1: typed openapi-fetch client + CSRF middleware (X-CSRFToken on unsafe methods)"
```

---

### Task 9: Add the TanStack Query key factory

**Files:**
- Create: `web/src/api/keys.ts`
- Create: `web/src/api/keys.test.ts`

- [ ] **Step 1: Write the failing test in `web/src/api/keys.test.ts`**

```ts
import { describe, expect, it } from "vitest";
import { queryKeys } from "./keys";

describe("queryKeys", () => {
  it("me() returns a stable tuple", () => {
    expect(queryKeys.me()).toEqual(["me"]);
  });

  it("customers.list() includes params object", () => {
    expect(queryKeys.customers.list({ q: "ab" })).toEqual([
      "customers",
      "list",
      { q: "ab" },
    ]);
    expect(queryKeys.customers.list()).toEqual(["customers", "list", {}]);
  });

  it("customers.detail() includes id", () => {
    expect(queryKeys.customers.detail("abc")).toEqual([
      "customers",
      "detail",
      "abc",
    ]);
  });

  it("nested invalidation keys are prefixes", () => {
    const detail = queryKeys.customers.detail("abc");
    const list = queryKeys.customers.list();
    expect(detail[0]).toBe("customers");
    expect(list[0]).toBe("customers");
  });
});
```

- [ ] **Step 2: Run the test (defer pass/fail check until Vitest wired in Task 14)**

Run:
```bash
cd web && pnpm test src/api/keys.test.ts
```
Expected: fails on missing `./keys`.

- [ ] **Step 3: Implement `web/src/api/keys.ts`**

```ts
/**
 * TanStack Query key factory.
 *
 * Mirrors the OpenAPI path structure so a mutation on /api/customers/:id/
 * can invalidate ["customers"] (list + every detail) in one call, while
 * a get-by-id only touches its specific detail key.
 *
 * Add a new branch every time a new resource is introduced.
 */
export const queryKeys = {
  me: () => ["me"] as const,

  customers: {
    all: () => ["customers"] as const,
    list: (params: Record<string, unknown> = {}) =>
      ["customers", "list", params] as const,
    detail: (id: string) => ["customers", "detail", id] as const,
  },

  contacts: {
    all: () => ["contacts"] as const,
    list: (customerId: string) => ["contacts", "list", customerId] as const,
    detail: (id: string) => ["contacts", "detail", id] as const,
  },

  audit: {
    all: () => ["audit"] as const,
    list: (params: Record<string, unknown> = {}) =>
      ["audit", "list", params] as const,
  },

  documents: {
    all: () => ["documents"] as const,
    list: (customerId: string) =>
      ["documents", "list", customerId] as const,
  },
} as const;

export type QueryKeys = typeof queryKeys;
```

- [ ] **Step 4: Commit**

```bash
git add web/src/api/keys.ts web/src/api/keys.test.ts
git commit -m "F1: TanStack Query key factory (mirrors API paths for prefix invalidation)"
```

---

### Task 10: Install TanStack Query and wrap app in `QueryClientProvider`

**Files:**
- Create: `web/src/lib/query/client.ts`
- Modify: `web/src/main.tsx`

- [ ] **Step 1: Install TanStack Query**

Run:
```bash
cd web && pnpm add @tanstack/react-query@^5.59.16 && pnpm add -D @tanstack/react-query-devtools@^5.59.16
```
Expected: `@tanstack/react-query` under `dependencies`, devtools under `devDependencies`.

- [ ] **Step 2: Write `web/src/lib/query/client.ts`**

```ts
import { QueryClient } from "@tanstack/react-query";

/**
 * Project-wide QueryClient.
 *
 * Defaults:
 *  - staleTime 30s → most screens don't refetch on every focus
 *  - retry: skip on 401/403 (auth) and 404 (not found); otherwise retry once
 *  - refetchOnWindowFocus: false (we explicitly invalidate after mutations)
 */
export function makeQueryClient(): QueryClient {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 30_000,
        gcTime: 5 * 60_000,
        refetchOnWindowFocus: false,
        retry: (failureCount, error: unknown) => {
          const status =
            typeof error === "object" && error !== null && "status" in error
              ? Number((error as { status: unknown }).status)
              : undefined;
          if (status === 401 || status === 403 || status === 404) return false;
          return failureCount < 1;
        },
      },
      mutations: {
        retry: false,
      },
    },
  });
}
```

- [ ] **Step 3: Modify `web/src/main.tsx`** to wrap in `<QueryClientProvider>`

Replace the file with:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { makeQueryClient } from "./lib/query/client";
import "./styles/globals.css";

const rootEl = document.getElementById("root");
if (!rootEl) throw new Error("#root not found in index.html");

const queryClient = makeQueryClient();

ReactDOM.createRoot(rootEl).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>,
);
```

- [ ] **Step 4: Typecheck**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 5: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/src/lib/query/client.ts web/src/main.tsx
git commit -m "F1: wire TanStack Query (staleTime 30s, no retry on 401/403/404)"
```

---

### Task 11: Install React Router and replace `App.tsx` with a single-route data router

**Files:**
- Modify: `web/src/App.tsx`
- Create: `web/src/routes/_smoke/SmokePage.tsx`

- [ ] **Step 1: Install React Router v6**

Run:
```bash
cd web && pnpm add react-router-dom@^6.27.0
```
Expected: appears under `dependencies`.

- [ ] **Step 2: Write `web/src/routes/_smoke/SmokePage.tsx`** (placeholder home — Task 16 fleshes it out)

```tsx
export default function SmokePage() {
  return (
    <main className="container mx-auto py-10">
      <h1 className="text-2xl font-bold">FenaDigital boot</h1>
      <p className="text-muted-foreground">F1 smoke page.</p>
    </main>
  );
}
```

- [ ] **Step 3: Replace `web/src/App.tsx`** with a `createBrowserRouter` setup (one route — F2 expands it)

```tsx
import { createBrowserRouter, RouterProvider } from "react-router-dom";
import SmokePage from "./routes/_smoke/SmokePage";

const router = createBrowserRouter([
  {
    path: "/",
    element: <SmokePage />,
  },
]);

export default function App() {
  return <RouterProvider router={router} />;
}
```

- [ ] **Step 4: Typecheck + build**

Run:
```bash
cd web && pnpm typecheck && pnpm build
```
Expected: both exit 0.

- [ ] **Step 5: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/src/App.tsx web/src/routes/_smoke/SmokePage.tsx
git commit -m "F1: React Router v6 data router with single placeholder route"
```

---

### Task 12: Install react-i18next, write i18n setup + locale files

**Files:**
- Create: `web/src/lib/i18n/index.ts`
- Create: `web/src/locales/en/common.json`
- Create: `web/src/locales/sv/common.json`
- Modify: `web/src/main.tsx`

- [ ] **Step 1: Install i18n packages**

Run:
```bash
cd web && pnpm add \
  i18next@^23.16.4 \
  react-i18next@^15.1.0 \
  i18next-http-backend@^2.6.2 \
  i18next-browser-languagedetector@^8.0.0
```
Expected: all four appear under `dependencies`.

- [ ] **Step 2: Write `web/src/locales/en/common.json`**

```json
{
  "app": {
    "title": "FenaDigital"
  },
  "nav": {
    "login": "Log in",
    "logout": "Log out"
  },
  "theme": {
    "toggle": "Toggle theme",
    "light": "Light",
    "dark": "Dark"
  },
  "error": {
    "network": "Network error. Please check your connection and try again."
  }
}
```

- [ ] **Step 3: Write `web/src/locales/sv/common.json`**

```json
{
  "app": {
    "title": "FenaDigital"
  },
  "nav": {
    "login": "Logga in",
    "logout": "Logga ut"
  },
  "theme": {
    "toggle": "Växla tema",
    "light": "Ljust",
    "dark": "Mörkt"
  },
  "error": {
    "network": "Nätverksfel. Kontrollera anslutningen och försök igen."
  }
}
```

- [ ] **Step 4: Write `web/src/lib/i18n/index.ts`**

```ts
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import HttpBackend from "i18next-http-backend";
import LanguageDetector from "i18next-browser-languagedetector";

/**
 * Bundled fallback resources. `en` ships with the JS bundle so the app
 * never flashes untranslated keys before HttpBackend fetches the real
 * file. `sv` is lazy-loaded from /locales/sv/common.json at runtime.
 */
import enCommon from "@/locales/en/common.json";

export const SUPPORTED_LANGUAGES = ["en", "sv"] as const;
export type SupportedLanguage = (typeof SUPPORTED_LANGUAGES)[number];

void i18n
  .use(HttpBackend)
  .use(LanguageDetector)
  .use(initReactI18next)
  .init({
    fallbackLng: "en",
    supportedLngs: [...SUPPORTED_LANGUAGES],
    ns: ["common"],
    defaultNS: "common",
    interpolation: { escapeValue: false },
    backend: {
      loadPath: "/locales/{{lng}}/{{ns}}.json",
    },
    resources: {
      en: { common: enCommon },
    },
    detection: {
      order: ["localStorage", "navigator"],
      lookupLocalStorage: "fenadigital.lang",
      caches: ["localStorage"],
    },
    react: { useSuspense: false },
  });

export default i18n;
```

- [ ] **Step 5: Ship the JSON catalogs as static assets too (HttpBackend loads them at runtime)**

Run:
```bash
mkdir -p web/public/locales/en web/public/locales/sv
cp web/src/locales/en/common.json web/public/locales/en/common.json
cp web/src/locales/sv/common.json web/public/locales/sv/common.json
```

(We keep `src/locales/` as the source of truth — the typecheck imports from there — and copy into `public/` so the HTTP backend can fetch them. A future task can replace the copy with a Vite plugin.)

- [ ] **Step 6: Modify `web/src/main.tsx`** to import the i18n setup (side-effect import — registers i18next before React renders)

Replace the file with:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { makeQueryClient } from "./lib/query/client";
import "./lib/i18n";
import "./styles/globals.css";

const rootEl = document.getElementById("root");
if (!rootEl) throw new Error("#root not found in index.html");

const queryClient = makeQueryClient();

ReactDOM.createRoot(rootEl).render(
  <React.StrictMode>
    <QueryClientProvider client={queryClient}>
      <App />
    </QueryClientProvider>
  </React.StrictMode>,
);
```

- [ ] **Step 7: Typecheck**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 8: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/src/lib/i18n/ web/src/locales/ \
        web/public/locales/ web/src/main.tsx
git commit -m "F1: react-i18next setup (en default, sv lazy) with common namespace"
```

---

### Task 13: Add the `ThemeProvider` (dark mode + localStorage)

**Files:**
- Create: `web/src/lib/theme/ThemeProvider.tsx`
- Create: `web/src/lib/theme/useTheme.ts`
- Modify: `web/src/main.tsx`

- [ ] **Step 1: Write `web/src/lib/theme/ThemeProvider.tsx`**

```tsx
import { createContext, useEffect, useMemo, useState, type ReactNode } from "react";

export type Theme = "light" | "dark" | "system";

interface ThemeContextValue {
  theme: Theme;
  resolvedTheme: "light" | "dark";
  setTheme: (theme: Theme) => void;
}

export const ThemeContext = createContext<ThemeContextValue | undefined>(undefined);

const STORAGE_KEY = "fenadigital.theme";

function readStored(): Theme {
  if (typeof localStorage === "undefined") return "system";
  const v = localStorage.getItem(STORAGE_KEY);
  if (v === "light" || v === "dark" || v === "system") return v;
  return "system";
}

function resolveSystem(): "light" | "dark" {
  if (typeof window === "undefined" || !window.matchMedia) return "light";
  return window.matchMedia("(prefers-color-scheme: dark)").matches ? "dark" : "light";
}

function applyTheme(resolved: "light" | "dark") {
  const root = document.documentElement;
  root.classList.remove("light", "dark");
  root.classList.add(resolved);
}

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setThemeState] = useState<Theme>(() => readStored());
  const [resolvedTheme, setResolvedTheme] = useState<"light" | "dark">(() =>
    readStored() === "system" ? resolveSystem() : (readStored() as "light" | "dark"),
  );

  useEffect(() => {
    const resolved = theme === "system" ? resolveSystem() : theme;
    setResolvedTheme(resolved);
    applyTheme(resolved);
    localStorage.setItem(STORAGE_KEY, theme);
  }, [theme]);

  useEffect(() => {
    if (theme !== "system" || typeof window === "undefined" || !window.matchMedia) return;
    const mq = window.matchMedia("(prefers-color-scheme: dark)");
    const onChange = () => {
      const resolved = mq.matches ? "dark" : "light";
      setResolvedTheme(resolved);
      applyTheme(resolved);
    };
    mq.addEventListener("change", onChange);
    return () => mq.removeEventListener("change", onChange);
  }, [theme]);

  const value = useMemo<ThemeContextValue>(
    () => ({ theme, resolvedTheme, setTheme: setThemeState }),
    [theme, resolvedTheme],
  );

  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
}
```

- [ ] **Step 2: Write `web/src/lib/theme/useTheme.ts`**

```ts
import { useContext } from "react";
import { ThemeContext } from "./ThemeProvider";

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error("useTheme must be used within <ThemeProvider>");
  return ctx;
}
```

- [ ] **Step 3: Modify `web/src/main.tsx`** to wrap in `<ThemeProvider>`

Replace the file with:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { makeQueryClient } from "./lib/query/client";
import { ThemeProvider } from "./lib/theme/ThemeProvider";
import "./lib/i18n";
import "./styles/globals.css";

const rootEl = document.getElementById("root");
if (!rootEl) throw new Error("#root not found in index.html");

const queryClient = makeQueryClient();

ReactDOM.createRoot(rootEl).render(
  <React.StrictMode>
    <ThemeProvider>
      <QueryClientProvider client={queryClient}>
        <App />
      </QueryClientProvider>
    </ThemeProvider>
  </React.StrictMode>,
);
```

- [ ] **Step 4: Typecheck**

Run:
```bash
cd web && pnpm typecheck
```
Expected: exits 0.

- [ ] **Step 5: Commit**

```bash
git add web/src/lib/theme/ web/src/main.tsx
git commit -m "F1: ThemeProvider (light/dark/system) persisted to localStorage"
```

---

### Task 14: Wire Vitest + React Testing Library; run a smoke test

**Files:**
- Create: `web/vitest.config.ts`
- Create: `web/src/test/setup.ts`
- Create: `web/src/routes/_smoke/SmokePage.test.tsx`

- [ ] **Step 1: Install Vitest + RTL**

Run:
```bash
cd web && pnpm add -D \
  vitest@^2.1.4 \
  @vitest/coverage-v8@^2.1.4 \
  jsdom@^25.0.1 \
  @testing-library/react@^16.0.1 \
  @testing-library/jest-dom@^6.6.3 \
  @testing-library/user-event@^14.5.2
```

- [ ] **Step 2: Write `web/vitest.config.ts`**

```ts
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";
import path from "node:path";

export default defineConfig({
  plugins: [react()],
  resolve: {
    alias: { "@": path.resolve(__dirname, "./src") },
  },
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: ["./src/test/setup.ts"],
    css: false,
    coverage: {
      provider: "v8",
      reporter: ["text", "html"],
      include: ["src/**/*.{ts,tsx}"],
      exclude: [
        "src/**/*.test.{ts,tsx}",
        "src/test/**",
        "src/mocks/**",
        "src/api/types.ts",
        "src/main.tsx",
        "src/vite-env.d.ts",
      ],
      thresholds: {
        statements: 70,
        branches: 70,
        functions: 70,
        lines: 70,
      },
    },
  },
});
```

(Coverage thresholds start at 70 % per spec §12.)

- [ ] **Step 3: Write `web/src/test/setup.ts`**

```ts
import "@testing-library/jest-dom/vitest";
import { afterEach } from "vitest";
import { cleanup } from "@testing-library/react";

// matchMedia polyfill for ThemeProvider running under jsdom.
if (typeof window !== "undefined" && !window.matchMedia) {
  Object.defineProperty(window, "matchMedia", {
    writable: true,
    value: (query: string) => ({
      matches: false,
      media: query,
      onchange: null,
      addListener: () => {},
      removeListener: () => {},
      addEventListener: () => {},
      removeEventListener: () => {},
      dispatchEvent: () => false,
    }),
  });
}

afterEach(() => {
  cleanup();
});
```

- [ ] **Step 4: Write `web/src/routes/_smoke/SmokePage.test.tsx`** (asserts rendering — the i18n string assertion comes after Task 16 expands the page)

```tsx
import { describe, expect, it } from "vitest";
import { render, screen } from "@testing-library/react";
import SmokePage from "./SmokePage";

describe("<SmokePage />", () => {
  it("renders the F1 smoke heading", () => {
    render(<SmokePage />);
    expect(
      screen.getByRole("heading", { name: /fenadigital boot/i }),
    ).toBeInTheDocument();
  });
});
```

- [ ] **Step 5: Run the full Vitest suite**

Run:
```bash
cd web && pnpm test
```
Expected: every test from Tasks 8, 9, and 14 passes (`SmokePage`, `client`, `keys`). No failing or skipped tests.

- [ ] **Step 6: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/vitest.config.ts web/src/test/setup.ts \
        web/src/routes/_smoke/SmokePage.test.tsx
git commit -m "F1: Vitest + React Testing Library setup; smoke page test"
```

---

### Task 15: MSW handlers + `useMe()` hook

**Files:**
- Create: `web/src/mocks/handlers.ts`
- Create: `web/src/mocks/browser.ts`
- Create: `web/src/mocks/server.ts`
- Create: `web/src/lib/auth/useMe.ts`
- Create: `web/src/lib/auth/useMe.test.tsx`
- Modify: `web/src/main.tsx`
- Modify: `web/src/test/setup.ts`

- [ ] **Step 1: Install MSW**

Run:
```bash
cd web && pnpm add -D msw@^2.6.0
```

- [ ] **Step 2: Write `web/src/mocks/handlers.ts`**

```ts
import { http, HttpResponse } from "msw";

/**
 * Default mocked responses. Tests can `server.use(...)` to override per test.
 *
 * The shapes here mirror the OpenAPI schema (Me, Error). When the backend
 * publishes its real schema and `pnpm api:sync` regenerates types, anything
 * that drifts will surface as a TypeScript error at the consumer site —
 * because the MSW handlers don't run through the typed client, they don't
 * fail on their own. Keep them in sync by hand and let the consumer tests
 * fail loudly when something changes.
 */
export const handlers = [
  http.get("/api/me/", () =>
    HttpResponse.json({
      id: "00000000-0000-0000-0000-000000000001",
      email: "demo@fenadigital.com",
      full_name: "Demo Admin",
      role: "admin",
      language: "en",
      theme: "system",
    }),
  ),
];
```

- [ ] **Step 3: Write `web/src/mocks/browser.ts`**

```ts
import { setupWorker } from "msw/browser";
import { handlers } from "./handlers";

export const worker = setupWorker(...handlers);
```

- [ ] **Step 4: Write `web/src/mocks/server.ts`**

```ts
import { setupServer } from "msw/node";
import { handlers } from "./handlers";

export const server = setupServer(...handlers);
```

- [ ] **Step 5: Initialize the MSW service worker file**

Run:
```bash
cd web && pnpm dlx msw@2.6.0 init public/ --save
```
Expected: `public/mockServiceWorker.js` is created.

- [ ] **Step 6: Modify `web/src/main.tsx`** to start MSW in the browser when `VITE_USE_MOCKS=1`

Replace the file with:

```tsx
import React from "react";
import ReactDOM from "react-dom/client";
import { QueryClientProvider } from "@tanstack/react-query";
import App from "./App";
import { makeQueryClient } from "./lib/query/client";
import { ThemeProvider } from "./lib/theme/ThemeProvider";
import "./lib/i18n";
import "./styles/globals.css";

async function bootstrap() {
  if (import.meta.env.VITE_USE_MOCKS === "1") {
    const { worker } = await import("./mocks/browser");
    await worker.start({ onUnhandledRequest: "bypass" });
  }

  const rootEl = document.getElementById("root");
  if (!rootEl) throw new Error("#root not found in index.html");

  const queryClient = makeQueryClient();

  ReactDOM.createRoot(rootEl).render(
    <React.StrictMode>
      <ThemeProvider>
        <QueryClientProvider client={queryClient}>
          <App />
        </QueryClientProvider>
      </ThemeProvider>
    </React.StrictMode>,
  );
}

void bootstrap();
```

- [ ] **Step 7: Modify `web/src/test/setup.ts`** to start the MSW node server around every test

Replace the file with:

```ts
import "@testing-library/jest-dom/vitest";
import { afterAll, afterEach, beforeAll } from "vitest";
import { cleanup } from "@testing-library/react";
import { server } from "@/mocks/server";

if (typeof window !== "undefined" && !window.matchMedia) {
  Object.defineProperty(window, "matchMedia", {
    writable: true,
    value: (query: string) => ({
      matches: false,
      media: query,
      onchange: null,
      addListener: () => {},
      removeListener: () => {},
      addEventListener: () => {},
      removeEventListener: () => {},
      dispatchEvent: () => false,
    }),
  });
}

beforeAll(() => server.listen({ onUnhandledRequest: "error" }));
afterEach(() => {
  cleanup();
  server.resetHandlers();
});
afterAll(() => server.close());
```

- [ ] **Step 8: Write the failing test in `web/src/lib/auth/useMe.test.tsx`**

```tsx
import { describe, expect, it } from "vitest";
import { renderHook, waitFor } from "@testing-library/react";
import { QueryClientProvider } from "@tanstack/react-query";
import { makeQueryClient } from "@/lib/query/client";
import { useMe } from "./useMe";

function wrapper({ children }: { children: React.ReactNode }) {
  const client = makeQueryClient();
  return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
}

describe("useMe", () => {
  it("returns the mocked admin user", async () => {
    const { result } = renderHook(() => useMe(), { wrapper });
    await waitFor(() => expect(result.current.isSuccess).toBe(true));
    expect(result.current.data?.role).toBe("admin");
    expect(result.current.data?.email).toBe("demo@fenadigital.com");
  });
});
```

- [ ] **Step 9: Run the test and verify it fails**

Run:
```bash
cd web && pnpm test src/lib/auth/useMe.test.tsx
```
Expected: fails on missing `./useMe`.

- [ ] **Step 10: Implement `web/src/lib/auth/useMe.ts`**

```ts
import { useQuery } from "@tanstack/react-query";
import { api } from "@/api/client";
import { queryKeys } from "@/api/keys";

/**
 * Fetch the current authenticated user. 401 → `data` is undefined and
 * `error` carries the structured backend response; consumers decide
 * whether to redirect to /login (F2 wires that via <MeGate>).
 */
export function useMe() {
  return useQuery({
    queryKey: queryKeys.me(),
    queryFn: async () => {
      const { data, error, response } = await api.GET("/api/me/");
      if (error) {
        throw Object.assign(new Error("Failed to load /api/me/"), {
          status: response.status,
          body: error,
        });
      }
      return data;
    },
  });
}
```

- [ ] **Step 11: Run the test and verify it passes**

Run:
```bash
cd web && pnpm test src/lib/auth/useMe.test.tsx
```
Expected: 1 test passes.

- [ ] **Step 12: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/src/mocks/ web/public/mockServiceWorker.js \
        web/src/lib/auth/ web/src/main.tsx web/src/test/setup.ts
git commit -m "F1: MSW handlers + browser/node setup; useMe() hook with TDD test"
```

---

### Task 16: Expand the smoke page (Button, i18n, theme toggle, useMe)

**Files:**
- Modify: `web/src/routes/_smoke/SmokePage.tsx`
- Modify: `web/src/routes/_smoke/SmokePage.test.tsx`

- [ ] **Step 1: Modify `web/src/routes/_smoke/SmokePage.tsx`**

Replace the file with:

```tsx
import { useTranslation } from "react-i18next";
import { Button } from "@/components/ui/button";
import { useTheme } from "@/lib/theme/useTheme";
import { useMe } from "@/lib/auth/useMe";

export default function SmokePage() {
  const { t } = useTranslation();
  const { resolvedTheme, setTheme } = useTheme();
  const me = useMe();

  return (
    <main className="container mx-auto py-10 space-y-6">
      <h1 className="text-2xl font-bold">{t("app.title")}</h1>

      <section className="space-y-2">
        <p className="text-muted-foreground" data-testid="me-status">
          {me.isLoading
            ? "Loading user…"
            : me.isError
              ? `Not signed in (${me.error instanceof Error ? me.error.message : "error"})`
              : me.data
                ? `Signed in as ${me.data.email} (${me.data.role})`
                : "Unknown"}
        </p>
      </section>

      <section className="flex items-center gap-3">
        <Button
          variant="outline"
          onClick={() => setTheme(resolvedTheme === "dark" ? "light" : "dark")}
          aria-label={t("theme.toggle")}
          data-testid="theme-toggle"
        >
          {t("theme.toggle")}
          <span className="ml-2 text-xs text-muted-foreground" data-testid="resolved-theme">
            ({resolvedTheme})
          </span>
        </Button>

        <Button data-testid="login-cta">{t("nav.login")}</Button>
      </section>
    </main>
  );
}
```

- [ ] **Step 2: Modify `web/src/routes/_smoke/SmokePage.test.tsx`** to assert i18n string + theme toggle + useMe under MSW

Replace the file with:

```tsx
import { describe, expect, it } from "vitest";
import { render, screen, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { QueryClientProvider } from "@tanstack/react-query";
import { makeQueryClient } from "@/lib/query/client";
import { ThemeProvider } from "@/lib/theme/ThemeProvider";
import "@/lib/i18n";
import SmokePage from "./SmokePage";

function renderPage() {
  const client = makeQueryClient();
  return render(
    <ThemeProvider>
      <QueryClientProvider client={client}>
        <SmokePage />
      </QueryClientProvider>
    </ThemeProvider>,
  );
}

describe("<SmokePage />", () => {
  it("renders the i18n title and login CTA", async () => {
    renderPage();
    expect(
      await screen.findByRole("heading", { name: /fenadigital/i }),
    ).toBeInTheDocument();
    expect(screen.getByTestId("login-cta")).toHaveTextContent(/log in/i);
  });

  it("shows the mocked admin from useMe()", async () => {
    renderPage();
    await waitFor(() =>
      expect(screen.getByTestId("me-status")).toHaveTextContent(
        /demo@fenadigital\.com.*admin/i,
      ),
    );
  });

  it("toggles theme from light → dark", async () => {
    const user = userEvent.setup();
    renderPage();
    const toggle = await screen.findByTestId("theme-toggle");
    const initial = screen.getByTestId("resolved-theme").textContent;
    await user.click(toggle);
    await waitFor(() =>
      expect(screen.getByTestId("resolved-theme").textContent).not.toBe(initial),
    );
  });
});
```

- [ ] **Step 3: Run the suite and verify all tests pass**

Run:
```bash
cd web && pnpm test
```
Expected: every test passes — `SmokePage` (3), `useMe` (1), `client` (4), `keys` (4). 12 tests total.

- [ ] **Step 4: Commit**

```bash
git add web/src/routes/_smoke/SmokePage.tsx web/src/routes/_smoke/SmokePage.test.tsx
git commit -m "F1: expand smoke page with Button, i18n title, theme toggle, useMe; component test"
```

---

### Task 17: ESLint + Prettier

**Files:**
- Create: `web/eslint.config.js`
- Create: `web/.prettierrc`
- Create: `web/.prettierignore`

- [ ] **Step 1: Install ESLint, plugins, and Prettier**

Run:
```bash
cd web && pnpm add -D \
  eslint@^9.13.0 \
  @eslint/js@^9.13.0 \
  typescript-eslint@^8.11.0 \
  eslint-plugin-react@^7.37.2 \
  eslint-plugin-react-hooks@^5.0.0 \
  eslint-plugin-react-refresh@^0.4.14 \
  eslint-plugin-jsx-a11y@^6.10.1 \
  globals@^15.11.0 \
  prettier@^3.3.3 \
  eslint-config-prettier@^9.1.0
```

- [ ] **Step 2: Write `web/eslint.config.js`** (flat config)

```js
import js from "@eslint/js";
import globals from "globals";
import tseslint from "typescript-eslint";
import react from "eslint-plugin-react";
import reactHooks from "eslint-plugin-react-hooks";
import reactRefresh from "eslint-plugin-react-refresh";
import jsxA11y from "eslint-plugin-jsx-a11y";
import prettier from "eslint-config-prettier";

export default tseslint.config(
  { ignores: ["dist", "coverage", "playwright-report", "src/api/types.ts"] },
  {
    extends: [
      js.configs.recommended,
      ...tseslint.configs.recommended,
      react.configs.flat.recommended,
      react.configs.flat["jsx-runtime"],
      jsxA11y.flatConfigs.recommended,
      prettier,
    ],
    files: ["**/*.{ts,tsx}"],
    languageOptions: {
      ecmaVersion: 2022,
      globals: { ...globals.browser, ...globals.node },
    },
    settings: { react: { version: "18.3" } },
    plugins: {
      "react-hooks": reactHooks,
      "react-refresh": reactRefresh,
    },
    rules: {
      ...reactHooks.configs.recommended.rules,
      "react-refresh/only-export-components": [
        "warn",
        { allowConstantExport: true },
      ],
      "react/prop-types": "off",
      "@typescript-eslint/no-unused-vars": [
        "error",
        { argsIgnorePattern: "^_", varsIgnorePattern: "^_" },
      ],
    },
  },
);
```

- [ ] **Step 3: Write `web/.prettierrc`**

```json
{
  "semi": true,
  "singleQuote": false,
  "trailingComma": "all",
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "arrowParens": "always"
}
```

- [ ] **Step 4: Write `web/.prettierignore`**

```
dist
coverage
playwright-report
test-results
pnpm-lock.yaml
src/api/types.ts
public/mockServiceWorker.js
```

- [ ] **Step 5: Run lint and format check**

Run:
```bash
cd web && pnpm lint && pnpm format:check
```
Expected: both exit 0. If lint surfaces errors in the files written above, run `pnpm lint:fix && pnpm format` and re-run.

- [ ] **Step 6: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/eslint.config.js web/.prettierrc web/.prettierignore
git commit -m "F1: ESLint flat config (ts-eslint, react, react-hooks, jsx-a11y) + Prettier"
```

---

### Task 18: Playwright config + one E2E for the smoke page

**Files:**
- Create: `web/playwright.config.ts`
- Create: `web/tests/e2e/smoke.spec.ts`
- Create: `web/.env.test`

- [ ] **Step 1: Install Playwright**

Run:
```bash
cd web && pnpm add -D @playwright/test@^1.48.2 && pnpm exec playwright install --with-deps chromium
```
Expected: `@playwright/test` under `devDependencies`; Chromium browser cached.

- [ ] **Step 2: Write `web/.env.test`** (used by Playwright to enable MSW during E2E)

```
VITE_USE_MOCKS=1
```

- [ ] **Step 3: Write `web/playwright.config.ts`**

```ts
import { defineConfig, devices } from "@playwright/test";

export default defineConfig({
  testDir: "./tests/e2e",
  timeout: 30_000,
  expect: { timeout: 5_000 },
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: [["html", { open: "never" }], ["list"]],
  use: {
    baseURL: "http://localhost:5173",
    trace: "on-first-retry",
    screenshot: "only-on-failure",
  },
  projects: [
    { name: "chromium", use: { ...devices["Desktop Chrome"] } },
  ],
  webServer: {
    command: "pnpm dev --mode test",
    url: "http://localhost:5173",
    reuseExistingServer: !process.env.CI,
    timeout: 60_000,
    env: { VITE_USE_MOCKS: "1" },
  },
});
```

- [ ] **Step 4: Write `web/tests/e2e/smoke.spec.ts`**

```ts
import { test, expect } from "@playwright/test";

test.describe("F1 smoke page", () => {
  test("renders the i18n title and shows the mocked admin", async ({ page }) => {
    await page.goto("/");
    await expect(page.getByRole("heading", { name: /fenadigital/i })).toBeVisible();
    await expect(page.getByTestId("me-status")).toContainText(/demo@fenadigital\.com/);
    await expect(page.getByTestId("me-status")).toContainText(/admin/);
  });

  test("theme toggle changes the resolved theme and the <html> class", async ({ page }) => {
    await page.goto("/");
    const initialClass = await page.locator("html").getAttribute("class");
    const initialResolved = await page.getByTestId("resolved-theme").textContent();

    await page.getByTestId("theme-toggle").click();

    await expect.poll(async () => page.locator("html").getAttribute("class")).not.toBe(
      initialClass,
    );
    await expect.poll(async () => page.getByTestId("resolved-theme").textContent()).not.toBe(
      initialResolved,
    );
  });
});
```

- [ ] **Step 5: Run the E2E suite**

Run:
```bash
cd web && pnpm test:e2e
```
Expected: 2 tests pass.

- [ ] **Step 6: Commit**

```bash
git add web/package.json web/pnpm-lock.yaml web/playwright.config.ts \
        web/tests/e2e/smoke.spec.ts web/.env.test
git commit -m "F1: Playwright config + smoke E2E (page renders + theme toggle works)"
```

---

### Task 19: Cloudflare Pages `_redirects` (SPA fallback)

**Files:**
- Create: `web/public/_redirects`

- [ ] **Step 1: Write `web/public/_redirects`**

```
/*    /index.html   200
```

(Cloudflare Pages copies anything under `public/` into the build output; this rule routes every unmatched path back to the SPA so React Router takes over.)

- [ ] **Step 2: Verify the file is included in the build**

Run:
```bash
cd web && pnpm build && test -f dist/_redirects && echo "ok: _redirects in dist/"
```
Expected: `ok: _redirects in dist/`.

- [ ] **Step 3: Commit**

```bash
git add web/public/_redirects
git commit -m "F1: Cloudflare Pages _redirects (SPA fallback)"
```

---

### Task 20: GitHub Actions workflow for the frontend

**Files:**
- Create: `.github/workflows/frontend.yml`

- [ ] **Step 1: Write `.github/workflows/frontend.yml`**

```yaml
name: Frontend CI

on:
  push:
    branches: [main]
    paths:
      - "web/**"
      - "backend/schema.yml"
      - ".github/workflows/frontend.yml"
  pull_request:
    paths:
      - "web/**"
      - "backend/schema.yml"
      - ".github/workflows/frontend.yml"

jobs:
  ci:
    runs-on: ubuntu-latest
    timeout-minutes: 20
    defaults:
      run:
        working-directory: web

    steps:
      - uses: actions/checkout@v4

      - uses: pnpm/action-setup@v4
        with:
          version: 9

      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "pnpm"
          cache-dependency-path: web/pnpm-lock.yaml

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Typecheck
        run: pnpm typecheck

      - name: Lint
        run: pnpm lint

      - name: Prettier check
        run: pnpm format:check

      - name: Unit + component tests
        run: pnpm test --coverage

      - name: Cache Playwright browsers
        uses: actions/cache@v4
        with:
          path: ~/.cache/ms-playwright
          key: pw-${{ runner.os }}-${{ hashFiles('web/pnpm-lock.yaml') }}
          restore-keys: pw-${{ runner.os }}-

      - name: Install Playwright browsers
        run: pnpm exec playwright install --with-deps chromium

      - name: Playwright E2E
        run: pnpm test:e2e
        env:
          VITE_USE_MOCKS: "1"

      - name: Build
        run: pnpm build

      - name: OpenAPI types up to date (schema-drift gate)
        run: |
          pnpm api:sync
          git diff --exit-code -- src/api/schema.yml src/api/types.ts

      - name: Upload Playwright report on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: playwright-report
          path: web/playwright-report
          retention-days: 7
```

- [ ] **Step 2: Commit**

```bash
git add .github/workflows/frontend.yml
git commit -m "F1: frontend CI (typecheck, lint, vitest, playwright, schema-drift gate)"
```

---

### Task 21: Web README + final local verification

**Files:**
- Create: `web/README.md`

- [ ] **Step 1: Write `web/README.md`**

````markdown
# FenaDigital Web

React SPA for FenaDigital. Talks to the Django + DRF backend over same-origin
requests (Vite proxy in dev; `*.fenadigital.com` cookie scope in prod).

## Stack

Vite 5 · React 18 · TypeScript (strict) · Tailwind v3 · shadcn/ui · React Router v6
· TanStack Query 5 · openapi-fetch · react-i18next · MSW · Vitest · Playwright.

## Prerequisites

- Node 20 (`.nvmrc` pins it)
- pnpm 9

```bash
corepack enable
corepack prepare pnpm@9 --activate
```

## Install

```bash
pnpm install
```

## Daily commands

| Command | What it does |
|---|---|
| `pnpm dev` | Vite dev server on http://localhost:5173 (proxies `/api` → http://localhost:8000) |
| `VITE_USE_MOCKS=1 pnpm dev` | Same, but with MSW serving fake API responses (use when backend isn't running) |
| `pnpm build` | Type-check then production build into `dist/` |
| `pnpm preview` | Serve the built bundle |
| `pnpm typecheck` | `tsc --noEmit` |
| `pnpm lint` | ESLint |
| `pnpm format` / `pnpm format:check` | Prettier write / check |
| `pnpm test` | Vitest (unit + component, jsdom + MSW) |
| `pnpm test:watch` | Vitest in watch mode |
| `pnpm test:e2e` | Playwright (boots dev server with MSW automatically) |
| `pnpm api:sync` | Copy `../backend/schema.yml` into `src/api/` and regenerate `types.ts` |

## API types

The backend publishes an OpenAPI schema at `../backend/schema.yml`. We sync it
into the frontend and regenerate TypeScript types:

```bash
pnpm api:sync
git add src/api/schema.yml src/api/types.ts
```

Both files are committed. CI re-runs `api:sync` and fails if either differs —
that's the schema-drift gate. A PR that consumes a new endpoint must include the
regenerated types in the same commit.

While the backend is still under construction, the script reuses a checked-in
stub schema so the frontend can boot in isolation. The first run after the
backend publishes its real schema overwrites the stub.

## Layout

```
src/
├── api/         # openapi-fetch client, generated types, query-key factory
├── components/
│   ├── ui/      # shadcn primitives (we own them)
│   └── app/     # FenaDigital-specific composites (F2/F3)
├── lib/
│   ├── auth/    # useMe, login flow, RoleRoute (F2 expands)
│   ├── forms/   # unsaved-changes hook, resolvers (F2 adds)
│   ├── i18n/    # i18next setup
│   ├── query/   # QueryClient factory
│   └── theme/   # ThemeProvider + useTheme
├── locales/     # en/, sv/ JSON catalogs (source of truth)
├── mocks/       # MSW handlers, browser/node setup
├── routes/      # one folder per route area (F2/F3 add staff/, portal/, public/)
└── styles/      # globals.css + tokens.css (brand vars)
```

## Deploy

Cloudflare Pages, EU. Build command `pnpm install --frozen-lockfile && pnpm build`,
output `dist/`. `_redirects` provides SPA fallback. Set `VITE_API_URL` per env in
the Pages dashboard.
````

- [ ] **Step 2: Run the full local suite end-to-end**

Run each in turn and confirm it passes:

```bash
cd web && pnpm typecheck
cd web && pnpm lint
cd web && pnpm format:check
cd web && pnpm test
cd web && pnpm test:e2e
cd web && pnpm build
cd web && pnpm api:sync && git diff --exit-code -- src/api/schema.yml src/api/types.ts
```

Expected per command:
- `typecheck`: exits 0, no output.
- `lint`: exits 0, no output.
- `format:check`: exits 0, "All matched files use Prettier code style!".
- `test`: every Vitest test passes (12 tests across 4 files).
- `test:e2e`: 2 Playwright tests pass.
- `build`: exits 0; `dist/` populated.
- `api:sync` + `git diff`: no diff (exit 0).

- [ ] **Step 3: Commit**

```bash
git add web/README.md
git commit -m "F1: web README with commands, layout, and schema-sync notes"
```

---

## Summary

After F1 is implemented, the repository has:

- A working `web/` SPA that boots Vite + React 18 + TypeScript strict, Tailwind v3, and shadcn/ui primitives (`button`, `input`, `label`, `form`, `dialog`, `sonner`, `select`, `card`, `tabs`, `dropdown-menu`).
- A typed `openapi-fetch` client with CSRF middleware, a checked-in stub `schema.yml` + generated `types.ts`, and a `pnpm api:sync` script wired to the backend repo.
- TanStack Query 5 with sensible defaults (no retry on 401/403/404), a query-key factory, a `useMe()` hook.
- React Router v6 data router with a single placeholder route (`/`).
- react-i18next (en default, sv lazy) with bundled `common.json` catalogs.
- Dark-mode `ThemeProvider` persisted to `localStorage` (backend write-through lands in F2).
- MSW handlers for `/api/me/`, enabled in tests always and in dev when `VITE_USE_MOCKS=1`.
- A smoke page that renders a shadcn `Button`, an i18n string, the mocked admin from `useMe()`, and a working theme toggle — covered by both a Vitest component test and a Playwright E2E test.
- ESLint (typescript-eslint + react + react-hooks + jsx-a11y), Prettier, Vitest with 70 % coverage thresholds, Playwright with one chromium project.
- Cloudflare Pages `_redirects` for SPA fallback.
- GitHub Actions workflow that runs typecheck, lint, prettier, vitest (coverage), playwright (browsers cached), build, and the schema-drift gate.

The next plan (**F2 — Auth flows + layouts + profile**) builds: `<MeGate>`, `<RoleRoute>`, `/login` + `/login/2fa`, `/invite/accept`, `/password-reset` (+ confirm), `/email/confirm`, the staff and portal layouts, and the profile page (language + theme write-through to `PATCH /api/me/`, 2FA enrol/disable). The plan after that (**F3**) builds customers/contacts CRUD, audit viewer, documents, and the portal read-only pages.
