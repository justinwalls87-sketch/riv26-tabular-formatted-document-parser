---
name: okta-users-groups
description: Use when reading or changing Okta users and groups through the Management API - listing and searching users or groups, paging results, managing group membership, group rules, or user lifecycle (activate, suspend, unsuspend, unlock, deactivate, delete, reset password). Do not use for app assignment (okta-apps-oidc-saml), admin roles (okta-roles-resource-sets) or Terraform import of users (okta-terraform-provider).
---

# Okta users and groups (Management API)

## Purpose
Safe, least-privilege reads and writes of users and groups. DRAFT skill.

Spec file used below: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (OpenAPI 3.0.3, "Okta Admin Management API", version 2026.44.0). Line numbers are approximate and refer to that file. CONFIRMED = read in that spec or in the developer docs repo.

## 1. Scopes (CONFIRMED in spec security blocks)
| Scope | Covers |
|---|---|
| `okta.users.read` | `GET /api/v1/users`, `GET /api/v1/users/{id}/groups` |
| `okta.users.manage` | create, replace, delete, all `/api/v1/users/{id}/lifecycle/*` |
| `okta.groups.read` | `GET /api/v1/groups`, `GET /api/v1/groups/{groupId}`, members, group rules list/get |
| `okta.groups.manage` | create, replace, delete groups; membership `PUT`/`DELETE`; group rules create/replace/delete/activate/deactivate |
- Use a read-only service app for reports and a separate write app for changes.
- Add an admin role limited by a resource set so the token cannot touch every user (see okta-roles-resource-sets).
- Every operation also accepts `apiToken` (SSWS). Prefer OAuth 2.0 with `private_key_jwt` (see okta-api-tokens-scopes).

## 2. Read operations (CONFIRMED in spec)
| Task | Request | Notes |
|---|---|---|
| List users | `GET /api/v1/users?limit=<N>&after=<CURSOR>` | `limit` default 200. Omits `DEPROVISIONED` users unless you use `filter` or `search`. |
| Search users | `GET /api/v1/users?search=profile.department eq "<DEPT>"` | Operators `sw`, `eq`, `co` (`co` only on firstName, lastName, email, login). No `ne`. URL-encode. Eventually consistent. `sortBy`, `sortOrder` allowed. |
| Filter users | `GET /api/v1/users?filter=status eq "LOCKED_OUT"` | Only `status`, `lastUpdated`, `id`, `profile.login`, `profile.email`, `profile.firstName`, `profile.lastName`. Only `eq` (plus `gt/ge/lt/le` on `lastUpdated`), `and`, `or`. |
| Quick lookup | `GET /api/v1/users?q=<PREFIX>&limit=10` | No pagination; not for large sets. |
| Return fewer fields | `GET /api/v1/users?search=...&fields=id,status,profile:(firstName,lastName)` | Cuts payload and data exposure. |
| User's groups | `GET /api/v1/users/{id}/groups` | `okta.users.read` |
| List groups | `GET /api/v1/groups?search=type eq "OKTA_GROUP"&limit=200` | `limit` maximum 10000; Okta recommends 200 or less. `filter` supports `id`, `type`, `lastUpdated`, `lastMembershipUpdated`. `q` matches name, default 300 results, cannot be paged. `expand=stats` returns `_embedded.stats.usersCount`. |
| Get group | `GET /api/v1/groups/{groupId}` | |
| Group members | `GET /api/v1/groups/{groupId}/users?limit=200&after=<CURSOR>` | Default limit 1000; spec recommends `limit=200`. |
| Group's apps | `GET /api/v1/groups/{groupId}/apps` | Default limit 20. |

### Pagination (CONFIRMED in spec)
1. Send `limit`. Read the `next` link relation from the response.
2. Pass its `after` cursor value unchanged. Treat `after` as opaque.
3. Stop when there is no `next` link.
4. If a request times out, retry with a smaller `limit`.

## 3. Group membership (CHANGES STATE; approval needed)
1. Preview: `GET` the group and the target users; confirm each ID. Cap each run (for example 100 changes) and stop on the first error. (Recommendation.)
2. Only `OKTA_GROUP` groups can be changed. `APP_GROUP` groups (for example Active Directory) are managed by app imports. CONFIRMED.
3. Add: `PUT /api/v1/groups/{groupId}/users/{userId}` returns `204` (operationId `assignUserToGroup`). CONFIRMED. A read-only group returns 403 (release notes 2026.04.0).
4. Remove: `DELETE /api/v1/groups/{groupId}/users/{userId}` returns `204` (`unassignUserFromGroup`). CONFIRMED.
5. Rollback: the reverse call.
6. Verify with `GET /api/v1/groups/{groupId}/users` and System Log `group.user_membership.add`.

## 4. Group rules (CONFIRMED in spec)
| Task | Request |
|---|---|
| List | `GET /api/v1/groups/rules?limit=<1-200>&after=&search=` (default 50) |
| Create | `POST /api/v1/groups/rules` (created `INACTIVE`) |
| Get / replace | `GET` / `PUT /api/v1/groups/rules/{groupRuleId}` (replace only while `INACTIVE`; `actions` cannot be updated) |
| Delete | `DELETE /api/v1/groups/rules/{groupRuleId}?removeUsers=false` (returns 202) |
| Activate / deactivate | `POST /api/v1/groups/rules/{groupRuleId}/lifecycle/activate` or `/deactivate` |
Procedure: create, review the expression, test with a pilot attribute, then activate. Use `removeUsers=true` on delete only with approval.

## 5. User lifecycle (CHANGES STATE; approval needed; CONFIRMED in spec)
Before any run: preview targets with `GET`, cap the batch size, log IDs only (no PII).

| Action | Request | Prerequisite and effect |
|---|---|---|
| Create | `POST /api/v1/users?activate=false` | `activate` default `true`. Also `provider`, `nextLogin=changePassword`. |
| Activate | `POST /api/v1/users/{id}/lifecycle/activate?sendEmail=false` | Only `STAGED` or `DEPROVISIONED`. Async. `sendEmail` default `true`. |
| Reactivate | `POST /api/v1/users/{id}/lifecycle/reactivate?sendEmail=false` | Only `PROVISIONED` or `RECOVERY`. |
| Suspend | `POST /api/v1/users/{id}/lifecycle/suspend` | Only `ACTIVE`. Keeps group and app assignments. User cannot sign in. |
| Unsuspend | `POST /api/v1/users/{id}/lifecycle/unsuspend` | Only `SUSPENDED`; returns to `ACTIVE`. |
| Unlock | `POST /api/v1/users/{id}/lifecycle/unlock` | `LOCKED_OUT` users; Okta-sourced users only. |
| Reset password | `POST /api/v1/users/{id}/lifecycle/reset_password?sendEmail=true&revokeSessions=true` | `sendEmail` required. Moves user to `RECOVERY`. |
| Expire password | `POST /api/v1/users/{id}/lifecycle/expire_password` | Sets `PASSWORD_EXPIRED`; also expires in AD if integrated. |
| Reset factors | `POST /api/v1/users/{id}/lifecycle/reset_factors` | Unenrolls all MFA factors. |
| Deactivate | `POST /api/v1/users/{id}/lifecycle/deactivate` | Any status except `DEPROVISIONED`. Spec: **destructive, cannot be recovered**; deprovisions from all apps, may destroy app data. Optional header `Prefer: respond-async`. |
| Delete | `DELETE /api/v1/users/{id}` | Only `DEPROVISIONED`. On a non-deactivated user the first call deactivates; a second call deletes. **Cannot be undone.** |

Rollback: suspend is reversed by unsuspend. Deactivate and delete have no rollback; prefer suspend when unsure. Deactivating the creator of an SSWS token also deprovisions that token.

Avoid `expire_password_with_temp_password`: it returns a temporary password to the caller. If you must use it, never log the response and pass the value only through a vault. (Recommendation.)

## 6. Create a user without a password in logs
1. `POST /api/v1/users?activate=false` with body `{"profile":{"firstName":"<FIRST>","lastName":"<LAST>","email":"<EMAIL>","login":"<EMAIL>"}}`.
2. Do not put passwords in scripts. Let the user set one through the activation email or enrollment policy.
3. Review, then activate.
4. A `PUT /api/v1/users/{id}` (`replaceUser`) replaces the whole profile. Missing properties are deleted. For partial updates use `POST /api/v1/users/{id}` (`updateUser`). Both accept `strict` and the `If-Match` ETag header (from `GET /api/v1/users/{id}`) for concurrency. CONFIRMED.

## 6a. Revoke a user's sessions (CHANGES STATE; CONFIRMED in spec)
`DELETE /api/v1/users/{userId}/sessions?oauthTokens=true` (`revokeUserSessions`, `okta.users.manage`). `oauthTokens` default `false`; `forgetDevices` default `true`. Spec: this doesn't clear sessions created for web or native apps. Use it in offboarding and credential-leak response.

## 7. Common errors and fixes
| Error | Fix |
|---|---|
| 403 | Missing scope or role, or resource set does not include the user or group |
| 403 on membership change | Group is read-only or `APP_GROUP` |
| 404 | Wrong ID or object outside the resource set |
| 400 on profile | Attribute not in schema, or uniqueness violation |
| 400 on group rule replace | Rule is `ACTIVE`; deactivate first |
| Search misses recent change | `search` is eventually consistent; use an ID lookup |
| 429 | See okta-management-api-rate-limits |

## 8. Security checklist
- [ ] No PII (names, emails, IDs) in logs, examples or tickets. Use `<USER>` placeholders.
- [ ] Least-privilege scopes and a role limited by resource set.
- [ ] `fields=` projection to limit data returned.
- [ ] Human approval for deactivate, delete, reset factors, bulk changes.
- [ ] System Log review for `user.lifecycle.*` and `group.user_membership.*` after bulk jobs (event name patterns UNCONFIRMED except `group.user_membership.add`).

## 9. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (paths `/api/v1/users`, `/api/v1/users/{id}/lifecycle/*`, `/api/v1/groups*`, about lines 12560-13900 and 24440-25660)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-manage-groups\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\terraform-import-existing-resources\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\release-notes\2026\index.md`

## UNCONFIRMED
- `user.lifecycle.*` System Log event names.
- Maximum `limit` for `GET /api/v1/users`: the spec shows only a default of 200 and states no maximum.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
