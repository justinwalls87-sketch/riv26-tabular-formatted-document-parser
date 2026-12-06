---
name: okta-user-types-schemas
description: Use when adding, changing or removing Okta profile attributes through the Schemas API (user, group or app user schemas), creating or editing user types, or defining linked object relationships such as manager and subordinate. Do not use for setting a single user's profile values (okta-users-groups) or for profile mappings between apps (UNCONFIRMED area, not covered).
---

# Okta user types, profile schemas and linked objects

## Purpose
Change profile structure safely. Schema changes affect every user of a type. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Everything in sections 1-4 is CONFIRMED there (`/api/v1/meta/*`, about lines 18355-19080).

## 1. Scopes and roles (CONFIRMED)
| Area | Read | Manage |
|---|---|---|
| User, group and app user schemas | `okta.schemas.read` | `okta.schemas.manage` |
| User types | `okta.userTypes.read` | `okta.userTypes.manage` |
| Linked objects | `okta.linkedObjects.read` | `okta.linkedObjects.manage` |
The spec lists `API_ACCESS_MANAGEMENT_ADMIN`, `APP_ADMIN` and `ORG_ADMIN` as admin roles for schema operations. Give the service app a role that covers schemas only if it truly changes them.

## 2. Endpoints (CONFIRMED)
| Task | Request | Notes |
|---|---|---|
| Get user schema | `GET /api/v1/meta/schemas/user/{schemaId}` | Use `default` for the default user type. |
| Update user schema | `POST /api/v1/meta/schemas/user/{schemaId}` | Partial update. Set a property to `null` to remove it. |
| Get / update group schema | `GET` / `POST /api/v1/meta/schemas/group/default` | One schema for all groups; base group properties can't change. |
| Get / update app user schema | `GET` / `POST /api/v1/meta/schemas/apps/{appId}/default` | One app user schema per app; user types don't apply. |
| List / create user types | `GET` / `POST /api/v1/meta/types/user` | Default type plus up to nine more. |
| Get / update / replace / delete user type | `GET` / `POST` / `PUT` / `DELETE /api/v1/meta/types/user/{typeId}` | Only `displayName` and `description` change; `name` can't change (but must be sent on `PUT`). Can't delete `default` or a type assigned to users. |
| Linked object definitions | `GET` / `POST /api/v1/meta/schemas/user/linkedObjects`; `GET` / `DELETE .../linkedObjects/{linkedObjectName}` | Up to 200 definitions. Delete removes the whole definition by either name. |
| Set a user's link | `PUT /api/v1/users/{userIdOrLogin}/linkedObjects/{primaryRelationshipName}/{primaryUserId}` (`okta.users.manage`) | A user has at most one primary per definition. |

Rules from the spec:
- Base user properties allow limited changes: permissions, nullability of `firstName` and `lastName`, and the `login` pattern.
- You can't remove a default-schema property that a `SAML2` IdP uses as `matchAttribute`.
- SAML assertion validation uses only the default user type.
- New user types copy the current default schema. Later default-schema changes don't flow to existing types.
- Linked objects aren't available as OIDC claims.

## 3. Procedure: add a custom user attribute (CHANGES STATE; approval needed)
1. Read the current schema: `GET /api/v1/meta/schemas/user/default`. Save it as a backup.
2. Pick a clear variable name and type. Mark it non-sensitive data only; don't store secrets or high-risk PII in profiles. (Recommendation.)
3. Add it with a partial update. The body shape below follows the spec example name `UserSchemaAddRequest`; field names are UNCONFIRMED here:
```
POST https://<OKTA_DOMAIN>/api/v1/meta/schemas/user/default
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json

{"definitions":{"custom":{"properties":{"<ATTRIBUTE_NAME>":{"title":"<TITLE>","type":"string"}}}}}
```
4. Set permissions so users can't edit admin-owned attributes (recommendation; permission field names UNCONFIRMED).
5. Verify with `GET`.
6. Rollback: send the property as `null` to remove it. Removing a property deletes its values for all users (UNCONFIRMED; treat as data loss).

## 4. Procedure: create a user type
1. `POST /api/v1/meta/types/user` with `name`, `displayName`, `description`.
2. The new type copies today's default schema. Add type-specific attributes with `POST /api/v1/meta/schemas/user/{schemaId}` using the new type's schema ID.
3. Assign users at create time (spec has a "Create user with non-default user type" example; field UNCONFIRMED).
4. Max ten types in total.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| Property not removed | Send it explicitly as `null`; omitted means unchanged |
| 400 removing property | Used as a SAML IdP `matchAttribute`; change the IdP first |
| Can't delete user type | It's `default` or still assigned to users |
| Can't rename user type | `name` is fixed; change `displayName` |
| 409 creating linked object | Name conflicts with an existing definition |
| New attribute missing on another type | Types don't inherit later default changes; add it per type |

## 6. Security checklist
- [ ] Schema backup taken before changes.
- [ ] No secrets or high-risk PII in custom attributes.
- [ ] Admin-owned attributes are read-only for end users.
- [ ] Removals treated as data loss and approved.
- [ ] Automation uses `.read` scopes unless it changes schemas.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/meta/schemas/apps/{appId}/default` about line 18355; `/api/v1/meta/schemas/group/default` about line 18455; `/api/v1/meta/schemas/user/linkedObjects*` about line 18606; `/api/v1/meta/schemas/user/{schemaId}` about line 18760; `/api/v1/meta/types/user*` about lines 18850-19065; LinkedObject tag text about line 445)

## UNCONFIRMED
- Schema request body field names and permission settings.
- Whether removing a property deletes stored values.
- The user create field for a user type.
- UI schemas (`/api/v1/meta/uischemas`, `okta.uischemas.manage`, LIMITED_GA) and profile mappings (`okta.profileMappings.manage`) are not covered.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
