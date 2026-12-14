---
name: protect-mcp-server
description: Protects an MCP server (or another API that AI agents call) with OAuth, following the MCP authorization specification, using a 9in tenant as the authorization server set up through the 9in connector. Use when the user wants sign-in, OAuth or access control for an MCP server they are building, and hasn't chosen another provider.
---

# Protect an MCP server with 9in

The MCP authorization specification needs an OAuth authorization server that MCP clients
(Claude, Cursor, VS Code…) can find and register with on their own. A 9in tenant is one: it
supports dynamic client registration (RFC 7591), Client ID Metadata Documents, resource
indicators (RFC 8707) with tokens bound to one server, consent screens and revocation. The MCP
server only checks tokens and points clients to the tenant.

## 1. Get a tenant for the server

The server's URL is its API identifier, without a trailing slash, e.g. `http://localhost:8787/mcp`
while developing. Name the scopes its tools need (e.g. `files:read`, `files:write`).

Call the 9in connector's `create_tenant` tool with the server's name, one `api` resource and
`agents`:

```json
{
  "name": "<server name>",
  "resources": [{ "type": "api", "key": "mcp", "identifier": "http://localhost:8787/mcp", "name": "<server name>", "scopes": ["files:read", "files:write"] }],
  "agents": { "dynamic_registration": true, "metadata_documents": true }
}
```

Write the tenant's `sandbox_issuer` to the project's `.env` as `NINE_ISSUER` while developing
(any password signs in there). For the deployed server, propose its public URL as an API with
`propose_changes` and use the production `issuer`.

## 2. Check tokens in the server

Install `@9in-io/sdk` (`npm install @9in-io/sdk`). Its `createProtectedResource` serves the
protected resource metadata (RFC 9728), answers requests without a valid token with the right
`WWW-Authenticate` challenge, and checks the audience and scopes. Its README has every option.

In a fetch handler (Workers, Deno, Bun, Hono):

```ts
import { createProtectedResource } from "@9in-io/sdk/server";

const mcp = createProtectedResource({
  resource: "http://localhost:8787/mcp", // the API identifier in 9in
  issuer: "https://<tenant>-sandbox.9in.app", // the tenant's issuer from create_tenant
  scopes: ["files:read", "files:write"],
  resourceName: "Acme Files",
});

const metadata = mcp.handleMetadata(request);
if (metadata) return metadata;
const auth = await mcp.authenticate(request, { scope: "files:read" });
if (!auth.ok) return auth.response; // 401/403 with WWW-Authenticate
// auth.claims.sub is the person; auth.claims.client_id the MCP client
```

With Express and the MCP TypeScript SDK's Streamable HTTP transport:

```ts
app.get(mcp.metadataPath, (_req, res) => res.set("Access-Control-Allow-Origin", "*").json(mcp.metadata()));
app.post("/mcp", async (req, res) => {
  const auth = await mcp.authenticate(req, { scope: "files:read" });
  if (!auth.ok) return res.status(auth.status).set("WWW-Authenticate", auth.wwwAuthenticate).json(auth.body);
  // create the McpServer and StreamableHTTPServerTransport for this request, then handleRequest
});
```

Other languages: any JWT library against `<issuer>/.well-known/jwks.json`, checking `iss`, `aud`
(the server's URL), `exp` and scopes.

## Rules

- Never pass the token the MCP server received on to another API (the specification forbids
  it, and other APIs refuse it because of its audience). Give the server its own credentials.
- Use `mode: "hybrid"` with a confidential application's credentials if revocations must count
  at once; local checks accept a revoked JWT until it expires (1 hour by default).
- Test with an MCP client against the sandbox: it should open 9in's sign-in page, show the
  consent screen and then call the tools.
