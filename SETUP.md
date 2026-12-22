# KALAKARI
1. Supabase: create a project, turn off public signup, run `supabase/migrations/001_init.sql` once (skip if already run).
2. Authentication > Users: add your login. Then in SQL Editor:
   `update profiles set role='admin', active=true, full_name='You' where id=(select id from auth.users where email='you@example.com');`
3. Copy `.env.example` to `.env.local` and fill in the URL and anon/publishable key.
4. `npm install`, `npm run check-keys`, `npm run dev`.
5. Deploy: push to GitHub, import in Vercel, add the same two variables.
   Camera scanning needs HTTPS (or localhost). Vercel Hobby is non-commercial only; Supabase Free pauses when idle.

## Not built yet
Custom ticket template editor, PDF, WhatsApp/email sharing, in-app user creation,
ticket reissue button, scan history, staff/event statistics, CSV export, Tailwind/shadcn.

## Test before an event
Each role's login; approve then scan twice; two phones at once; wrong event; pending ticket.
