# 02 Okta Service Apps and OAuth Setup

- **Owner:** <OKTA_SUPER_ADMIN_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Create OAuth service apps so Terraform signs in with client credentials and `private_key_jwt`, with least privilege.

Design choice: each of the dev and prod orgs gets two API Services apps:

- **Read-write app** `<APP_NAME>-<ENV>-rw`: used for plan and apply in the pipeline.
- **Read-only app** `<APP_NAME>-<ENV>-ro`: used for the PR speculative plan (dev) and the drift job (dev and prod).

The test org gets one app, `<APP_NAME>-test-rw`, used only by regression tests. Each app has its own key pair and its own secret.

Sources:
- https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
- https://developer.okta.com/docs/guides/create-an-api-token/main/
- https://developer.okta.com/docs/reference/rate-limits/
- Provider settings: `<REPO_CLONE>\terraform-provider-okta\docs\index.md`

## Prerequisites

- [03](03-aws-foundation-state-and-secrets.md) steps 1 to 8 are done, so the empty secrets exist.
- A named Okta Super Admin. Only a Super Admin can grant scopes. Once scoped grants exist, only a Super Admin can rotate keys. Source: OAuth service app guide above.
- A secure machine to make key pairs.
- Do not use an API token (SSWS). It inherits admin privileges, expires 30 days from creation or last use (the window refreshes on each API call), and conflicts with the provider OAuth settings. It is legacy. Sources: API token guide above; provider `docs\index.md`.

## Steps (repeat for each app in each org)

1. **Create the app.** CHANGES STATE (Okta); approval: Okta security owner. Create an API Services app with the name above. Console menu path: VERIFY BEFORE USE.
   - Verify: the app is in the app list and uses client credentials.
2. **Make the key pair** on the secure machine. The provider accepts an unencrypted PKCS#1 or PKCS#8 private key (provider `docs\index.md`). Exact commands: VERIFY BEFORE USE.
   - Verify: a public and a private key file exist only on the secure machine.
3. **Register the public key.** Set client authentication to `private_key_jwt` and add the public key as a JWKS key with a `kid` (OAuth service app guide).
   - Verify: the app shows the public key. Record the `kid` as `<PRIVATE_KEY_ID>`.
4. **Store the private key** in this app's empty secret created in [03](03-aws-foundation-state-and-secrets.md) step 7. CHANGES STATE (AWS); approval: security owner. Then securely delete the local copy.
   - Secret names: `<ENV>/okta/rw-private-key`, `<ENV>/okta/ro-private-key`, `test/okta/rw-private-key`.
   - Verify: the secret has a current version. No copy of the key remains on disk, in shell history, or in the repo.
5. **Grant scopes** (Super Admin only). Use the [scope table](#scope-table) below. Read-write (apply) app: `.read` plus `.manage` for the managed families only. Read-only (plan and drift) app: `.read` only. Final lists: TO BE FILLED LATER.
   - Verify: the grants list shows only approved scopes. The read-only app has no `.manage` scope.
6. **Assign a least-privilege admin role.** CHANGES STATE (Okta); approval: Okta security owner. Okta docs name no minimum admin role per scope. Every service app needs an assigned admin role, either a standard role or a custom role with resource sets, and only a Super Admin can grant scopes (OAuth service app guide). Using a custom least-privilege role is a Design choice. The role needed per resource type: VERIFY BEFORE USE (test each in a dev org). Read-only app: a role with read access only. Custom role definitions: TO BE FILLED LATER.
   - Verify: neither app has the Super Admin role.
7. **Turn off auto Super Admin.** The setting **Public client app admins** (Settings > Account in the Admin Console) auto-assigns SUPER_ADMIN when scopes are granted to a service app. Disable it after the admin roles are assigned. Source: https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
   - Verify: the setting is off and the app has no Super Admin role.
8. **Set rate-limit capacity.** A new service app gets 50% rate-limit capacity by default (https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/). Okta returns HTTP 429 when a limit is exceeded: VERIFY BEFORE USE (confirm on the rate-limits page; source https://developer.okta.com/docs/reference/rate-limits/). Provider `max_api_capacity` takes 1 to 100 percent. Design choice: set the provider value below the app's capacity so Terraform leaves room for other clients. Preview-org differences: VERIFY BEFORE USE (confirm on the rate-limits page).
   - Verify: both values are recorded in the environment table.
9. **Record non-secret settings** for CodeBuild: `OKTA_ORG_NAME`, `OKTA_BASE_URL`, `OKTA_API_CLIENT_ID`, `OKTA_API_PRIVATE_KEY_ID`, `OKTA_API_SCOPES`. `OKTA_API_PRIVATE_KEY` comes from Secrets Manager at run time only. Where the non-secret values live: TO BE FILLED LATER.
   - Verify: none of these values are in tfvars or committed files.
10. **Rotate keys** on a schedule. Interval: owner decides; 90 days is a Best practice (not from a fetched source) suggestion. CHANGES STATE (Okta and AWS); approval: Okta Super Admin and security owner.
    1. Add a new public key with a new `kid`. Verify: both keys show in the app.
    2. Put the new private key in the secret and update `<PRIVATE_KEY_ID>`. Verify: the secret has a new version.
    3. Run a plan with this app (dev first). Verify: the plan succeeds.
    4. Deactivate and remove the old key. Verify: only the new `kid` remains and a plan still succeeds.

## Scope table

Sources: https://developer.okta.com/docs/api/oauth2/ and the Okta Management OpenAPI spec (`<REPO_CLONE>\okta-management-openapi-spec\dist\2026.44.0\management-minimal.yaml`). Scope names: high confidence. Family-to-endpoint mapping: medium confidence (not every operation was read).

| Family (resources) | Read app (plan, drift) | Apply app |
|---|---|---|
| Groups (also group rules) | `okta.groups.read` | `okta.groups.read`, `okta.groups.manage` |
| Users | `okta.users.read` | `okta.users.read`, `okta.users.manage` |
| Apps (OIDC, SAML) | `okta.apps.read` | `okta.apps.read`, `okta.apps.manage` |
| Policies (sign-on, password, MFA, access) | `okta.policies.read` | `okta.policies.read`, `okta.policies.manage` |
| Authorization servers (policies, rules, scopes, claims) | `okta.authorizationServers.read` | `okta.authorizationServers.read`, `okta.authorizationServers.manage` |
| Network zones | `okta.networkZones.read` | `okta.networkZones.read`, `okta.networkZones.manage` |
| Trusted origins | `okta.trustedOrigins.read` | `okta.trustedOrigins.read`, `okta.trustedOrigins.manage` |
| Event hooks | `okta.eventHooks.read` | `okta.eventHooks.read`, `okta.eventHooks.manage` |
| Brands and themes | `okta.brands.read` | `okta.brands.read`, `okta.brands.manage` |
| Authenticators | `okta.authenticators.read` | `okta.authenticators.read`, `okta.authenticators.manage` |

Grant only the families the code manages. The spec also lists `okta.roles.read` on some operations; whether Terraform needs it: VERIFY BEFORE USE.

VERIFY BEFORE USE: Terraform may need adjacent scopes. Check in a dev org, for example `okta.groups.*` for app group assignments and `okta.policies.*` for policy mappings. Per-endpoint admin roles were not found in the Management spec.

## Rollback/undo

- Wrong scope or role: remove it, then add the right one. Verify with a dev plan.
- Failed rotation: switch the secret back to the previous version while the old key is still active.
- Suspected key leak: deactivate the key in Okta, rotate (step 10), and follow `<INCIDENT_RUNBOOK>` (TO BE FILLED LATER).
- Do not delete an app while Terraform state still manages objects through it.

## Security notes

- Confirmed: the service-app access token lifetime is fixed at 1 hour, and the client assertion JWT `exp` is at most 1 hour ahead. Source: https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
- Confirmed: SSWS tokens are valid 30 days from creation or last use, and the window refreshes on each call. The period is fixed. Source: https://developer.okta.com/docs/guides/create-an-api-token/main/
- PR plan read exposure (Design choice, VERIFY BEFORE USE): PR plan code runs with the read-only app and can read dev state and the read-only secret. Run PR plans only for branches in the same repo, never forks. Give the PR check role the minimum state and secret read access. See [05](05-cloudformation-cicd-pipeline.md#pr-checks).
- Never share a key between apps, orgs or environments.
- Every app's role stays narrower than Super Admin.
- The read-only app limits harm if the PR or drift path is abused.
