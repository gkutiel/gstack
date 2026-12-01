# Frontend and design

## Visual direction

Before writing pages, agree with the developer on colors, fonts and a simple logo. Use a design skill if one is
available. Show it, and get approval.

## Rendering

- **Hono JSX everywhere.** Server pages use `hono/jsx`; rich app screens use `hono/jsx/dom`. No React, no Tailwind, no
  state library.
- **Build reusable components** whenever something repeats or has a clear job of its own (buttons, form fields, cards,
  dialogs, page sections). Share them between server and client where it makes sense.
- Plain CSS and small scripts in `public/`.
- A rich app is added **when a feature needs it**, not at setup: built by `bun build` into `public/build/`, with
  requests typed through Hono RPC.
- **Live updates** (with the rich app): after a write commits, the server notifies the user's open screens, which reload
  what changed. Components never reload data themselves after saving.
- **Browser crashes** (with the rich app) are reported to the same alerts as server errors.
- Never `dangerouslySetInnerHTML` or a new `raw()` without the developer's explicit approval.

## Static files

Only listed paths are served. `asset(path)` adds a content hash; hashed URLs are cached forever, others are `no-cache`
with a weak ETag. The CDN compresses and caches, the app doesn't.

## Design rules

- Icons: Lucide only, apart from brand logos.
- Mobile first. Check every screen at phone and desktop widths.
- Accessibility: keyboard use, labels, contrast, reduced motion.
- Dark mode follows the system setting, from the first page.
- After a UI change, take screenshots and look at them before saying the work is done.
- Once the product has screens, add tests that open the main ones in a real browser (`playwright-core`).

## Text, languages and search

- Every user-visible string is in `src/i18n`, in every language, written naturally rather than word for word. A test
  checks no language is missing a string.
- With more than one language: pages live under `/<lang>/…`, an unprefixed page redirects by the `lang` cookie and then
  `Accept-Language`, and pages declare `hreflang`.
- CSS uses logical properties, so right-to-left works.
- Public pages have a title, description, canonical URL and a sitemap entry. Private pages are `noindex`.
