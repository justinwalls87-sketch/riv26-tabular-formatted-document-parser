---
name: hipaa-eligible-service-check
description: Use to check from official AWS pages whether a service is listed as HIPAA eligible. Do not use as legal or compliance advice.
metadata:
  version: "1.0"
  idea-source: own idea, not a Kiro fact
---

1. Name the AWS service.
2. Look up AWS's official HIPAA eligible services page. Record the URL and its date.
3. Report listed, not listed, or not found.
4. Remind the user that eligibility is not compliance. A signed agreement and correct setup are also needed. Confirm that with the user's compliance team.
5. Never include PHI in the question or the answer.
6. Output: service, status, link, caveat.
