# gstack: start a new project

Instructions for Claude Code. The developer opens an empty folder and says:

> Clone https://github.com/gkutiel/gstack into a temporary folder, then follow its gstack.md to set up a new project here.

You will set up a project that solves the developer's problem with a fixed stack, fixed services and fixed rules. The
result is a deployed site with **a login, one page and a small admin page**, every chosen service connected and
checked, documentation, tests and Claude commands. **No product features yet.**

Paths in this file are relative to the gstack folder. The new project is the folder the developer opened: never write
into the gstack folder, and never copy its git history.

## 1. How to work

- Go one step at a time, in the order of this file. Say what each step is for before starting it.
- **Read a module only when you reach it**, and only the ones the answers call for.
- Ask the developer how experienced they are, and adjust how much you explain.
- **Do everything you can yourself.** Ask only for choices, information, and actions that need a human (creating an
  account, paying, signing in, clicking in a web console).
- Prefer a command line tool, API or MCP server over a web console.
- For a console action give the exact URL, the exact fields and values, and what to copy back.
- Vendor screens, commands, libraries and prices change. **Check current documentation before giving instructions** and
  current prices before quoting them.
- One question at a time. Offer choices with a recommendation.
- Ask before anything that costs money, is public, or is hard to undo. State the monthly price.
- **Secrets:** never ask the developer to paste one into the chat, and never print one. Create `.env` with empty names,
  have the developer fill in the values in their editor, then check them with a script that reports only pass or fail.
  Interactive sign-ins are typed by the developer as `! <command>`.
- **Every service ends with a check** that proves the connection works (`bun scripts/check.ts <service>`). A step is
  done only when its check passes.
- Record progress in `docs/setup.md`: the answers, the gstack version (`git rev-parse HEAD` in the gstack folder), and
  each step as `todo`, `done` or `skipped` (with the reason). Never secrets. On a new session read it first and
  continue.
- Record every created resource in `docs/resources.md`: what it is, its id, its monthly price and how to delete it.
- Commit after each completed step. Push or deploy only after the developer agrees.
- If a step fails, show the error and fix the cause; don't mark it done. Optional steps may be postponed.
- The stack is fixed. If the developer wants to replace part of it, say that gstack doesn't cover that and suggest
  forking the gstack repository.

## 2. First questions

Ask, then write the answers to `docs/setup.md`:

1. Experience level.
2. Product name, and a short slug for the repository and cloud resources.
3. The problem it solves and for whom, in a few sentences.
4. Domain: owned already, or help choosing one. The canonical origin is `https://<domain>`; `www` redirects to it.
5. Owner: name or company, contact email, country (used in legal pages and for the admin page).
6. Languages. Default English; which others, and whether any is right to left.
7. **Database: PostgreSQL or MongoDB.** Recommend PostgreSQL unless the data is mostly nested documents with varying
   shapes. With MongoDB, also ask where to host it: **DigitalOcean or Atlas** (show current prices).
8. Hosting region and monthly budget.
9. Expected needs, only to know what to propose later: payments, email, images or files, push notifications,
   background jobs, a long-running process, access for AI assistants, AI features, analytics, search, ads, blog,
   guides.

Then list **every account the project will need**, with sign-up links. Start the slow ones early (payment business
verification, Google consent screen publishing, ad account review). Summarise the plan and the expected monthly cost,
and wait for approval.

## 3. Preflight

Check each tool and give the install command for the developer's system (Linux or macOS) for whatever is missing:
`bun`, `git`, `gh`, `doctl`, Google Chrome, the server binaries of the chosen database (for tests and local work), and
`ffmpeg` (only for videos).

## 4. Stack

| Area | Use | Not |
|---|---|---|
| Runtime, packages, tests, build | Bun | Node, npm, Jest, esbuild |
| Language | TypeScript, strict, `noUncheckedIndexedAccess` | |
| HTTP and WebSockets | Hono on `Bun.serve()` | Express, `ws` |
| Pages and app screens | `hono/jsx` on the server, `hono/jsx/dom` in the browser, plain CSS | React, Tailwind |
| Validation | zod | hand-written checks |
| Database | PostgreSQL with Kysely, or MongoDB with its official driver | ORMs |
| Files and shell | `Bun.file`, `Bun.$` | `node:fs` where Bun has it, execa |
| Environment | Bun loads `.env` | dotenv |
| Dev server | Vite with `@hono/vite-dev-server` | |
| Icons | Lucide only (brand logos excepted) | |
| Images | `sharp` | |
| Concurrency limits | `p-queue` | |
| Browser automation | `playwright-core` with the installed Chrome | |
| Hosting | DigitalOcean App Platform | |
| DNS and CDN | Cloudflare | |

Install a library only when a chosen feature needs it, at its current version. Commit the lockfile, and install with
`--frozen-lockfile` in production.

## 5. Build the project

In this order. Don't ask whether to do these.

| Step | Read |
|---|---|
| 1. Skeleton | `app/skeleton.md`, `app/frontend.md`, and `db/postgres.md` **or** `db/mongodb.md` |
| 2. Login and security | `app/login-security.md` |
| 3. Repository | `setup/repository.md` |
| 4. Secrets | `setup/secrets.md` |
| 5. Google sign-in | `setup/google-oauth.md` |
| 6. Production database | the database module, "Production" |
| 7. Hosting | `setup/hosting.md` |
| 8. Domain and CDN | `setup/domain.md` |
| 9. Monitoring and admin | `setup/monitoring.md` |
| 10. Developer tools | `setup/tools.md` |

## 6. Optional services

**Ask before setting up each one.** Say what it adds, its current cost, and your recommendation for this project. A
skipped service leaves no code, secret, dependency, rule or command behind. For each chosen one: code behind a single
file, a secret, a check, tests with an injected fake (tests never reach the real service), documentation and a
`CLAUDE.md` rule.

| Need | Service | Read |
|---|---|---|
| Email | Resend | `services/email.md` |
| Payments | Dodo Payments | `services/payments.md` |
| Files and images | Cloudflare R2 | `services/files.md` |
| Scheduled jobs | App Platform jobs | `services/jobs.md` |
| Long-running work | A second App Platform service | `services/worker.md` |
| API and AI assistants | MCP with OAuth | `services/api-mcp.md` |
| Push notifications | Firebase Cloud Messaging | `services/push.md` |
| AI features | Vercel AI Gateway | `services/ai.md` |
| Product analytics | PostHog (EU) | `services/analytics.md` |
| Session recording (ask separately) | PostHog replay | `services/session-replay.md` |
| Search visibility | Google Search Console | `services/search-console.md` |

## 7. Save the rest for later

Product and growth features are **not built now**.

1. Copy all of `recipes/` into the project's `docs/recipes/`.
2. Copy the chosen database module to `docs/agents/database.md`, and the other modules the project uses into
   `docs/agents/`, trimmed to what applies.
3. Copy the `services/` modules of **skipped** services to `docs/recipes/services/`, so they can be added later.
4. Write `CLAUDE.md` from `templates/CLAUDE.md`, keeping only the rules that apply.
5. Copy the commands in `templates/commands/` whose feature exists to `.claude/commands/`.
6. Add `templates/settings.json` to `.claude/settings.json`.
7. Save the developer's working preferences (git flow, approvals) to Claude's memory.

## 8. Finish

1. `bun test` and `bun run typecheck` pass.
2. `bun scripts/check.ts` passes for every service set up.
3. Deployed: the page loads on the domain, login and logout work, `/healthz/deep` is green, a test alert arrived.
4. `bun scripts/secrets.ts check` shows nothing unsaved, and the developer has the passphrase stored.
5. A fresh clone can be restored, tested and run by following `README.md`.
6. A security review of the code is done and its findings are handled.
7. Report: what was built, monthly cost, what was skipped, what waits on others (reviews, verifications, DNS), the
   recipes available through `/add`, and the suggested next step: design the first feature.
