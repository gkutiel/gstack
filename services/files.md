# Files and images: Cloudflare R2

1. A bucket and a media domain (`media.<domain>`). An access key limited to that bucket.
2. Limit size, type and dimensions **before** reading the whole file. Re-encode images with `sharp` (AVIF).
3. Name files by content hash. They are immutable and cached forever.
4. Uploads and deletes go through one file, under a database lock, so a shared object is never removed while in use.
5. A sweeper job deletes unused objects after a grace period longer than any signed upload.

Tests inject a fake store.

Check: upload, fetch through the media domain, delete.
