---
name: okta-policies-mfa
description: Use when designing, reviewing or changing Okta sign-in policies, authenticator enrollment policies, MFA requirements, authenticators, global session policies, password policies, device assurance, policy rule priority, or policy simulation through the Admin Console or Management API. Do not use for API access policies on custom authorization servers (okta-authorization-servers) or network zone setup (okta-network-zones).
---

# Okta policies, authenticators and MFA

## Purpose
Design policy order and MFA so sign-in is strong and predictable. DRAFT skill. Describes Identity Engine (OIE) behavior.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED = read there or in the developer docs repo.

## 1. Policy model (CONFIRMED)
- Policies contain rules. Policies are evaluated by priority. If a policy's conditions match, its rules are evaluated by rule priority. The first matching rule applies. Priority `1` is highest.
- A policy with no rules is never applied. Put restrictive rules first.
- Only the default policy has a default rule. In OIE default rules can't be deleted but can be edited, except read-only parts (`usePersistentCookie` of the default global session rule; the default IdP routing rule; the default rule of the default authenticator enrollment policy).
- Policy `type` values: `OKTA_SIGN_ON` (global session), `ACCESS_POLICY` (app sign-in), `MFA_ENROLL` (authenticator enrollment), `PASSWORD`, `PROFILE_ENROLLMENT`, `IDP_DISCOVERY`, `ENTITY_RISK`, `POST_AUTH_SESSION`, `SESSION_VIOLATION_DETECTION`, `DEVICE_SIGNAL_COLLECTION`, `CLIENT_UPDATE`, `IDENTITY_CLAIM_SOURCING`.
- You can't add rules to `PROFILE_ENROLLMENT`, `POST_AUTH_SESSION`, `CLIENT_UPDATE` or `IDENTITY_CLAIM_SOURCING` policies.

## 2. Policy API (CONFIRMED)
Scopes: `okta.policies.read` (GET, simulate) and `okta.policies.manage` (writes).
| Task | Request |
|---|---|
| List | `GET /api/v1/policies?type=<TYPE>&status=ACTIVE` (`type` required; also `q`, `expand`, `sortBy`, `limit`, `resourceId`, `after`) |
| Create | `POST /api/v1/policies?activate=false` (`activate` default `true`; spec says this parameter is only valid for Classic Engine orgs) |
| Get / replace / delete | `/api/v1/policies/{policyId}` |
| Activate / deactivate | `POST /api/v1/policies/{policyId}/lifecycle/activate` or `/deactivate` |
| Clone | `POST /api/v1/policies/{policyId}/clone` (LIMITED_GA, OIE) |
| Rules | `GET` / `POST /api/v1/policies/{policyId}/rules?activate=false`; `/rules/{ruleId}`; `/rules/{ruleId}/lifecycle/activate` or `/deactivate` |
| Mappings | `GET` / `POST /api/v1/policies/{policyId}/mappings`; `GET` / `DELETE .../mappings/{mappingId}` |
| Simulate | `POST /api/v1/policies/simulate?expand=EVALUATED` (LIMITED_GA, OIE; types `ACCESS_POLICY`, `MFA_ENROLL`, `OKTA_SIGN_ON`, `PROFILE_ENROLLMENT`) |
| Assign app sign-in policy | `PUT /api/v1/apps/{appId}/policies/{policyId}` (`okta.apps.manage`; replaces the app's previous assignment) |

## 3. Authenticator API (CONFIRMED)
Scopes: `okta.authenticators.read` and `okta.authenticators.manage`. Most operations are LIMITED_GA, OIE.
| Task | Request |
|---|---|
| List / create | `GET` / `POST /api/v1/authenticators?activate=false` |
| Get / replace | `/api/v1/authenticators/{authenticatorId}` |
| Activate / deactivate | `POST /api/v1/authenticators/{authenticatorId}/lifecycle/activate` or `/deactivate` |
| Methods | `GET /api/v1/authenticators/{authenticatorId}/methods`; `/methods/{methodType}` and its `/lifecycle/activate` or `/deactivate` |
| Custom passkey AAGUIDs | `/api/v1/authenticators/{authenticatorId}/aaguids` (only admin-created AAGUIDs can be deleted) |
- Supported factors (spec): Password, Security Question, Temporary access code (knowledge); Phone (SMS, voice), Email, Passkey (FIDO2 WebAuthn), Duo, Custom app (possession). Passkey key is still `webauthn` after the 2026.04.0 rename.

## 4. Procedure: require MFA for an app (CHANGES STATE; approval needed; lockout risk)
1. Enable the authenticators. The Admin Console path "Security > Authenticators" is UNCONFIRMED; check the Admin Console. API: `POST .../lifecycle/activate`.
2. Create an authenticator enrollment policy (`MFA_ENROLL`). Assign explicit groups. Exclude a break-glass group (recommendation).
3. Create or edit the app sign-in policy (`ACCESS_POLICY`) rule: require possession factor or phishing-resistant methods; restrict by network zone or device assurance.
4. Create rules with `activate=false`, review, then activate.
5. Set rule priority: specific rules (admins, risky networks) first; catch-all last.
6. Run policy simulation (`POST /api/v1/policies/simulate`) or the Admin Console simulation (`guides\policy-simulation`).
7. Pilot group, then widen.
8. Rollback: deactivate the new rule (`.../rules/{ruleId}/lifecycle/deactivate`) or reassign the earlier app policy.

## 5. Network zones and device assurance
- Network zones allow or block by IP, location, ASN (okta-network-zones).
- Device assurance policies check device posture (`guides\device-assurance-policies`); API scope `okta.deviceAssurance.manage` (CONFIRMED for writes).

## 6. Terraform drift traps (CONFIRMED in developer docs)
- An enrollment policy with no group gets the Everyone group automatically; Terraform keeps reverting it. Always set groups.
- Duplicate policy priorities loop. Use unique priorities.

## 7. Common errors and fixes
| Symptom | Fix |
|---|---|
| Users locked out after change | Use break-glass account; deactivate the new rule |
| 400 listing policies | Missing required `type` |
| Rule never matches | A broader rule above it; reorder |
| Can't add rule | Policy type does not allow extra rules |
| Policy has no effect | No rules, inactive, or not assigned to the app |
| Unexpected MFA prompts | Check global session and app sign-in rules together |

## 8. Security checklist
Items marked Recommendation are my ideas, not Okta requirements.
- [ ] Recommendation: Admin Console and sensitive apps require phishing-resistant MFA.
- [ ] Recommendation: no SMS-only MFA for admins.
- [ ] Recommendation: two break-glass accounts, monitored by System Log alerts.
- [ ] Recommendation: simulate before assignment.
- [ ] Recommendation: alert on `policy.lifecycle.*` and `policy.rule.*` (event names CONFIRMED in `reference\system-log-query`).
- [ ] Automation uses `okta.policies.read` unless it must change policies.

## 9. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (Policy and Authenticator tag text; `/api/v1/policies*` about lines 20540-21640; `/api/v1/authenticators*` about lines 4937-5525; `/api/v1/apps/{appId}/policies/{policyId}` about line 4457)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\policies\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\authenticators-overview\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-design-rate-limits\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\policy-simulation`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\device-assurance-policies`

## UNCONFIRMED
- Admin Console path for authenticators.
- Policy and rule request body fields; `limit` maximum (spec types it as a string with no maximum).
- Read scope for device assurance.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
