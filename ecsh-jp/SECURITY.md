# Security and distribution boundary — ECSH-JP v0.60

**Status: REVIEW / HOLD.** This is non-deployable documentation. Do **not** treat a passing preflight as authority to remove the elevated launcher HOLD.

## Operational boundaries

- Intended input is non-classified CSV data. Do not upload protected, personal, confidential business, or classified defense data to this review repository.
- AI proposals are untrusted until independently verified. Human approval must be a separate deliberate operation.
- Do not publish credentials, personal identifiers, account or SID inventories, runtime secrets, security probes, machine-specific paths, full private logs, or production configurations.
- This repository's pre-existing ECSH paper and patent material has separate rights and scope. No software license, patent license, or permission to deploy follows from this documentation.

## Review before any release

1. Complete the deployment-specific review of identity/approval, ACL segregation, incident behavior, cleanup, audit retention, TOCTOU and model provenance.
2. Confirm that evidence describes the **same source candidate** being released; do not combine different versions into one PASS.
3. Check the proposed public files for private information, secrets, and prohibited operational material.
4. Decide the licensing/patent scope explicitly with the rights holder.
5. Obtain the author's explicit approval before merging, publishing software, removing HOLD, or creating a release.

For reported vulnerabilities, contact the author privately using the research contact in the repository root README. Do not submit sensitive technical detail in a public issue.
