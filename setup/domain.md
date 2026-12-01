# Domain and CDN

1. No domain yet: help choose one and recommend Cloudflare Registrar. Ask before buying, and state the yearly price.
2. Cloudflare DNS with proxy on, TLS **Full (strict)**, `www` redirects to the bare domain.
3. A contact address on the domain (for example `hello@<domain>`) forwarding to the developer with Cloudflare Email
   Routing. If the email service needs its own records, make sure both work.
4. API tokens are limited to this one zone and only the permissions needed.
5. Cloudflare compresses and caches; the app sets the cache headers.

Check: HTTPS works, `www` redirects, a static file has the right cache headers, and a test mail reaches the developer.
