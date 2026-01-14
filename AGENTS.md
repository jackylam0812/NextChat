# Repository Guidelines

## Project Structure & Module Organization

- `app/`: Next.js App Router source (UI, routes, server handlers). Key areas include `app/components/`, `app/api/`, and `app/config/`.
- `public/`: Static assets served by Next.js.
- `docs/`: Project documentation and screenshots (`docs/images/`).
- `test/`: Jest tests (`*.test.ts(x)`).
- `src-tauri/`: Tauri desktop app wrapper (Rust + config).
- `scripts/`: Maintenance utilities (e.g., `scripts/fetch-prompts.mjs`).

## Build, Test, and Development Commands

Use Yarn Classic (`packageManager: yarn@1.x`):

- `yarn install`: Install dependencies.
- `yarn dev`: Local web dev server (also watches/rebuilds masks).
- `yarn build` / `yarn start`: Production build and serve.
- `yarn lint`: ESLint via `next lint`.
- `yarn test`: Run Jest in watch mode.
- `yarn test:ci`: Run Jest once (CI-friendly).
- `yarn app:dev` / `yarn app:build`: Run/build the Tauri desktop app.

## Coding Style & Naming Conventions

- TypeScript + React; prefer small, focused modules under `app/`.
- Formatting: Prettier (2 spaces, `printWidth: 80`, semicolons, double quotes).
- Linting: `next/core-web-vitals` + `unused-imports` (warn). Pre-commit runs `lint-staged` on `app/**/*.{js,ts,jsx,tsx,...}`.
- Tests: name files `*.test.ts` / `*.test.tsx` in `test/` (or near the module when appropriate).

## Testing Guidelines

- Framework: Jest + `@testing-library/*` with `jsdom` (`jest.config.ts`).
- Keep tests deterministic; avoid real network calls. Prefer small unit tests for provider/model logic.

## Commit & Pull Request Guidelines

- Commits follow Conventional Commits seen in history: `feat: ...`, `fix: ...`, `docs: ...`, `chore: ...` (imperative, short subject).
- PRs should follow `.github/PULL_REQUEST_TEMPLATE.md`: select a change type, describe what/why, and add screenshots for UI changes. Link issues with `Fixes #123` when applicable.

## Security & Configuration Tips

- Create `.env.local` from `./.env.template` (never commit secrets). Set `OPENAI_API_KEY` and optional provider keys; enable MCP with `ENABLE_MCP=true` when needed.
