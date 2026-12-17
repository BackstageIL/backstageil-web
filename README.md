# BackstageIL Web

Website for BackstageIL: technical information about performance venues and halls in Israel, for
technicians, stage managers and production crews.

## How it works

- [Astro](https://astro.build) with React components. Every venue and hall page is built to
  plain HTML from the [BackstageIL API](https://github.com/BackstageIL/backstageil-api) at build
  time, in one call. A visitor's browser calls the API only to send the contribution form.
- Live at https://www.backstageil.com (Hebrew: /he/). Hosted on Vercel (static); the domain is
  registered at Namecheap, whose DNS points `www` (CNAME) and `backstageil.com` (A, redirects
  to www) to Vercel. The API triggers a rebuild through a Vercel deploy hook after every
  admin change, so the site shows new data about 1-2 minutes later.
- English and Hebrew (`/he/`): every UI string is in both `src/i18n/en.ts` and `src/i18n/he.ts`. Venue
  data is stored in English; names and addresses also in Hebrew. The Hebrew pages keep the same
  left-to-right layout.

## Pages

| Page                                                                          | What it shows                                                                        |
| ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `/`                                                                           | Search and filters over all venues                                                   |
| `/venues/<venue>/`                                                            | The venue: photo, address, navigation links, its halls                               |
| `/venues/<venue>/halls/<hall>/`                                               | The hall's technical document, stage drawing with a 3D view, pictures, places nearby |
| `/vendors/`, `/vendors/<vendor>/`                                             | Vendors directory, filtered by type and region                                       |
| `/send/`                                                                      | Form to send information or files; nothing is published without review               |
| `/about/`, `/contact/`, `/donate/`, `/terms/`, `/privacy/`, `/accessibility/` | Text pages                                                                           |

Link-preview images are drawn at build time (`/og/`). Redirects from old addresses and the security
headers are in `vercel.json`.

## Develop

Requires Node 24 (see `.nvmrc`).

```bash
npm ci                 # install (locked)
npm run dev            # http://localhost:4321, reads the production API by default
npm run build          # build every page into dist/
npm run preview        # serve the built site
npm run check          # type check (astro check)
npm run lint           # ESLint
npm run format         # Prettier (format:check in CI)
npm test               # unit tests (Vitest)
npm run gen:api        # regenerate src/lib/api-types.ts from the API's OpenAPI schema
```

Settings (all optional, see `.env.example`): `API_URL`, `SITE_URL`, `PUBLIC_CONTACT_EMAIL`.

## Maintain

Checks, updates, merging and incidents for both repos, also for Claude agents:
[maintenance guide](https://github.com/BackstageIL/backstageil-api/blob/main/docs/maintenance.md).
