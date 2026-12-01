# ECSH-JP v0.60 — Government AI Use Governance Prototype (REVIEW / HOLD)

**Author:** Ryutaro Yonezu · **Status:** Technical preview; deployment and formal publication HOLD · **Scope:** non-classified CSV workflows only.

> **Distinction from ECSH research:** This directory documents the separate ECSH-JP operational prototype. It is not a revision of the ECSH structural-capability-birth research, and publication of this document does not change the earlier paper, patent position, rights, or license.

## Purpose

Support responsible use of AI in organizational CSV workflows by separating **AI-generated proposals**, **independent deterministic verification**, and **human final authorization**. The system provides audit records and fail-closed controls for errors, tampering, changes of model, and incident holds.

## Workflow (conceptual)

`Non-classified CSV → AI candidate → Independent verification → Human review/approval → Controlled release → Audit trail`

A model's claimed identity/digest is not treated as hardware- or vendor-backed attestation. No unconditional automatic approval or authorization is claimed.

## Evidence status as of 2026-12-01

| Check | Evidence / status |
| --- | --- |
| Windows 10 Pro / Python 3.12.10 full regression | **253 tests; 252 passed, 1 skipped; 0 failures/errors**, exit code 0, on the initialization/cleanup-fix candidate |
| Skipped test | Symlink denial test could not create a symlink due to Windows privilege error 1314; **not tested** on Windows |
| Newer audit-log-cleanup-hardening candidate | PowerShell 5.1 parse, trust manifest PIN, 12-file SHA-256 verification and launch HOLD preflight passed; **253-test Windows full regression not yet rerun for this exact candidate** |
| Trusted runtime file verification | 12 of 12 passed in Windows preflight (not a deployment/ACL security certification) |
| Protected audit-log directory | Ordinary-user listing/ACL query denied; actual ACL policy not independently validated |
| Elevated integrated/ACL test | **Not executed** for v0.60; launch deliberately BLOCKED |
| Government guideline assessment | Self-assessment in progress; **not formally certified or fully compliant** |

Details: [Evidence summary](EVIDENCE.md), [government policy correspondence](POLICY_ALIGNMENT.md), [security/limitations](SECURITY.md).

## Government-policy context

Design references include Digital Agency DS-920 (v2.0) and the Ministry of Defense's public AI vision. **These references do not mean endorsement, government certification, procurement approval, or complete compliance.** Applicability varies with deployment and procurement conditions, which must be determined by the receiving organization.

## Review boundary

This review branch contains **documentation only**, not live credentials, audit archives, private evidence logs, account SIDs, customer data, the full protected launcher, or a deployable product package. Publicly publishing operational source or removing the Windows launch HOLD requires a separate security and rights review.

## Links

- Digital Agency guideline context: https://www.digital.go.jp/councils/social-promotion-executive/8b8d1635-cea3-4d36-bb9a-bac732779d1e
- Ministry of Defense public AI announcement: https://www.mod.go.jp/j/press/news/2026/11/27a.html

Copyright © 2026 Ryutaro Yonezu. All rights reserved. No software license is granted by these review documents.
