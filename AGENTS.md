# Repository Guidelines

## Project Structure & Module Organization
- `src/` hosts all TypeScript React code; keep feature-specific components inside `src/components/<FeatureName>/` with colocated hooks or utilities when practical.
- `src/assets/` handles static media referenced by components; import via ES modules to leverage Vite bundling.
- Global styles live in `src/index.css` and `src/App.css`; prefer scoped class names to avoid collisions.
- `public/` contains static files served as-is (e.g., favicons) and is the right place for non-hashed assets referenced by absolute URLs.

## Build, Test, and Development Commands
- `npm run dev` starts the Vite dev server with fast HMR for component iteration.
- `npm run build` runs TypeScript project references (`tsc -b`) and Vite’s production build; use this before submitting large changes to catch type issues.
- `npm run preview` serves the last production build locally, mirroring deployment behavior.
- `npm run lint` executes the ESLint config in `eslint.config.js`; run it prior to every commit to keep CI green once added.

## Coding Style & Naming Conventions
- Use TypeScript with strict typings; favor explicit component props interfaces.
- Follow 2-space indentation, single quotes, and trailing commas per the default ESLint rules.
- React components and files are PascalCase (`ProductCard.tsx`); hooks/utilities use camelCase (`useCartState.ts`).
- Keep components functional and side-effect free; extract reusable logic into hooks within `src/hooks/` when it grows beyond ~30 lines.

## Testing Guidelines
- A formal test harness is not yet configured; plan for Vitest + React Testing Library to stay aligned with Vite.
- Place specs under `src/__tests__/` or next to the component with the `.test.tsx` suffix (`ProductCard.test.tsx`).
- Prefer behavior-focused tests that assert rendered output and accessibility roles.
- When adding tests, target at least smoke coverage for new components before opening a PR.

## Commit & Pull Request Guidelines
- Git history is not initialized; adopt imperative, descriptive commit messages (e.g., `feat: add hero banner`) to set a consistent tone.
- Keep PRs focused: link the issue, outline the solution, list commands run, and attach UI screenshots/GIFs for visible changes.
- Request at least one review before merging and ensure `npm run build` and `npm run lint` pass locally.
