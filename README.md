# Ethical Access

Nigerian SME & retail business mobilization platform — registers businesses and
builds a structured database for referral to participating non-interest /
ethical financing partners.

## What's built in this scaffold

- Next.js 14 (App Router) + TypeScript + Tailwind, styled to the navy/emerald
  "passbook" design direction
- **Landing page** (`app/page.tsx`)
- **Registration wizard** (`app/register/`) — wired to a real API route that
  writes to Postgres via Prisma
- **Business-owner dashboard** (`app/dashboard/`) — profile completeness,
  status, financing interest
- **Admin dashboard** (`app/admin/`) — KPIs, state/sector breakdowns,
  business database table
- **Agent portal** (`app/agent/`) — agent ID, tracked registration link,
  performance stats, registered-businesses list
- **Partner portal** (`app/partner/`) — referred businesses with an
  interactive status pipeline
- API route `app/api/registrations` that writes to Postgres via Prisma
- Complete Prisma schema (`prisma/schema.prisma`) covering every entity from
  the spec: Users, Businesses, Locations, Sectors, FinancingInterests, Agents,
  Partners, Referrals, ReferralRules, Notifications, AuditLogs, Consents

**Frontend status:** all five pages are complete, responsive, and deployable
as-is. The dashboard, admin, agent, and partner pages currently render
**sample data** hard-coded in each `page.tsx` — there's no auth or per-role
data-scoping wired up yet, so anyone who reaches `/admin` today sees the same
sample rows. That's the next piece of backend work.

## What's NOT built yet — hand this to Claude Code

- OTP-based login and role-based routing/access control (who can see
  `/admin`, `/agent`, `/partner`, and which partner sees which referrals)
- Real queries replacing the sample data in `dashboard`, `admin`, `agent`,
  and `partner` pages
- The referral rules engine (auto-assigning businesses to partners)
- Notifications (SMS/WhatsApp/email), audit logging, CSV/Excel/PDF export

Use `ethical-access-claude-code-prompt.md` (the full build spec) as the
prompt for Claude Code, pointed at this repo, and build in the order listed
in section 8 of that document. Claude Code can run `npm install`, edit these
files directly, run the dev server, and iterate — which this chat interface
can't do for a project this size.

## Local setup

```bash
npm install
cp .env.example .env        # fill in DATABASE_URL
npx prisma db push          # creates tables from schema.prisma
npm run dev                 # http://localhost:3000
```

## Deployment

**Database** — create a free Postgres instance on one of:
- [Neon](https://neon.tech)
- [Supabase](https://supabase.com)
- [Railway](https://railway.app)

Copy the connection string into `DATABASE_URL` (both locally in `.env` and in
your hosting provider's environment variables).

**App hosting** — [Vercel](https://vercel.com) is the simplest path for
Next.js:

1. Push this repo to GitHub
2. Import the repo in Vercel
3. Add the `DATABASE_URL` environment variable in the Vercel project settings
4. Deploy — Vercel runs `npm run build` automatically
5. After the first deploy, run `npx prisma db push` once (locally, pointed at
   the production `DATABASE_URL`) to create the tables in production

**Domain** — point your custom domain at the Vercel project once it's live.

## Notes

- Registration IDs (`EA-2026-000001`) are generated sequentially from the
  business count — fine for MVP, but move to a proper sequence/lock once
  multiple registrations can happen concurrently at scale.
- OTP login, the admin dashboard, agent portal, and partner portal are
  intentionally out of this scaffold — see "What's NOT built yet" above.
