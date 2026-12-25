# Verifirm

![Verifirm: a picture of the project above a band with its logo, its name and verifirm.dawidolko.pl](https://raw.githubusercontent.com/wiki/dawidolko/Verifirm-Platform-Preact/images/banner.jpg)

Verifirm helps you check a company before you pay it or sign with it. One search runs across the Polish company register (KRS), the Ministry of Finance VAT white list, GLEIF LEI records and EU VIES, and returns a plain verdict (all clear, check this, stop, or no confirmed match) with a link to every register. Polish is at `/`, English at `/en/`.

It is a static Preact site prerendered to HTML and served by GitHub Pages. The browser queries the VAT white list, KRS and GLEIF directly; no keys are needed and no query is stored. An optional Hono worker in `worker/` can also check VIES, which refuses requests from web pages.

**Live site:** https://verifirm.dawidolko.pl

## Features

- One field for NIP, KRS, REGON, EU VAT number or LEI, with checksum validation in the browser.
- Optional bank account number, checked against the VAT white list.
- Verdict stamp, company card, findings per register with official links, change timeline.
- Pages: home, how it works, registers, twelve example checks (paginated), sources, support, accessibility statement.
- No cookies, no analytics, no stored queries.
- Light and dark themes, section sidebar with scroll-spy, mobile drawer with focus trap; WCAG 2.2 AA rules checked with axe.

![Home, light](https://raw.githubusercontent.com/dawidolko/Verifirm-Platform-Preact/main/docs/readme/home-desktop-light.png)

## Data sources

| Source | Gives | Access |
| --- | --- | --- |
| KRS API (Ministry of Justice) | Entity, legal form, seat, capital | Directly from the browser |
| VAT white list API (Ministry of Finance) | VAT status, registered accounts | Directly from the browser (daily limits) |
| GLEIF API | LEI records; daily count of Polish LEIs | Directly from the browser; snapshot job |
| VIES (European Commission) | EU VAT validity | Link, or via the optional worker |

Details: [.docs/data-sources.md](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/.docs/data-sources.md).

![List of the registers on a desktop, light theme](https://raw.githubusercontent.com/dawidolko/Verifirm-Platform-Preact/main/docs/readme/registers-desktop-light.png)

## Tech stack

From [package.json](https://github.com/dawidolko/Verifirm-Platform-Preact/blob/main/package.json):

- Preact ^10.26.4, preact-render-to-string ^6.8.3 (prerender), Vite ^6.2.6 with `@preact/preset-vite`
- Hono ^4.7.6 for the optional Cloudflare Worker (`worker/`, `wrangler.toml`)
- TypeScript ^5.8.2, plain CSS, Public Sans and Source Serif 4 variable fonts
- Vitest 5, Playwright with `@axe-core/playwright`, ESLint 9, Prettier 3
- Node >= 22 (`engines`); CI uses Node 24

## Pages

- [[Getting Started|Getting-Started]]
- [[Architecture]]
- [[Deployment]]
- [[FAQ]]
- [[Support]]

License: MIT. Data belongs to the official registers. The hero photograph is CC0 (Wikimedia Commons), credited in `data/credits.json`.
