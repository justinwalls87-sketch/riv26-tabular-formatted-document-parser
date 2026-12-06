---
name: okta-management-api-rate-limits
description: Use when an Okta API client gets HTTP 429, when designing bulk or scheduled Okta API jobs, reading X-Rate-Limit headers, or tuning service app rate limit share. Do not use for Terraform-specific tuning only (see also okta-terraform-provider).
---

# Okta Management API rate limits

## Purpose
Stay under limits and recover cleanly from 429. DRAFT skill.

## 1. How limits work
- Limits are per **bucket**: a set of endpoints with a quota per time window. Counters usually reset every 60 seconds.
- The most specific bucket applies (exact match, then longest prefix).
- Exceeding a quota returns **HTTP 429**.
- Not rate limited: `/oauth2/v1/keys`, `/.well-known/openid-configuration`, `/.well-known/oauth-authorization-server`.
- Limits vary by subscription, license count and add-ons (for example DynamicScale). COST DRIVER.
- Service apps default to 50% of org capacity; change on the app's **Application rate limits** tab. SSWS tokens default to 50% too.

## 2. Response headers
| Header | Meaning |
|---|---|
| `X-Rate-Limit-Limit` | Quota for the bucket |
| `X-Rate-Limit-Remaining` | Calls left in window |
| `X-Rate-Limit-Reset` | UTC epoch seconds when the window resets |
For concurrency-limit errors, limit and remaining are `0`.

## 3. Procedure: handle 429
1. Read `X-Rate-Limit-Reset`. Sleep until that time plus a small random jitter.
2. Retry the same request. Cap retries (for example 5) then fail loudly.
3. Never retry in a tight loop.
4. Prefer to slow down when `Remaining` is low (for example under 10%).

## 4. Procedure: design bulk jobs
1. Page with `limit` and follow the `next` link in the `Link` header. Treat the `after` cursor as opaque (follow it, don't parse it). CONFIRMED in `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`queryAfter` parameter; group push mapping and app limit parameter text). Page sizes CONFIRMED in the spec:
   | Endpoint | `limit` default / max |
   |---|---|
   | `GET /api/v1/users` | 200 / not stated |
   | `GET /api/v1/groups` | not stated / 10000 (Okta recommends 200 or less) |
   | `GET /api/v1/groups/{groupId}/users` | 1000 / not stated (spec recommends 200) |
   | `GET /api/v1/groups/rules` | 50 / 200 |
   | `GET /api/v1/logs` | 100 / 1000 |
   | `GET /api/v1/authorizationServers` | 200 / 200 |
   | Shared `queryLimit` parameter (role targets, log streams) | 20 / 200 |
   Use `fields=` on `GET /api/v1/users` to cut payload size.
2. Cache tokens and reusable lookups. Reuse one token until near expiry.
3. Use filters and `search` instead of listing everything.
4. Use a dedicated service app per job so one job cannot starve another; set its rate-limit share.
5. Use event hooks instead of polling where possible (see okta-hooks).
6. Run large jobs off-peak.

## 5. Monitoring
- Okta writes System Log events for rate-limit bursts, warnings and violations.
- Warning emails go to super admins at most once a day; violation emails once an hour.
- Alert on those events (see okta-system-log).

## 6. Common errors and fixes
| Symptom | Fix |
|---|---|
| 429 on `/api/v1/users` loops | Add backoff using reset header; lower job concurrency |
| 429 with `Remaining: 0`, `Limit: 0` | Concurrency limit; reduce parallel calls |
| One app starves others | Lower its share on Application rate limits tab |

## 7. Security checklist
- [ ] Do not retry with a new token to dodge limits; that hides abuse.
- [ ] Unusual 429 spikes can mean a leaked credential. Check System Log by client.
- [ ] Rate-limit share set per service app (least capacity needed).

## 8. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\reference\rate-limits\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\reference\rl2-monitor\index.md`
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (every operation documents a `429` response `ErrorTooManyRequests429`; pagination parameters)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\implement-oauth-for-okta-serviceapp\main\index.md`
- https://developer.okta.com/docs/reference/rate-limits/

## UNCONFIRMED
- Specific per-endpoint quotas (vary by org; see Admin Console Reports > Rate limits).
- Per-endpoint `limit` maximums not listed in section 4.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
