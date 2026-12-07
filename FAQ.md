# FAQ

### Why is VIES only a link?

VIES refuses requests from web pages, so the static site cannot call it. Deploy the optional worker and build with `VITE_WORKER_URL` to check VIES automatically.

### I set `VITE_WORKER_URL` but lookups are blocked.

The variable is read at build time and also adds the worker origin to the CSP `connect-src`. Rebuild after setting it; changing it in a running dev server or on an already built `dist/` has no effect. The worker must also allow your origin in `ALLOWED_ORIGIN` (`worker/wrangler.toml`).

### Do I need any API key?

No. KRS, the VAT white list, GLEIF and VIES are keyless. CEIDG was removed in 0.3.1 because its API needs a token.

### Are my searches stored?

No. There are no cookies, no analytics and no backend storage. Without the worker, the query goes from your browser straight to the registers.

### I get a "rate limited" message.

The VAT white list API has daily limits per client, and the worker allows 30 requests a minute per isolate (it returns HTTP 429). Wait and try again.

### Which identifiers are accepted?

NIP, KRS, REGON, EU VAT number and LEI, validated by checksum in the browser before any request. A Polish bank account number can be added to check it against the VAT white list.

### How fresh is the data?

Lookups are live on each search. Only the count of Polish LEIs (`data/gleif-poland.json`) is a snapshot, refreshed daily at 05:23 UTC.

### `npm test` fails after a fresh clone.

`npm test` includes `test:e2e`, which needs `dist/` and Chromium. Run `npm run build` and `npx playwright install chromium` first, or run `npm run test:unit` alone.

### Which Node version?

`engines` requires Node 22+, and CI runs Node 24.
