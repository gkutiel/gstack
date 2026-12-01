---
description: Write a database migration, test it, and apply it after approval
argument-hint: "<what should change>"
---

Change: $ARGUMENTS

1. Read `docs/agents/database.md`.
2. Update the schema and write the migration.
3. Test it on a throwaway database holding the old schema and sample data. Run `bun test` and the typecheck.
4. Show the migration, what it locks or rewrites, and how to undo it.
5. Apply to the **live** database only after approval, before deploying code that needs it.
6. Verify, and report the result.
