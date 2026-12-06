---
name: okta-oauth-oidc
description: Use when choosing or implementing an OAuth 2.0 or OpenID Connect (OIDC) flow with Okta, validating ID or access tokens, setting token lifetimes, or enabling DPoP for an app. Do not use for Okta Management API access (use okta-api-tokens-scopes) or for custom authorization server setup (use okta-authorization-servers).
---

# Okta OAuth 2.0 and OIDC

## Purpose
Pick the right flow, secure tokens, and validate them correctly. DRAFT skill. Facts come from the cloned okta-developer-docs repo; items marked UNCONFIRMED were not verified.

## 1. Choose the flow
| App type | Flow |
|---|---|
| Web, SPA, native | Authorization Code with PKCE (or Interaction Code on Identity Engine) |
| Service (no user) | Client Credentials. Returns an access token only, no ID token. |

1. Prefer redirect authentication over embedded. Okta says it is stronger.
2. Do not use Implicit or Resource Owner Password for new work. (Idea, not a repo fact: both are discouraged by current OAuth security guidance.)
3. Always send `state` and, for code flow, `code_challenge` (S256) and `code_challenge_method=S256`.

## 2. Authorization Code with PKCE (steps)
1. Generate a random `code_verifier` (43-128 chars). Compute `code_challenge = BASE64URL(SHA256(code_verifier))`.
2. Redirect the browser:
```
GET https://<OKTA_DOMAIN>/oauth2/<AUTH_SERVER_ID>/v1/authorize
  ?client_id=<CLIENT_ID>&response_type=code&scope=openid%20profile%20offline_access
  &redirect_uri=<REDIRECT_URI>&state=<STATE>&nonce=<NONCE>
  &code_challenge=<CHALLENGE>&code_challenge_method=S256
```
3. Check `state` on return. Exchange the code:
```
POST https://<OKTA_DOMAIN>/oauth2/<AUTH_SERVER_ID>/v1/token
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=<CODE>&redirect_uri=<REDIRECT_URI>
&client_id=<CLIENT_ID>&code_verifier=<VERIFIER>
```
4. Validate the ID token (section 4) before trusting it.
Use `/oauth2/v1/...` (no server id) only for the org authorization server, which is for Okta APIs, not your own APIs.

## 3. Token lifetimes and refresh tokens
- Access tokens are short-lived. Refresh tokens are long-lived and sensitive; store them securely.
- Public clients (SPA, native) carry more risk: shorten refresh token lifetime and enable refresh token rotation.
- Refresh tokens need the `offline_access` scope. For Authorization Code, request it at `/authorize`, not at `/token`. Only Authorization Code and Resource Owner Password return refresh tokens. The app must have the `refresh_token` grant type. CONFIRMED in `guides\refresh-tokens\main\index.md`.
- Lifetimes are set in the access policy rule (`refreshTokenLifetimeMinutes`, default Unlimited). An unused refresh token expires after seven days. Keep SPA lifetimes short. CONFIRMED (same guide).
- Rotation: `settings.oauthClient.refresh_token` with `rotation_type` `ROTATE` or `STATIC` and `leeway` 0-60 seconds (default grace 30). Rotation is the default for SPAs. Reuse of an old refresh token invalidates the newest refresh token and all access tokens since sign-in. System Log events: `app.oauth2.as.token.detect_reuse` (custom server) and `app.oauth2.token.detect_reuse` (org server). CONFIRMED (same guide). Alert on both.
- The `scope` parameter value can be at most 4096 characters. CONFIRMED (same guide).
- Revoke on logout or compromise: `POST /oauth2/<AUTH_SERVER_ID>/v1/revoke` (custom server, CONFIRMED in `okta-management-openapi-spec\dist\current\oauth-minimal.yaml`) or `POST /oauth2/v1/revoke` (org server, `guides\revoke-tokens\main\index.md`), with `token` and `token_type_hint` (`access_token` or `refresh_token`). The custom-server endpoint accepts client authentication by `client_secret_basic`, `client_secret_post`, `client_secret_jwt` or `private_key_jwt`; use `private_key_jwt`. Revoking a refresh token also revokes its access token; revoking an access token does not revoke the refresh token. Revoking an invalid or expired token returns 200.
- To revoke all tokens and sessions for one user across apps (CHANGES STATE; approval needed): `POST /oauth2/v1/global-token-revocation` (operationId `globalTokenRevocation`, OAuth scope `okta.universalLogout.manage`, returns 204). Body `GlobalTokenRevocationRequest` with `sub_id`: use the `opaque` format for Okta user IDs, or `iss_sub` for users from a SAML or OIDC IdP (EA). It also runs IdP-initiated sign-out across apps that use global token revocation. CONFIRMED in `okta-management-openapi-spec\dist\current\oauth-minimal.yaml` (about line 714). Use it in credential-leak response.
- Introspect a token: `POST /oauth2/v1/introspect` (or the custom-server variant). Use the `/introspect` endpoint of the same authorization server that issued the token. CONFIRMED (same file, about line 756).

## 4. Validate tokens
1. Get discovery metadata: `GET https://<OKTA_DOMAIN>/oauth2/<AUTH_SERVER_ID>/.well-known/openid-configuration`.
2. Fetch keys from `jwks_uri` (`/oauth2/<ID>/v1/keys`). Cache and refresh on unknown `kid`. These discovery and keys endpoints are not rate limited.
3. Check signature, `iss` (exact issuer), `aud` (your API or client ID), `exp`, `nbf`/`iat`, and `nonce` (ID token).
4. Never validate org authorization server access tokens in your own API. Their contents can change without notice.
5. Use a maintained JWT library. Do not hand-roll signature checks.

## 5. DPoP (sender-constrained tokens, RFC 9449)
1. Enable on the app: Admin Console checkbox, or API `settings.oauthClient.dpop_bound_access_tokens: true`.
2. Client creates a key pair and a proof JWT. Header: `typ: dpop+jwt`, asymmetric `alg` (not `none`, not HMAC), `jwk` = public key. Claims include `htm`, `htu`, `iat`, unique `jti`.
3. First `/token` call fails with `use_dpop_nonce`. Retry with the `dpop-nonce` response header value as the `nonce` claim and a new `jti`.
4. The nonce renews every 24 hours; the old nonce works 3 more days.
5. Access token carries `cnf.jkt`. The resource server must compare `jkt` with the proof key and reject reused `jti`.
6. You cannot add or change `cnf` with a token inline hook when DPoP is on.
7. Send `Authorization: DPoP <ACCESS_TOKEN>` plus a `DPoP: <PROOF>` header on resource calls. CONFIRMED in `guides\dpop\main\nonoktaresourceserver\requestresource.md`.

## 6. Common errors and fixes
| Error | Cause | Fix |
|---|---|---|
| `invalid_grant` | Code reused, expired, or wrong `code_verifier` or `redirect_uri` | Restart flow; match redirect URI exactly |
| `invalid_client` | Wrong auth method or client secret | Match app's client authentication setting |
| `use_dpop_nonce` | First DPoP call | Retry with server nonce |
| `access_denied` / no policy match | Access policy rule does not allow grant, user, or scope | Add or fix rule (see okta-authorization-servers) |
| `invalid_scope` | Scope not defined or not allowed | Add scope to server or request fewer |
| 401 at API with valid-looking token | Wrong `aud` or `iss`, or org server token | Use custom server and check `aud` |

## 7. Security checklist
- [ ] PKCE on all public clients; exact-match redirect URIs, HTTPS only.
- [ ] `state` and `nonce` verified.
- [ ] Confidential clients use `private_key_jwt`, not client secret.
- [ ] DPoP on for high-value APIs.
- [ ] Refresh token rotation on; short lifetimes for public clients.
- [ ] No tokens, secrets or real org domains in logs, code or tickets. Secrets live in a vault.
- [ ] Trusted Origins (CORS/redirect) limited to your own origins.

## 8. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\oauth-openid\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\token-lifecycles\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\dpop\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\dpop\main\nonoktaresourceserver\requestresource.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\validate-access-tokens`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\validate-id-tokens`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\refresh-tokens\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\revoke-tokens\main\index.md`
- `okta-management-openapi-spec\dist\current\oauth-minimal.yaml` (`/oauth2/v1/authorize`, `/oauth2/{authorizationServerId}/v1/revoke` about line 2427, GlobalTokenRevocation and OrgAS tags)
- https://developer.okta.com/docs/concepts/oauth-openid/

## UNCONFIRMED
- Discouragement of Implicit/ROPC (general guidance, not read in repo).

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
