# Login and security

Google sign-in written by hand, no auth library, no other sign-in methods.

## Sign-in

- **Flow:** `GET /login` is both the start and the redirect URI. Without `code`, set a short-lived random `g_state`
  cookie and redirect to Google (`scope=openid email`, `prompt=select_account`). With `code`, check the state, exchange
  the code at Google's token endpoint, and require: issuer is Google, audience is our client id, not expired, email
  present and **verified**. The token comes straight from Google over TLS, so its signature is not checked. Any failure
  returns to the home page.
- **Account:** upsert the user by lower-cased email. Work done only for a new account must not delay or break login.
- **Popup login:** a gated page's button opens `/login?popup=1` in a new tab. The final page announces the login on a
  `BroadcastChannel` and closes itself; other tabs reload. A blocked popup falls back to a normal link.
- **In-app browsers** (Facebook, Instagram, Messenger), which Google refuses: show how to open the page in a real
  browser.
- **Redirects:** returning to a page after login (`next`) only through an allow-list. Never an open redirect.

## Sessions

- A signed cookie (`cookie-signature`, `COOKIE_SECRET`) holding `{ user_id, version, timestamp }`; `httpOnly`,
  `sameSite=Lax`, `secure` in production, the longest lifetime the browser allows. No session table.
- Each user has a `session_version`. A cookie with an older version is rejected, so raising the number logs that account
  out everywhere. The admin page can do this.
- `POST /logout` clears the cookie.

## Protection

- **CSRF:** every cookie-authenticated write checks `Origin` (or `Sec-Fetch-Site`) on top of `SameSite`.
- **Authorization:** every user-reachable record has `user_id`, and every query filters on it in the database.
- **Headers** on every response: CSP allowing only the site's own sources (no inline scripts), `frame-ancestors 'none'`,
  HSTS, `nosniff`, a strict referrer policy.
- A request body size limit on the server.
- **Rate limits** on public and costly actions, with the numbers in `src/limits.ts`.
- Verify the signature of every incoming webhook and internal request.
- Every cookie, storage use and third-party script is listed in `docs/cookies.md` and the privacy policy. Aim to need no
  consent banner.
- Run a security review before the first launch and after major features.
