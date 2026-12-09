# Pornarr

Self-hosted media manager: Python API and workers (`apps/api`, `apps/worker`,
`packages/core`) and a React web app (`apps/web`, `packages/ui`). Everything runs
in Docker Compose. Full conventions live in `docs/contributing/`.

## Build and run

```bash
make setup        # first run: .env and download directories
make up           # postgres, redis, api, workers, vite (http://localhost:5173)
make down
make migrate      # apply alembic revisions
make openapi      # regenerate openapi.json and the API client after an API change
```

## Checks

```bash
make lint         # ruff + biome
make typecheck    # ty + tsc
make test         # pytest -m "not integration" + vitest
make check        # lint, typecheck, test and `alembic check` -- what CI blocks on
make test-integration   # real PostgreSQL, Redis, qBittorrent, SABnzbd
make test-e2e           # Playwright, run locally; CI only runs tests/e2e/smoke.spec.ts
```

`packages/core` is pure (no I/O) and held to 95% line coverage.

## Workflow

- `feat/*`, `fix/*`, `chore/*` branch off `develop`, open a PR to `develop`
  (squash merge).
- `develop` goes to `main` by PR with a merge commit. `main` accepts PRs from
  `develop` only, and a push to `main` rolls out a release.
- Never push to `main` or `develop` directly; never force-push.
- Conventional Commits; the type decides the released version (`feat` minor,
  `fix` patch). PR titles must be conventional too.
- Branch names: lowercase, hyphens, issue number when there is one
  (`feat/142-torznab-adapter`).
- Stage files by path, not with `git add -A`.
- The API contract (`openapi.json`) changes first; both code owners approve it.

See `docs/contributing/workflow.md`, `testing.md` and `releases.md`.
