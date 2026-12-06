# Reviewer checklist (reviewer-docs and reviewer-all)

## Severity
- HIGH: secret, real name or PII present; missing CHANGES STATE on a state-changing step; circular setup order; unsourced vendor fact stated as certain; contradiction between files; a step cannot be done as written; missing required section.
- MEDIUM: step without a verify check; missing rollback; missing approver; missing label (VERIFY BEFORE USE, TO BE FILLED LATER, Design choice, Best practice); broken relative link; index missing a list.
- LOW: wording, style, small formatting.

Verdict: FAIL on any HIGH or CRITICAL. LOW alone never fails. Otherwise PASS, or PASS WITH NOTES. This matches the `review-severity-report-format` skill.

## Checks
- [ ] Each file has Purpose, Prerequisites, numbered Steps, Rollback/undo, Security notes.
- [ ] Each step has a verify check.
- [ ] State-changing steps say CHANGES STATE and name an approver.
- [ ] Facts supplied later say TO BE FILLED LATER.
- [ ] Unconfirmed facts say VERIFY BEFORE USE.
- [ ] Own ideas say "Design choice". General advice says "Best practice (not from a fetched source)".
- [ ] Each fact has a URL or file path beside it (provenance).
- [ ] Placeholders only: no real names, secrets or local user paths.
- [ ] Relative Markdown links resolve.
- [ ] 00 index has overview, setup order, TO BE FILLED LATER list, unconfirmed list.
- [ ] Setup order has no circular dependency.
- [ ] Plan-before-merge and after-merge guidance is the same in every file.
- [ ] Each file names the role that owns each step.
- [ ] Files match the intake file list and the named output folder.

## reviewer-all only
- [ ] Whole set is consistent: index lists match file contents.
- [ ] Open questions are listed and none are hidden.
