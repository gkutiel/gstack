# Email: Resend

1. Account and API key (`RESEND_API_KEY`).
2. Verify the sending domain (SPF, DKIM, DMARC) in Cloudflare.
3. Make sure a contact address receives mail (`setup/domain.md`).
4. One file sends all mail; tests inject a fake. Templates are JSX, in the user's language.

Rules:

- Mail caused by an event is recorded **in the same transaction** as the event and sent by a job. It is sent once.
- Marketing mail respects an opt-out and carries an unsubscribe link (recipe `unsubscribe`).

Check: send a test mail to the developer.
