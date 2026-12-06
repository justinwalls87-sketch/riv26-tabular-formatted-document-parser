# 03 AWS Foundation: State and Secrets

- **Owner:** <AWS_PLATFORM_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

In each target account (dev, prod, test), create with CloudFormation: a KMS key, an encrypted S3 state bucket with versioning and native locking, a lifecycle rule for old versions, and empty Secrets Manager secrets for the Okta private keys. Check CloudTrail.

Role ownership (Design choice): this file does **not** create pipeline or target roles. [05](05-cloudformation-cicd-pipeline.md) owns all roles. This stack starts with a placeholder principal list and gets the role ARNs in step 9.

Sources:
- https://developer.hashicorp.com/terraform/language/backend/s3
- https://docs.aws.amazon.com/AmazonS3/latest/userguide/Versioning.html

## Prerequisites

- [01](01-prerequisites-and-accounts.md) done. AWS platform admin access to the target account.
- Template file names and parameter values: TO BE FILLED LATER.
- CloudFormation resource pages for S3 and KMS: VERIFY BEFORE USE.

## Steps (per target account)

1. **Write the foundation template.** Parameters use AllowedPattern or AllowedValues. No hard-coded account IDs, regions or ARNs. Cost tags come from parameters. A parameter `AllowedPrincipalArns` holds the principal list; it starts with the account admin role only. Template: TO BE FILLED LATER.
   - Verify: `cfn-lint` passes (run by CI or the engineer).
2. **KMS key.** Customer-managed, key rotation on, key policy limited to the admin role and `AllowedPrincipalArns`. State callers need `kms:Encrypt`, `kms:Decrypt`, `kms:GenerateDataKey` (backend/s3 page).
   - Verify: the key policy names only those principals. No `"Principal": "*"` without a condition.
3. **State bucket** (dev and prod; test only if tests use a backend, VERIFY BEFORE USE). Versioning on. Default encryption with the KMS key. Block all public access. DeletionPolicy and UpdateReplacePolicy set to `Retain`. Bucket policy denies non-TLS requests and server access logging is on: Best practice (not from a fetched source).
   - Verify: the bucket shows versioning Enabled, SSE-KMS, and public access blocked.
4. **Lifecycle rule.** S3 bills each version as a full object. Expire noncurrent versions after `<RETENTION_DAYS>` days (Versioning page). Pick a value long enough for state recovery ([08](08-change-process-and-rollback.md#steps-state-recovery-from-s3-versions)).
   - Verify: the rule is listed on the bucket.
5. **Backend with native locking.** Use `use_lockfile = true`. The `dynamodb_table` option is deprecated. Set `encrypt = true` and `kms_key_id`. Pass AWS credentials by environment, not backend arguments (backend/s3 page). Set `required_version = ">= 1.14"` (Design choice, [01](01-prerequisites-and-accounts.md) step 6). The minimum Terraform version for `use_lockfile`: VERIFY BEFORE USE. Backend values: TO BE FILLED LATER.
   - Verify: during a plan a `<key>.tflock` object appears, then goes away.
6. **CloudTrail.** Confirm a trail (or an organization trail) logs this account's management events to a protected, encrypted bucket. If none exists, ask the AWS platform lead to add one. Best practice (not from a fetched source). CHANGES STATE if a trail is added; approval: AWS platform lead. Cost driver: trail storage and any data events.
   - Verify: CloudTrail shows an active trail covering this account and region.
7. **Create empty secrets** for the Okta private keys, encrypted with the KMS key. The template creates the secret with no key material. [02](02-okta-service-app-oauth-setup.md) step 4 fills the value. CHANGES STATE (AWS); approval: security owner.
   - Dev and prod: `<ENV>/okta/rw-private-key` and `<ENV>/okta/ro-private-key`.
   - Test: `test/okta/rw-private-key`.
   - Resource policy allows only `AllowedPrincipalArns`.
   - Verify: each secret exists with no value. Docs show values only as `<SECRET: see vault>`.
8. **Deploy the stack** after PR review. CHANGES STATE (creates AWS resources); approval: AWS platform lead.
   - Cost drivers: KMS key (monthly fee plus requests), Secrets Manager secrets (monthly fee each plus calls), S3 storage for state versions and logs.
   - Limits: the lifecycle rule in step 4, and cost tags for tracking.
   - Verify: stack status is `CREATE_COMPLETE`.
9. **After [05](05-cloudformation-cicd-pipeline.md) is deployed, update the principal list** with the target role ARNs from 05. CHANGES STATE; approval: AWS platform lead and security owner.
   - Deploy role `<ENV>-okta-deploy`: state read/write, lock file, KMS, read-write secret only.
   - Read-only role `<ENV>-okta-readonly`: `s3:ListBucket` and `s3:GetObject` on state, lock file actions (see note), KMS decrypt, read-only secret only.
   - Test role `test-okta-tests`: test secret only (plus state if used).
   - Least-privilege state access (backend/s3 page): `s3:ListBucket` on the bucket with an `s3:prefix` condition; `s3:GetObject`, `s3:PutObject` on the state key; `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on `<key>.tflock`.
   - Note: a read-only plan still writes the lock file unless locking is off for that run. Whether `-lock=false` is safe for this use: VERIFY BEFORE USE.
   - Secret read: `secretsmanager:GetSecretValue` on one secret ARN per role. Best practice (not from a fetched source).
   - Verify: IAM policy simulator allows each role only its own key and secret, and denies the read-only role `s3:PutObject` on the state key.

## Rollback/undo

- A failed stack update rolls back automatically.
- Step 9 changes: redeploy with the previous parameter values.
- Data resources are `Retain`. Deleting the stack leaves the bucket, key and secrets. Remove them by hand only with owner approval, after state is backed up. Deleting a KMS key makes encrypted state unreadable.

## Security notes

- State holds sensitive values. For example `okta_app_oauth` stores `client_secret` in plain text in state (`<REPO_CLONE>\terraform-provider-okta\examples\resources\okta_app_oauth\README.md`). Limit who can read the bucket.
- Separate state key, roles and secrets per environment (Design choice).
- Supply `OKTA_API_PRIVATE_KEY` from Secrets Manager at run time. Never in tfvars or state.
