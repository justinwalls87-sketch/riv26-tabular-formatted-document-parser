---
name: okta-system-log
description: Use when querying the Okta System Log API, building audit or alert queries, tracing a token or admin action, polling events, configuring log streaming to a SIEM, or choosing event types for event hooks. Do not use for hook setup (okta-hooks).
---

# Okta System Log

## Purpose
Read audit events safely and build useful detections. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED = read in that spec or the developer docs repo.

## 1. Facts
- The System Log API gives near-real-time, read-only access. It is the programmatic counterpart of the Admin Console System Log.
- Okta recommends scoped OAuth tokens over SSWS.
- Scope: `okta.logs.read` for `GET /api/v1/logs` (operationId `listLogEvents`). CONFIRMED in spec.
- Event hook payloads use the `LogEvent` object. Hook-eligible event types are a subset.
- SSWS token IDs appear in the `transaction` object of events.
- The `clientSecret` value in the System Log is hashed. It is not the value used to authenticate. CONFIRMED in spec.

## 2. Query parameters (CONFIRMED in spec)
| Parameter | Meaning | Default and limits |
|---|---|---|
| `since` | Lower bound on `published` (ISO 8601) | 7 days before `until` |
| `until` | Upper bound (ISO 8601) | current time |
| `after` | Opaque cursor from the `rel=next` Link header | |
| `filter` | SCIM filter expression; all operators except `[ ]` | |
| `q` | Case-insensitive keywords | max 40 characters per keyword, max 10 keywords |
| `limit` | Page size | integer 0-1000, default 100 |
| `sortOrder` | Sort by `published` | `ASCENDING` (default) or `DESCENDING` |

## 3. Query procedure
1. Use a read-only service app with `okta.logs.read` only.
2. Request:
```
GET https://<OKTA_DOMAIN>/api/v1/logs?since=<ISO_TIMESTAMP>&until=<ISO_TIMESTAMP>&filter=eventType eq "<EVENT_TYPE>"&limit=1000&sortOrder=ASCENDING
Authorization: Bearer <ACCESS_TOKEN>
```
3. URL-encode `filter` and `q`.
4. Page by following the `next` link in the Link header. Do not parse or build the `after` value.
5. Always set `since` (and `until` for bounded queries) to limit volume.
6. Respect rate limits (okta-management-api-rate-limits).

## 4. Polling procedure (for a collector)
1. Omit `until` for polling. Store the last `next` link.
2. Call the stored `next` link on each poll. `since`/`until` then refer to persistence time for polling queries (CONFIRMED in spec description).
3. Dedupe on event `uuid` (UNCONFIRMED field name; check the `LogEvent` schema).

## 5. Log streaming (CONFIRMED in spec)
- Up to two log stream integrations per org.
- Paths under `/api/v1/logStreams`, with `/api/v1/logStreams/{logStreamId}/lifecycle/activate` and `/deactivate`.
- Scopes `okta.logStreams.read` (list, get) and `okta.logStreams.manage` (create, replace, delete, lifecycle). CONFIRMED.
- `GET /api/v1/logStreams` takes `after`, `limit` (1-200, default 20) and `filter` with `eq` on `status` or `type` only (example `type eq "aws_eventbridge"`). CONFIRMED.
- On replace, `writeOnce` properties can't change but must still be sent with their original values. CONFIRMED.
- The full list of stream types is UNCONFIRMED here; `aws_eventbridge` appears in the spec example.
- CHANGES STATE and may add cost at the destination (COST DRIVER). Get approval.

## 6. Useful event types (CONFIRMED in developer docs repo)
- `application.lifecycle.*`
- `group.user_membership.add`
- `policy.lifecycle.*`, `policy.rule.*`, `policy.evaluate_sign_on`
- Rate-limit burst, warning and violation events
Other types such as `user.session.start` and `user.lifecycle.*` are UNCONFIRMED here; check the event types catalog at `okta-developer-docs\packages\@okta\vuepress-site\docs\reference\api\event-types`.

## 7. Detections to build (ideas, not Okta facts)
1. Admin role or policy change outside change windows (`policy.lifecycle.*`).
2. New or changed API token or service app.
3. Rate-limit violation spikes.
4. Many failed sign-ins for one user, or success after many failures.
5. Hook endpoint failures.
Send to SIEM or alerting. Keeping logs past Okta's retention needs your own storage (retention period UNCONFIRMED).

## 8. Common errors and fixes
| Symptom | Fix |
|---|---|
| 403 | Missing `okta.logs.read` or an admin role that can view logs |
| 400 | Bad filter syntax, `[ ]` operator used, or `q` keyword too long |
| Empty results | `since` too narrow or filter wrong; check quoting |
| 429 | Back off using `X-Rate-Limit-Reset` |
| Huge result sets | Add `since`/`until` and tighter filters |

## 9. Security checklist
- [ ] Read-only OAuth app with `okta.logs.read`; no SSWS.
- [ ] Logs contain PII; store encrypted, restrict access, set retention.
- [ ] Do not paste log lines with real user data into tickets.
- [ ] Alert on changes to log-reading apps and log streams.

## 10. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/logs` about line 18104; `/api/v1/logStreams*` before it; LogStream tag text)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\reference\system-log-query\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\event-hooks\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\create-an-api-token\main\index.md`

## UNCONFIRMED
- Retention period; `LogEvent` dedupe field name; full list of log stream types; event type names other than those in section 6.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
