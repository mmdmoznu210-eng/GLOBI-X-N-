# GLOBI'X N: Front-end Demo

Next.js 14 (App Router), mock data only. Not a live platform.

## Preview
```
npm install
npm run dev
```
Open http://localhost:3000 (site, any valid-looking login works) and http://localhost:3000/owner-admin (admin demo).

## Deploy (demo only, free)
1. Push this folder to a GitHub repo.
2. On vercel.com choose "Add New Project", import the repo, keep defaults (Next.js detected), Deploy.
No environment variables needed. Do not present the deployed demo as a live earning platform.

## Demo-only features
- Login/registration (client-side validation only, nothing stored), Fingerprint/Face ID button, forgot password, support
- All balances, transactions, referrals, tasks, memberships (sample data in lib/data.js)
- Submit Proof, withdrawal requests, membership selection (local state, reset on refresh)
- Owner/Moderator role switch and approve/reject actions (UI simulation; real access control must be server-side)
- No payments, gateways, database, email/SMS or real authentication

## Next (after approval)
Supabase auth + PostgreSQL schema, ledger, RLS, manual withdrawal review.
