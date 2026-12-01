# Database: PostgreSQL

## Code

- **Write queries with Kysely.** `Bun.sql` is only the connection underneath. No ORM, `pg` or `postgres.js`. Raw SQL
  stays in schema and migration files, plus Kysely's `sql` tag where the builder cannot express something.
- `db.sql` is the source of truth; `db.ts` mirrors it.
- First table:
  `users (user_id int generated always as identity primary key, email text not null unique, session_version int not null default 1, created_at timestamptz not null default now())`,
  plus `lang` with more than one language.

## Rules

- Every user-reachable table has `user_id`, and every query filters on it in SQL. No separate ownership checks.
- Ownership through composite foreign keys `(user_id, x_id)` with cascading deletes.
- `int` identity ids. Enums stored as numbers only ever gain new values.
- Times are `timestamptz`. For recurring events keep the local time and the user's time zone.
- Index foreign keys and other columns that are often filtered.
- Every query has a time limit (`statement_timeout`), so a stuck one cannot hold connections.
- Lock the rows being changed, in one transaction.
- Anything irreversible done for a user (a charge, a message) happens at most once.

## Changes

Edit `db.sql` and `db.ts`, add `migrations/<date>-<name>.sql`, and apply it with `bun migrations/apply.ts <file>`: one
transaction, **live database**, ask first, and before deploying code that needs it. A test checks that the old schema
plus the migrations equals `db.sql`.

## Tests and local work

`src/throwaway-pg.ts` starts a temporary server (RAM disk where available, fsync off, schema from `db.sql`).
`test-setup.ts` sets `TEST_PG_PORT`, and `db.ts` then uses it **instead of any other database**. Local development uses
a local server with sample data.

## Production

DigitalOcean Managed PostgreSQL, the smallest plan.

1. Create it in the hosting region (ask first, state the price).
2. Host and user in `config.ts`, `PG_PASSWORD` in `.env`.
3. TLS **with certificate verification**.
4. Restrict trusted sources to the app and the developer.
5. Note the connection limit and divide it between processes. Pool sizes are in `config.ts`, small outside production.
6. Apply `db.sql`.
7. Confirm backups and their retention. Offer to practice a restore once (it briefly costs a second database).

Check: `bun scripts/check.ts db` connects over verified TLS and reads the schema.
