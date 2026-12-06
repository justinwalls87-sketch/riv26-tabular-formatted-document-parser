---
name: okta-identity-providers
description: Use when adding, reviewing or changing an external identity provider (IdP) in Okta through the Management API - SAML 2.0, generic OIDC, Okta-to-Okta, Google, Microsoft, Apple, Facebook, Smart Card X509, or identity verification vendors - and when managing IdP signing certificates in the IdP key store. Do not use for apps that Okta signs into (okta-apps-oidc-saml) or IdP discovery routing rules (okta-policies-mfa).
---

# Okta identity providers (inbound federation)

## Purpose
Federate sign-in from another IdP safely and keep its certificates current. DRAFT skill.

Spec file: `okta-management-openapi-spec\dist\current\management-minimal.yaml` (version 2026.44.0). CONFIRMED items were read there (`/api/v1/idps*`, about lines 16355-16800, and the IdentityProvider tag text).

## 1. Scopes (CONFIRMED)
- `okta.idps.read`: list and get IdPs and IdP keys.
- `okta.idps.manage`: create, replace, delete IdPs and keys.
- IdP users for one user: `GET /api/v1/users/{id}/idps` with `okta.users.read`.

## 2. Endpoints (CONFIRMED)
| Task | Request |
|---|---|
| List | `GET /api/v1/idps?q=<NAME>&type=<TYPE>&limit=<1-200>&after=` |
| Create | `POST /api/v1/idps` |
| Get / replace / delete | `/api/v1/idps/{idpId}` |
| IdP key store list / create | `GET` / `POST /api/v1/idps/credentials/keys` |
| IdP key get / replace / delete | `/api/v1/idps/credentials/keys/{kid}` (delete only if no active or inactive IdP uses it) |
| CSRs for an IdP | `GET /api/v1/idps/{idpId}/credentials/csrs` |
| Activate / deactivate IdP | `POST /api/v1/idps/{idpId}/lifecycle/activate` or `/deactivate` (`okta.idps.manage`) |
| IdP users | `GET /api/v1/idps/{idpId}/users?filter=&after=&limit=` (`listIdentityProviderApplicationUsers`) |
| Okta signing keys for an IdP (sign requests to the IdP) | `GET /api/v1/idps/{idpId}/credentials/keys`; `GET .../keys/active`; `POST .../keys/generate?validityYears=<2-10>` (required, 2 to 10); `GET .../keys/{kid}`; clone to another IdP with `POST /api/v1/idps/{idpId}/credentials/keys/{kid}/clone?targetIdpId=<IDP_ID>` (`cloneIdentityProviderKey`; `targetIdpId` required; 201 on success; 400 if the key already exists on the target). Spec caution: "Sharing certificates isn't a recommended security practice." Prefer generating a separate key per IdP. |
Signing keys are read-only. After generating one, replace the IdP with the new `kid` in `protocol.credentials.signing.kid`. CONFIRMED (about lines 16995-17230).
Create examples in the spec cover: Okta integration, generic OIDC, SAML, Apple, Facebook, Google, Microsoft, Smart Card, Persona, CLEAR, Incode and Custom IDV.

Key facts (CONFIRMED):
- SAML 2.0 IdP: add the IdP's signing certificate to the key store first, then reference it by `kid`.
- Smart Card `X509` IdP: upload the whole trust chain as one key first.
- RSA certificates work for all IdP types. EC certificates (P-256, P-384, P-521) only for `X509`.
- Okta uses the same key for request signing and for decrypting SAML assertions that the IdP encrypts. Changing the signing key also changes the decryption key.
- Don't use `fromURI` to send users to an app after IdP sign-in. Use SAML deep links: `https://<OKTA_DOMAIN>/sso/saml2/<IDP_ID>/app/<APP_LOCATION>/<APP_ID>/sso/saml?RelayState=<URL_ENCODED_VALUE>`.
- Deleting an IdP unlinks all its users. They keep their authentication provider (`FEDERATION` or `SOCIAL`).

## 3. Procedure: add a SAML 2.0 IdP (CHANGES STATE; approval needed)
1. Get the partner's signing certificate (PEM) and metadata through a trusted channel.
2. Check the certificate: `openssl x509 -text -noout -in <PEMFILE>`. Expect SHA-256 and a sane expiry. (Recommendation.)
3. Add it to the key store: `POST /api/v1/idps/credentials/keys` with the `x5c` certificate (body schema `IdPCertificateCredential`; field names UNCONFIRMED beyond `x5c`). Note the returned `kid`.
4. Create the IdP with `POST /api/v1/idps`, referencing the `kid`. Start from the `CreateSamlIdPRequest` example in the spec. Body fields UNCONFIRMED here.
5. Set account linking and JIT provisioning conservatively: do not auto-link by email unless the partner is trusted for email ownership. (Recommendation.)
6. Add an IdP discovery or routing rule for the partner's users only (okta-policies-mfa).
7. Test with one pilot user.

## 4. Procedure: rotate a partner IdP certificate (CHANGES STATE)
1. Add the new certificate to the key store (new `kid`).
2. Replace the IdP (`PUT /api/v1/idps/{idpId}`) to reference the new `kid`, timed with the partner's switch.
3. Test sign-in.
4. Delete the old key after no IdP uses it (`DELETE /api/v1/idps/credentials/keys/{kid}`).
5. Rollback: point the IdP back to the old `kid` before deleting it.
6. To take an IdP out of service without losing config, deactivate it (`POST /api/v1/idps/{idpId}/lifecycle/deactivate`) instead of deleting it. Delete unlinks all its users.

## 5. Common errors and fixes
| Symptom | Fix |
|---|---|
| 400 on SAML IdP create | Certificate not in the key store, or wrong `kid` |
| Can't delete key | Key still used by an active or inactive IdP |
| SAML assertion decrypt fails after key change | Signing and decryption share a key; give the partner the new key |
| Users land on the dashboard, not the app | Use a SAML deep link, not `fromURI` |
| EC certificate rejected | EC only works for `X509` IdPs |

## 6. Security checklist
- [ ] Certificates come from the partner by a trusted channel; fingerprints checked.
- [ ] Certificate expiry tracked; rotation planned.
- [ ] No automatic account linking by unverified attributes.
- [ ] Routing rules limited to the partner's domains or groups.
- [ ] MFA still required by sign-in policy for federated users where risk calls for it.
- [ ] Automation uses `okta.idps.read` unless it must change IdPs.

## 7. Sources
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (IdentityProvider tag about line 425; `/api/v1/idps*` about lines 16355-16800; `/api/v1/users/{id}/idps` about line 25145)
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\add-an-external-idp`

## UNCONFIRMED
- IdP create and key request body fields.
- Social token paths and IdP user link and unlink paths (not read).
- `type` enum values for `IdentityProviderType`.

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
