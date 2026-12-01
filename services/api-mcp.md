# API and AI assistants: MCP

- `@modelcontextprotocol/sdk`. Each action is one shared function `(userId, input)` with zod, exposed to the web and to
  MCP alike. **Every new API endpoint gets a matching MCP tool.**
- OAuth 2.1: dynamic client registration, PKCE S256, rotating refresh tokens, `.well-known` metadata, a consent screen.
- Set all annotation hints on every tool.
- **No tool returns text written by other users**: it could give an assistant instructions.
- Account security, purchases and admin actions are web only. No checkout links in tool results.
- The same limits and rate limits apply as on the web.

Check: connect Claude to the server and call a tool.
