---
name: okta-org-security-settings
description: Use when reviewing or hardening org-wide Okta security settings through the Management API - trusted origins (CORS, redirect, iframe), ThreatInsight, self-service Early Access and Beta features, user session revocation, and an org security baseline audit. Do not use for sign-in policies (okta-policies-mfa), network zones (okta-network-zones) or admin roles (okta-roles-resource-sets).
---

# Okta org security settings

## Purpose
Audit and tighten org-wide settings that sit outside policies. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED = read there.

## 1. Scopes (CONFIRMED)
| Area | Read | Manage |
|---|---|---|
| Trusted origins | `okta.trustedOrigins.read` | `okta.trustedOrigins.manage` |
| ThreatInsight | `okta.threatInsights.read` | `okta.threatInsights.manage` |
| Features | `okta.features.read` | `okta.features.manage` |
| User sessions | - | `okta.users.manage` |
Use a read-only audit app with only the read scopes.

## 2. Trusted origins
Trusted origins allow cross-origin requests (CORS), redirects and iframe embedding from listed origins.
| Task | Request |
|---|---|
| List | `GET /api/v1/trustedOrigins?q=<PREFIX>&filter=status eq "ACTIVE"&limit=<1-200>&after=` (`filter` on `name`, `origin`, `status`, `type`; `limit` default 20, max 200). CONFIRMED. |
| Create | `POST /api/v1/trustedOrigins` (body `TrustedOriginWrite`; examples include iframe embedding). CONFIRMED. |
| Deactivate | `POST /api/v1/trustedOrigins/{trustedOriginId}/lifecycle/deactivate` (sets `INACTIVE`). CONFIRMED. |
| Get, replace, delete, activate | `GET` / `PUT` / `DELETE /api/v1/trustedOrigins/{trustedOriginId}` and `POST .../lifecycle/activate`. CONFIRMED. Full procedures in okta-trusted-origins. |

Audit procedure:
1. List all trusted origins.
2. Flag wildcards, plain `http://` origins, origins you don't own, and iframe embedding entries. (Recommendation.)
3. Deactivate unknown entries after owner review (CHANGES STATE). Rollback: activate again.

## 3. ThreatInsight (CONFIRMED)
- Read: `GET /api/v1/threats/configuration` (`getCurrentConfiguration`).
- Update: `POST /api/v1/threats/configuration` (`updateConfiguration`, body `ThreatInsightConfiguration`). CHANGES STATE.
- Body fields (for example action mode and excluded zones) are UNCONFIRMED here; read the schema before changing.
- Recommendation: run in log mode first, review System Log, then move to block. Exclude trusted network zones such as your egress IPs.

## 4. Self-service features (CONFIRMED)
| Task | Request |
|---|---|
| List | `GET /api/v1/features` |
| Get | `GET /api/v1/features/{featureId}` |
| Dependencies / dependents | `GET /api/v1/features/{featureId}/dependencies` and `/dependents` |
| Enable / disable | `POST /api/v1/features/{featureId}/{lifecycle}` with optional `mode=force` |
- Without `mode=force`, enabling a feature with disabled dependencies (or disabling one with enabled dependents) returns 400.
- `mode=force` also enables dependencies or disables dependents. Treat it as a bigger change; list them first. CHANGES STATE; may affect production.
- The allowed `{lifecycle}` values are UNCONFIRMED here (see the `pathLifecycle` parameter).

## 5. Revoke a user's sessions (CONFIRMED)
`DELETE /api/v1/users/{userId}/sessions?oauthTokens=true` (`okta.users.manage`). `forgetDevices` defaults to `true`. It does not clear sessions created for web or native apps. Use it in incident response with okta-users-groups.

## 6. Other areas in the spec (tags only; not detailed here)
The spec has tags for these areas. Their endpoints are UNCONFIRMED in this skill; read the spec before use:
- Attack Protection (user lockout and authenticator settings)
- Bot Protection and Behavior Rules (now covered by okta-behaviors-bot-protection)
- CAPTCHA (hCaptcha or reCAPTCHA v2)
- Brands, custom pages and email templates (now covered by okta-brands-templates)
- User types, schemas and linked objects (now covered by okta-user-types-schemas)
- Sessions (now covered by okta-sessions)
- Trusted origins detail (now covered by okta-trusted-origins)
- Org General, Admin, Contact and Support settings
- Brands, Custom Pages, Custom Email Templates, Custom Domains, Email Domains, Email Servers (`okta.emailServers.manage` CONFIRMED)
- Identity Providers and IdP users (now covered by okta-identity-providers)
- User factors (now covered by okta-user-factors)
- User Types, schemas and Linked Objects (up to 200 linked object definitions, CONFIRMED)
- Devices (now covered by okta-devices), Device Assurance (`okta.deviceAssurance.manage` CONFIRMED), Device Integrations, Device Posture Checks (`okta.devicePostureChecks.manage` CONFIRMED)
- Group owners (Okta Identity Governance only, CONFIRMED tag text)
- Enhanced Disaster Recovery (EA; base URL `https://drapp.<ORG_SUBDOMAIN>.okta.com/`, OAuth only)
- Log Streaming (see okta-system-log)

## 7. Baseline audit procedure (read-only; ideas)
1. Trusted origins: section 2.
2. ThreatInsight mode: section 3.
3. Features enabled: compare to an approved list.
4. Network zones: okta-network-zones.
5. Admin roles: okta-roles-resource-sets audit.
6. Hooks and log streams: okta-hooks, okta-system-log.
7. Record findings with IDs only, no PII.

## 8. Common errors and fixes
| Symptom | Fix |
|---|---|
| 400 enabling a feature | Dependencies off; review, then use `mode=force` only with approval |
| CORS errors after cleanup | An app origin was removed; restore its trusted origin |
| 403 | Missing read or manage scope or admin role |

## 9. Security checklist
- [ ] Only HTTPS origins you own are trusted; iframe embedding limited.
- [ ] ThreatInsight on, with trusted zones excluded.
- [ ] Feature changes approved and logged.
- [ ] Audit app is read-only.

## 10. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/features*` about lines 12317-12520; `/api/v1/threats/configuration` about line 24095; `/api/v1/trustedOrigins*` about lines 24164-24420; `/api/v1/users/{userId}/sessions` about line 28004; tag list lines 24-560)

## UNCONFIRMED
- `TrustedOriginWrite` fields.
- ThreatInsight body fields; feature `{lifecycle}` values.
- Every endpoint for the areas in section 6.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
