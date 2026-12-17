# backstageil-web

Website for BackstageIL: technical information about performance venues and halls in Israel.
Astro 7 (static output) + React components + Tailwind CSS 4, TypeScript strict, Node 24, npm.
Hosted on Vercel; data from the BackstageIL API at build time only.

## Commands

```bash
npm ci                # install (locked)
npm run dev           # dev server, reads the production API (API_URL to override)
npm run build         # build all pages from the API (fails loudly if the API fails)
npm run check && npm run lint && npm run format:check && npm test   # what CI runs, plus build
npm run gen:api       # regenerate src/lib/api-types.ts after API schema changes (commit it)
```

`package.json` `overrides` (BSIL-78) need npm 8.3 or newer (CI: npm 11 with Node 24); an older npm
ignores them and rewrites the lockfile, so use `npx npm@11 install` if the local npm is older.

- `openapi-typescript` 7.13 declares TypeScript 5 only: it runs on our TypeScript 6 (same output).
- `minimatch` 11 (security fix) under ESLint, until ESLint itself moves off minimatch 10.
# backstageil-web

Website for BackstageIL: technical information about performance venues and halls in Israel.
Astro 7 (static output) + React components + Tailwind CSS 4, TypeScript strict, Node 24, npm.
Hosted on Vercel; data from the BackstageIL API at build time only.

## Commands

```bash
npm ci                # install (locked)
npm run dev           # dev server, reads the production API (API_URL to override)
npm run build         # build all pages from the API (fails loudly if the API fails)
npm run check && npm run lint && npm run format:check && npm test   # what CI runs, plus build
npm run gen:api       # regenerate src/lib/api-types.ts after API schema changes (commit it)
```

`package.json` `overrides` (BSIL-78) need npm 8.3 or newer (CI: npm 11 with Node 24); an older npm
ignores them and rewrites the lockfile, so use `npx npm@11 install` if the local npm is older.

- `openapi-typescript` 7.13 declares TypeScript 5 only: it runs on our TypeScript 6 (same output).
- `minimatch` 11 (security fix) under ESLint, until ESLint itself moves off minimatch 10.
  Remove an override once the package's own release covers it.
- `css-what` 8 (security fix, BSIL-85) under svgo, until svgo itself moves off css-what 7.

## Layout and conventions

- `src/pages/` routes (file = URL); dynamic routes use `getStaticPaths()` from the API.
- `src/lib/api.ts` typed, retrying API client (testable without Astro): a build makes one call,
  the site snapshot, and every method reads from it;
  `src/lib/site-api.ts` the instance for this build (`API_URL` from `astro:env`).
- `src/lib/api-types.ts` is generated from the API's OpenAPI schema: never edit by hand.
- Vendors directory (BSIL-79): `/vendors/` (`VendorBrowser.tsx` filters by type and region) and
  `/vendors/<slug>/`; `src/lib/vendors.ts`. Never call a listing "sponsored"; companies that want
  to be listed write to the contact email (handled outside the site).
- React only where the page needs interactivity (islands with `client:*`); everything else is
  `.astro` rendered to HTML at build time.
- Every UI string through i18n (English first, Hebrew later): no hard-coded copy in components.
  Use logical CSS (`ms-`/`pe-`/`start`/`end`) so RTL works later.
- Mobile-first (used backstage on phones); light/dark follows the device.
- Content is neutral facts from the API; the site never stores or shows personal contact
  details. The project email (`PUBLIC_CONTACT_EMAIL`) is the site's contact address; the only
  other contact details shown are a vendor's own business phone and email, which the vendor
  gave for publication (BSIL-79).
- A hall or venue whose URL (slug) changes keeps its old URL: add a permanent redirect in
  `vercel.json` `redirects`, with and without the trailing slash, for `/` and `/he/` (BSIL-83).
- Every behavior change comes with tests (Vitest for `src/lib`).

## Way of work

1. Every change has a Jira ticket in project **BSIL**.
2. Branch `usr/uriel_s/BSIL-XXX` from an up-to-date `main`; commits and PR titles start with `BSIL-XXX:`.
3. Test before push: check, lint, format:check, test and build must pass; the PR says how it was tested.
4. `main` is protected: PR only, the `ci` check must pass, squash merge.

## Confidential info never goes into this repo

`.env` files, tokens and the Vercel deploy hook URL stay out of the repo (Vercel/GitHub settings
only). Only `.env.example` with variable names is committed. gitleaks runs in CI.

## Layout and conventions

- `src/pages/` routes (file = URL); dynamic routes use `getStaticPaths()` from the API.
- `src/lib/api.ts` typed, retrying API client (testable without Astro): a build makes one call,
  the site snapshot, and every method reads from it;
  `src/lib/site-api.ts` the instance for this build (`API_URL` from `astro:env`).
- `src/lib/api-types.ts` is generated from the API's OpenAPI schema: never edit by hand.
- Vendors directory (BSIL-79): `/vendors/` (`VendorBrowser.tsx` filters by type and region) and
  `/vendors/<slug>/`; `src/lib/vendors.ts`. Never call a listing "sponsored"; companies that want
  to be listed write to the contact email (handled outside the site).
- React only where the page needs interactivity (islands with `client:*`); everything else is
  `.astro` rendered to HTML at build time.
- Every UI string through i18n (English first, Hebrew later): no hard-coded copy in components.
  Use logical CSS (`ms-`/`pe-`/`start`/`end`) so RTL works later.
- Mobile-first (used backstage on phones); light/dark follows the device.
- Content is neutral facts from the API; the site never stores or shows personal contact
  details. The project email (`PUBLIC_CONTACT_EMAIL`) is the site's contact address; the only
  other contact details shown are a vendor's own business phone and email, which the vendor
  gave for publication (BSIL-79).
- A hall or venue whose URL (slug) changes keeps its old URL: add a permanent redirect in
  `vercel.json` `redirects`, with and without the trailing slash, for `/` and `/he/` (BSIL-83).
- Every behavior change comes with tests (Vitest for `src/lib`).

## Way of work

1. Every change has a Jira ticket in project **BSIL**.
2. Branch `usr/uriel_s/BSIL-XXX` from an up-to-date `main`; commits and PR titles start with `BSIL-XXX:`.
3. Test before push: check, lint, format:check, test and build must pass; the PR says how it was tested.
4. `main` is protected: PR only, the `ci` check must pass, squash merge.

## Confidential info never goes into this repo

`.env` files, tokens and the Vercel deploy hook URL stay out of the repo (Vercel/GitHub settings
only). Only `.env.example` with variable names is committed. gitleaks runs in CI.
