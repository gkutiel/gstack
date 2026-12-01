# Scheduled jobs: App Platform

- `job/*.ts`, and only jobs live there.
- Each uses one `runJob` wrapper: logs, reports failures, flushes alerts, exits.
- Safe to run twice at once. Claims on work expire, so a dead run's work is picked up again.
- Each job gets its own small database pool. Spread the cron minutes so jobs rarely connect at the same time.
- The shortest interval is 15 minutes (check the current limit).
- Each job has an entry in `app.yml`.
- An important job pings a heartbeat after success, and `/healthz/deep` notices when its work falls behind
  (`setup/monitoring.md`).

Check: run the job once locally, and confirm a successful run in production.
