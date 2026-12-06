---
name: okta-api-tokens-scopes
description: Use when giving a script, service or Terraform access to the Okta Management API, creating a service app with private_key_jwt, granting okta.* scopes, assigning admin roles, rotating keys, or replacing SSWS API tokens. Do not use for end-user sign-in flows (use okta-oauth-oidc).
---

# Okta Management API access: scoped OAuth tokens over SSWS

## Purpose
Give automation the least access it needs. Okta strongly recommends OAuth 2.0 scoped tokens over SSWS API tokens. DRAFT skill.

## 1. Decide
| Option | Use when |
|---|---|
| OAuth 2.0 service app, `private_key_jwt`, scopes + custom admin role | Default for all automation |
| Add DPoP to the above | API supports it and you want sender-constrained tokens |
| SSWS token | Only if an endpoint or tool does not support OAuth. Use a dedicated service account and a network zone. |

## 2. Create the service app (private_key_jwt)
1. Admin Console: Applications > Create App Integration > **API Services**. Name it for the one job it does.
2. Under client credentials set the authentication method to **Public key / Private key**. WARNING: this deletes existing client secrets for the app.
3. Generate the key pair with your own tooling (for example `openssl`), never a public web generator. Add the public key in Okta, or host a JWKS URL (best for easy rotation). An app can hold up to 50 signing keys.
4. Store the private key in a vault. It is shown only once if Okta generates it.
5. Optional: turn on DPoP (`settings.oauthClient.dpop_bound_access_tokens: true`).

## 3. Grant scopes (least privilege)
1. Only a Super Admin can grant scopes (same guide). Use the **Okta API Scopes** tab, or:
```
POST https://<OKTA_DOMAIN>/api/v1/apps/<CLIENT_ID>/grants
{"issuer":"https://<OKTA_DOMAIN>","scopeId":"okta.users.read"}
```
   Body fields `scopeId` and `issuer` (the org URL) are CONFIRMED in `guides\implement-oauth-for-okta-serviceapp\main\index.md`. The spec operation is `grantConsentToScope` (`POST /api/v1/apps/{appId}/grants`, returns 201). List: `GET /api/v1/apps/{appId}/grants` (`listScopeConsentGrants`). Revoke: `DELETE /api/v1/apps/{appId}/grants/{grantId}` (`revokeScopeConsentGrant`). Managing grants needs `okta.appGrants.manage`; reading needs `okta.appGrants.read`. CONFIRMED in spec.
2. Grant only what the job needs. Prefer `.read` scopes. Scope names CONFIRMED in the spec security blocks (`okta-management-openapi-spec\dist\current\management-minimal.yaml`):

| Area | Read | Manage |
|---|---|---|
| Users, lifecycle, sessions | `okta.users.read` | `okta.users.manage` |
| Groups, members, group rules | `okta.groups.read` | `okta.groups.manage` |
| Apps, app groups | `okta.apps.read` | `okta.apps.manage` |
| App scope grants | `okta.appGrants.read` | `okta.appGrants.manage` |
| Admin roles and targets | `okta.roles.read` | `okta.roles.manage` |
| System Log | `okta.logs.read` | - |
| Log streams | `okta.logStreams.read` | `okta.logStreams.manage` |
| Event hooks | `okta.eventHooks.read` | `okta.eventHooks.manage` |
| Policies | `okta.policies.read` | `okta.policies.manage` |
| Authenticators | `okta.authenticators.read` | `okta.authenticators.manage` |
| Authorization servers | `okta.authorizationServers.read` | `okta.authorizationServers.manage` |
| Network zones | `okta.networkZones.read` | `okta.networkZones.manage` |
| Trusted origins | `okta.trustedOrigins.read` | `okta.trustedOrigins.manage` |
| Sessions | `okta.sessions.read` | `okta.sessions.manage` |
| Schemas | `okta.schemas.read` | `okta.schemas.manage` |
| User types | `okta.userTypes.read` | `okta.userTypes.manage` |
| Linked objects | `okta.linkedObjects.read` | `okta.linkedObjects.manage` |
| Brands, pages, themes | `okta.brands.read` | `okta.brands.manage` |
| Email templates | `okta.templates.read` | `okta.templates.manage` |
| Behavior rules | `okta.behaviors.read` | `okta.behaviors.manage` |
| Bot protection | `okta.botProtection.read` | `okta.botProtection.manage` |
| Identity providers | `okta.idps.read` | `okta.idps.manage` |
| Devices | `okta.devices.read` | `okta.devices.manage` |
| Universal Logout (global token revocation) | - | `okta.universalLogout.manage` |
| ThreatInsight | `okta.threatInsights.read` | `okta.threatInsights.manage` |
| Inline hooks and hook keys | `okta.inlineHooks.read` | `okta.inlineHooks.manage` |
| Features | `okta.features.read` | `okta.features.manage` |
| Device assurance | UNCONFIRMED | `okta.deviceAssurance.manage` |
| Email servers | UNCONFIRMED | `okta.emailServers.manage` |
Note the case: OAuth scopes are camelCase (`okta.eventHooks.manage`). Custom admin role permissions are lowercase (`okta.eventhooks.manage`). They are different things.
Group push mappings need two scopes together: `okta.apps.read` + `okta.groups.read` to read, `okta.apps.manage` + `okta.groups.manage` to change. CONFIRMED.
3. Scopes are not enough. The service app also needs an admin role. Assign a **custom role** with a **resource set** limited to what it manages. Do not use Super Admin.
4. Disable the org setting **Public client app admins** once role assignment is in your workflow. It auto-assigns Super Admin after grants.
5. Only a Super Admin can rotate keys after grants exist. Source: `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\implement-oauth-for-okta-serviceapp\main\index.md` ("After the service app has Okta-scoped grants, only an admin with Super Admin role permissions can rotate the keys").

## 4. Get a token
1. Build a client assertion JWT. Claims: `iss` = client ID, `sub` = client ID, `aud` = `https://<OKTA_DOMAIN>/oauth2/v1/token`, `exp` at most 1 hour ahead, optional `jti`, `iat`. `alg` is RS256/384/512 or ES256/384/512. Header `kid` = key ID.
2. Request:
```
POST https://<OKTA_DOMAIN>/oauth2/v1/token
Content-Type: application/x-www-form-urlencoded

grant_type=client_credentials&scope=okta.users.read okta.groups.read
&client_assertion_type=urn:ietf:params:oauth:client-assertion-type:jwt-bearer
&client_assertion=<SIGNED_JWT>
```
3. Scopes are space-separated. Only Client Credentials mints Okta-scoped tokens.
4. Call the API: `Authorization: Bearer <ACCESS_TOKEN>` (or `DPoP <ACCESS_TOKEN>` with a proof header).
5. The access token lifetime is fixed at one hour (`expires_in: 3600`). CONFIRMED in `guides\implement-oauth-for-okta-serviceapp\main\index.md`. Cache it until near expiry. Do not request one per call (rate limits).
6. SSWS tokens can be listed and revoked through `/api/v1/api-tokens` (ApiToken tag: "manage SSWS API tokens for your org"). CONFIRMED tag in spec; operation details UNCONFIRMED.
`spiffe_jwt` is also accepted as a client auth method (see `guides\spiffe-jwt-client-auth`).

## 5. If you must use SSWS
1. Create from a **dedicated service account**, not a person. The token inherits that admin's privileges.
2. Set a **network zone** restriction on the token.
3. Header: `Authorization: SSWS <API_TOKEN>`. Value is shown once; store in a vault.
4. Expires after 30 days without use (fixed). Deactivating the creator deprovisions it.
5. Default rate limit is 50% of each API maximum. Token IDs appear in the System Log.
6. Plan to migrate to OAuth.

## 6. Common errors and fixes
| Symptom | Fix |
|---|---|
| 401 `invalid_client` | Wrong `iss`/`sub`/`aud`, expired assertion, unknown `kid`, or client secret method still set |
| `invalid_scope` | Scope not granted to the app first |
| 403 with valid token | Missing admin role or resource set does not cover the object |
| 429 | See okta-management-api-rate-limits |
| Key rotation breaks app | Host a JWKS URL; add new key before removing the old |

## 7. Security checklist
- [ ] One service app per job; minimal scopes; custom role with resource set.
- [ ] `private_key_jwt`; no client secret; DPoP where supported.
- [ ] Private keys only in a vault; rotate on a schedule and on staff change.
- [ ] Network zone restricts where tokens and SSWS can be used.
- [ ] Alerts on System Log events for the service app (see okta-system-log).
- [ ] No tokens or real domains in code, logs or tickets.

## 8. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\create-an-api-token\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\implement-oauth-for-okta-serviceapp\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-design-access-security\main\index.md`
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/apps/{appId}/grants*` about line 3588; security blocks for scope names)

## UNCONFIRMED
- Read scopes for device assurance and email servers.
- `/api/v1/api-tokens` operation details.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
