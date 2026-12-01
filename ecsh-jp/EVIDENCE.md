# ECSH-JP v0.60 — Verification evidence register

**Evidence type:** Author-provided Windows console logs and source package/static review. **Not an independent third-party certification.** Date: 2026-12-01.

| Evidence ID | Observed result | Limits |
| --- | --- | --- |
| WIN-REG-01 | `Ran 253 tests in 336.538s\nOK (skipped=1)\nEXIT_CODE=0` | Initialization/cleanup-fix candidate, not later audit-log-cleanup candidate. One symlink test skipped for unavailable privilege. |
| WIN-REG-00 | Earlier `Ran 253 tests in 320.755s\nOK (skipped=1)` | Prior candidate, not additive to WIN-REG-01 |
| WIN-PRE-02 | `POWERSHELL_PARSE_PASS`, `PIN_ALIGNMENT_PASS`, `TRUSTED_BUNDLE_PASS 12`, `SAFETY_HOLD_CONFIRMED`, `V60_CLEANUP_STATIC_PREFLIGHT_PASS` | Later log-cleanup candidate; does not exercise elevated start or cleanup faults |
| WIN-ACL-READ | Interactive PowerShell process was medium-integrity; user-owned Downloads source tree allowed owner FullControl | This source tree is not a protected execution root |
| WIN-RESIDUAL | Role-account residual count 0; one retained log folder; ordinary user `icacls` denied with exit code 5 | Cannot infer log-folder ACL correctness; retained logs may be intentional |
| STATIC-LAUNCH | 12 trusted runtime file hashes checked; launch contains explicit `REVIEW DRAFT HOLD` | Static checks do not demonstrate role segregation during execution |

## Safety claims not yet established

- A v0.60 elevated integrated run, ACL role separation and 240-operation probe on Windows.
- Live cleanup under a simulated failure or audit-log write failure on Windows.
- Symlink rejection with the necessary Windows privilege; one test was skipped.
- Full regression for the latest audit-log-cleanup-hardening package.
- Requirement-by-requirement deployment-specific approval and organizational controls.

**Interpretation:** Passing regression tests supports the corresponding tested software behavior. It is not evidence that every government procurement and operational requirement is satisfied. Do not advertise `FULL PASS` for the elevated deployment path or `government-certified`.
