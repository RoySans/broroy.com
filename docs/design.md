# Broy.com — Design Notes

Last updated: 2026-12-14

## Intent

broy.com is a personal blog built with Hugo and the Hulga theme (MIT, by
wlh320). The design is quiet and content-first: a text-only brand, a plain
post list, year-grouped archives, and a search page backed by Pagefind.
The site must be production-ready: no dummy content, no broken links,
searchable and indexable.

## Structure

- Minimal hero: tagline only. The site name is an `is-sr-only` `<h1>` so the
  homepage still has a heading for accessibility and SEO.
- Post feed: title, `date ・ category`, then `#tag` links on their own
  right-aligned line. No excerpts, no images.
- Archives grouped by year (using the WIB year), category and tag cards in the
  sidebar, copyright footer with an automatic year plus a theme credit.
- Navigation in Indonesian: Beranda, Tentang, Kategori, Tag, Arsip, RSS, Cari.

## Identity

- Site title `Broy`; tagline `Broy | Learning by Doing`.
- Primary color `#1d9bf0`, dark-mode toggle kept.
- No images: no logo, no favicon files, no og:image. Text-only brand.

## Routing

- Every post lives at `/post/<file-name>/` (`permalinks.post =
  "/post/:contentbasename/"`). The URL follows the file name, so editing a
  title never breaks links.
- Taxonomies: `/categories/`, `/tags/`, and per-term pages.
- RSS: `/index.xml` for the whole blog, plus `/categories/<term>/index.xml`
  and `/tags/<term>/index.xml` per term. A human-friendly `/rss/` page lists
  every feed.

## Dates

- Times are displayed in WIB (UTC+7) through `partials/date.html`, so a post
  published late in the evening UTC shows the correct local date.
- `partials/datetime.html` emits the matching ISO 8601 timestamp for `<time>`
  and structured data.

## SEO

Canonical URLs, Open Graph, JSON-LD (WebSite + BlogPosting), sitemap,
robots.txt (blocking `/search/` and `/admin/`), RSS, `lang="id-ID"`, and
descriptive meta tags. The search and 404 pages are `noindex`.

## Building

- `npm run dev` — TinaCMS admin (http://localhost:1313/admin/), Hugo live
  server, and the Pagefind watcher together, writing to `.devsite/`.
- `npm run build` — Hugo + Pagefind into `public/` for publishing. `static/admin`
  is removed from the output because a local Tina admin only works on the dev
  machine.
- `npm run build:tina` — same, but keeps a locally-built Tina admin bundle.
- `public/` is not committed: Cloudflare rebuilds it from source on every push.

## Deployment

Cloudflare Workers static assets, built from source:

- Root directory: repo root (where `wrangler.jsonc` lives).
- Build command: `hugo --minify && npx --yes pagefind@1.6.0 --site public`
- Deploy command: `npx wrangler deploy`

Cloudflare's build image ships Hugo extended 0.147.7, so templates must avoid
APIs newer than that. The html lang comes from `params.htmlLang` via
`partials/lang.html` for this reason.

## Constraints

- `themes/hulga` is vendored as plain files (not a submodule) so the site
  builds from a single clone; all template changes live in `layouts/` and
  `i18n/id.toml`.
- Local Hugo 0.172.0; templates also build on 0.147.7.
