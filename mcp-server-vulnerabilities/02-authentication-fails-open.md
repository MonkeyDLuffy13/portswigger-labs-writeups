# Lab 02 — MCP server authentication fails open

> **—** · [Official lab](https://portswigger.net/web-security/mcp/lab-mcp-server-authentication-fails-open)

**Entry point:** unknown bearer tokens are treated as partner OAuth tokens · **Auth:** arbitrary token

## Goal

Delete the user `carlos` through the shop's MCP server at `/mcp`. Log in with
`wiener:peter`.

## Solution

1. Send a `tools/list` request to `/mcp` without an `Authorization` header —
   the server responds with `401 Unauthorized`.
2. Log in to your account and copy the API key shown on the **My account** page.
3. Send an `initialize` request with your API key in an `Authorization: Bearer`
   header:

```
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
Authorization: Bearer YOUR-API-KEY

{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"repeater","version":"1.0"}}}
```

   Notice that the server's instructions say that OAuth access tokens issued
   for a **partner API** are also accepted.
4. Send a `tools/list` request with your API key — the list doesn't include
   any tools for managing users.
5. Replace your API key with an arbitrary value such as
   `Authorization: Bearer not-a-real-token` and send `tools/list` again. The
   request succeeds, and the list now includes `list_users` and `delete_user`.
6. Using the same arbitrary token, call `delete_user`:

```
{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"delete_user","arguments":{"username":"carlos"}}}
```

The user `carlos` is deleted — lab solved.

## Notes

- **Fails open**: because the token isn't a known API key, the server assumes
  it's a partner OAuth token. Instead of rejecting the request when it can't
  validate that token, it carries on as a privileged service account.
- Compare three cases when testing auth: no token, valid token, garbage token —
  divergent behavior exposes the flaw.
