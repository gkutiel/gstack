# Hosting

DigitalOcean App Platform, one `Dockerfile`, spec in `app.yml`. Ask first and state the monthly price.

- A `web` service with `health_check` and `liveness_health_check` on `/healthz`.
- Alerts: deployment failed, domain failed, restarts, memory, CPU.
- Secrets as `type: SECRET`. After setting them, copy the encrypted values back into `app.yml`.
- Deploy on push to `main`.
- Long-running processes finish their work before shutting down during a deploy (a termination grace period).

A push builds the code but **does not apply `app.yml`**. To apply: get the live spec (`doctl apps spec get`), compare,
carry over anything that exists only there, validate, ask, then update.

Also:

- Write the rollback steps for a bad release (code and database) in `docs/monitoring.md`.
- Set a billing alert, or schedule a monthly spending check, for every paid service.

Check: `bun scripts/check.ts hosting` confirms the latest deployment is live and healthy.
