---
description: Check production, read-only, and diagnose problems
argument-hint: "[symptom]"
---

Symptom: $ARGUMENTS (if empty, a general health check).

**Read only.** No restarts, deploys, writes or messages. No secrets or personal data in the output.

1. Read `docs/monitoring.md`.
2. Check health endpoints, recent deployments, logs, alerts and the database's status.
3. If something is wrong: the evidence, the likely cause, and the smallest fix. Ask before doing anything.
4. For a real incident, add a note to the incident log.

Report: what is healthy, what is not, what could not be checked.
