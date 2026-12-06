# 08 Change Process and Rollback

- **Owner:** <OKTA_ENGINEERING_TEAM>
- **Last reviewed:** 2026-12-06 (draft)

## Purpose

The daily change flow, rollback by revert PR, emergency break-glass, break-glass state commands, state recovery from S3 versions, and the break-glass drill.

## Prerequisites

- [01](01-prerequisites-and-accounts.md) to [07](07-regression-testing-and-drift-detection.md) done.
- Break-glass account names and where they are stored: TO BE FILLED LATER.

## Steps: daily change

1. **Create a feature branch** from the latest `main`.
   - Verify: `git log` shows the branch is based on the current `main`.
2. **Make one logical change** and run `terraform fmt` and `terraform init -backend=false` then `terraform validate` locally. Do not plan or apply from a laptop. Design choice.
   - Verify: both commands pass.
3. **Commit with a signed commit** and push the branch.
   - Verify: the commit shows as signed (VERIFY BEFORE USE for how GitHub shows it).
4. **Open a PR** and fill in the template ([04](04-github-repo-and-branch-protection.md) step 7).
   - Verify: the PR checks run, including the read-only dev plan.
5. **Review.** Reviewers read the code and the posted PR plan ([05](05-cloudformation-cicd-pipeline.md#pr-checks)). Look for destroys, recreates (for example group rules), and changes to admin roles or policies. Each change or destroy needs an explicit reviewer acknowledgement in a comment ([04](04-github-repo-and-branch-protection.md) step 8).
   - Verify: required approvals come from people other than the author, and every destroy is acknowledged.
6. **Merge to `main`.** CHANGES STATE (starts the pipeline, then dev apply); approval: the PR review.
   - Verify: the pipeline starts.
7. **Check dev** after dev apply.
   - Verify: the change works in the dev org.
8. **Approve prod** after reading the prod plan. CHANGES STATE (Okta prod); approval: a prod approver who is not the author.
   - Verify: prod apply succeeds and a new plan shows no changes.

## Steps: rollback by revert PR

1. **Open a revert PR** for the bad merge commit.
   - Verify: the diff is the exact reverse of the bad change.
2. **Check the PR plan** for side effects. A revert can destroy objects that were created. Warning (provider 8.0.0): removing `okta_policy_rule_profile_enrollment` from code and applying deletes that rule in Okta. To stop managing the default rule without deleting it, use `terraform state rm` through the break-glass state steps below ([06](06-terraform-code-standards-and-import.md#special-cases)). The PR plan runs only against dev, so for a prod revert read the prod plan before approving. Destroyed Okta objects get new IDs if recreated and lose links (for example app assignments).
   - Verify: the plan matches the expected undo, and each destroy is acknowledged.
3. **Review and merge** the revert PR through the normal flow. CHANGES STATE; approval: normal review plus prod approval.
   - Verify: a fresh plan shows no changes, and the issue is fixed.

## Steps: emergency break-glass

Use only when Okta is broken and the pipeline cannot fix it in time.

1. **Declare the emergency** to `<INCIDENT_CHANNEL>` and the security owner. Record the reason.
   - Verify: an incident ticket `<TICKET_ID>` exists.
2. **Get two-person approval** (Okta engineering lead and security owner). Best practice (not from a fetched source).
   - Verify: both approvals are in the ticket.
3. **Fix in the Okta console** with a named break-glass admin. CHANGES STATE (Okta prod).
   - Verify: the service is restored.
4. **Bring code in line** with a PR that matches the console change, or reverts it, within `<HOURS>` hours.
   - Verify: the next drift check ([07](07-regression-testing-and-drift-detection.md#steps-drift-detection)) exits 0.
5. **Review afterward.** Check the Okta system log and AWS CloudTrail for the break-glass session, and rotate the break-glass credential.
   - Verify: the review is attached to the ticket.

## Steps: break-glass state commands

Use to remove a wrong import from state, or to clear a stale lock. All commands and the run method are VERIFY BEFORE USE. CHANGES STATE (Terraform state); approval: Okta engineering lead and security owner, recorded in a ticket.

1. **Open a ticket** naming the exact resource address or lock file and the reason.
   - Verify: both approvals are in the ticket.
2. **Pause the pipeline** so nothing else writes state (method VERIFY BEFORE USE).
   - Verify: no run is in progress.
3. **Note the current state object version** in S3, so it can be restored ([recovery steps](#steps-state-recovery-from-s3-versions)).
   - Verify: the version ID is in the ticket.
4. **Run the command** from a controlled CodeBuild run as `<ENV>-okta-deploy`, not from a laptop. Design choice. Examples, VERIFY BEFORE USE: `terraform state rm <ADDRESS>` for a wrong import; for a stale lock, confirm no run is active, then remove `<key>.tflock`.
   - Verify: the build log shows only the approved command.
5. **Run a plan** through the pipeline.
   - Verify: the plan shows only expected differences.
6. **Resume the pipeline.**
   - Verify: the next run succeeds.

## Steps: state recovery from S3 versions

Use when state is corrupted or wrong. CHANGES STATE (Terraform state); approval: Okta engineering lead and AWS platform lead.

1. **Pause the pipeline** so nothing writes state. Method: VERIFY BEFORE USE.
   - Verify: no run is in progress.
2. **Check for a stale lock.** Look for `<key>.tflock` in the bucket. Do not delete it while a run is active.
   - Verify: no active run holds the lock.
3. **List state object versions** in the S3 console and find the last good version by time.
   - Verify: the version time is before the bad change.
4. **Download the good version** to a secure, encrypted location for review. It contains sensitive values.
   - Verify: the file opens and its serial and resources look right.
5. **Restore** by copying the good version as the new current version. Exact console or CLI steps: VERIFY BEFORE USE. Keep newer versions for evidence.
   - Verify: the current version matches the good version.
6. **Run a plan** through the pipeline.
   - Verify: the plan shows only expected differences.
7. **Resume the pipeline** and securely delete the local copy.
   - Verify: the next run succeeds.

## Steps: break-glass drill

Test the break-glass process so it works when needed. Frequency: at least twice a year, Best practice (not from a fetched source). Run in the dev org only.

1. **Schedule the drill** with the Okta engineering lead and security owner.
   - Verify: a drill ticket exists.
2. **Get the break-glass credential** from `<SECRET: see vault>` using the documented steps.
   - Verify: sign-in works with MFA.
3. **Make and undo a harmless change** in the dev org. CHANGES STATE (Okta dev); approval: drill ticket.
   - Verify: drift detection reports the change, then exits 0 after the undo.
4. **Run the review steps** (system log, CloudTrail, credential rotation).
   - Verify: findings and the rotation date are in the ticket, and [09](09-security-hardening-checklist.md) item 32 is marked.

## Rollback/undo

- A restored state version can be undone by restoring the newer version, since versions are kept.
- A revert PR can itself be reverted.

## Security notes

- No laptop plans or applies. All changes go through the pipeline, except break-glass.
- Break-glass use is always reviewed and the credential rotated.
- State copies are secrets.
