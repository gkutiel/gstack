# Payments: Dodo Payments

Dodo is the merchant of record: it handles sales tax as the seller. **Business verification takes time: start early.**

1. Account; offer Dodo's Claude plugin and MCP server.
2. Create test products first. Product ids in `config.ts`, API keys and the webhook secret in `.env`.
3. A signed webhook, verified including its timestamp. Fulfilment happens **once per payment id**, from both the webhook
   and the return page.
4. Live mode only in production with an explicit switch (`DODO_ENV=live`).

**Charge by credits by default** (recipes `credits` and `purchases`), as one-time payments, and say so in the interface.
Subscriptions are not covered yet.

Refunds and privacy and terms changes are handled before going live.

Check: a test purchase is fulfilled exactly once, even when the webhook is repeated.
