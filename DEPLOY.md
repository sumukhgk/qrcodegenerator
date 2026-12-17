# Deploy guide — Dynamic QR Manager

Your Supabase database is already set up: the schema is installed and your admin user works.
These steps put the app online at a permanent address so printed QR codes work from any phone.

> **Important:** every printed QR contains the domain from `NEXT_PUBLIC_SITE_URL`.
> Choose a domain you will keep for years (for example `qr.ultimategrowth.in`) **before** printing any cards.
> If the domain changes later, every card already printed stops working.

---

## Option A: Vercel (recommended, free tier is enough)

### 1. Put the code on GitHub
1. Unzip this folder.
2. Create a new **private** repository at <https://github.com/new>.
3. Upload all files, either by dragging the unzipped folder contents onto the repo page ("uploading an existing file") or with git:
   ```bash
   git init
   git add .
   git commit -m "Dynamic QR Manager"
   git branch -M main
   git remote add origin https://github.com/YOUR-USER/YOUR-REPO.git
   git push -u origin main
   ```

### 2. Import into Vercel
1. Go to <https://vercel.com/new> and import the repository. Vercel detects **Next.js** automatically.
2. Before clicking **Deploy**, open **Environment Variables** and add the four values below (they are also in `.env.example`):

| Name | Value |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | `https://zkzcpfitpuezgntycsup.supabase.co` |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | `sb_publishable_B13H7PxZ8aZFu1cmUOMSnA_EMxP40VG` |
| `NEXT_PUBLIC_SITE_URL` | your final domain, e.g. `https://qr.ultimategrowth.in` (no trailing slash) |
| `SCAN_IP_SALT` | any long random text (already generated in `.env.example`) |

3. Click **Deploy**. It takes about 2 minutes.

### 3. Connect your domain
1. In Vercel go to **Project → Settings → Domains → Add**, and enter e.g. `qr.ultimategrowth.in`.
2. Vercel shows a DNS record (usually a **CNAME** to `cname.vercel-dns.com`). Add it at your domain provider (GoDaddy, Hostinger, Cloudflare, etc.).
3. Wait until Vercel shows **Valid Configuration**. HTTPS is set up automatically.
4. If `NEXT_PUBLIC_SITE_URL` was not your final domain yet, update it now and **redeploy** (Deployments → ⋯ → Redeploy). The value is built into the app, so a redeploy is required.

### 4. Tell Supabase about the new address
In Supabase go to **Authentication → URL Configuration** and set:
- **Site URL:** `https://qr.ultimategrowth.in`
- **Redirect URLs:** add `https://qr.ultimategrowth.in/**`

### 5. Lock down sign-ups
Supabase → **Authentication → Sign In / Providers → Email**: turn **off** "Allow new users to sign up".
Add new admins yourself (Authentication → Users → Add user), then run this in the SQL Editor:
```sql
insert into public.admins (user_id, email)
select id, email from auth.users where email = 'new-admin@example.com'
on conflict do nothing;
```

### 6. Test before printing
1. Sign in at your domain and create one QR code.
2. Download its PDF, print it on paper, and scan it with **two different phones** (camera app).
3. Change the destination in the dashboard and scan again: it should go to the new link.
4. Deactivate it and scan: you should see the "not active" page. Reactivate it.

Only start bulk printing after this test passes.

---

## Option B: Any Node.js host (VPS, Render, Railway, Hostinger Node)

Requires Node.js 18.18 or newer.
```bash
npm install
# create .env.local (or set the same 4 environment variables in your host's panel)
npm run build
npm start          # serves on port 3000; put Nginx/Caddy with HTTPS in front
```

---

## What's in this package

| Path | Purpose |
|---|---|
| `supabase/migrations/0001_init.sql` | Full database schema. **Already applied to your project.** Only re-run it for a brand-new Supabase project. It is safe to re-run. |
| `supabase/schema.test.mjs` | Automated database tests (optional) |
| `src/` | Application source (dashboard, redirect route, card templates, PDF/PNG export) |
| `.env.example` | Environment variables, pre-filled with your Supabase project values |
| `README.md` | Features, architecture and security model |
| `package.json`, `package-lock.json` | Dependencies with exact locked versions |

`node_modules` and build output are not included; the host installs and builds them.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Login works but you see "Access pending" | Your user isn't an admin. Run the SQL in step 5 with your email. |
| QR scans open `localhost` | `NEXT_PUBLIC_SITE_URL` was wrong at build time. Fix it and redeploy, then re-export the cards. Cards already printed with localhost cannot be fixed. |
| "QR code not found" page | The code was mistyped, or the card came from a different database. |
| Build fails on Vercel | Check that all 4 environment variables are set, then redeploy. |
