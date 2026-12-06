# Example orchestrator prompt

Fill the intake form first, then paste this as a /goal. Replace the placeholders.

```
/goal Produce runbooks for <TOPIC> using the runbook-workflow skill.

Intake: use the filled form at <PATH_TO_FILLED_INTAKE>.
Output folder: <OUTPUT_FOLDER>. creator-docs writes only there.
Pre-approval: <PRE_APPROVAL_STATEMENT from intake item 11>
Sequence: researcher only if a vendor fact is missing (official docs and local repos, URL or path for each fact, NOT FOUND if none) -> creator-docs writes the numbered files -> reviewer-docs once per pass -> on FAIL send findings to creator-docs and review once more -> reviewer-all once, last.
No tests for documents (fixed, do not change). Cap: <SPAWN_CAP, default 10> spawns. Stop if the same FAIL comes twice.
Follow the document standards and reviewer-checklist.md in the skill.
Report: files by absolute path, spawn count, open items.
```
