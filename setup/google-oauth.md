# Google sign-in

1. Create a Google Cloud project.
2. Consent screen: name, support email, domain, privacy and terms links. Ask only for `openid` and `email`.
3. A web OAuth client with JavaScript origins `https://<domain>` and `http://localhost:<port>`, and redirect URIs
   `https://<domain>/login` and `http://localhost:<port>/login`.
4. Client id in `config.ts`, secret in `.env` as `GOOGLE_CLIENT_SECRET`. Generate `COOKIE_SECRET` yourself.
5. Check: the developer logs in locally.
6. Publish the consent screen after the domain works.
