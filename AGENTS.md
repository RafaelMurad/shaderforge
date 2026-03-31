# ShaderForge

Interactive 3D graphics learning platform. Three.js/WebGL lessons, exercises, live code preview, progress tracking.

## Stack

npm workspaces monorepo. Node >= 18.
- `apps/web` — Vite 5, vanilla TypeScript (no React), Three.js, Monaco Editor
- `apps/api` — Express 4, Prisma 5, SQLite, JWT auth

The two apps communicate via HTTP REST only — no shared TypeScript packages.

## Development

```bash
npm run setup       # install + prisma generate + migrate (run first)
npm run dev         # starts api (port 3001) + web (port 3000) in parallel
```

## Sub-areas

- `apps/web/AGENTS.md` — frontend: 3D scenes, shader editor, curriculum
- `apps/api/AGENTS.md` — backend: auth, progress, exercises, achievements
