# AI features: Vercel AI Gateway

**All AI features go through Vercel AI Gateway.** No provider is called directly.

1. A Vercel account and a gateway key (`AI_GATEWAY_API_KEY`).
2. Use Vercel's AI SDK (`ai`). One file makes every call; tests inject a fake.
3. Model names are in `config.ts`. Check the current model list and prices, and recommend one per feature.
4. Per-user limits in `src/limits.ts` (and credits, if the product charges).
5. A spending cap or alert at the gateway.
6. Validate model output with zod. Treat it, and any user text sent to the model, as untrusted: it never runs as code,
   becomes HTML, or triggers an action without a check.
7. Name the gateway and model providers in the privacy policy before sending user data.

Check: one short request returns a validated answer.
