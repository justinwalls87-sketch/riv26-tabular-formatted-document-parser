---
name: okta-brands-templates
description: Use when managing Okta brands, the hosted sign-in, error and sign-out pages, or email template customizations through the Management API, including preview-before-publish and test emails. Do not use for custom domain DNS setup or SMTP servers (not covered) or for sign-in policy (okta-policies-mfa).
---

# Okta brands, custom pages and email templates

## Purpose
Change what users see without breaking sign-in or sending bad emails. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). Everything in sections 1-3 is CONFIRMED there (`/api/v1/brands*`, about lines 7710-9330).

## 1. Scopes (CONFIRMED)
- `okta.brands.read` / `okta.brands.manage`: brands, domains, custom pages, themes.
- `okta.templates.read` / `okta.templates.manage`: email templates, customizations, settings, test emails.
- The spec notes some examples use SSWS, but Okta recommends scoped OAuth tokens.

## 2. Endpoints (CONFIRMED)
Brands
| Task | Request |
|---|---|
| List / create | `GET /api/v1/brands?expand=&after=&limit=&filter=` / `POST /api/v1/brands` (409 if the name exists) |
| Get / replace / delete | `/api/v1/brands/{brandId}` (can't delete the default brand or a brand tied to a domain; 409) |
| Domains for a brand | `GET /api/v1/brands/{brandId}/domains` |

Custom pages (per brand)
| Page | Requests |
|---|---|
| Sign-in (sub-resources) | `GET /api/v1/brands/{brandId}/pages/sign-in?expand=` |
| Sign-in live | `GET` / `PUT` / `DELETE .../pages/sign-in/customized` (delete reverts to default) |
| Sign-in preview | `GET` / `PUT` / `DELETE .../pages/sign-in/preview` (view at `https://<OKTA_DOMAIN>/login/preview`) |
| Sign-in default | `GET .../pages/sign-in/default` |
| Widget versions | `GET .../pages/sign-in/widget-versions` |
| Error page | `.../pages/error`, `/customized`, `/preview` (view at `/error/preview`) |
| Sign-out settings | `GET` / `PUT .../pages/sign-out/customized` |
Themes are also under `/api/v1/brands/{brandId}/themes/...` (favicon delete reverts to the Okta favicon). Full theme paths UNCONFIRMED here.

Email templates (per brand)
| Task | Request |
|---|---|
| List templates | `GET /api/v1/brands/{brandId}/templates/email?after=&limit=&expand=` (Link header pagination) |
| Get template | `GET .../templates/email/{templateName}` |
| Customizations | `GET` / `POST` / `DELETE .../templates/email/{templateName}/customizations` (DELETE removes all) |
| One customization | `GET` / `PUT` / `DELETE .../customizations/{customizationId}`; preview at `.../customizations/{customizationId}/preview` |
| Default content | `GET .../templates/email/{templateName}/default-content?language=` and `/default-content/preview` |
| Settings | `GET` / `PUT .../templates/email/{templateName}/settings` (422 on invalid recipients; 409 on a race) |
| Test email | `POST .../templates/email/{templateName}/test?language=` (204) |

Email rules from the spec:
- If a template has customizations, exactly one must be the default (`isDefault: true`). One customization per language.
- Test emails go to the current user's primary and secondary email. Custom content in tests needs a custom email domain.
- Super admins get the default template in real notification flows, not the customization.

## 3. Procedure: change the sign-in page (CHANGES STATE; approval needed)
1. Back up the live page: `GET .../pages/sign-in/customized`.
2. Write the change to preview: `PUT .../pages/sign-in/preview` with a `SignInPage` body.
3. Review at `https://<OKTA_DOMAIN>/login/preview` with a test user.
4. Check the widget version is supported (`GET .../widget-versions`).
5. Publish by sending the same body to `PUT .../pages/sign-in/customized`.
6. Test sign-in in a private window. Keep an admin session open in another browser. (Recommendation.)
7. Rollback: `PUT` the backup, or `DELETE .../customized` to return to the default page.

## 4. Procedure: customize an email template (CHANGES STATE)
1. Read default content: `GET .../default-content`.
2. Create a customization: `POST .../customizations` with `language`, `subject`, `body`, `isDefault` (field names follow the `EmailCustomization` schema; UNCONFIRMED beyond `isDefault` and `language`).
3. Preview: `GET .../customizations/{customizationId}/preview`.
4. Send a test: `POST .../test`.
5. Keep links pointing only to your own domains; never add tracking pixels or external scripts. (Recommendation.)
6. Rollback: `DELETE .../customizations/{customizationId}`, or delete all customizations to return to defaults.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| 409 creating brand | Name already used |
| 409 deleting brand | Default brand, or tied to a custom domain |
| 409 creating customization | Default already exists, or language already customized |
| 409 clearing `isDefault` | One customization must stay default |
| 422 on settings | Invalid recipients value |
| Test email shows default content | No custom email domain configured |
| Super admin sees default email | Expected; customizations don't apply to super admins in real flows |

## 6. Security checklist
- [ ] Changes go to preview first; live page backed up.
- [ ] No external scripts or untrusted hosts in custom pages (recommendation; CSP settings UNCONFIRMED).
- [ ] Email links point to your own domains; no secrets in templates.
- [ ] Automation for reports uses `.read` scopes only.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (Brands, CustomPages, CustomTemplates tag text about lines 250-330; `/api/v1/brands` about line 7710; `/pages/sign-in*` about lines 8175-8440; `/templates/email*` about lines 8520-9080; theme favicon about line 9315)

## UNCONFIRMED
- `SignInPage`, `EmailCustomization` and theme body fields; full theme paths; CSP settings.
- Custom domains, email domains and email servers (`okta.emailServers.manage` confirmed) are not covered.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
