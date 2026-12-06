---
name: okta-user-factors
description: Use when a help desk or script must list, verify, reset or unenroll a user's MFA factors through the Okta Factors API - for example sending an Okta Verify push to confirm a caller's identity, clearing a lost phone, or listing enrolled factors. Do not use for authenticator or enrollment policy setup (okta-policies-mfa) or full user lifecycle (okta-users-groups).
---

# Okta user factors (help desk MFA operations)

## Purpose
Verify a caller and fix MFA problems without weakening security. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Everything in sections 1-4 is CONFIRMED there (`/api/v1/users/{userId}/factors*`, about lines 26440-27050).

## 1. Scopes (CONFIRMED)
- `okta.users.read`: list, get, catalog, push transaction status.
- `okta.users.manage`: enroll, activate, resend, verify, unenroll, reset all factors.
- A help desk tool should use a service app with a role limited to the users it supports (okta-roles-resource-sets). `HELP_DESK_ADMIN` is a standard role type.

## 2. Endpoints (CONFIRMED)
| Task | Request | Notes |
|---|---|---|
| List enrolled | `GET /api/v1/users/{userId}/factors` | Returns only factors `REQUIRED` or `OPTIONAL` in the highest-priority enrollment policy. Evaluated with the admin's client context (for example the admin's network zone). |
| Supported catalog | `GET /api/v1/users/{userId}/factors/catalog` | Same policy note. |
| Get | `GET /api/v1/users/{userId}/factors/{factorId}` | |
| Enroll | `POST /api/v1/users/{userId}/factors?activate=false&tokenLifetimeSeconds=300` | `tokenLifetimeSeconds` minimum 1, maximum 86400, default 300 (spec parameter schema on enroll and verify, about lines 26524 and 26990). `activate=true` only for `sms`, `call`, `email`, `token:hotp`. Can't enroll FastPass (`signed_nonce`). |
| Activate | `POST /api/v1/users/{userId}/factors/{factorId}/lifecycle/activate` | Needed for `call`, `email`, `push`, `sms`, `token:software:totp`, `u2f`, `webauthn`. Max 5 attempts in 5 minutes. |
| Resend enrollment OTP | `POST /api/v1/users/{userId}/factors/{factorId}/resend` | `sms`, `call`, `email` only. The spec marks the `ResendUserFactor` request body as required: send `factorType`, `provider` and `profile`, for example `{"factorType":"sms","provider":"OKTA","profile":{"phoneNumber":"<PHONE_NUMBER>"}}`. Optional `templateId` query for `sms`. One OTP per device every 30 seconds for `sms`/`call`. |
| Verify (challenge) | `POST /api/v1/users/{userId}/factors/{factorId}/verify` | First call without a body issues the challenge for `call`, `email`, `push`, `sms`, `u2f`, `webauthn`. `User-Agent` header required for `push`. Number matching push needs a body with `useNumberMatchingChallenge: true`. |
| Push status | `GET /api/v1/users/{userId}/factors/{factorId}/transactions/{transactionId}` | Poll the link from the push challenge. States include `WAITING`, `SUCCESS`, `REJECTED`, `TIMEOUT` (the response example names in `getFactorTransactionStatus`, about line 26900; the enum itself is in the `UserFactorPushTransaction` schema, not read). |
| Unenroll | `DELETE /api/v1/users/{userId}/factors/{factorId}?removeRecoveryEnrollment=false` | Not allowed on deactivated users. Unenrolling `push` or `signed_nonce` also removes the user's other Okta Verify `totp`, `signed_nonce` and `push` factors. |
| Reset all factors | `POST /api/v1/users/{id}/lifecycle/reset_factors` | All MFA enrollments return to unenrolled; status stays `ACTIVE`. |

## 3. Procedure: verify a caller's identity with Okta Verify push (read plus challenge)
1. Find the user by an approved lookup (okta-users-groups). Record only the user ID.
2. `GET /api/v1/users/{userId}/factors`; pick the factor with `factorType` `push`.
3. Send a number matching challenge:
```
POST https://<OKTA_DOMAIN>/api/v1/users/<USER_ID>/factors/<FACTOR_ID>/verify
Authorization: Bearer <ACCESS_TOKEN>
User-Agent: <TOOL_NAME>
Content-Type: application/json

{"useNumberMatchingChallenge": true}
```
4. Read the `correctAnswer` from `_embedded` in the response. Ask the caller which number Okta Verify shows. Never read the number out first.
5. Poll the transaction link until `SUCCESS`, `REJECTED` or `TIMEOUT`.
6. Treat `REJECTED` or an unexpected push the user did not start as a possible attack (MFA fatigue). Escalate to security. (Recommendation.)

## 4. Procedure: user lost their phone (CHANGES STATE; approval needed)
1. Verify identity by another approved method first (manager confirmation or a second factor). Never reset factors on the caller's word alone. (Recommendation.)
2. Unenroll only the lost factor: `DELETE /api/v1/users/{userId}/factors/{factorId}`. Use `removeRecoveryEnrollment=true` for `sms`/`call` only if the phone number itself is gone.
3. Use `reset_factors` only if every factor is lost.
4. Revoke the user's sessions (`DELETE /api/v1/users/{userId}/sessions`, see okta-users-groups) so a thief's session ends.
5. The user re-enrolls at next sign-in per the enrollment policy. A Temporary access code authenticator can bridge the gap if your org uses it (okta-policies-mfa).
6. Rollback: none for unenroll; the user must re-enroll.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| Factor missing from list | Not in the highest-priority enrollment policy for the admin's client context |
| 429 on resend | Wait 30 seconds per phone number |
| Activation error after retries | Over 5 attempts in 5 minutes; wait; resend is blocked meanwhile |
| 400 enrolling a second phone | Only one `sms` phone and one `call` phone per user |
| Unenroll fails | User is deactivated |
| Push verify fails | Missing `User-Agent` header |

## 6. Security checklist
- [ ] Identity verified by an approved method before any factor change.
- [ ] Number matching on pushes; never prompt the code to the caller.
- [ ] Least-privilege role (help desk scope limited to target groups).
- [ ] Sessions revoked after factor reset for lost devices.
- [ ] Log user IDs and ticket numbers only; no phone numbers or names.
- [ ] Alert on many factor resets by one admin (event names UNCONFIRMED).

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/users/{userId}/factors*` about lines 26440-27050; `/api/v1/users/{id}/lifecycle/reset_factors` about line 25400; role types under `/api/v1/groups/{groupId}/roles`)

## UNCONFIRMED
- System Log event names for factor reset and unenroll.
- Response field names other than `correctAnswer` and the push transaction states.
- Admin Console steps for the same tasks.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
