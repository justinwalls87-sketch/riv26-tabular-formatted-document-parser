# 10 Rate Limits and Troubleshooting

- **Owner:** <OKTA_ENGINEERING_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

Avoid Okta rate-limit errors and fix common pipeline and Terraform problems.

Sources:
- https://developer.okta.com/docs/reference/rate-limits/
- https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
- Provider settings: `<REPO_CLONE>\terraform-provider-okta\docs\index.md`

## Prerequisites

- Read access to pipeline logs and the Okta system log.

## Rate limit facts

- Okta returns HTTP 429 when a rate limit is exceeded. VERIFY BEFORE USE (confirm on the rate-limits page). Source: https://developer.okta.com/docs/reference/rate-limits/
- A new service app gets 50% rate-limit capacity by default (OAuth service app guide). New SSWS tokens also default to 50% (https://developer.okta.com/docs/guides/create-an-api-token/main/), but this design does not use SSWS.
- Service-app access tokens last 1 hour and cannot be changed (OAuth service app guide). A very long run needs a new token; the provider handles this (VERIFY BEFORE USE).
- Spec and docs read so far give no rate-limit text or preview-org differences. The Okta rate-limit page was not readable: VERIFY BEFORE USE.
- Provider settings: `backoff` (default true), `min_wait_seconds` (default 30), `max_wait_seconds` (default 300), `max_retries` (default 5), `max_api_capacity` (1 to 100 percent) (provider `docs\index.md`).
- Preview-org differences: VERIFY BEFORE USE (confirm on the rate-limits page, https://developer.okta.com/docs/reference/rate-limits/).

## Steps: tune for rate limits

1. **Keep `backoff = true`.**
   - Verify: the provider block or env does not turn it off.
2. **Set `max_api_capacity`** below the app's capacity (the default is 50%), so Terraform leaves room for other apps. Design choice. Value: TO BE FILLED LATER.
   - Verify: plans finish with no 429 errors.
3. **Split large configs** into smaller root modules so each plan reads fewer objects. Best practice (not from a fetched source). Layout: TO BE FILLED LATER.
   - Verify: plan time drops.
4. **Schedule drift jobs and big imports** at low-traffic times ([07](07-regression-testing-and-drift-detection.md)).
   - Verify: no 429 alerts during business hours.

## Troubleshooting

Each item: symptom, check, fix, verify.

1. **429 Too Many Requests.** Check the pipeline log and Okta system log. Fix: lower `max_api_capacity`, rerun later, split modules. Verify: rerun passes.
2. **Auth fails (invalid client or invalid key).** Check that `OKTA_API_CLIENT_ID` and `OKTA_API_PRIVATE_KEY_ID` match the app and active key, and that the right app's secret is used (read-write vs read-only). The key must be unencrypted PKCS#1 or PKCS#8. Fix: correct values or rotate ([02](02-okta-service-app-oauth-setup.md) step 10). Verify: dev plan passes.
3. **403 or missing scope.** Check granted scopes and `OKTA_API_SCOPES`. Fix: a Super Admin grants the missing scope, after review. Read-only apps never get write scopes. Verify: the call succeeds.
4. **Insufficient permissions with the right scopes.** The admin role may be too narrow. Fix: extend the custom role by a reviewed request. Never assign Super Admin to fix it. Verify: plan passes.
5. **Error about `api_token` conflicting with OAuth settings.** Remove `api_token` and any API token env setting. Verify: init and plan pass.
6. **State lock error.** Check for an active run. If none, a stale `<key>.tflock` may remain. Fix: follow [break-glass state commands](08-change-process-and-rollback.md#steps-break-glass-state-commands). CHANGES STATE; approval: Okta engineering lead and security owner. Verify: the next plan gets the lock.
7. **Access denied on state, KMS or secret.** Check the role has the actions from [03](03-aws-foundation-state-and-secrets.md) step 9 for this environment only, and that the assume-role chain is right ([05](05-cloudformation-cicd-pipeline.md#cross-account-roles)). Fix the policy by PR. Verify: plan reads state.
8. **Connection Pending.** The GitHub connection was not authorized. Fix: a GitHub org owner authorizes it in the console ([05](05-cloudformation-cicd-pipeline.md)). Verify: status Available.
9. **Group rule recreated in every plan.** The API may have set it to `INVALID`; the provider deletes and recreates it. Fix the rule expression. Verify: plan shows no change.
10. **Group memberships keep changing.** Mixed management with group rules, or `track_all_users` misuse. Fix per [06](06-terraform-code-standards-and-import.md). Verify: drift job exits 0.
11. **Cannot create `DefaultExemptIpZone` or `BlockedIpZone`.** These must be imported ([06](06-terraform-code-standards-and-import.md)). Verify: the import plan shows imports only.
12. **Saved plan apply fails as stale.** State changed since the plan. Fix: start a new pipeline run. Never edit the plan. Verify: the new run applies.
13. **Test run touches the wrong org.** Stop the pipeline. Check the test project uses `test-okta-tests` and the test secret only ([07](07-regression-testing-and-drift-detection.md)). Verify: the test log shows the test org URL.

## Rollback/undo

Tuning changes go through a PR and can be reverted ([08](08-change-process-and-rollback.md#steps-rollback-by-revert-pr)).

## Security notes

- Never fix a permission error by granting Super Admin or by using an API token.
- Do not paste logs with secrets into tickets or chat. Redact first.
