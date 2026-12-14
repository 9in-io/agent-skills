# 9in for coding agents

Skills and an MCP server that let coding agents (Claude Code, Claude, Cursor, VS Code, Codex and
others) add sign-in to apps and OAuth to MCP servers with [9in](https://9in.io): hosted login,
OAuth 2.1 and OpenID Connect, on your domain and in your design.

An agent can start without a 9in account: it gets a working sandbox tenant in one request, and
you keep it later from a link.

## What's inside

| | What it does |
|---|---|
| Skill `add-sign-in` | Adds sign-in, sign-up and SSO to a web, mobile or server app: gets a tenant, installs the 9in SDK for the stack, wires sign-in, sign-out and a protected route. |
| Skill `protect-mcp-server` | Protects an MCP server you're building with OAuth, following the MCP authorization specification, with 9in as the authorization server. |
| MCP server `9in` (`https://app.9in.io/mcp`) | Works in your 9in account: lists your tenants and their settings, creates a tenant for a local project, and proposes changes that you confirm in the 9in console. It signs you in with OAuth the first time. |

The skills follow the open [Agent Skills](https://agentskills.io) format (a folder with a
`SKILL.md`), so they work in any agent that reads skills.

## Install

Claude Code:

```sh
/plugin marketplace add 9in-io/agent-skills
/plugin install 9in@9in
```

Other agents: copy `plugins/9in/skills/*` into the agent's skills folder, and add the MCP server
`https://app.9in.io/mcp` (Streamable HTTP) in its MCP settings. See
[Build with AI](https://9in.io/docs/build-with-ai) for Claude, Cursor and VS Code.

The MCP server is listed in the [official MCP Registry](https://registry.modelcontextprotocol.io)
as `io.9in/9in` (`server.json` in this repository).

## How the MCP server keeps you in control

An agent can be talked into things by what it reads, so the server can't change anything that
exists without you. It reads your tenants without their secrets, creates new tenants with local
URLs only, and turns every other change (production URLs, webhooks, your user database adapter)
into a link that you review and confirm in the console. You can remove its access at any time
under **Apps with access** on your 9in account page.

## What is sent where

- **The MCP server** (`https://app.9in.io/mcp`) acts in your 9in account with the access you
  allowed when you connected it. It never returns secrets from your existing tenants; new client
  secrets are handed over once, when a tenant is created or a change you confirmed is applied.
- **The skills**, when no 9in account is connected, can make a sandbox tenant with one request to
  `https://app.9in.io/api/instant/tenants`. It sends the project's name, the application names
  and types, their local redirect URLs (http://localhost…) and, for an MCP server, the API's URL
  and scopes. No personal data. The tenant is deleted after 72 hours unless you claim it.
- **The skills** read documentation from `https://9in.io` (no data sent).

9in keeps tenant settings for as long as the tenant exists; see the
[privacy policy](https://9in.io/privacy).

## Links

- Documentation for agents: https://9in.io/llms.txt
- MCP servers with 9in: https://9in.io/docs/mcp
- Privacy: https://9in.io/privacy
- Security issues: security@9in.io

## License

MIT
