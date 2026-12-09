# Subperonline (Suburban Toppers CRM)

Phase 1: UI shell with realistic mock data.
Phase 2: CRM functionality (data, persistence, auth) — TBD.

## Stack

- Next.js 16 (App Router) + TypeScript
- Tailwind CSS v4 (`@theme` block in `src/app/globals.css`)
- Lucide React (icons)
- Recharts (area + donut charts)
- TanStack Table v8 (data tables)
- Space Grotesk (display) + Inter (UI), via `next/font/google`

## Develop

```bash
npm install
npm run dev
```

Open http://localhost:3000. `next dev` uses the local D1 and R2 bindings from `wrangler.jsonc` (`initOpenNextCloudflareForDev` in `next.config.ts`). Apply the local schema once first:

```bash
npm run db:migrate:local
```

Copy `.env.example` to `.env.local` for `next dev`. The PIN falls back to `1234` when `PIN_CODE` is unset.

## Cloudflare Workers

The app runs on Cloudflare Workers via [`@opennextjs/cloudflare`](https://opennext.js.org/cloudflare/get-started) (worker name `topperonline2`). Leads live in D1. An R2 bucket is bound for later file storage; nothing writes to it yet.

`npm run build` stays `next build` because the OpenNext CLI invokes that script. Use the scripts below for the Workers build.

| Script | What it does |
| --- | --- |
| `npm run preview` | Apply local D1 migrations, `opennextjs-cloudflare build`, then preview in workerd |
| `npm run deploy` | Build and deploy (needs the target Cloudflare account) |
| `npm run upload` | Build and upload a version without deploying it |
| `npm run db:migrate:local` | Apply `migrations/` to the local D1 database |
| `npm run db:migrate:remote` | Apply `migrations/` to the remote D1 database |
| `npm run cf-typegen` | Regenerate `cloudflare-env.d.ts` after binding changes (`--include-runtime false`, so Workers runtime types do not replace the DOM lib) |

Local preview state (including D1 rows) is kept in `.wrangler/` and survives preview restarts. Copy `.dev.vars.example` to `.dev.vars` before previewing. `.dev.vars`, `.env.local`, and `.wrangler/` are gitignored.

### Required secrets

Set these on the Worker. Do not commit them.

| Name | Purpose |
| --- | --- |
| `PIN_CODE` | PIN sign-in. Falls back to `1234` when unset. |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL. Read at request time on the server (clients, dashboard, stock). |
| `SUPABASE_SERVICE_ROLE_KEY` | Supabase service-role key. Server-only. Bypasses RLS. |

`NEXT_PUBLIC_SUPABASE_URL` is also a Next.js public env name. This app reads it with dynamic `process.env` access so a value set only at runtime is visible. Still set it for the **build** (Workers Builds "Build variables and secrets", or `.env.production` locally) if you later reference it as `process.env.NEXT_PUBLIC_SUPABASE_URL` — Next inlines that form at build time.

### Deploy

Do this from a machine logged into the Cloudflare account that will own `www.suburbantoppers.net`. This repo does not deploy by itself.

1. `npm install`
2. Create the database and paste its id into `wrangler.jsonc`, replacing the `database_id` placeholder `00000000-0000-0000-0000-000000000000`:

   ```bash
   npx wrangler d1 create topperonline2-db
   ```

3. Apply migrations to that database (includes the demo leads in `migrations/0002_seed_leads.sql`; remove that file first if production should start empty):

   ```bash
   npm run db:migrate:remote
   ```

4. Create the R2 bucket named in `wrangler.jsonc`:

   ```bash
   npx wrangler r2 bucket create topperonline2-storage
   ```

5. Set secrets (each command prompts for the value; do not pass it as an argument):

   ```bash
   npx wrangler secret put PIN_CODE
   npx wrangler secret put NEXT_PUBLIC_SUPABASE_URL
   npx wrangler secret put SUPABASE_SERVICE_ROLE_KEY
   ```

6. Deploy. `wrangler.jsonc` attaches the custom domain `www.suburbantoppers.net`. The zone `suburbantoppers.net` must already be on the same account.

   ```bash
   npm run deploy
   ```

`wrangler secret put` deploys a new version immediately. Until `database_id` is a real id from step 2, remote migrate and deploy cannot see the database.

Bindings: D1 `DB` → `topperonline2-db`, R2 `STORAGE` → `topperonline2-storage` (`src/lib/storage.ts`).

## Project structure

```
src/
  app/                  # Next.js App Router
    layout.tsx          # Root layout (fonts, metadata)
    page.tsx            # Redirects to /dashboard
    globals.css         # Design tokens (@theme) + base styles
    dashboard/          # Dashboard page
    clients/            # Clients list + [id] record
    leads/              # Leads & Outreach
    stock/              # Stock (3 tabs)
    schedule/           # Schedule (dual-location calendar)
    reports/            # Reports index + [type] sub-pages
    maintenance/        # Maintenance index + [section] sub-pages
  components/
    ui/                 # Bespoke design-system primitives
    layout/             # App shell, sidebar
    charts/             # Recharts wrappers
  lib/
    utils.ts            # cn(), formatters
    mock-data.ts        # Hardcoded placeholder data
```

## Design reference

The full visual spec is in `/DESIGN.md` at the repo root (or in the chat
where it was shared). The `@theme` block in `globals.css` is the single
source of truth for all design tokens.
