---
name: runbook-workflow
description: Use when the orchestrator must produce a set of step-by-step runbook documents for a topic, with research, writing and review. Do not use for single short runbooks, staff guides, code, or tests.
metadata:
  version: "1.0"
  idea-source: own idea, built from one run; not a Kiro fact
---

# Runbook workflow

Run by the orchestrator. Output is Markdown files only.

## When to use
- The user wants several linked runbooks for one topic.
- The user names an output folder.

## Steps
1. Read `intake-template.md` in this folder. Fill it from the request. Ask the user only for human-only facts that are missing (output folder, approvers, names to supply later).
2. Show the plan first: files, agent order, spawn count. If the user pre-approved, start at once.
3. Researcher: spawn only if a vendor fact is missing. Use official docs and local repos. Return each fact with a URL or file path. Mark anything not found as NOT FOUND.
4. creator-docs: writes the numbered files into the user-named folder. Write only there.
5. reviewer-docs: review once per pass, using `reviewer-checklist.md`.
6. On FAIL: send the findings to creator-docs, then review once more. A pass is one creator-docs run plus one reviewer-docs run. Maximum 2 fix passes, then stop and report. If the second review fails with a different FAIL, stop and report; the user decides. After a stop, skip reviewer-all and report to the user.
7. reviewer-all: run once, last. After a stop in step 6, skip reviewer-all and report to the user.
8. Report files by absolute path, the spawn count and the cap (for example 8 of 10), and open items.

## Rules
- No tests for documents.
- Cap 10 spawns per task. Count every spawn.
- Stop if the same FAIL comes back twice. Report it.
- Re-run rule: when new facts arrive (for example a cloned spec repo), researcher answers the open questions list, creator-docs updates the files, then review again.

## Document standards for every runbook file
- Sections: Purpose, Prerequisites, numbered Steps, Rollback/undo, Security notes.
- Each step has a verify check.
- Mark state-changing steps `CHANGES STATE` and name the approver.
- `TO BE FILLED LATER` for facts the user supplies later.
- `VERIFY BEFORE USE` for unconfirmed facts.
- Label own ideas "Design choice". Label general advice "Best practice (not from a fetched source)".
- Cite a URL or file path next to each fact.
- Use placeholders such as `<ORG_NAME>`. No real names, secrets or local user paths.
- Link between files with relative Markdown links.
- File `00-index.md` holds: overview, setup order, the TO BE FILLED LATER list, the unconfirmed list.

## Lessons from the Okta Terraform run
Put these on the reviewer checklist:
- Circular setup-order checks: no file may need something a later file creates.
- Plan-before-merge vs after-merge consistency: all files agree on when plans run.
- Role ownership per file: each file names who does what.
- Provenance of every cited fact: each fact has a source, or a label.

Worked example: `<EXAMPLE_FOLDER>` (the Okta Terraform runbook set from the first run; add its path here after you verify it exists).

## Related
- `runbook-standard-structure` for single-runbook layout.
- `example-orchestrator-prompt.md` for a ready-to-paste goal.
