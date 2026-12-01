# Guides and slideshows

A guide is a page of short sections, one per task, each showing an **auto-generated slideshow**: real screenshots of the
running app that zoom to each control, circle it and type into it. Slideshows are never made by hand, so a UI change
costs one command. Build the engine with the first guide. Then add `/guide`.

## Parts

| Part | File | Job |
|---|---|---|
| Script | `walkthrough/scripts/<id>.yml` | What to do and point at |
| Engine | `walkthrough/run.ts` | Runs the script, writes the folder |
| Planner | `walkthrough/plan.ts` | Turns targets into a timeline |
| Translations | `walkthrough/i18n/<lang>.yml` | Another language's words |
| Player | `src/slideshow.tsx`, `public/slideshow.js` | Renders and animates; knows nothing about the content |

## The process

`bun walkthrough/run.ts walkthrough/scripts/<id>.yml [--lang <lang>]`

1. Validate the script and any hand-taken screenshots, reporting all problems at once.
2. Start a throwaway database, seed a dummy user and the data the guide needs, build the client if there is one.
3. Start the dev server on a random port with **external credentials emptied**; uploads stay in memory. Fake anything
   that needs an outside service or process, with harmless values: screenshots are public.
4. Open headless Chrome (1280×800 at 2x, the language's locale and time zone) and sign in with a self-signed session
   cookie, no Google.
5. For each step: open `url`, wait for `wait`, do the `before` actions, measure each target's box as fractions of the
   screen (and the input's font when it will be typed into), take the screenshot, then really type the text and do
   `action`, so the next step shows the result.
6. Plan the timeline per target: pan and zoom to it (about 1.5× to 2.4×), pause, draw a circle or arrow, then type.
7. Write images as AVIF named by content hash, plus `slideshow.json`, into a temporary folder; replace
   `public/walkthrough/[<lang>/]<id>/` only on success. The folder is committed.
8. **Look at every slide** playing: mark on the right element, text inside its field, nothing private.

## Script format

```yaml
id: add-item                 # the file name
title: Add an item
steps:
  - id: fill                 # blog posts refer to it: don't rename
    caption: Type a <b>name</b> and click <b>Add</b>.
    url: "/{lang}/items"
    wait: "form.add"
    targets:
      - { el: "form.add input[name=name]", type: Example }
      - { el: "form.add button", mark: arrow }     # circle (default) | arrow | none
    action: click            # click | type | select | upload (with value)
    el: "form.add button"
  - id: done
    caption: It appears in the list.
    wait: "ul.items li"
    targets: ["ul.items li"]
```

A step may instead use `screenshot:` (a committed PNG of another product, exactly the viewport at 2x) with targets given
as `{ name, box: [x, y, w, h], mark, type }`; `type` first paints over the existing text.

## Data and player

- `slideshow.json`: `{ title, slides: [{ id, image, width, height, alt, caption, timeline }] }`. Timeline events:
  `view {at, duration, center, zoom}`, `circle {at, duration, box, seed}`, `arrow {at, duration, from, to, seed}`,
  `type {at, duration, box, text, size, color, family, weight, inset}`. Coordinates 0..1, times in ms.
- Player: plain script, no library. Hand-drawn looking SVG marks, deterministic by seed. A slide plays when revealed and
  can be replayed; arrows, dots, keyboard and swipe; never advances by itself; the next arrow pulses when done;
  respects reduced motion; lazy-loads; also works as a single embedded slide.

## Rules

- One slideshow per task, a few steps each. Captions are one sentence, saying what to do and why if not obvious.
- Selectors use `name`, classes or `data-*`, never translated text. Dashboard URLs use `{lang}`.
- Translations cover every caption by step id and all sample text, with the market's names, phone numbers and time zone.
  A missing or unused translation fails the run and the tests.
- Right to left: typed text and arrows mirror.
- Invented sample data only. Never real users, real codes or secrets.
- Rerun every language after changing a script or the UI.
