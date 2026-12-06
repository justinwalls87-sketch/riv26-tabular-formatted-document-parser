---
name: okta-sessions
description: Use when looking up, refreshing or revoking an Okta session through the Sessions API, ending all of a user's sessions during offboarding or an incident, or choosing between session revocation, token revocation and global token revocation. Do not use for session policy design (okta-policies-mfa) or OAuth refresh token rules (okta-oauth-oidc).
---

# Okta sessions

## Purpose
End the right sessions quickly and know what each call does and does not stop. DRAFT skill.

Spec files: `okta-management-openapi-spec\dist\current\management-minimal.yaml` and `oauth-minimal.yaml` (version 2026.44.0). CONFIRMED items were read there.

## 1. Scopes (CONFIRMED)
- `okta.sessions.read`: get a session.
- `okta.sessions.manage`: revoke or refresh a session.
- `okta.users.manage`: revoke all sessions for a user.
- `okta.universalLogout.manage`: global token revocation.

## 2. Endpoints (CONFIRMED)
| Task | Request | Notes |
|---|---|---|
| Get one session | `GET /api/v1/sessions/{sessionId}` | 404 if gone |
| Revoke one session | `DELETE /api/v1/sessions/{sessionId}` | 204 |
| Refresh one session | `POST /api/v1/sessions/{sessionId}/lifecycle/refresh` | Returns a new `expiresAt` |
| Revoke all of a user's sessions | `DELETE /api/v1/users/{userId}/sessions?oauthTokens=true&forgetDevices=true` | `oauthTokens` default `false`; `forgetDevices` default `true` (default `false` on Classic Engine). Doesn't clear sessions created for web or native apps. |
| Revoke one OAuth token | `POST /oauth2/{authorizationServerId}/v1/revoke` or `/oauth2/v1/revoke` | See okta-oauth-oidc |
| Global token revocation | `POST /oauth2/v1/global-token-revocation` | Revokes all tokens and sessions for a user (`sub_id`) and runs IdP-initiated sign-out in apps that support it |

## 3. Which call to use
| Situation | Call |
|---|---|
| One suspicious Okta session | Revoke one session |
| Offboarding or account takeover | Revoke all user sessions with `oauthTokens=true`, then global token revocation if apps support Universal Logout |
| Reset an app's access only | Revoke that app's refresh token |
App sessions that the app keeps itself are not ended by Okta session revocation. Use global token revocation for apps that support it, and ask app owners to end the rest. (CONFIRMED that user session revocation doesn't clear web or native app sessions.)

## 4. Procedure: account takeover response (CHANGES STATE; approval from security)
1. Suspend the user (okta-users-groups) so they can't sign back in.
2. `DELETE /api/v1/users/<USER_ID>/sessions?oauthTokens=true`.
3. `POST /oauth2/v1/global-token-revocation` with `{"sub_id":{"format":"opaque","id":"<USER_ID>"}}`. Body shape follows the spec's opaque example; field names UNCONFIRMED beyond `sub_id` and `opaque`.
4. Reset factors or unenroll the compromised factor (okta-user-factors).
5. Check System Log for activity by the user and from the attacker's IPs (okta-system-log).
6. Rollback: none for revocation; the user signs in again after unsuspend.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| 404 on get or refresh | Session already ended or wrong ID |
| User still in an app | App holds its own session; use global token revocation or the app's own logout |
| Tokens still work after session revoke | `oauthTokens` was `false`; repeat with `true` |
| 403 | Missing `okta.sessions.manage` or `okta.users.manage`, or role scope |
| 403 or 404 on global token revocation | The feature may not be enabled in your org, or the token lacks `okta.universalLogout.manage`. Fall back to revoking the user's sessions with `oauthTokens=true` and ask app owners to end app sessions. The spec marks this path `lifecycle: GA` with `isGenerallyAvailable: false` (`oauth-minimal.yaml` about lines 714-718), so check availability with Okta before relying on it. |

## 6. Security checklist
- [ ] Incident runbooks use `oauthTokens=true`.
- [ ] Global token revocation planned for apps that support it.
- [ ] Session IDs treated as secrets; never logged in tickets.
- [ ] Revocations logged with ticket number and user ID only.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/sessions/{sessionId}*` about lines 23182-23275; `/api/v1/users/{userId}/sessions` about line 28004)
- `okta-management-openapi-spec\dist\current\oauth-minimal.yaml` (`/oauth2/v1/global-token-revocation` about line 714; GlobalTokenRevocation tag)

## UNCONFIRMED
- Global token revocation body field names beyond `sub_id` and `opaque`.
- Session object fields; how to find a session ID for a user without the cookie (no list-sessions path seen).
- `/api/v1/sessions/me` paths (not read).

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
