---
layout: post
title: "Securing an Exposed MCP Server: Vigil's Path from Bearer Tokens to OAuth"
date: 2026-12-11
author: "John Van Lowe"
category: "Engineering"
tags: [mcp, oauth, cimd, sso, authentication, identity, security, agents, release-1.3.0]
excerpt: "If you expose an MCP server, who is actually calling it? How Vigil went from per-user bearer tokens to OAuth 2.1 with PKCE bound to a live, SSO-backed sign-in, and in 1.3.0 from Dynamic Client Registration to Client ID Metadata Documents, with what changed in the MCP spec along the way."
---

> **If you run an MCP server that anyone can reach over HTTP, the first question is not which tools to expose. It is: who is calling, how do you know, and how do you take it away?**

Vigil's own MCP server answers at `/mcp`. Behind it sit the tools a SOC actually runs on: cases, findings triage, hunt replays, detection rules, approvals. Wire a coding assistant or an analyst's agent into that endpoint and it can do, on a human's behalf, most of what the human can do in the console. An endpoint like that is a credential boundary first and an integration second.

This post walks through how Vigil answered that question three times: first with per-user bearer tokens, then with OAuth 2.1 that starts every MCP connection from a live sign-in, single sign-on included, and then, in Vigil 1.3.0, by moving how clients identify themselves from Dynamic Client Registration to Client ID Metadata Documents. We cover what changed in the MCP specification to make each step possible, how local and directory (SSO) users fit in, and how to migrate a client such as Antigravity (`agy`) or Claude Code. Everything here is checked against Vigil 1.3.0. The receipts are at the end.

---

## 1. Where we started: one bearer token per person

The fastest way to put an MCP client in front of `/mcp` was a personal API token sent as a bearer header. That is still a supported path, and Vigil's version of it is stricter than "a long string in an env var":

- **Every token belongs to a person or a service account.** Any active person mints their own in Settings, or an operator mints one from a shell with `python -m core.auth.mcp_token <username>`. There is no shared bot token.
- **Prefixed and hashed.** New tokens are `vgl_api_...` (older ones are `vgl_mcp_...`). Vigil stores only a SHA-256 hash.
- **Bounded life.** 90 days by default, 365 at most, and no "never expires". Rotation mints a successor and ends the old token within 24 hours, or immediately if you flag a suspected compromise.
- **Unused tokens are reminded, then revoked.** After `token_unused_days` (default 45) with no use, the holder is reminded, and the token is revoked once the reminder has stood for at least seven days.
- **A token is a machine caller.** Whoever holds it, a token never widens access, never meets step-up, can't mint or rotate tokens, and is refused on every `/api/auth/*` route.

During setup against a test instance, Antigravity reached `/mcp` through the `mcp-remote` bridge with a token from the environment:

```bash
#!/usr/bin/env bash
# ~/.gemini/config/plugins/vigil/run.sh (bearer token)
set -e
exec npx -y mcp-remote@0.16.7 https://vigil.example.com/mcp \
  --header "Authorization: Bearer ${VIGIL_MCP_TOKEN}"
```

A `list_cases` call came back with live cases, and the SOC tools were usable within minutes. One lesson from that setup is worth passing on: declare an MCP server **once**. We had Vigil in both the global `~/.gemini/config/mcp_config.json` and the plugin's own `mcp_config.json`, and the agent saw every tool twice (`vigil` and `vigil_vigil`). Leave the lifecycle to the plugin.

### Why that wasn't the end state

Per-user tokens attribute correctly, but they leave real gaps for human analysts:

1. **They don't follow the identity provider.** A token minted on Monday keeps working on Thursday whether or not the person's SSO session, MFA or group membership still holds. Deactivating the account in Vigil revokes it, but nothing re-checks the person at the IdP.
2. **Secrets end up in places.** Shell profiles, dotfiles, `.env` files, CI variables. Every copy is something to rotate and something that can leak.
3. **Hosted connectors can't hold a pasted secret.** Clients such as claude.ai or ChatGPT connectors expect to discover an authorization server and sign the user in. A static header doesn't fit.
4. **No consent moment.** Nobody is asked, at connect time, "do you want *this* app to act as you?"

OAuth closes the last three gaps and narrows the first; section 5 says exactly what still reaches a connection after it is approved. It became practical for MCP once the spec grew a real authorization model.

---

## 2. How the MCP spec got to OAuth

The first public MCP revision (2024-11-05) defined no authorization at all, so servers on HTTP invented their own, usually API keys in headers. The next four revisions built an OAuth story step by step:

![Timeline of MCP authorization by spec revision: 2024-11-05 no authorization; 2025-03-26 OAuth 2.1 with PKCE, server metadata (RFC 8414) and Dynamic Client Registration (RFC 7591); 2025-06-18 the MCP server becomes an OAuth resource server with resource metadata (RFC 9728) and audience-bound tokens (RFC 8707); 2025-11-25 Client ID Metadata Documents recommended; 2026-07-28 Dynamic Client Registration deprecated and the issuer check (RFC 9207) added, with removal no earlier than July 28, 2027.](/assets/blog/2026-12-11-securing-mcp-servers-from-bearer-tokens-to-oauth/spec-timeline.svg)

The 2025-06-18 split matters most for anyone running a server. Once the MCP server is a *resource server* and not also a homegrown login system, it can lean on the same identity infrastructure as everything else. That is what lets an MCP connection inherit SSO. The 2026-07-28 revision adds one more guard: clients check `iss` before redeeming a code, and client credentials are bound to the issuer that granted them.

---

## 3. How Vigil implements OAuth on `/mcp`

### Off until an operator turns it on

OAuth is **off by default**. It takes effect only while all three of these hold, and Vigil re-checks them on every request:

1. The MCP surface is open (Settings → Integrations → Vigil MCP server, or `VIGIL_MCP_ENABLED`).
2. The public base URL, `VIGIL_FRONTEND_URL`, is `https`, or loopback for local development.
3. `mcp.oauth_enabled` is on (the **OAuth for MCP clients** switch, or `VIGIL_MCP_OAUTH_ENABLED` at first boot).

While it's off, every OAuth path returns 404 and `/mcp` sends a bare `WWW-Authenticate: Bearer`. Once it's on, the challenge names where discovery starts and the scope to ask for:

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer resource_metadata="https://vigil.example.com/.well-known/oauth-protected-resource/mcp", scope="mcp"
```

`mcp` is the only scope Vigil issues, and it is coarse: it opens the MCP surface and nothing finer. What an agent can do through it is whatever the approving person's Vigil role allows at the moment of each call, checked tool by tool. There are no per-tool OAuth scopes.

Every URL Vigil advertises comes from `VIGIL_FRONTEND_URL`, never from the request's `Host` header. A forged host therefore can't redirect discovery.

### The flow

![Sequence diagram of an MCP client connecting to Vigil: the client gets a 401 that points to the metadata, reads the server metadata, and starts /authorize with PKCE and its metadata URL as client_id. Vigil fetches and checks the client's metadata document, shows the person a consent page, and the person signs in and approves. Vigil returns a one-use code with the issuer through the browser, the client exchanges it for a one-hour access token and a rotating refresh token, and then calls /mcp as that person.](/assets/blog/2026-12-11-securing-mcp-servers-from-bearer-tokens-to-oauth/oauth-flow.svg)

What keeps this tight:

- **Public clients only, PKCE S256 required.** Vigil issues no client secrets.
- **Audience-bound.** A `resource` that isn't this server's `/mcp` gets `invalid_target`.
- **A redirect allowlist.** Loopback redirects (`localhost`, `127.0.0.1`, `::1`, any port) work with no setup, which covers Claude Code, MCP Inspector, the SDKs and `mcp-remote`. Every other callback, including hosted connectors, has to be on `mcp.oauth_redirect_allowlist`, matched exactly, or belong to a client ID the operator trusts (see section 4). The list starts empty. A refused client lands on the audit trail along with the exact URI to allow.
- **Lifetimes.** The pending request lives 10 minutes. The authorization code lives 60 seconds, works once, and only while the approving sign-in is still open. An access token lives one hour, and a grant lasts at most 90 days. Every refresh rotates both tokens.
- **Refresh-reuse detection.** If a refresh token that was just rotated out is presented again, someone else may hold a copy. Vigil ends the whole grant, records `oauth.refresh_reuse`, and sends the holder a high-priority notice.
- **Rate limits per client address** on `/register`, `/token`, `/revoke` and `/authorize`.

### A grant is a token you can see and kill

A grant is stored in the same table as personal API tokens. It shows up in Settings › Team & access under **API tokens**, marked **Connected app**, and for a client that identified itself with a metadata document, the host that published the document sits next to its name. A person or an administrator can revoke it with the same control. A grant also ends when the client calls `/revoke`, when the account is deactivated, when it expires, or when it sits unused past `token_unused_days`.

---

## 4. From Dynamic Client Registration to Client ID Metadata Documents

A client needs a `client_id` before it can send a person to `/authorize`. The first version of Vigil's authorization server, in 1.2.0, gave it one way to get one: Dynamic Client Registration. The client posts its name and redirect URIs to `/register`, and Vigil hands back an identifier.

That is where my OAuth post went down a rabbit hole. While checking the draft against the spec, it turned out we had built registration on a mechanism the 2026-07-28 revision had already put on a deprecation clock. DCR stays in the spec for at least twelve months, so nothing breaks before 2027-07-28, but the spec now tells clients to try things in this order:

1. **A pre-registered `client_id`**, if the client was configured with one for this server.
2. **A Client ID Metadata Document.** The `client_id` *is* an `https` URL, and the client publishes a small JSON document about itself at that URL.
3. **Dynamic Client Registration**, only when the server does not advertise metadata documents.

Shipping a new OAuth server on the deprecated path didn't sit right, so we moved it before writing this up. Vigil 1.3.0, released 8 December, supports both, with CIMD first ([#5604](https://github.com/Vigil-SOC/vigil/pull/5604)).

### Why CIMD is the better default

With DCR, every client that ever connects leaves a row in your database, created by an anonymous `POST`, holding whatever name it chose to give itself. With CIMD, the identity lives with the client's publisher: the `client_id` is a URL on their domain, the consent page can show who published it, and there is nothing to register. A client that changes its callbacks changes its document, not your database.

### What Vigil does with a metadata document

A `client_id` that is an `https` URL is read as the address of a document. Vigil fetches it **only at `/authorize`**. `/token`, refresh and `/revoke` use the stored copy and never fetch, so a client's host going down stops new connections but not existing ones.

Because whoever calls `/authorize` chooses that URL, five checks stand between a document and a consent page:

![Diagram of the five checks Vigil runs at /authorize on a client's metadata document: the URL shape (https, default port, host name, path, no query or fragment, at most 2,000 characters); one DNS resolution that refuses loopback, private, link-local, cloud metadata and reserved addresses; a fetch to the checked address with the certificate matched to the name, no redirects, at most 5 seconds and 5 KB; the document's fields (client_id equal to the URL, client_name set, at most 10 redirect URIs, public client, mcp scope); and trusted redirects. Any failure is refused and logged with no consent page. A passing document is cached between 5 minutes and 24 hours.](/assets/blog/2026-12-11-securing-mcp-servers-from-bearer-tokens-to-oauth/cimd-checks.svg)

The address check is the one that matters most. Vigil resolves the name once and connects to the address it checked, so a second DNS answer can't swap the target. A document that fails writes `oauth.client_metadata_refused` on the audit trail with the reason, and a passing copy is refetched only when it goes stale, conditional on `ETag` or `Last-Modified`.

### Who you trust

The redirect rule is the same for both kinds of client: loopback, or on the operator's allowlist. CIMD adds a second option for hosted clients. Put a `client_id` URL on **Trusted client IDs** (`mcp.oauth_client_id_allowlist`) and Vigil accepts that document's `https` redirect URIs without listing each one. That is a real trust decision: you are trusting whoever controls that URL, and any callback they add to it later. If that URL is ever compromised, or its publisher lets its own customers add callbacks, your trust grows with it. Open the document and check it belongs to the client you mean before you click **Trust**.

The consent page carries the identity through to the person approving. For a metadata-document client it reads "Identity published by" and the host. When every redirect URI is loopback, it warns: "This app runs on your computer. Approve only if you started it just now." Any program on a laptop can claim to be a local client, so approve only a sign-in you started.

### DCR is now a switch

**Allow dynamic client registration (deprecated)** on the Vigil MCP server panel (`mcp.oauth_dynamic_registration`, defaulting on) controls the old path. Switch it off and `registration_endpoint` leaves the server metadata and `/register` answers 404. Clients that already registered, and their grants, keep working.

Leave it on while any client you use still registers, and on an air-gapped install: a CIMD fetch needs outbound `https` from the Vigil backend to each client's host, and an enclave has none. Vigil plans to default DCR off for new installs once the common clients are confirmed to use metadata documents, and to remove it no earlier than 2027-07-28.

### How we checked it

We ran the change on a test instance and connected with the MCP Python SDK client, using a test metadata document. Discovery, the document fetch at `/authorize`, consent in the browser, a callback carrying `iss`, the token exchange and a `/mcp` call listing the tools all worked, and `/register` was never called. Refresh rotated both tokens, `/revoke` ended the grant, and the access token got a 401 after. The refusal cases did what they should: a document URL answering 404, and a host name that resolves to loopback, both got a 400 at `/authorize` with the reason on the trail. Claude Code's existing DCR registration stayed in place beside the new client.

---

## 5. Local users, domain users, and who may approve

OAuth is only as good as the sign-in behind the consent page. Vigil has two kinds of human account, and both can connect apps.

**Local users** sign in with a Vigil password, with two-step sign-in available (authenticator app, security key, recovery codes). This is the typical setup for a small team, a lab, or an install with no identity provider.

**Domain users** sign in through **single sign-on**, an OpenID Connect redirect flow to your IdP:

- A first SSO sign-in links to an existing account by email **only** if the ID token says `email_verified: true`. Otherwise it creates a new account, or refuses when that would collide with an existing local one.
- Roles can follow IdP groups (`groups_claim`), and **directory sync** (SCIM) can provision accounts ahead of the first sign-in.
- Under **Require MFA**, an SSO sign-in counts as multi-factor only on the provider's signed claim. Otherwise Vigil asks for its own factor.

The **Require single sign-on** setting turns domain sign-in from an option into policy. It switches off password sign-in and self-service reset links for people, and it ends any open sign-in that didn't come through SSO. That is what makes OAuth the *preferred* path rather than just *a* path. Approving a connection mints a credential for yourself, so the token-minting rules apply, and under Require SSO a leftover password sign-in can't confirm its way to a token:

![Diagram of how an MCP grant in Vigil traces back to a live sign-in. In the browser, the person signs in through the identity provider with its MFA or a password, confirms it's them (at the IdP if SSO-only; service accounts can't approve), and approves the app on a consent page that names it and where it returns. Then the client redeems a code that works once within 60 seconds and only while that sign-in is open, receives a one-hour access token and a rotating refresh token under a grant of at most 90 days, and every /mcp call checks the holder is still active and uses their current role. A grant ends on revocation, deactivation, refresh-token reuse, expiry or disuse. Break-glass accounts sign in at the console only and hold no API tokens.](/assets/blog/2026-12-11-securing-mcp-servers-from-bearer-tokens-to-oauth/consent-chain.svg)

### After approval: what still reaches a grant

Approval is the last time the identity provider is asked. A refresh and every `/mcp` call check Vigil's own records: the grant must be unrevoked and unexpired, and the person's Vigil account must still be active. The one-hour access token limits how long a copied token works, but a refresh doesn't send the person back through SSO or MFA, and signing out of the console doesn't end a grant. Changes at the IdP reach a grant through the account:

- **Disabled at the IdP.** With directory sync on, the push deactivates the Vigil account, which ends every grant and API token it holds and every open sign-in. Without directory sync, deactivate the account in Vigil, or the grant runs until it expires or goes unused.
- **Group changes.** With directory sync, a group push changes the person's role, and the next tool call uses it. Without it, the role follows the groups at the person's next SSO sign-in.
- **MFA changes.** These apply at the next sign-in, not to a grant already issued.

If you rely on the IdP to cut people off, turn on directory sync.

### Break-glass is not a bearer token

It is tempting to keep a static token "in case SSO is down". Vigil deliberately does not allow that. A **break-glass account** is a local account marked at the host (`reset_password.py --mark-break-glass <user>`). Under Require SSO it signs in to the console with its password, one recovery code from the safe, and a written reason. Every use is on the audit trail as `auth.break_glass_used`, and every account manager is told.

Marking an account as break-glass **refuses if it holds live API tokens**, and no token can be minted or rotated for a marked account afterwards. Emergency access goes through a person at a screen, on the record, not through a long-lived secret in a script.

---

## 6. Choosing a path

Both paths coexist on the same install, by design:

| | OAuth 2.1 (PKCE, CIMD or registration) | Personal / service-account API token (`vgl_api_`) |
|---|---|---|
| **Best for** | Interactive clients: `agy`, Claude Code, IDE extensions, hosted connectors | Headless callers: CI, scripts, scheduled jobs, daemons |
| **How identity is established** | Consent from a live sign-in (SSO under Require SSO) and a step-up confirmation | Minted by or for a person or service account |
| **Secret handling** | Nothing to paste. The client caches rotating tokens | A long-lived string you store and rotate |
| **Lifetime** | 1-hour access tokens, rotating refresh, grant ≤ 90 days | 90 days by default, 365 at most |
| **Acts as** | The approving person, with their current role | Its holder, with their current role and no consent prompt; treated as a machine caller (no step-up, no auth routes, no minting) |
| **Revocation** | Tokens list, `/revoke`, deactivation, refresh reuse | Tokens list, rotation, deactivation, unused-token rule |
| **Emergency access** | n/a | n/a: break-glass is a console sign-in, not a token |

Our recommendation: **people use OAuth, and machines use a service account's token.** When a person's script needs a token, mint it to that person, give it the shortest life that works, and let the unused-token rule clean up behind you.

---

## 7. Migrating a client from bearer token to OAuth

### Step 0 (operator): turn it on and route it

Turn on the three conditions in section 3. If a reverse proxy sits in front of Vigil, the authorization server lives at the **host root**, even when the console is served under `VIGIL_CONTEXT_PATH`. Route these to the backend alongside `/mcp`:

```
/.well-known/oauth-authorization-server
/.well-known/oauth-protected-resource   (and everything under it)
/authorize   /token   /register   /revoke
```

Keep the `/register` route even with DCR switched off, so a client gets Vigil's 404 rather than the console's HTML. A proxy that forwards only `/vigil/*` will return 404s or console HTML at discovery. This is the most common reason "OAuth doesn't work."

Then decide on client identity:

- **Hosted connectors:** add each published callback to **Redirect URIs allowed**, or, for a client that publishes a metadata document, add its `client_id` to **Trusted client IDs**. You can also have it try once, then click **Allow** or **Trust** next to the refusal on the panel.
- **CIMD needs egress:** the Vigil backend must reach each client's host on port 443 to fetch its document.
- **DCR:** leave **Allow dynamic client registration (deprecated)** on until every client you use connects with a metadata document. The `client_id` on its `oauth.grant_issued` entry is then an `https` URL.

### Step 1: verify discovery

```bash
curl -s https://<vigil-host>/.well-known/oauth-authorization-server \
  | jq '{issuer, client_id_metadata_document_supported, registration_endpoint}'
# issuer: the origin of VIGIL_FRONTEND_URL
# client_id_metadata_document_supported: true
# registration_endpoint: present only while DCR is switched on

curl -si https://<vigil-host>/mcp -X POST | grep -i www-authenticate
# Bearer resource_metadata="https://<vigil-host>/.well-known/oauth-protected-resource/mcp", scope="mcp"
```

A bare `WWW-Authenticate: Bearer` with no `resource_metadata` means OAuth is not in effect. The MCP server panel tells you which condition is missing.

### Step 2: remove the static header

Clients don't attempt OAuth when an `Authorization` header is configured. For `mcp-remote`, drop the header and the environment variable:

```bash
#!/usr/bin/env bash
# ~/.gemini/config/plugins/vigil/run.sh (OAuth)
set -e
exec npx -y mcp-remote@0.16.7 https://vigil.example.com/mcp
```

For Claude Code, add the server without a header and sign in. Leave the Vigil plugin's credential unset, because Claude Code won't attempt OAuth for a server whose `Authorization` header is set, even to an empty value:

```bash
claude mcp add --transport http vigil https://vigil.example.com/mcp
claude mcp login vigil
```

Then unset `VIGIL_MCP_TOKEN` in your shell, and revoke the old token in Settings once the OAuth connection works.

### Step 3: approve the connection

Restart the agent session. The client identifies itself, either with its metadata document or by registering, starts a loopback listener, and opens your browser at Vigil's consent page. Sign in through SSO (or locally), confirm it's you if asked, check the app name, who published it and the address it returns to, then **Approve**.

`mcp-remote` caches its tokens under `~/.mcp-auth/`. Treat that directory like any other credential store: keep it out of dotfile repos, backups you share, and container images.

### Step 4: check the trail

Run a tool, for example `list_cases`, then open Settings › Audit and filter on the `oauth` area. You should see `oauth.client_metadata_fetched` (for a metadata-document client) or `oauth.client_registered` (for one that registered), then `oauth.consent_granted` and `oauth.grant_issued` with your name as the actor. Tool calls through the grant act as you, and case handoff and closure entries carry the grant's `credential_id`. The audit trail is a single hash-chained table, so these entries sit in the same tamper-evident record as everything else.

---

## 8. What's next

The server side of CIMD is in 1.3.0. The client side of the ecosystem is still moving: hosted connectors and IDE clients are each adopting metadata documents on their own schedules, and some still register. Interop testing against the real clients is the open piece of work, and it is a good place to contribute. If you connect a client to Vigil over OAuth, tell us which path it took (the `client_id` on its `oauth.grant_issued` entry shows you) in the community channels or on the repo.

So: if you expose an MCP server, make it a proper OAuth resource server, tie consent to the same identity provider your people already use, let clients identify themselves with a document their publisher controls, keep static tokens for machines, and don't let "break-glass" turn into a secret in a script.

---

### Receipts

- Vigil: [OAuth on the MCP surface](https://github.com/Vigil-SOC/vigil/blob/main/docs/mcp-oauth.md) · [Break-glass accounts](https://github.com/Vigil-SOC/vigil/blob/main/docs/break-glass.md) · [Audit trail](https://github.com/Vigil-SOC/vigil/blob/main/docs/audit-trail.md#oauth-on-the-mcp-surface) · [Claude Code plugin: sign in with OAuth](https://github.com/Vigil-SOC/vigil/blob/main/clients/claude-code/README.md#sign-in-with-oauth-instead-of-a-token) · [CHANGELOG](https://github.com/Vigil-SOC/vigil/blob/main/CHANGELOG.md)
- Vigil PRs: SSO sign-in [#4288](https://github.com/Vigil-SOC/vigil/pull/4288), Require SSO [#4290](https://github.com/Vigil-SOC/vigil/pull/4290), break-glass [#4552](https://github.com/Vigil-SOC/vigil/pull/4552), authorization server [#4810](https://github.com/Vigil-SOC/vigil/pull/4810), tokens and `/mcp` acceptance [#4817](https://github.com/Vigil-SOC/vigil/pull/4817), consent page and allowlist [#4823](https://github.com/Vigil-SOC/vigil/pull/4823), Require SSO blocks password step-up for minting [#4837](https://github.com/Vigil-SOC/vigil/pull/4837), Client ID Metadata Documents and the DCR switch [#5604](https://github.com/Vigil-SOC/vigil/pull/5604)
- MCP spec changelogs: [2025-03-26](https://modelcontextprotocol.io/specification/2025-03-26/changelog) · [2025-06-18](https://modelcontextprotocol.io/specification/2025-06-18/changelog) · [2025-11-25](https://modelcontextprotocol.io/specification/2025-11-25/changelog) · [2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- RFCs: [OAuth 2.1 draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/) · [RFC 7591](https://www.rfc-editor.org/rfc/rfc7591) · [RFC 8414](https://www.rfc-editor.org/rfc/rfc8414) · [RFC 8707](https://www.rfc-editor.org/rfc/rfc8707) · [RFC 9207](https://www.rfc-editor.org/rfc/rfc9207) · [RFC 9728](https://www.rfc-editor.org/rfc/rfc9728) · [Client ID Metadata Document draft](https://datatracker.ietf.org/doc/draft-ietf-oauth-client-id-metadata-document/)
