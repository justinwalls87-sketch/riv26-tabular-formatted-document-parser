---
name: leaked-credential-incident-runbook
description: Use to draft a runbook for when a password, token or key is exposed. Do not use to rotate real credentials.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

Draft these steps, with placeholders only:
1. Confirm what leaked and where. Record the time.
2. Notify the security team.
3. Revoke or disable the credential (CHANGES STATE; needs approval).
4. Rotate and store the new value in the vault, not in chat or tickets.
5. Review logs for use of the old credential since the leak.
6. Remove the leak from the source (and from history if it was committed).
7. Verify services work with the new credential.
8. Write the lessons learned.

Follow the runbook-standard-structure skill for layout.
