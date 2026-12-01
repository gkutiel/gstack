# Blog

Posts are published **without releasing the app**: written as folders in git, stored in the database, pictures in R2.
Without the files service, keep posts in the repository and say that publishing then needs a release. Add `/post`.

## Format

```
blog/<slug>/post.json     date, updated?, image, walkthroughs?
blog/<slug>/<lang>.json   title, description (≤160 characters), blocks
blog/<slug>/social.png    1200×630, shared by all languages
```

- A body is a list of **typed blocks** (paragraph, heading, list, table, link, code box, image, button, slide,
  slideshow), validated by zod, with a generated JSON schema. **Nothing stored is read as HTML**, so a post can never run
  code. A new block type needs a release.
- Numbers that come from code (limits, prices) are variables, not typed text.

## `scripts/blog.ts`

`check` and `preview` are local. `publish`, `unpublish`, `pull` (live version back to a folder), `history` and `rollback`
use the **live** site. `publish` requires committed files and keeps revisions; the site shows it within minutes.

Pages: list, post, feed, sitemap entries, `hreflang`, Open Graph tags, `BlogPosting` JSON-LD.

## Writing rules

- One reader and one question per post, with the words they would search. Answer first. Short paragraphs, headings in
  order, no filler.
- Verify every claim about the product against the code, and claims about others on their own pages (linked, "as of"
  month). Drop what cannot be verified. Say when you compare against your own product.
- Never disclose an open security issue, user data or secrets.
- The slug is short English, the same in all languages, and cannot be renamed.
- Every language, written natively, using the interface's exact button names.
- Pictures only where they help; reuse slideshows.
- Check, preview, look at every language, then **publish only after the developer approves what they saw**. Verify live.
