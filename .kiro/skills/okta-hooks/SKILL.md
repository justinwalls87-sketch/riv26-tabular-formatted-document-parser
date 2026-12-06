---
name: okta-hooks
description: Use when building, securing or troubleshooting Okta event hooks or inline hooks (token, registration, SAML, password import, telephony), verifying a hook endpoint, or handling hook timeouts, retries and limits. Do not use for Workflows automation (okta-workflows).
---

# Okta event hooks and inline hooks

## Purpose
Build hook endpoints that are authenticated, fast and idempotent. DRAFT skill.

## 1. Types
- **Event hooks:** asynchronous HTTPS POSTs to your endpoint when System Log events occur. Delivery is at least once and can be out of order.
- **Inline hooks:** synchronous calls that pause the Okta process until you reply. Types in repo: token, registration, SAML, password import, telephony.

## 2. Limits (CONFIRMED in the limits table of `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\hooks-best-practices\index.md`, except the inline hook count; see that row)
| Item | Limit |
|---|---|
| Event hooks per org (active) | 25 |
| Event types per event hook | 300 |
| Event-triggering events per org per day | 400,000 (not recorded or replayed after) |
| Inline hooks per org (all types) | 50: CONFIRMED in `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`createInlineHook` description, about line 17498). The best practices guide says 100, which conflicts with the spec. Plan for 50 until Okta support confirms. |
| Hook keys per org | 50 (spec, `createHookKey`) |
| Timeout, all hooks | 3 seconds, one retry |
| Redirects | Not followed |
| Inline hook concurrency | Variable by org type (see rl2-concurrency) |
- Event hooks retry on timeout or 5xx, not 4xx. Retries do not count toward the daily limit.
- Token and telephony inline hooks never retry.
- Inline: any 2xx is success.

## 3. Procedure: create and verify an event hook (CHANGES STATE; super admin or custom role with permission `okta.eventhooks.manage`; automation uses OAuth scope `okta.eventHooks.manage`)
1. Build an HTTPS endpoint. Plain HTTP is rejected.
2. Admin Console: Workflow > Event Hooks > Create Event Hook (path UNCONFIRMED; check Admin Console). Enter URL, auth header name `Authorization`, and secret **including scheme**, for example `Basic <BASE64_USER_PASSWORD>` or a separate secret header.
3. Pick only the event types you need.
4. Verification is a one-time GET. Okta sends header `x-okta-verification-challenge`; return `200` and body `{"verification":"<VALUE_FROM_HEADER>"}`.
5. Receive events by POST. Reply `200`/`204` immediately; process after replying.
6. Dedupe on `eventId`; order by `published`.
7. Preview with Okta's event hook preview before activating.

## 3a. Event hook API (CONFIRMED in spec)
OAuth scopes: `okta.eventHooks.read` (GET) and `okta.eventHooks.manage` (writes). These are OAuth scopes. The lowercase `okta.eventhooks.*` names are custom admin role permissions.
| Task | Request |
|---|---|
| List / create | `GET` / `POST /api/v1/eventHooks` (created `ACTIVE`; URI must be HTTPS) |
| Get / replace / delete | `/api/v1/eventHooks/{eventHookId}` (delete only when `INACTIVE`) |
| Activate / deactivate | `POST /api/v1/eventHooks/{eventHookId}/lifecycle/activate` or `/deactivate` |
| Verify | `POST /api/v1/eventHooks/{eventHookId}/lifecycle/verify` (3-second timeout, one retry) |
- Only `ACTIVE` and `VERIFIED` event hooks receive events.
- Changing `channel` requires verifying again.
- Eligible event types: Event Types catalog, search `event-hook-eligible`.

## 3b. Inline hook API (CONFIRMED in spec)
OAuth scopes: `okta.inlineHooks.read` and `okta.inlineHooks.manage` (also used for hook keys).
| Task | Request |
|---|---|
| List / create | `GET /api/v1/inlineHooks?type=<TYPE>` / `POST /api/v1/inlineHooks` (created `ACTIVE`; URI must start with `https://`) |
| Get / update / replace / delete | `GET`, `POST` (partial), `PUT`, `DELETE /api/v1/inlineHooks/{inlineHookId}` (delete only when `INACTIVE`) |
| Test | `POST /api/v1/inlineHooks/{inlineHookId}/execute` (testing only; 3 seconds, one retry) |
| Activate / deactivate | `POST /api/v1/inlineHooks/{inlineHookId}/lifecycle/activate` or `/deactivate` |
| Hook keys (for `private_key_jwt`) | `GET` / `POST /api/v1/hook-keys`, `GET /api/v1/hook-keys/{id}`, `GET /api/v1/hook-keys/public/{keyId}` |
`type` values: `com.okta.import.transform`, `com.okta.oauth2.tokens.transform`, `com.okta.saml.tokens.transform`, `com.okta.user.credential.password.import`, `com.okta.user.pre-registration`, `com.okta.telephony.provider`.
The hook's auth secret or key in the config is unrelated to the Okta API token. Keep it in a vault.

## 4. Procedure: inline hook
1. Create the endpoint; return a valid response in under 3 seconds.
2. Admin Console: configure the hook, then attach it (token inline hook attaches in an authorization server access policy rule; see okta-authorization-servers).
3. For errors, return the `error` object so Okta shows a meaningful failure.
4. Use the preview feature for SAML, telephony, token and registration hooks.
5. With DPoP on, token hooks cannot add or modify `cnf`.

## 5. Secure the endpoint
1. HTTPS with valid certificate and secured DNS.
2. Authenticate every call: header secret or Basic. For inline hooks, prefer OAuth 2.0 with `private_key_jwt` (alternative `client_secret_post`).
3. Validate the auth value on every request, constant-time compare.
4. Optional IP allowlist: the Okta IP list is large and changes. Use auth instead unless policy requires.
5. Keep secrets in a vault; rotate on schedule.
6. Do not log payloads containing PII.
7. Custom admin roles: grant `okta.eventhooks.read/manage` and `okta.inlinehooks.read/manage` (custom hook permissions are GA in Production per release notes 2026.04.0, `okta-developer-docs\packages\@okta\vuepress-site\docs\release-notes\2026\index.md`).

## 6. Common errors and fixes
| Symptom | Fix |
|---|---|
| "invalid URL provided" | Use HTTPS |
| Can't delete hook | Deactivate first; delete works only when `INACTIVE` |
| Event hook gets no events after edit | `channel` changed; verify again |
| Create inline hook fails on limit | Org at inline hook maximum (see section 2 conflict) |
| Verification fails | Return JSON body with the challenge value; respond within 3 seconds |
| 401 at your endpoint | Secret missing scheme prefix (`Basic ...`) |
| Duplicate events | Dedupe on `eventId` |
| Events missing | Daily cap hit, or event type not hook-eligible |
| Inline hook timeout | Move work off the hot path; cache lookups |

## 7. Security checklist
- [ ] HTTPS only; authentication enforced on every call.
- [ ] OAuth 2.0 `private_key_jwt` for inline hooks where possible.
- [ ] Idempotent handlers; queue for slow work.
- [ ] Least privilege hook roles; changes audited.
- [ ] Endpoint not exposing stack traces or secrets.

## 8. Sources
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\hooks-best-practices\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\event-hooks\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\concepts\inline-hooks\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\secure-hooks\main\index.md`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\event-hook-implementation`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\guides\token-inline-hook`
- `okta-developer-docs\packages\@okta\vuepress-site\docs\release-notes\2026\index.md` (hook permissions GA)
- `okta-management-openapi-spec\dist\current\management-minimal.yaml` (`/api/v1/eventHooks*` about line 12027; `/api/v1/hook-keys*` about line 13880; `/api/v1/inlineHooks*` about line 17430)

## UNCONFIRMED
- Inline hook org limit: 100 (docs) versus 50 (spec). Unresolved conflict.
- Admin Console menu path for event hooks.
- Details of the OAuth private-key section of secure-hooks (only partly read).

## Path note
All source paths in this skill are relative to `C:\Users\Justin\.kiro\crew\workspace\`. Spec paths start with `okta-management-openapi-spec\` (full base `C:\Users\Justin\.kiro\crew\workspace\okta-management-openapi-spec\`). Developer docs paths start with `okta-developer-docs\`; short paths that start with `guides\`, `concepts\`, `reference\` or `release-notes\` are under `C:\Users\Justin\.kiro\crew\workspace\okta-developer-docs\packages\@okta\vuepress-site\docs\`. If you copy this skill elsewhere, these paths only resolve on a machine that has both repos in that workspace.
