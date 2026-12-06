# Second Brain
Static site (index.html) + Supabase (auth + one `brain` table, RLS locked to the owner's email). Deploys on Vercel from `main`.
- `vendor/supabase.js` is `@supabase/supabase-js@2.119.2` (UMD), self-hosted so the CSP stays `script-src 'self'`.
- Backups: `brain_backup` table keeps the last 30 hourly snapshots server-side.
