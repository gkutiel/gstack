# Long-running worker

For stateful connections or long work. A second App Platform service from the same `Dockerfile`.

- Its API is on a private port. Requests are signed (HMAC with a timestamp, compared in constant time).
- Only one instance acts at a time, enforced by a database lock.
- On deploy it stops taking work and finishes what is in progress.
- Keep it small: jobs and email belong elsewhere. A test checks it does not import them.
- Limit concurrent work with `p-queue`.

Check: the web service reaches the worker, and an unsigned request is refused.
