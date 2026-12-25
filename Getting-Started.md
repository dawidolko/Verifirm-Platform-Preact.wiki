# Getting Started

## Prerequisites

- Node.js 22 or newer (`engines`); CI uses Node 24
- npm

## Clone and install

```bash
git clone https://github.com/dawidolko/Verifirm-Platform-Preact.git
cd Verifirm-Platform-Preact
npm install
```

## Run and build

```bash
npm run dev       # vite dev server
npm run build     # vite build, SSR build of src/entry-server.tsx into .ssr/, then scripts/postbuild.mjs
npm run preview   # vite preview
```

![Home, dark](https://raw.githubusercontent.com/dawidolko/Verifirm-Platform-Preact/main/docs/readme/home-desktop-dark.png)

## Data

```bash
npm run fetch:data   # scripts/fetch/gleif-stats.mjs -> data/gleif-poland.json
```

## Quality checks

```bash
npm run check:secrets
npm run typecheck     # tsc --noEmit
npm run lint
npm run format
npm run format:check
npm run test:unit     # vitest run
npm run verify        # check:secrets, typecheck, lint, format:check, test:unit, build, test:seo
```

## Browser tests

```bash
npm run build
npx playwright install chromium
npm run test:e2e      # starts its own static server for dist/
npm run test:seo
```

`npm test` runs `test:unit` and `test:e2e`, so build first.

## Optional: the worker

The site works without it. To check VIES automatically:

```bash
cd worker
npx wrangler deploy
cd ..
VITE_WORKER_URL=https://<your-worker-url> npm run build
```

See [worker/README.md](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/worker/README.md).
