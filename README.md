# Pocket Ledger

A personal money tracker. React + Vite frontend, Supabase (Postgres + Auth) backend.
This is the foundation that future pages, the mobile apps, and a paid tier are built on.

---

## What's in here

```
src/
  lib/         supabase client + helpers
  context/     AuthContext (session + premium entitlement)
  hooks/       useLedger (all data reads/writes)
  components/  Layout, QuickAdd, CategoryBars, TransactionList
  pages/       Login, Dashboard, Reports, Settings
supabase/
  schema.sql   tables, row-level security, signup triggers
```

**Pages:** Ledger (dashboard), Reports (income + expense breakdowns), Settings (categories, account).
Routing is via `react-router-dom`, so adding more pages is just another `<Route>`.

---

## Setup (about 10 minutes)

### 1. Install
```bash
npm install
```

### 2. Create a Supabase project
- Go to https://supabase.com, create a free project.
- In the dashboard: **SQL Editor → New query**, paste the contents of
  `supabase/schema.sql`, and **Run**. This creates the tables, security rules,
  and the trigger that seeds starter categories for every new user.

### 3. Add your keys
- In Supabase: **Project Settings → API**. Copy the **Project URL** and the
  **anon public** key.
- Copy `.env.example` to `.env` and paste them in:
```bash
cp .env.example .env
```

### 4. Run
```bash
npm run dev
```
Open http://localhost:5173, create an account, and start logging.

> Tip: during development, turn **off** email confirmation in Supabase
> (**Authentication → Providers → Email**) so you can sign in immediately.

---

## How "premium" works (and why it's real)

`profiles.is_premium` lives in the database, not the browser. A trigger blocks
users from setting it themselves — only a trusted server (e.g. a Stripe webhook
using the service-role key) can flip it. So a user can't unlock premium by
editing local storage or network requests.

**To test premium:** in Supabase, open the `profiles` table, find your row,
set `is_premium` to `true`. Reload the app — quick-add custom categories unlocks.

---

## Deploy (free)

It's a static build, so any static host works:

```bash
npm run build      # outputs to dist/
```

- **Cloudflare Pages / Netlify / Vercel:** connect the repo (or drag the `dist`
  folder). Add the two `VITE_SUPABASE_*` env vars in the host's settings.
- Because it uses client-side routing, add a catch-all rewrite to `/index.html`
  (Netlify: a `_redirects` file with `/* /index.html 200`; Vercel/Cloudflare
  handle SPAs automatically).

---

## Roadmap from here

1. **Stripe** for real premium billing (web checkout → webhook flips `is_premium`).
2. **More pages:** budgets, recurring transactions, multiple accounts.
3. **Capacitor** wrapper → submit to the App Store and Google Play.
4. **Bank sync** (Plaid) as a premium feature once there's revenue to cover it.
```
