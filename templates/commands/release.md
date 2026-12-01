---
description: Test, merge dev into main, deploy and verify
---

1. Clean tree on `dev`; `bun test` and `bun run typecheck` pass. Stop if not.
2. Check for migrations not yet applied and for `app.yml` changes. Handle each with approval, in the right order
   (migrations before the code that needs them).
3. Show what will be released and ask for approval.
4. Merge `dev` into `main`, push.
5. Watch the deployment (`doctl`). On failure show the logs and propose a fix or rollback.
6. Verify live: the home page, `/healthz/deep`, and what changed.
7. Rebase `dev` on `main` and push it.

Report: what was released, the checks made, anything left to do.
