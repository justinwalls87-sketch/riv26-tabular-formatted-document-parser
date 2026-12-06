---
name: okta-roles-resource-sets
description: Use when assigning Okta admin roles to users, groups or service apps (OAuth clients), building custom admin roles with resource sets and bindings, narrowing a role with group or app targets, or auditing who holds Super Admin. Do not use for OAuth scope grants (okta-api-tokens-scopes) or end-user app assignment (okta-apps-oidc-saml).
---

# Okta admin roles, custom roles and resource sets

## Purpose
Give people and service apps the least admin power they need. A service app needs both scope grants and an admin role. The role limits what the scopes can reach. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Everything marked CONFIRMED was read there. Line numbers are approximate.

## 1. Scopes (CONFIRMED)
- `okta.roles.read`: list and get roles, assignments, targets, resource sets, bindings.
- `okta.roles.manage`: create, replace, delete and assign.
- Give `okta.roles.manage` only to the one pipeline app that manages admin roles. Most automation never needs it.

## 2. Model
- **Standard roles** (type values in spec): `SUPER_ADMIN`, `ORG_ADMIN`, `APP_ADMIN`, `USER_ADMIN`, `HELP_DESK_ADMIN`, `GROUP_MEMBERSHIP_ADMIN`, `READ_ONLY_ADMIN`, `REPORT_ADMIN`, `MOBILE_ADMIN`, `API_ACCESS_MANAGEMENT_ADMIN`, `WORKFLOWS_ADMIN`, `ACCESS_CERTIFICATIONS_ADMIN`, `ACCESS_REQUESTS_ADMIN`. Custom roles use `CUSTOM`.
- **Custom role**: a set of permissions (for example `okta.users.userprofile.manage`).
- **Resource set**: up to 1000 resources, named by ORN or REST URL. CONFIRMED.
- **Binding**: custom role + resource set + members (users or groups). The spec prefers bindings over assigning a custom role straight to a group.
- A permission that does not apply to the resources in the set gives nothing. Example from the spec: `okta.users.userprofile.manage` on a set holding only `https://<OKTA_DOMAIN>/api/v1/groups/<GROUP_ID>` gives no user rights. Add `https://<OKTA_DOMAIN>/api/v1/groups/<GROUP_ID>/users` to manage that group's users.

## 3. Endpoints (CONFIRMED)
| Task | Request |
|---|---|
| List / create custom roles | `GET` / `POST /api/v1/iam/roles` (`listRoles`, `createRole`) |
| Get / replace / delete custom role | `/api/v1/iam/roles/{roleIdOrLabel}` (`replaceRole` changes label and description only) |
| List / create resource sets | `GET` / `POST /api/v1/iam/resource-sets` |
| Get / replace / delete resource set | `/api/v1/iam/resource-sets/{resourceSetIdOrLabel}` |
| Resource set resources | `/api/v1/iam/resource-sets/{resourceSetIdOrLabel}/resources` (add, list, delete by `resourceId`) |
| Bindings | `GET` / `POST /api/v1/iam/resource-sets/{resourceSetIdOrLabel}/bindings`; `/bindings/{roleIdOrLabel}` and its members |
| User role assignments | `GET` / `POST /api/v1/users/{userId}/roles`; `GET` / `DELETE /api/v1/users/{userId}/roles/{roleAssignmentId}` |
| User role group targets | `GET /api/v1/users/{userId}/roles/{roleAssignmentId}/targets/groups`; `PUT` / `DELETE .../targets/groups/{groupId}` |
| Group role assignments | `GET` / `POST /api/v1/groups/{groupId}/roles`; `GET` / `DELETE /api/v1/groups/{groupId}/roles/{roleAssignmentId}` |
| Group role targets | `.../roles/{roleAssignmentId}/targets/groups/{targetGroupId}` and `.../targets/catalog/apps/{appName}` |
| Service app (client) roles | `GET` / `POST /oauth2/v1/clients/{clientId}/roles` (`listRolesForClient`) |
`POST` role assignment accepts `disableNotifications` (default `false`). List calls page with the opaque `after` cursor. Bindings return `links.next` past 100 entries. Target lists use `limit` (max 200).

## 4. Procedure: least-privilege role for a service app (CHANGES STATE; Super Admin approval)
1. List what the app must touch (for example users in one group).
2. Create a resource set holding only those resources:
```
POST https://<OKTA_DOMAIN>/api/v1/iam/resource-sets
Authorization: Bearer <ACCESS_TOKEN>
{"label":"<SET_LABEL>","description":"<WHY>","resources":["https://<OKTA_DOMAIN>/api/v1/groups/<GROUP_ID>","https://<OKTA_DOMAIN>/api/v1/groups/<GROUP_ID>/users"]}
```
   Body field names follow the spec example names `CreateResourceSetRequest`; exact fields UNCONFIRMED (check the schema).
3. Create a custom role with only the needed permissions (`POST /api/v1/iam/roles`; permission list UNCONFIRMED here, see the permissions guide).
4. Bind role + set to the service app (client role assignment with type `CUSTOM` at `POST /oauth2/v1/clients/{clientId}/roles`; body UNCONFIRMED) or to a group through bindings.
5. Grant matching OAuth scopes to the app (okta-api-tokens-scopes).
6. Turn off **Public client app admins** after this is in place (it auto-assigns Super Admin).
7. Verify: call an allowed endpoint (200) and an out-of-set object (403).

## 5. Procedure: role for people
1. Assign roles to a group, not to people one by one.
2. Narrow standard roles with targets (group targets for `USER_ADMIN`, `HELP_DESK_ADMIN`, `GROUP_MEMBERSHIP_ADMIN`; app targets for `APP_ADMIN`).
3. Note: assigning the first OIN app target narrows the role to that target only; an OIN target overrides instance targets for that app. CONFIRMED.
4. You can't remove the last group target from a user role assignment. CONFIRMED. Remove the assignment instead.

## 6. Audit procedure (read-only)
1. List groups with roles and users with roles (`/api/v1/groups/{groupId}/roles`, `/api/v1/users/{userId}/roles`).
2. Flag every `SUPER_ADMIN` and `ORG_ADMIN`. Keep Super Admin to two break-glass accounts plus named staff. (Recommendation.)
3. List client role assignments for every service app.
4. Check System Log for role grant events (event names UNCONFIRMED).

## 7. Common errors and fixes
| Symptom | Fix |
|---|---|
| 403 for service app with right scope | No admin role, or resource set lacks the object |
| Role has no effect | Permission does not apply to set resources (see section 2) |
| 400 on target removal | Last group target; delete the assignment |
| Scopes granted but app is Super Admin | Public client app admins setting is on |

## 8. Security checklist
- [ ] No service app holds `SUPER_ADMIN` or `ORG_ADMIN` in production.
- [ ] Custom roles plus resource sets for automation.
- [ ] Roles assigned to groups; groups reviewed quarterly.
- [ ] `okta.roles.manage` held by one controlled pipeline only.
- [ ] Changes go through approval and are logged.

## 9. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/iam/resource-sets*` about lines 14460-15210; `/api/v1/iam/roles*` about 15210; `/api/v1/groups/{groupId}/roles*` about 13290-13790; `/api/v1/users/{userId}/roles*` about 27350-27960; `/oauth2/v1/clients/{clientId}/roles` about 28972)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\implement-oauth-for-okta-serviceapp\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\role-assignment\index.md`

## UNCONFIRMED
- Request body fields for resource sets, custom roles, bindings and client role assignment.
- Custom role permission names other than `okta.users.userprofile.manage` and the hook and Workflows permissions.
- System Log event names for role changes.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
