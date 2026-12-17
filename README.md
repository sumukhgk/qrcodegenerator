# Dynamic QR Code Manager

A production-ready admin app for permanent, dynamic QR codes printed on **4 × 4 in** and **6 × 4 in** cards.
Built with Next.js 15 (App Router), Supabase (Postgres + Auth + RLS) and Tailwind CSS.

> **Deploying?** Start with [DEPLOY.md](DEPLOY.md).

## How dynamic QR works here

```
printed QR  ──►  https://YOUR-DOMAIN/r/k7m2xq9p   (permanent, never changes)
                         │
                         ▼  record_scan() in Postgres: logs scan, reads CURRENT destination
                 302 redirect (no-store) ──►  https://wa.me/91…  (editable any time)
```

* Every card gets a database-generated 8-character code (`issued_codes` keeps every code ever issued, so codes are **never reused**).
* The `code` column cannot be updated, and rows cannot be deleted. Triggers enforce both. Deactivate a code instead.
* Editing the destination changes only the redirect target. The printed QR stays the same, and every change is written to the audit log (`qr_events`).
* Inactive codes go to a friendly “not active” page. Scans made while a code is inactive are logged but not counted.
* Link-preview bots (WhatsApp/Facebook/Slack unfurlers, HEAD requests) are redirected but never counted as scans.

## Features

| Area | What you get |
|---|---|
| Dashboard | Total / active / inactive codes, total scans (today, 7 days), 30-day daily chart, top codes, recent activity, latest scans |
| QR management | Search (label, customer, ID, destination), filter (status, size, batch), sort, pagination, per-row activate/deactivate, copy link |
| Individual QR | Live card preview, full-screen preview with safe-zone overlay, destination editing with WhatsApp/Instagram/Forms detection, card design editing, scan stats (total, first, last), daily chart (7/30/90 days), scan log, change history |
| Bulk | Generate 10 / 100 / 500 / 1,000 / up to 5,000 per batch in one set-based SQL insert. Bulk activate/deactivate, change destination, download/print, and select all matching |
| Batches | Per-batch counts and scans, download/print a whole batch, switch a batch on/off |
| Printing | Vector PDF (exact card-size pages, or imposed on Letter/A4/A3/Tabloid/12×18/13×19 with crop marks). PNG at 300 or 600 DPI with DPI metadata (single file or ZIP) |

### Print accuracy

* All geometry is defined in inches in `src/lib/card/layout.ts`. The SVG preview, PNG and PDF are drawn from the same op-list, so the preview matches the print.
* Text is measured with the official Helvetica AFM metrics, so line breaks are the same in every output.
* QR uses error-correction level **Q** (about 25% recovery) and a **4-module quiet zone**, always black on white.
* QR size: 2.3 in on 4×4 cards, 2.6 in on 6×4 cards, about 1.4 mm per module.
* PDF QR codes are true vector paths. PNG QR modules are snapped to whole pixels, so there is no blur.
* 0.25 in safe margin for all text.
* Card text uses the standard PDF Helvetica font. Emoji and non-Latin scripts are removed from printed cards, and the editor warns you when that happens.

## Setup

1. **Create a Supabase project** at <https://supabase.com>.
2. **Run the schema:** open *SQL Editor* and paste and run `supabase/migrations/0001_init.sql`. If you use the CLI, run `supabase db push` instead.
3. **Create your admin user:** *Authentication → Users → Add user* (email + password, auto-confirm).
   The **first user ever created becomes admin automatically**. To add more admins later:
   ```sql
   insert into public.admins (user_id, email)
   select id, email from auth.users where email = 'teammate@example.com';
   ```
   Recommended: *Authentication → Providers → Email*: turn off “Allow new users to sign up”.
4. **Configure env:** copy `.env.example` to `.env.local` and fill in the values:
   * `NEXT_PUBLIC_SUPABASE_URL`, `NEXT_PUBLIC_SUPABASE_ANON_KEY` come from *Project Settings → API*.
   * `NEXT_PUBLIC_SITE_URL` is **your final production domain**. It is baked into every printed QR, so set it before printing. Use a domain you will keep, for example a dedicated subdomain like `https://qr.yourbrand.com`.
   * `SCAN_IP_SALT` is any random string. Scanner IPs are stored only as salted hashes.
5. **Run locally:**
   ```bash
   npm install
   npm run dev      # http://localhost:3000
   ```
6. **Deploy** to Vercel (or any Node host): set the same env vars and point your domain at it.

## Security model

* Only users in `public.admins` can read or modify data. Every table has RLS, and policies call `is_admin()`.
* The public redirect uses only the anon key and the `record_scan()` SECURITY DEFINER function. Anonymous users cannot read any table.
* Scan statistics can only be written by `record_scan()`. Manual updates to `scan_count`, `first_scan_at` and `last_scan_at` are ignored.
* `/dashboard/*` is protected by middleware and server-side session checks. The redirect path skips auth middleware so it stays fast.

## Project structure

```
supabase/migrations/0001_init.sql   schema, triggers, RLS, RPCs
src/app/r/[code]/route.ts           permanent redirect + scan tracking
src/app/dashboard/…                 overview, qr list, qr detail, create, bulk, batches
src/lib/card/layout.ts              the two card templates (inches)
src/lib/card/render.ts              PDF (vector) / PNG (300–600 DPI) / ZIP / sheet imposition
src/lib/card/qr.ts                  QR matrix + vector path (EC level Q, quiet zone 4)
```

## Testing the schema

`supabase/schema.test.mjs` runs the migration in an embedded Postgres (PGlite) with Supabase-style `anon`/`authenticated` roles. It checks:

* RLS (non-admins and anon see nothing)
* permanent codes, blocked deletes, URL validation
* scan counting, bot and inactive handling
* redirects to the updated destination and the audit log
* 1,000-card bulk generation with unique codes
* the analytics RPCs

```bash
npm i -D @electric-sql/pglite
node supabase/schema.test.mjs supabase/migrations/0001_init.sql
```
