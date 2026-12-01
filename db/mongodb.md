# Database: MongoDB

Everything is type-safe and goes through schema validation, both in the app and in the database.

## Code

- The official `mongodb` driver. No Mongoose or other ODM.
- **zod schemas in `db.ts` are the source of truth.** TypeScript types are derived from them (`z.infer`); never write a
  document type by hand.
- Each schema is strict (unknown fields rejected), and declares its indexes, including unique ones, beside it.
- **One typed module** is the only code that touches raw collections. It parses every document with its schema on write
  **and** on read, including updates (validate the result, not only the patch).
- Ids are `ObjectId`, branded per collection so one kind cannot be passed as another.
- First collection: `users { _id, email (unique, lower-cased), session_version, created_at }`, plus `lang` with more
  than one language.

## Database validators

A script generates a `$jsonSchema` validator for each collection from its zod schema and applies it with
`validationLevel: "strict"` and `validationAction: "error"`.

MongoDB supports only part of JSON Schema, so translate zod's output:

- use `bsonType` (`int`, `long`, `date`, `objectId`, …); the `integer` type is not supported;
- drop unsupported keywords (`$schema`, `$ref`, definitions, `default`, `format`, `id`); inline references;
- rules the database cannot express stay enforced by zod.

Tests must prove that the **database itself refuses** bad documents for every collection. Check the current MongoDB
documentation for the supported keywords.

## Rules

- Every user-reachable document has `user_id`. Access functions require it as an argument and put it in every filter.
- There are no foreign keys: delete related documents together in a transaction, and check that a referenced document
  belongs to the same user.
- Enums stored as numbers only ever gain new values.
- Store times as dates (UTC). For recurring events keep the local time and the user's time zone.
- Index every field that is often filtered or sorted.
- Every query has a time limit (`maxTimeMS` or the client timeout).
- Use atomic updates or transactions for changes that depend on current values.
- Anything irreversible done for a user (a charge, a message) happens at most once.

## Changes

Edit the schema, add `migrations/<date>-<name>.ts` that updates existing documents, validators and indexes, and apply it
with `bun migrations/apply.ts <file>`: **live database**, ask first, before deploying code that needs it. A migration is
safe to run again. A test applies the migrations to sample old data and checks the result against the schemas.

## Tests and local work

A temporary local `mongod` started as a **single-node replica set**, so transactions work. `db.ts` uses it instead of any
other database. Local development uses a local server with sample data.

## Compatibility check

The driver targets Node.js. Before building on it, run a script under Bun that connects, writes, reads, runs a
transaction and gets a validator rejection. Stop and tell the developer if it fails.

## Production

Ask where to host: **DigitalOcean Managed MongoDB** or **MongoDB Atlas**. Compare current prices, backups and limits
(including free tiers).

- **DigitalOcean:** one account with hosting; restrict trusted sources to the app and the developer.
- **Atlas:** check how to limit access to the app's addresses. App Platform's outgoing addresses may not be fixed; look
  up the current options and their cost, and tell the developer. Don't open access to every address without their
  explicit approval.

Then:

1. Create the cluster in the hosting region (ask first, state the price).
2. Host and user in `config.ts`, the password in `.env`. The app user can only reach its own database.
3. TLS with certificate verification.
4. Note the connection limit and divide it between processes.
5. Apply validators and indexes.
6. Confirm backups and their retention. Offer to practice a restore once.

Check: `bun scripts/check.ts db` connects over verified TLS, runs a transaction and confirms the validators exist.
