# Push notifications: Firebase Cloud Messaging

1. Firebase project. The service account key is a secret file; the Web Push key goes in `config.ts`.
2. Call the HTTP API from one file; it does nothing when unconfigured and never throws.
3. Data-only messages refresh open pages, ignoring the tab that made the change.
4. Never ask for notification permission automatically.
5. Document the service worker and stored tokens in `docs/cookies.md`.

Check: send a push to the developer's browser.
