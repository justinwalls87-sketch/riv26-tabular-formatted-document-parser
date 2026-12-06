---
name: okta-apps-oidc-saml
description: Use when creating or reviewing Okta app integrations (OIDC web, SPA, native, API service, SAML 2.0), rotating a SAML signing certificate, upgrading SAML from SHA1 to SHA256, or assigning apps to groups. Do not use for authorization server scopes and claims (okta-authorization-servers).
---

# Okta app integrations: OIDC and SAML

## Purpose
Create apps with the right type and secure settings, and rotate SAML certificates safely. DRAFT skill.

## 1. Pick the integration type
- Prebuilt (OIN), custom, or API Service.
- Custom supports OIDC, SAML, SWA and SCIM. API Service supports OAuth 2.0 only.
- Prefer OIDC for new apps. Use SAML when the vendor requires it.

## 2. OIDC app procedure
1. Admin Console: Applications > Create App Integration > OIDC. Choose Web, SPA, Native or API Services.
2. Set **sign-in redirect URIs** to exact HTTPS URLs. No wildcards.
3. Grant types: Authorization Code (+ PKCE for public clients); Refresh Token only if needed. Leave Implicit off.
4. Web apps: client authentication `private_key_jwt` preferred over client secret. Rotate secrets with `guides\client-secret-rotation-key`.
5. Optional: require DPoP (`settings.oauthClient.dpop_bound_access_tokens: true`).
6. Assign to groups, not users (CHANGES STATE). API: `PUT /api/v1/apps/{appId}/groups/{groupId}` (`assignGroupToApplication`, body `ApplicationGroupAssignment` optional, `okta.apps.manage`). Remove: `DELETE /api/v1/apps/{appId}/groups/{groupId}` (`unassignApplicationFromGroup`, returns 204). Read: `GET` on the same path (`okta.apps.read`). The resulting app user scope is `GROUP`. CONFIRMED in spec.
7. Set the sign-on policy (see okta-policies-mfa).
8. Test with a non-admin test user.

## 3. SAML 2.0 app procedure
1. Create App Integration > SAML 2.0. Enter vendor's ACS (Single sign-on) URL, Audience URI (SP Entity ID), Name ID format, attribute statements.
2. New SAML apps use SHA256 certificates automatically.
3. Download IdP metadata or the certificate and give to the vendor (SAML Setup Instructions).
4. Assign groups. Test using SAML tracer (`guides\saml-tracer`).
5. Use group attribute statements with a filter, not "all groups".

## 4. Rotate or upgrade a SAML certificate (CHANGES STATE; change approval from the app owner required; users lose access to the app until the vendor has the new cert)
Admin Console:
1. Applications > your app > **Sign On** tab > **SAML Signing Certificates**.
2. Check the **Type**. SHA-2 needs no upgrade. SHA-1 should be replaced.
3. Click **Generate new certificate**, then **Actions > Activate** on the new one. Do this in a maintenance window.
4. Click **View SAML Setup Instructions**; download the new certificate and metadata and upload to the vendor. This step cannot be automated.
5. Rollback: mark the SHA1 (old) certificate active again and re-upload it to the vendor. CONFIRMED in `guides\updating-saml-cert\main\index.md` ("To revert ... mark the SHA1 certificate active and upload it to your ISV").

API (the repo guide shows SSWS; use an OAuth token with `okta.apps.manage` instead. That scope is CONFIRMED in the spec for app changes):
1. `GET /api/v1/apps` to find `<APP_ID>`.
2. Save the cert as PEM (no trailing whitespace). Check: `openssl x509 -text -noout -in <PEMFILE>`. `sha256WithRSAEncryption` is good; `sha1WithRSAEncryption` should be upgraded.
3. `POST /api/v1/apps/<APP_ID>/credentials/keys/generate?validityYears=<YEARS>`; note the returned `kid`.
4. Update the app to use that `kid` with Replace an Application: `PUT /api/v1/apps/{appId}` with body `{"name":"<APP_NAME>","label":"<APP_LABEL>","signOnMode":"SAML_2_0","credentials":{"signing":{"kid":"<KEY_ID>"}}}`. CONFIRMED in `guides\updating-saml-cert\main\index.md`. Users lose access until step 5 is done.
5. Upload cert to the vendor (cannot be automated).
6. Revert by API: list the app keys (`listApplicationKeys`, `GET /api/v1/apps/{appId}/credentials/keys`; path UNCONFIRMED), find the SHA1 `kid`, and repeat step 4 with it.
7. If no company policy exists, the guide suggests `validityYears=10`. Shorter is safer; track expiry. (Recommendation.)

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| `redirect_uri` mismatch | Exact match including trailing slash |
| SAML "invalid signature" at vendor after rotation | Vendor still has old cert; upload new one |
| SAML audience mismatch | Audience URI must equal vendor SP Entity ID |
| User cannot see app | Not assigned (group) or policy denies |
| Invalid PEM | Trailing whitespace or missing header/footer |

## 6. Security checklist
- [ ] Exact HTTPS redirect URIs; no wildcards.
- [ ] No Implicit grant; PKCE on public clients.
- [ ] `private_key_jwt` for confidential clients; secrets in vault.
- [ ] SHA256 SAML certs; track expiry; rotate with a plan.
- [ ] Assign by group; remove unused apps.
- [ ] Do not paste certificates or private keys into tickets.
- [ ] Required: before rotating a certificate in production, get change approval from the app owner and schedule the vendor upload in the same window.

## 7. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\create-an-app-integration\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\updating-saml-cert\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\dpop\main\nonoktaresourceserver\nutrition.md` (file exists; DPoP client setting)
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/apps/{appId}/groups/{groupId}` about line 4036; `/api/v1/apps/{appId}/credentials/csrs/...` about line 2504; ApplicationGrants, ApplicationGroups, ApplicationSSOCredentialKey tags)

## UNCONFIRMED
- SAML attribute statement field names.
- Exact path of `listApplicationKeys`.
- `GET /api/v1/apps` filter and pagination parameters.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
