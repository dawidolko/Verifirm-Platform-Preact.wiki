# Deployment

The site is hosted on GitHub Pages at https://verifirm.dawidolko.pl (root `CNAME`). The worker in `worker/` is optional and deployed by hand with Wrangler; no workflow deploys it.

## Workflow: `deploy.yml`

File: [.github/workflows/deploy.yml](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/.github/workflows/deploy.yml)

**Triggers:** `push` to `main`, `workflow_dispatch`, and `gh workflow run deploy.yml` from the data workflow.

**Job `verify-and-build`** (Node 24, 15 min): `npm ci`, `npm run verify` (secrets, typecheck, lint, format check, unit tests, build, SEO spec), Chromium install, `npm run test:e2e`, upload `dist/`.

**Job `deploy`**: `actions/deploy-pages@v4`. Concurrency group `pages`.

The workflow does not set `VITE_WORKER_URL`, so the published build runs in direct-from-browser mode and links to VIES.

## Workflow: `refresh-data.yml`

File: [.github/workflows/refresh-data.yml](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/.github/workflows/refresh-data.yml)

**Triggers**

- `schedule`: `cron: '23 5 * * *'` (daily at 05:23 UTC)
- `workflow_dispatch`

**Job** (Node 24, 10 min, concurrency group `refresh-data`)

1. `node scripts/fetch/gleif-stats.mjs`: reads the number of Polish entities with an LEI from `api.gleif.org/api/v1/lei-records` (filtered by `entity.legalAddress.country=PL`) and writes `data/gleif-poland.json`. It fails if the API changes shape.
2. If `data/gleif-poland.json` changed: commit `chore(data): refresh GLEIF snapshot`, rebase, push to `main`, `gh workflow run deploy.yml --ref main`.

Permissions: `contents: write`, `actions: write`; `GH_TOKEN` from `github.token`.

## Worker (optional)

`worker/wrangler.toml` names the worker `verifirm-api` with entry `src/index.ts`. Routes: `GET /api/health`, `GET /api/lookup?q=...&account=...`. Deploy with `cd worker && npx wrangler deploy`, then rebuild the site with `VITE_WORKER_URL`.

## Environment variables

| Name | Purpose |
| --- | --- |
| `VITE_WORKER_URL` | Build-time URL of the optional worker. Empty means direct browser lookups and a VIES link. Also adds the worker origin to the CSP. |
| `ALLOWED_ORIGIN` | Worker variable in `wrangler.toml`: the only origin allowed by CORS (`https://verifirm.dawidolko.pl`) |
| `GH_TOKEN` | Set from `github.token` to trigger the deploy |

No API keys or repository secrets are used.
