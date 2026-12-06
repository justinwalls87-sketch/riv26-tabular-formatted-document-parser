---
name: okta-behaviors-bot-protection
description: Use when creating, reviewing or changing Okta behavior detection rules (new device, new location, velocity and similar) or the bot protection configuration through the Management API, or when tuning risk signals used in sign-in policies. Do not use for sign-in policy rule design (okta-policies-mfa) or network zones (okta-network-zones).
---

# Okta behavior detection rules and bot protection

## Purpose
Feed good risk signals into sign-in policy and block automated attacks without locking out real users. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Sections 1-3 are CONFIRMED there (`/api/v1/behaviors*` about lines 7350-7610; `/api/v1/bot-protection/configuration` about lines 7611-7710).

## 1. Scopes (CONFIRMED)
- `okta.behaviors.read` / `okta.behaviors.manage`
- `okta.botProtection.read` / `okta.botProtection.manage`

## 2. Endpoints (CONFIRMED)
| Task | Request |
|---|---|
| List / create behavior rules | `GET` / `POST /api/v1/behaviors` |
| Get / replace / delete | `/api/v1/behaviors/{behaviorId}` |
| Activate / deactivate | `POST /api/v1/behaviors/{behaviorId}/lifecycle/activate` or `/deactivate` |
| Get bot protection | `GET /api/v1/bot-protection/configuration` (LIMITED_GA) |
| Update bot protection | `POST /api/v1/bot-protection/configuration` (LIMITED_GA) |
- Bot protection detects bots during sign-in, self-service registration and self-service password recovery, and can enforce. The spec has "LogOnly" and "Enforced" request examples. A 400 names missing `level`, `mode`, enforcement type or supported flows.
- Rule types and body fields for behaviors (schema `BehaviorRule`) are UNCONFIRMED here.

## 3. Procedure: roll out bot protection (CHANGES STATE; approval needed)
1. Read the current configuration and save it.
2. Update with the log-only example first (mode and level fields per the spec's `BotProtectionConfigurationRequestLogOnly` example).
3. Watch the System Log for detections for a set period (for example two weeks). (Recommendation.)
4. Move to enforce, limited to the flows you need.
5. Rollback: post the saved configuration.

## 4. Procedure: behavior rules
1. List existing rules; note which ones sign-in policies reference (policy conditions; UNCONFIRMED field).
2. Create new rules inactive if the API allows, review, then activate. (Whether create is inactive by default: UNCONFIRMED.)
3. Deactivate before delete. Don't delete a rule a policy uses.
4. Rollback: deactivate the rule.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| 400 on bot protection update | Add the missing `level`, `mode`, enforcement type or supported flows |
| 404 on bot protection | Feature not available in the org (LIMITED_GA) |
| Many users challenged after a rule change | Deactivate the rule; widen thresholds |

## 6. Security checklist
- [ ] Log mode first, then enforce.
- [ ] Saved config before every change.
- [ ] Policies that use behaviors reviewed with each change.
- [ ] Automation uses `.read` scopes for reporting.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (Behavior and BotProtection tag text about lines 230-245; paths above)

## UNCONFIRMED
- `BehaviorRule` types and fields; `BotProtectionConfiguration` fields; default status of new behavior rules; how policies reference behaviors.
- CAPTCHA and Attack Protection APIs (tags exist; not read).

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
