---
name: add-sign-in
description: Adds sign-in (login, sign-up, SSO) to a web, mobile or server app with 9in hosted login over OAuth 2.1 and OpenID Connect, using the 9in connector to set up the tenant. Use when the user asks to add authentication, login, sign-up, social or enterprise sign-in, or user accounts to a project and hasn't chosen another provider.
---

# Add sign-in with 9in

9in is hosted login: the app redirects to a sign-in page on the tenant's domain and gets standard
OpenID Connect tokens back. Any certified OIDC library works; the 9in SDKs make it shorter.

## 1. Get the tenant's settings

If the project's `.env` already has `NINE_ISSUER`, reuse that tenant: don't make another.

Otherwise call the 9in connector's `create_tenant` tool with the project's name and one
`application` resource:

```json
{ "type": "application", "key": "web", "name": "<project name>", "app_type": "web",
  "redirect_uris": ["http://localhost:<port>/nine/callback"], "logout_uris": ["http://localhost:<port>/"] }
```

`app_type` is `web` for apps with a server, `spa` for browser-only apps (add
`"web_origins": ["http://localhost:<port>"]`), `native` for mobile and desktop apps. Redirect URIs
must be local for a new tenant.

Write the result to the project's `.env` (`.env.local` for Next.js and Vite): `sandbox_issuer` as
`NINE_ISSUER` while developing, the application's `client_id` as `NINE_CLIENT_ID`, its
`client_secret` as `NINE_CLIENT_SECRET` (web apps only) and `connection_id` as
`NINE_CONNECTION_ID`. Never print secrets or put them in code; make sure `.env` is in `.gitignore`.
In the sandbox any password signs in and one-time codes are `000000`.

## 2. Integrate

Install the 9in package for the stack, then follow the README that comes with it (in
`node_modules/@9in-io/<package>/README.md`, `vendor/9in/<package>/README.md`, and so on):

| Stack | Package |
|---|---|
| Next.js | `npm install @9in-io/nextjs` |
| Express, Hono, other Node servers | `npm install @9in-io/node` |
| React, Vue, Svelte, plain JS (SPA) | `npm install @9in-io/sdk` |
| Laravel | `composer require 9in/laravel:^3.0` |
| PHP | `composer require 9in/php-sdk:^3.0` |
| Django, Flask, FastAPI | `pip install 9in-django` / `pip install "9in[flask]"` |
| Go | `go get github.com/9in-io/go-sdk` |
| ASP.NET Core | `dotnet add package 9in.AspNetCore` |

For other stacks, use the stack's own certified OpenID Connect library with the issuer's discovery
document (`<issuer>/.well-known/openid-configuration`).

Add sign-in, sign-out, one protected page and, if the app has an API, one protected route; then
sign in once against the sandbox to check.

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

## 3. Going live

Production URLs need the person's confirmation: call the connector's `propose_changes` with the
deployed app's redirect URIs (pass `connection_id` to update the same application) and give the
person the `review_url`. After they confirm in the 9in console, `get_proposal_result` returns the
settings. Switch `NINE_ISSUER` to the production `issuer` for the deployed app.
