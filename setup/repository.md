# Repository

1. `git init`, `bun install`; tests and typecheck pass.
2. Ask first, then create a **private** GitHub repository (`gh repo create`), push `main`, create `dev`.
3. Work happens on `dev`. Ship by merging into `main`, then rebase `dev` on `main`. A push to `main` deploys.
4. Have the developer confirm two-factor sign-in is on for GitHub (and for every other service as it is set up).

Check: `bun scripts/check.ts github` confirms the remote exists and is private.
