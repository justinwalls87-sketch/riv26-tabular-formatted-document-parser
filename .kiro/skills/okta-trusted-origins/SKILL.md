---
name: okta-trusted-origins
description: Use when adding, auditing or removing Okta trusted origins for CORS, redirects or iframe embedding through the Management API, or when a browser app gets CORS errors calling Okta. Do not use for OAuth redirect URIs on an app (okta-apps-oidc-saml) or network zones (okta-network-zones).
---

# Okta trusted origins

## Purpose
Allow only the web origins you own to call Okta from a browser, redirect to Okta, or embed Okta in an iframe. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Sections 1-2 are CONFIRMED there (`/api/v1/trustedOrigins*`, about lines 24164-24430).

## 1. Scopes (CONFIRMED)
- `okta.trustedOrigins.read`: list and get.
- `okta.trustedOrigins.manage`: create, replace, delete, activate, deactivate.

## 2. Endpoints (CONFIRMED)
| Task | Request | Notes |
|---|---|---|
| List | `GET /api/v1/trustedOrigins?q=<PREFIX>&filter=<EXPR>&after=&limit=<1-200>` | `q` prefix-matches `name` and `origin`. `filter` on `name`, `origin`, `status`, `type`. `limit` default 20, max 200. |
| Create | `POST /api/v1/trustedOrigins` | Body `TrustedOriginWrite`; spec examples include iframe embedding. |
| Get / replace / delete | `GET` / `PUT` / `DELETE /api/v1/trustedOrigins/{trustedOriginId}` | |
| Activate / deactivate | `POST .../{trustedOriginId}/lifecycle/activate` or `/deactivate` | Sets `ACTIVE` or `INACTIVE` |

## 3. Procedure: add an origin (CHANGES STATE; approval needed)
1. Confirm the app owner and that the origin is HTTPS and owned by you. (Recommendation.)
2. Create with only the scopes needed (CORS, redirect, or iframe). Body example; field names follow the spec's `TrustedOriginBody` example and are UNCONFIRMED here:
```
POST https://<OKTA_DOMAIN>/api/v1/trustedOrigins
Authorization: Bearer <ACCESS_TOKEN>
Content-Type: application/json

{"name":"<APP_NAME>","origin":"https://<APP_HOST>","scopes":[{"type":"CORS"}]}
```
3. Add iframe embedding only if the app truly needs it; it raises clickjacking risk. (Recommendation.)
4. Test from the app.

## 4. Procedure: audit (read-only, then CHANGES STATE for cleanup)
1. List all origins with `limit=200` and follow the `next` link.
2. Flag: `http://` origins, wildcards, hosts you don't own, `localhost` in production, iframe scopes. (Recommendation.)
3. Confirm each with an owner.
4. Deactivate unknown entries first. Delete after a waiting period.
5. Rollback: activate again.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| CORS error in browser | Origin missing, inactive, or lacks the CORS scope; exact scheme, host and port must match (UNCONFIRMED matching rule) |
| Redirect blocked | Origin lacks the redirect scope |
| 400 on create | Bad origin format or scope type |
| App broke after cleanup | Activate the origin again |

## 6. Security checklist
- [ ] HTTPS origins you own only; no wildcards.
- [ ] Iframe embedding limited and approved.
- [ ] Deactivate before delete.
- [ ] Quarterly audit.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/trustedOrigins` about line 24164; `/{trustedOriginId}` about line 24268; lifecycle about lines 24370-24430)

## UNCONFIRMED
- `TrustedOriginWrite` field names and scope `type` values beyond the example.
- Exact origin matching rules.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
