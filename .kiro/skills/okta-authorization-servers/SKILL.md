---
name: okta-authorization-servers
description: Use when choosing between the Okta org and custom authorization servers, creating a custom authorization server, writing access policies and rules, adding custom scopes or claims, or debugging token issuance. Do not use for end-user app flows (okta-oauth-oidc).
---

# Okta authorization servers, scopes, claims, access policies

## Purpose
Configure a custom authorization server to protect your own APIs. DRAFT skill.

## 1. Which server
| | Org authorization server | Custom authorization server |
|---|---|---|
| Issuer | `https://<OKTA_DOMAIN>` | `https://<OKTA_DOMAIN>/oauth2/<AUTH_SERVER_ID>` |
| Customize scopes, claims, policies, audience | No | Yes |
| Use for | Okta APIs and SSO | Your own APIs |
- Never validate org server access tokens in your apps; contents can change without notice.
- Multiple custom servers need API Access Management (COST DRIVER). A `default` server exists on Integrator Free Plan and API Access Management orgs; it cannot be deleted.
- Each server has its own issuer and signing key.
- Discovery: org `/.well-known/openid-configuration` and `/.well-known/oauth-authorization-server`; custom `/oauth2/<ID>/.well-known/openid-configuration`.

## 2. Create a server (CHANGES STATE)
1. Admin Console: **Security > API > Authorization Servers > Add Authorization Server**.
2. Enter Name, **Audience** (absolute URI of your resource server, for example `https://api.example.com/<API>`), Description. The access token `aud` equals this value.
3. Plan signing key rotation (Edit > Signing Key Rotation).

## 3. Access policies and rules
1. Open the server > **Access Policies > Add Policy**. Assign to specific clients, not "All clients", where possible.
2. Add rules. Evaluation is in priority order; first matching policy and rule wins. No match means the request fails.
3. Rule fields: grant types, user (assigned app, or groups), scopes requested, optional inline hook, access token lifetime, refresh token lifetime, idle expiry (default 7 days).
4. Rules are allowlists. Do not create an "any user / any scope" rule if you want granular control.
5. Service apps (Client Credentials) have no user: add a rule with condition **No user**.
6. Reorder with drag and drop. Put restrictive rules first.

## 4. Custom scopes
1. Server > **Scopes > Add Scope**: Name, Display phrase (shown at consent), Description.
2. Options: require consent; set as default scope (granted if the request has no `scope`); include in public metadata.
3. Name scopes `resource:action`, for example `orders:read`. (Idea, not an Okta rule.)
4. Do not make write scopes default.

## 5. Custom claims
1. Server > **Claims > Add Claim**. Choose token type (access or ID), value type **Groups** (with filter) or **Expression** (Okta Expression Language, for example `appuser.username`).
2. Keep claims small. Do not put secrets or sensitive PII in tokens.
3. Check with the **Token Preview** tab before use.
4. Group claims: use a narrow filter (see `guides\customize-tokens-groups-claim`).
5. Token inline hook can add claims at issue time (see okta-hooks).

## 5a. Management API (CONFIRMED in spec)
Scopes: `okta.authorizationServers.read` (GET) and `okta.authorizationServers.manage` (all writes, key rotation, lifecycle). Use `default` in place of `{authServerId}` for the default server.
| Task | Request |
|---|---|
| List / create servers | `GET /api/v1/authorizationServers?q=&limit=<=200&after=` / `POST` |
| Get / replace / delete | `/api/v1/authorizationServers/{authServerId}` |
| Activate / deactivate | `POST .../{authServerId}/lifecycle/activate` or `/deactivate` |
| Scopes | `GET` / `POST .../{authServerId}/scopes` (`q`, `filter`, `after`, `limit` max 200); `/scopes/{scopeId}` |
| Claims | `GET` / `POST .../{authServerId}/claims`; `/claims/{claimId}` |
| Access policies | `GET` / `POST .../{authServerId}/policies`; `/policies/{policyId}`; `/policies/{policyId}/lifecycle/activate` or `/deactivate` |
| Policy rules | `.../policies/{policyId}/rules`; `/rules/{ruleId}`; `/rules/{ruleId}/lifecycle/activate` or `/deactivate` |
| Signing keys | `GET .../{authServerId}/credentials/keys`; `/credentials/keys/{keyId}` |
| Rotate signing keys | `POST .../{authServerId}/credentials/lifecycle/keyRotate` with a required `JwkUse` body. The `ACTIVE` key becomes `EXPIRED` and the `NEXT` key becomes `ACTIVE`. CHANGES STATE. |
| Clients and refresh tokens | `GET .../{authServerId}/clients`; `.../clients/{clientId}/tokens` and `/{tokenId}` (list, get, revoke; `limit` max 200) |
| Associated (trusted) servers | `.../{authServerId}/associatedServers` (token exchange) |
| Token encryption keys | `.../{authServerId}/resourceservercredentials/keys` (add as `INACTIVE`, then activate; one active key at a time; only inactive keys can be deleted) |

Key rotation procedure (CHANGES STATE; approval needed):
1. Confirm every resource server fetches `jwks_uri` and refreshes on unknown `kid`.
2. Rotate in a change window.
3. Watch API 401 rates. Old tokens signed by the expired key stop validating when they expire or when clients drop the key (UNCONFIRMED exact timing).

## 6. Test
1. Use Token Preview, then a real request to `/oauth2/<ID>/v1/authorize` or `/token`.
2. Decode and check `iss`, `aud`, `scp`, custom claims, `exp`.

## 7. Common errors and fixes
| Error | Fix |
|---|---|
| `access_denied: Policy evaluation failed` | No matching policy/rule: add the client to a policy and a rule for the grant type, user and scope |
| `invalid_scope` | Scope missing on this server or not allowed by rule |
| Token has wrong `aud` | Server Audience wrong |
| Service app denied | Missing **No user** rule |
| Claim missing | Not included in that token type, or expression returns null |

## 8. Security checklist
- [ ] Policies bound to named clients.
- [ ] Short access token lifetimes; refresh rotation; idle expiry set.
- [ ] Minimal scopes; no wildcard-like "any scope" rules.
- [ ] API validates `iss`, `aud`, `scp`.
- [ ] Changes tracked (Terraform, see okta-terraform-provider) and monitored via System Log `policy.lifecycle.*`.

## 9. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\auth-servers\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\customize-authz-server\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\configure-access-policy`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\customize-tokens-groups-claim`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\customize-tokens-returned-from-okta`
- https://developer.okta.com/docs/guides/customize-authz-server/main/
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (AuthorizationServer tags; `/api/v1/authorizationServers*` about lines 5549-7260)

## UNCONFIRMED
- Request body fields for scopes, claims, policies and rules.
- How long tokens signed by a rotated key keep validating.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
