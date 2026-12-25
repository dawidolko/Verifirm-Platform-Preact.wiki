# Architecture

A Preact app prerendered to static HTML. Lookups run live from the browser against public register APIs; the only scheduled data is a daily GLEIF count used on the site.

## Folder structure

```text
Verifirm-Platform-Preact/
├── .docs/               architecture, data sources, roadmap, TODO
├── .github/workflows/   deploy.yml, refresh-data.yml
├── data/                gleif-poland.json, credits.json
├── lang/                pl.json, en.json
├── public/              icons, images, a11y panel, robots.txt, manifest
├── scripts/
│   ├── fetch/           gleif-stats.mjs
│   ├── lib/inject.mjs   HTML injection helpers for postbuild
│   ├── postbuild.mjs    writes prerendered pages per route and language
│   └── check-secrets.mjs, make-banner.mjs, screenshots.mjs
├── src/
│   ├── components/      SearchWidget, ResultPanel, Stamp, Header, Footer, SectionNav, ...
│   ├── lib/             identifiers (checksums), lookup, dictionaries, i18n, routes, seo (CSP), json-ld
│   ├── pages/           Home, Sections
│   ├── main.tsx         client entry
│   └── entry-server.tsx SSR entry for prerender
├── worker/              optional Hono API for Cloudflare Workers (index, registers, verdict, types)
└── tests/               Vitest unit tests (incl. worker), Playwright e2e and SEO specs
```

## Lookup flow

```mermaid
flowchart LR
  U[User input: NIP / KRS / REGON / VAT / LEI + account] --> V[identifiers.ts checksum]
  V --> L[lookup.ts]
  L -->|VITE_WORKER_URL empty| D[Direct calls from browser]
  D --> WL[wl-api.mf.gov.pl VAT white list]
  D --> KRS[api-krs.ms.gov.pl]
  D --> G[api.gleif.org]
  L -->|VITE_WORKER_URL set| W[worker /api/lookup]
  W --> WL
  W --> KRS
  W --> G
  W --> VI[VIES REST API]
  WL --> R[verdict + company card]
  KRS --> R
  G --> R
  VI --> R
```

## Notes

- The browser and the worker share the register code in `worker/src/registers.ts` and the verdict logic in `worker/src/verdict.ts`.
- Raw register values (Polish legal forms, `Czynny`, GLEIF `ACTIVE`) are mapped to translated labels in `src/lib/dictionaries.ts`; names and addresses are shown exactly as the register gives them.
- The CSP is built in `src/lib/seo.ts`: `connect-src` lists `'self'`, the register origins called from the browser, and the worker origin when `VITE_WORKER_URL` is set. The inline theme script is allowed by hash.
- The worker accepts only fixed upstream hosts and validated identifiers, rate-limits to 30 requests a minute per isolate, allows CORS only from `ALLOWED_ORIGIN`, times out upstream calls after 8 s, and has logging (`observability`) off.

More: [.docs/architecture.md](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/.docs/architecture.md).
