# Contributing to B.Tech 3D Portfolio Template

## Local Setup

```bash
npm ci
npm run dev
```

Use Node.js **22.22+** or **24.x** LTS to match the engine requirements in `package-lock.json`.

## Code Conventions

- Centralize customizable profile, project, skill, and education data in `src/data/portfolio.ts` with types in `src/types/portfolio.ts`.
- Follow `.editorconfig` defaults (UTF-8, LF, 2 spaces, final newline).
- Keep `.env*`, `dist/`, `test-results/`, and `*.tsbuildinfo` untracked.

## Verification Before Opening a PR

```bash
npm run lint
npm run typecheck
npm test
npm run build
```
