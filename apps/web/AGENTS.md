# ShaderForge Web

Vanilla TypeScript frontend — no React/Vue. Interactive 3D learning with Three.js, Monaco editor, and WebGL examples.

## Stack

Vite 5, TypeScript (strict), Three.js, Monaco Editor, GSAP.
Path aliases: `@/*` → `src/*`, plus `@examples/*`, `@utils/*`, `@shaders/*`, `@lessons/*`, `@editor/*`, `@api/*`.
Multi-page build: `index.html` (landing) and `learning.html` (lesson IDE).

## Development

```bash
npm run lint        # must pass clean
npm run build       # tsc && vite build
```

## Conventions

- All shader code is inline template literal strings — no `.glsl` files.
- Raw WebGL examples in `src/examples/` use `src/utils/webgl-utils.ts` for shader compilation.
- Three.js lessons use `THREE.ShaderMaterial` with inline vertex/fragment shaders.
- Monaco editor registers custom `glsl` language mode for syntax highlighting.
- Curriculum modules defined in `src/curriculum/modules/` (6 modules, progressive difficulty).
- API client in `src/api/ApiClient.ts` — connects to backend at `localhost:3001`.
