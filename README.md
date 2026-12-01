<p align="center">
  <img src="assets/banner.png" alt="gstack: from an empty folder to a deployed project with Claude Code" width="100%">
</p>

# gstack

An opinionated stack for starting a new web project with [Claude Code](https://claude.com/claude-code). Claude asks the
questions, sets up each service with you, and deploys the result.

## Start

Open Claude Code in an empty folder and paste:

```
Clone https://github.com/gkutiel/gstack into a temporary folder, then follow its gstack.md to set up a new project here.
```

## What you get

A deployed site with Google login, a landing page, an admin page, monitoring, encrypted secrets, tests and Claude
commands. Features come later, with `/add`.

## The stack

| | |
|---|---|
| Code | Bun, TypeScript, Hono, Hono JSX, zod |
| Database | PostgreSQL with Kysely, **or** MongoDB with zod schemas |
| Hosting | DigitalOcean App Platform, Cloudflare |
| Optional | Resend, Dodo Payments, R2, MCP, Firebase push, Vercel AI Gateway, PostHog, Search Console |
| Later | Credits, waitlist, feedback, guides, blog, SEO, ads and [more](recipes/README.md) |

## Before you start

- You need a computer with Linux or macOS, and Claude Code.
- Some services cost money. Claude shows the price and asks first.
- Claude follows the instructions in this repository. Read [gstack.md](gstack.md) before you use it.
- The generated privacy policy and terms are drafts, not legal advice.

## What's inside

| Path | Contains |
|---|---|
| [`gstack.md`](gstack.md) | The steps Claude follows |
| [`app/`](app) | Skeleton, frontend, login and security |
| [`db/`](db) | PostgreSQL and MongoDB |
| [`setup/`](setup) | Repository, secrets, hosting, domain, monitoring |
| [`services/`](services) | Optional services |
| [`recipes/`](recipes) | Features to add later |
| [`templates/`](templates) | Files copied into your project |

The stack is opinionated on purpose. To change it, fork the repository.

## License

[MIT](LICENSE)
