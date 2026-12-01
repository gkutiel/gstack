# The initial project

## What it does

- `/`: **one page** with the product name, one sentence about it, and **Login with Google**. Signed in, the same page
  shows the user's email and **Logout**.
- `/admin`: the owner's page (`setup/monitoring.md`).
- `/login`, `/logout`, `/healthz`, `/healthz/deep`, `robots.txt`, `sitemap.xml`, a not-found page.
- `/privacy` and `/terms`: short drafts in English, written from the answers and from what the code really does.
  Google's consent screen needs them. Tell the developer they are drafts, not legal advice.

Nothing else: no dashboard, no API, no sample features.

## Layout

```
src/
  app.tsx          routes and middleware
  server.ts        production entry (Bun.serve, error handlers)
  web-server.ts    server options, including the request size limit
  layout.tsx       page shell
  pages.tsx        the pages
  components/      reusable JSX components
  admin.tsx        the owner's page
  login.tsx        login button and popup pages
  auth.ts          Google sign-in
  session.ts       signed session cookie
  origin.ts        canonical origin, www redirect, same-origin check
  assets.ts        static files and their cache headers
  health.ts        health checks
  discord.ts       alerts
  limits.ts        every limit, no imports
  i18n/            all user-visible strings
  test-setup.ts    test preload
  *.test.ts        tests, next to what they test
public/            only the files listed in assets.ts are served
scripts/           dev.ts, secrets.ts, check.ts
migrations/        see the database module
secrets/           encrypted secrets (committed)
docs/              setup, resources, secrets, monitoring, cookies, limits, agents/, recipes/
.claude/commands/
CLAUDE.md  README.md  config.ts  db.ts  app.yml  Dockerfile
package.json  tsconfig.json  vite.config.ts  bunfig.toml  .gitignore  .dockerignore  todo.txt
```

Keep `src/` flat. Add `job/` and `worker/` only with their modules.

## Rules for the code

- **Scripts:** `dev`, `start` (`NODE_ENV=production bun src/server.ts`), `typecheck`, `test`.
- `config.ts` holds public values (hosts, public ids and keys). `.env` holds secrets.
- Every limit is a constant in `src/limits.ts` and a row in `docs/limits.md`. No literals elsewhere.
- One shared function per action, `(userId, input)` with zod validation. Web routes, the API and MCP tools all call it.
- Each outside service or tricky library is imported by exactly one file, which offers a hook to inject a fake in tests.
- Limit concurrent work with `p-queue`.
- `.gitignore` and `.dockerignore` exclude `.env`, key files and build output; `.dockerignore` also excludes `secrets/`
  and `.git`.
- **Dockerfile:** `oven/bun:1-alpine`, `bun install --frozen-lockfile --production`, copy, run `src/server.ts`.
- **Local development** uses a local database with sample data, **never the live one**. `scripts/dev.ts` starts it.

## Health

- `/healthz` says the process answers and never touches the database.
- `/healthz/deep` checks the database with a timeout, caches the answer briefly, and returns 503 naming the problem.

## Tests

`bunfig.toml` preloads `src/test-setup.ts`, which starts a throwaway local database and points `db.ts` at it. Tests
never reach the live database or a real service.

The skeleton's tests cover: pages answer; login and logout; forged, malformed and logged-out sessions rejected; wrong
OAuth state rejected; cross-origin POST rejected; only the expected cookies are set and no external script is loaded;
files outside the static list are not served; the admin page is hidden from everyone else; health checks; the secrets
script round trip.
