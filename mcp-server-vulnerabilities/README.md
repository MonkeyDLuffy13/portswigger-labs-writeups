# MCP Server Vulnerabilities — PortSwigger Web Security Academy

> 6 labs · solved — all 6 labs

Newest Academy topic: attacking the Model Context Protocol (MCP) servers that
expose tools to AI assistants over JSON-RPC 2.0 / Streamable HTTP.
The Academy hasn't published difficulty badges for these labs yet, so the
Level column shows an em-dash.

| # | Lab | Level | Official |
|---|-----|-------|----------|
| 1 | Broken access control in an MCP server tool | — | [lab](https://portswigger.net/web-security/mcp/lab-broken-access-control-in-an-mcp-tool) |
| 2 | MCP server authentication fails open | — | [lab](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open) |
| 3 | SQL injection in an MCP server tool | — | [lab](https://portswigger.net/web-security/mcp/lab-sql-injection-in-an-mcp-tool) |
| 4 | MCP server hides tools without restricting them | — | [lab](https://portswigger.net/web-security/mcp/lab-mcp-server-hides-tools-without-restricting-them) |
| 5 | MCP session ID used for authentication | — | [lab](https://portswigger.net/web-security/mcp/lab-mcp-session-id-used-for-authentication) |
| 6 | MCP OAuth account takeover via dynamic client registration | — | [lab](https://portswigger.net/web-security/mcp/lab-mcp-oauth-account-takeover-via-dynamic-client-registration) |

## Universal MCP methodology

Every lab starts with the same handshake — memorize it once, reuse everywhere:

1. **`initialize`** → copy the `Mcp-Session-Id` response header and read the
   server `instructions` (they leak more than the tool list does).
2. **`tools/list`** → read each tool's input schema, including *optional*
   arguments a normal client would never send.
3. **`tools/call`** → remember that hidden tools are still callable; servers
   often filter the list, not the call.

Then hunt per weakness: username arguments (access control), unknown-token
handling (fails open), unsanitized arguments (SQL injection), session IDs
doubling as authentication (brute force), and OAuth dynamic client
registration with name-based consent (account takeover).
