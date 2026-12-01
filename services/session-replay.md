# Session recording: PostHog replay

Ask separately from analytics: it records what people do, and the rules depend on their region.

- Mask all text and inputs; block images and anything sensitive.
- Check current privacy rules for the visitors' regions, and honour Global Privacy Control.
- The only third-party browser code: add it to the security policy, `docs/cookies.md` and the privacy policy first.
- Write `docs/session-recording.md`: who is recorded, what is hidden, how long it is kept.

Check: record a test session and confirm nothing readable appears.
