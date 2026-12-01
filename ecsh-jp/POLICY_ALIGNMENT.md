# ECSH-JP v0.60 — Policy correspondence (self-assessment)

This is a **scope-limited mapping of design goals**, not a declaration of government guideline compliance or government approval. The DS-920 procurement checklist contains requirements whose applicability depends on procurement, use case, and organizational policies. The 33-item working crosswalk is not fully accepted against the official source and is **not** reported as 33 passed requirements.

| Public-policy consideration | ECSH-JP feature / intended control | Observed evidence | What remains |
| --- | --- | --- | --- |
| Human responsibility and final judgment | Human review and explicit approval separated from AI suggestions | Related Windows unit/regression tests pass | Authenticate approver identities and verify protected elevated workflow |
| AI output reliability and oversight | Independent CSV verification, reject unverified outputs | Related verification tests pass | Define deployment-specific acceptance criteria |
| Transparency / accountability | Evidence hashes and audit trail | Hash/pin checks and tested logging routines | Retention policy and organization-owned review records |
| Change management | Reject model or candidate mismatch; re-review required | Model-change test cases pass | Production change governance/authorization |
| Incident response / safe stop | Incident HOLD; fail-closed release denial | Incident/race tests pass | Elevated Windows end-to-end run and operator drills |
| Information security | Reparse/symlink defenses, role-based protected directories | Static implementation confirmed; symlink case skipped on Windows | Windows role ACL integration and symlink negative test |
| Governance, training, procurement and contracts | Templates and procedural guidance, not automatically fulfilled by software | Not proven by software tests | Receiving organization must assign responsibility and retain its own evidence |
| Applicability limits | Non-classified CSV scope only | Scope declaration | Validate actual intended deployment before claims |

## Reference basis

- Digital Agency, DS-920 v2.0 / public committee material: https://www.digital.go.jp/councils/social-promotion-executive/8b8d1635-cea3-4d36-bb9a-bac732779d1e
- Ministry of Defense, AI vision announcement, 2026-11-27: https://www.mod.go.jp/j/press/news/2026/11/27a.html

**Permitted description:** “A prototype developed with reference to Japanese government generative-AI usage/procurement guidance and the Ministry of Defense AI policy, supporting independent verification, human final decisions, and audit evidence for non-classified CSV data.”

**Not supported:** “Fully compliant,” “approved by the Ministry of Defense,” “certified,” or “ready for classified defense use.”
