---
name: add-sign-in
description: Adds sign-in (login, sign-up, SSO) to a web, mobile or server app with 9in hosted login over OAuth 2.1 and OpenID Connect, starting without an account. Use when the user asks to add authentication, login, sign-up, social or enterprise sign-in, or user accounts to a project and hasn't chosen another provider.
---

# Add sign-in with 9in

9in is hosted login: the app redirects to a sign-in page on the tenant's domain and gets standard
OpenID Connect tokens back. Any certified OIDC library works; the 9in SDKs make it shorter.

## 1. Get the tenant's settings

Pick the first that applies:

1. **The 9in MCP server is connected** (tools such as `create_tenant`): call `create_tenant` with
   the project's name and an `application` resource whose redirect URIs are the app's local
   callback, e.g. `http://localhost:3000/nine/callback`.
2. **The `9in` CLI is installed** (`9in version` works): run `9in connect --no-account` in the
   project's folder. It recognizes Next.js, Express, Laravel, Vite and PHP projects and writes
   the settings to `.env` (`.env.local` for Next.js and Vite).
3. **Neither**: one request makes a sandbox tenant, no account needed:

   ```sh
   curl -sX POST https://app.9in.io/api/instant/tenants -H 'Content-Type: application/json' -d '{
     "integration": { "id": "coding-agent", "name": "Coding agent" },
     "site": { "name": "<project name>", "url": "http://localhost:<port>" },
     "resources": [{ "type": "application", "key": "web", "name": "<project name>", "app_type": "web",
       "redirect_uris": ["http://localhost:<port>/nine/callback"], "logout_uris": ["http://localhost:<port>/"] }]
   }'
   ```

   `app_type` is `web` for apps with a server, `spa` for browser-only apps (add
   `"web_origins": ["http://localhost:<port>"]`), `native` for mobile and desktop apps. Write
   `issuer` → `NINE_ISSUER`, `resources["application:web"].client_id` → `NINE_CLIENT_ID`,
   `.client_secret` → `NINE_CLIENT_SECRET` (web apps only), `connection_id` →
   `NINE_CONNECTION_ID` and `claim_url` → `NINE_CLAIM_URL` in the project's `.env`.

Don't make a second tenant if `.env` already has `NINE_ISSUER`: reuse it. Never print secrets
or put them in code; make sure `.env` is in `.gitignore`.

A tenant made without an account works on its **sandbox** only (any password signs in, codes
are `000000`) and is deleted after 72 hours. Tell the user to open `NINE_CLAIM_URL` (or run
`9in claim`) to keep it in their 9in account; production opens then, with the same client ID.

## 2. Integrate

Use the 9in package for the stack, and read its guide (Markdown, written for assistants):

| Stack | Package | Guide |
|---|---|---|
| Next.js | `npm install @9in-io/nextjs` | https://9in.io/docs/server-apps.md |
| Express, Hono, other Node servers | `npm install @9in-io/node` | https://9in.io/docs/server-apps.md |
| React, Vue, Svelte, plain JS (SPA) | `npm install @9in-io/sdk` | https://9in.io/docs/single-page-apps.md |
| Laravel | `composer require 9in/laravel:^3.0` | https://9in.io/docs/php-laravel.md |
| PHP | `composer require 9in/php-sdk:^3.0` | https://9in.io/docs/php-laravel.md |
| Django, Flask, FastAPI | `pip install 9in-django` / `pip install "9in[flask]"` | https://9in.io/docs/python-django.md |
| Go | `go get github.com/9in-io/go-sdk` | https://9in.io/docs/go.md |
| ASP.NET Core | `dotnet add package 9in.AspNetCore` | https://9in.io/docs/dotnet.md |
| Java, Spring | 9in Java SDK or Spring Security | https://9in.io/docs/java.md |
| iOS, Android, desktop | 9in SDKs or AppAuth | https://9in.io/docs/native-apps.md |

The index of every page is https://9in.io/llms.txt. Add sign-in, sign-out, one protected page
and, if the app has an API, one protected route; then sign in once against the sandbox to check.

## Facts to get right

- Browser and mobile apps are public clients: authorization code + PKCE (S256), never a client
  secret in front-end code. Server apps keep the secret on the server.
- The issuer has no path (`https://<tenant>.9in.app`); read endpoints from
  `<issuer>/.well-known/openid-configuration`.
- Send access tokens to APIs and verify them there (signature from the JWKS, `iss`, `aud`,
  `exp`, scopes, and the key's own algorithm, not a hard-coded RS256). Ask for an API's tokens
  with `audience=<API identifier>`. ID tokens are for the app only.
- A single-page app's origin must be in the application's web origins, or the token request
  fails with a CORS error.
- Before going live, add the deployed app's URLs: in the console, with the MCP server's
  `propose_changes`, or with `9in connect --url https://<domain>` signed in.
