---
description: Add, check or rotate a service
argument-hint: "[add|check|rotate] [service]"
---

Request: $ARGUMENTS

- No arguments: run `bun scripts/check.ts` for all services and report.
- `add`: follow `docs/recipes/services/<service>.md`: ask first and state the price; code behind one file, secret, check,
  tests with a fake, docs, a CLAUDE.md rule, `docs/resources.md`.
- `check`: run the service's check and explain any failure.
- `rotate`: create the new secret, update `.env`, `app.yml` and production, check, then revoke the old one;
  `bun scripts/secrets.ts save` and commit.

Never ask for or print a secret.
