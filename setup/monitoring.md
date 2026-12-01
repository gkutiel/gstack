# Monitoring and admin

## Now

- **Discord webhook** (`DISCORD_WEBHOOK_URL`) for errors and signups: fire-and-forget, repeats merged, capped per hour,
  no mentions, **never emails or other personal data**, silent in tests unless a fake is injected.
- **DigitalOcean uptime check** on `https://<domain>/healthz/deep`, with alerts for downtime and certificate expiry.
- The App Platform alerts from `setup/hosting.md`.
- Send one test alert and have the developer confirm it arrived.
- Write `docs/monitoring.md`: what is watched, who is told, the first thing to check for each alert, rollback steps, and
  an incident log (what happened, what was changed afterwards).

No separate error tracking service.

## Admin page

`/admin`, server rendered, for the single account in `ADMIN_EMAIL`; for everyone else it does not exist (404). Writes are
checked for CSRF. Start with: number of users, signups per day, a user list, and "log out everywhere" for a user. It
grows with the product. Web only: no API or MCP tool.

## With the first job

- Every job runs through one wrapper (`services/jobs.md`) that logs and reports failures.
- An important job pings an outside **heartbeat** (Healthchecks.io, free tier) after each successful run, so silence
  raises an alert. Keep its URL out of the local `.env`.
- `/healthz/deep` turns red when important work falls behind.
