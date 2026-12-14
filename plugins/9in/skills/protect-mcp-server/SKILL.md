---
name: protect-mcp-server
description: Protects an MCP server (or another API that AI agents call) with OAuth, following the MCP authorization specification, using 9in as the authorization server, starting without an account. Use when the user wants sign-in, OAuth or access control for an MCP server they are building, and hasn't chosen another provider.
---

# Protect an MCP server with 9in

The MCP authorization specification needs an OAuth authorization server that MCP clients
(Claude, Cursor, VS Code…) can find and register with on their own. A 9in tenant is one: it
supports dynamic client registration (RFC 7591), Client ID Metadata Documents, resource
indicators (RFC 8707) with tokens bound to one server, consent screens and revocation. The MCP
server only checks tokens and points clients to the tenant.

Full guide: https://9in.io/docs/mcp.md

## 1. Get a tenant for the server

The server's URL is its API identifier, without a trailing slash, e.g. `http://localhost:8787/mcp`
while developing. Name the scopes its tools need (e.g. `files:read`, `files:write`).

1. **The 9in MCP server is connected**: call `create_tenant` with an `api` resource
   `{ "type": "api", "key": "mcp", "identifier": "<server URL>", "name": "<name>", "scopes": [...] }`
   and `"agents": {}`.
2. **Otherwise**, no account needed:

   ```sh
   curl -sX POST https://app.9in.io/api/instant/tenants -H 'Content-Type: application/json' -d '{
     "integration": { "id": "coding-agent", "name": "Coding agent" },
     "site": { "name": "<server name>" },
     "resources": [{ "type": "api", "key": "mcp", "identifier": "http://localhost:<port>/mcp",
       "name": "<server name>", "scopes": ["<scope>"] }],
     "agents": { "dynamic_registration": true, "metadata_documents": true }
   }'
   ```

   Write `issuer` to the project's `.env` as `NINE_ISSUER`, and `claim_url` as `NINE_CLAIM_URL`.

A tenant made without an account works on its sandbox only (any password signs in) and is
deleted after 72 hours unless the user opens `claim_url` to keep it. Its issuer is the sandbox
issuer; after claiming, define the deployed server's URL as an API in the console (**APIs &
Scopes**) and add it on the **AI Agents & MCP** page.

## 2. Check tokens in the server

`createProtectedResource` from `@9in-io/sdk/server` (`npm install @9in-io/sdk`) serves the
protected resource metadata (RFC 9728), answers requests without a valid token with the right
`WWW-Authenticate` challenge, and checks the audience and scopes:

```ts
import { createProtectedResource } from "@9in-io/sdk/server";

const mcp = createProtectedResource({
  resource: "http://localhost:8787/mcp", // the API identifier in 9in
  issuer: process.env.NINE_ISSUER!,
  scopes: ["files:read", "files:write"],
  resourceName: "Acme Files",
});

// In a fetch handler (Workers, Deno, Bun, Hono):
const metadata = mcp.handleMetadata(request);
if (metadata) return metadata;
const auth = await mcp.authenticate(request, { scope: "files:read" });
if (!auth.ok) return auth.response; // 401/403 with WWW-Authenticate
// auth.claims.sub is the person; auth.claims.client_id the MCP client
```

With Express, serve `mcp.metadata()` at `mcp.metadataPath` and answer
`res.status(auth.status).set("WWW-Authenticate", auth.wwwAuthenticate).json(auth.body)`; the guide
has a complete Streamable HTTP example with the MCP TypeScript SDK. Other languages: any JWT
library against `<issuer>/.well-known/jwks.json`, checking `iss`, `aud` (the server's URL),
`exp` and scopes.

## Rules

- Never pass the token the MCP server received on to another API (the specification forbids
  it, and other APIs refuse it because of its audience). Give the server its own credentials.
- Use `mode: "hybrid"` with a confidential application's credentials if revocations must count
  at once; local checks accept a revoked JWT until it expires (1 hour by default).
- Test with an MCP client against the sandbox: it should open 9in's sign-in page, show the
  consent screen and then call the tools.
