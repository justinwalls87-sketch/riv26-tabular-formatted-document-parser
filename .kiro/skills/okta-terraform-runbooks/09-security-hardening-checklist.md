# 09 Security Hardening Checklist

- **Owner:** <SECURITY_OWNER>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

One checklist to confirm the setup meets the security standard before the first prod apply and at each review.

## Prerequisites

- [01](01-prerequisites-and-accounts.md) to [08](08-change-process-and-rollback.md) done.
- Read-only access to Okta, AWS and GitHub settings.

## Steps (check each item; each line is its own verify check)

### Okta ([02](02-okta-service-app-oauth-setup.md))

1. [ ] Dev and prod orgs each have a read-write app and a read-only app; the test org has its own app. Each uses `private_key_jwt` with its own key and secret. Design choice. Source for `private_key_jwt`: https://developer.okta.com/docs/guides/implement-oauth-for-okta-serviceapp/main/
2. [ ] No API token (SSWS) used anywhere. Source: https://developer.okta.com/docs/guides/create-an-api-token/main/
3. [ ] Only approved scopes granted; read-only apps have no write scopes (see the [scope table](02-okta-service-app-oauth-setup.md#scope-table); adjacent scopes VERIFY BEFORE USE).
4. [ ] Each app has a least-privilege standard or custom admin role, not Super Admin.
5. [ ] "Public client app admins" auto Super Admin setting is off.
6. [ ] Key rotation dates recorded and within the owner's interval.
7. [ ] Rate-limit capacity set for each app and matched by `max_api_capacity`.

### AWS ([03](03-aws-foundation-state-and-secrets.md) and [05](05-cloudformation-cicd-pipeline.md))

8. [ ] State bucket: versioning on, SSE-KMS, public access blocked, `Retain` policies. Source: https://developer.hashicorp.com/terraform/language/backend/s3
9. [ ] Native locking with `use_lockfile = true`; no DynamoDB locking.
10. [ ] Lifecycle rule expires noncurrent versions. Source: https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html
11. [ ] Artifact bucket KMS-encrypted; saved plans treated as secrets.
12. [ ] Pipeline in the tooling account; each tooling role can assume only its one target role ([05](05-cloudformation-cicd-pipeline.md#cross-account-roles)).
13. [ ] No wildcard actions or resources in IAM without a written reason.
14. [ ] Okta private keys only in Secrets Manager, read at run time; not in tfvars or state.
15. [ ] Build logs show no secret values.
16. [ ] Log retention set on all CodeBuild log groups.
17. [ ] CloudTrail active in all four accounts ([03](03-aws-foundation-state-and-secrets.md) step 6; tooling account checked the same way).
18. [ ] Pipeline role limited to `codeconnections:UseConnection` / `codestar-connections:UseConnection` on its connection.
19. [ ] SNS topic encrypted with a KMS key and only approved subscribers ([05](05-cloudformation-cicd-pipeline.md) step 7).
20. [ ] CodeBuild privileged mode off on every project, or an approved written exception ([05](05-cloudformation-cicd-pipeline.md) step 5).
21. [ ] Approver IAM allows approval only on this pipeline's approval action (actions VERIFY BEFORE USE).
22. [ ] Drift and PR check roles are read-only; they cannot write state or start apply projects.

### GitHub ([04](04-github-repo-and-branch-protection.md), all VERIFY BEFORE USE)

23. [ ] `main` protected; no direct or force pushes.
24. [ ] Required reviews with code owner review.
25. [ ] Signed commits required.
26. [ ] Required PR checks: fmt, validate, scan, read-only dev plan.
27. [ ] MFA required for the org.
28. [ ] Connection app limited to the one repo.

### Terraform code ([06](06-terraform-code-standards-and-import.md))

29. [ ] Provider `okta/okta` pinned; lock file committed; no `api_token`.
30. [ ] Sensitive variables marked `sensitive = true`; `prevent_destroy` on high-impact objects.
31. [ ] No user PII managed in Terraform unless approved.

### Process ([07](07-regression-testing-and-drift-detection.md) and [08](08-change-process-and-rollback.md))

32. [ ] Break-glass process tested by a drill in the last `<DRILL_INTERVAL>` ([08](08-change-process-and-rollback.md#steps-break-glass-drill)).
33. [ ] Prod apply only from a saved plan after manual approval.
34. [ ] Every change or destroy in a PR plan is acknowledged by a reviewer.
35. [ ] Regression tests run only in the Okta test org with the `<TEST_PREFIX>` guard.
36. [ ] Drift job runs on schedule with the read-only apps and alerts.
37. [ ] Scanner chosen and blocking on high findings: Checkov (default, user to confirm; Trivy or tfsec are alternatives).

## Rollback/undo

The checklist changes nothing. For any failed item, fix it through the runbook that owns it.

## Security notes

- A failed item blocks the first prod apply until fixed or accepted in writing by the security owner.
- Re-run this checklist at least each quarter. Best practice (not from a fetched source).
