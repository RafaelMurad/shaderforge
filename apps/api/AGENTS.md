# ShaderForge API

Express REST API for user progress, exercise submissions, and achievements. SQLite via Prisma.

## Stack

Express 4, TypeScript (CommonJS output), Prisma 5 (SQLite), JWT auth, Zod validation, Winston logging.

## Development

```bash
npm run build       # tsc
npm run db:migrate  # prisma migrate dev
npm run db:generate # prisma generate
npm run db:studio   # prisma studio
```

## Conventions

- Auth is dual-mode: anonymous (fingerprint-based) or GitHub OAuth.
- Routes in `src/routes/`, services in `src/services/` — one file per domain.
- All request validation via Zod middleware.
- Prisma singleton in `src/lib/database.ts`.
- Config from env vars via `src/config/index.ts`.
