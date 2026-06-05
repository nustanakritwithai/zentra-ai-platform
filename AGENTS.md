# AGENTS.md

## Cursor Cloud specific instructions

### Product overview

Agentra (Zentra AI) is a monolithic TypeScript app: Express API + React/Vite SPA on a single port (default **5000**). See `package.json` scripts and `server/index.ts` for entry points.

### Services

| Service | Command | Notes |
|---------|---------|-------|
| Dev server | `npm run dev` | Vite HMR + Express API |
| Production | `npm run build` then `npm start` | Serves `dist/public` + `dist/index.cjs` |

**External (required for full E2E):** Supabase PostgreSQL (`SUPABASE_URL`, keys in `server/supabase.ts` or env). Optional: `GEMINI_API_KEY`, Google OAuth, Omise, Stripe.

### Dev startup gotcha

The dev server crashes on boot if `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET` are unset: `readGoogleSecret()` in `server/routes.ts` uses CommonJS `require("fs")`, which fails under ESM (`"type": "module"`). Set dummy or real values before `npm run dev`:

```bash
export GOOGLE_CLIENT_ID=dummy GOOGLE_CLIENT_SECRET=dummy
npm run dev
```

### Lint / typecheck / tests

- **Typecheck:** `npm run check` (`tsc`) — no ESLint configured; `tsc` currently reports pre-existing errors in the repo.
- **Tests:** No test runner or test scripts in `package.json`.
- **Build:** `npm run build` validates client + server production bundles.

### Health checks

- `GET /api/db/status` — Supabase connectivity
- `GET /api/config` — frontend Supabase config
- `GET /` — SPA (200 when dev server is up)

### Database migrations

`npm run db:push` needs `DATABASE_URL` (local Postgres); runtime uses Supabase REST, not direct Postgres.

### Hash routing

Frontend routes use Wouter hash mode (e.g. `/#/auth`, `/#/mall`, `/#/shop/:slug`).
