# ECSH-JP v0.60 — 実機検証の証拠台帳

**根拠：** 著者側Windows実行ログ、配布ソース、静的検査。第三者認証ではありません。記録日：2026年12月1日。

| 証拠ID | 実際に確認した結果 | 限界・未確認部分 |
| --- | --- | --- |
| WIN-REG-01 | `Ran 253 tests in 336.538s`、`OK (skipped=1)`、`EXIT_CODE=0` | 初期化・後始末修正版の結果。最新版のログ障害対策版ではない |
| WIN-REG-00 | 旧候補で`Ran 253 tests in 320.755s`、`OK (skipped=1)` | WIN-REG-01とは別候補であり、件数を合算しない |
| WIN-PRE-02 | `POWERSHELL_PARSE_PASS`、`PIN_ALIGNMENT_PASS`、`TRUSTED_BUNDLE_PASS 12`、`SAFETY_HOLD_CONFIRMED`、`V60_CLEANUP_STATIC_PREFLIGHT_PASS` | 最新のログ障害対策版の起動前確認。管理者実行や異常系の実動作は未検証 |
| WIN-ACL-READ | 通常権限（Medium）でのACL読み取り。Downloadsのソース領域は本人にFullControl | Downloadsは保護された本番実行領域ではない |
| WIN-RESIDUAL | 一時アカウント残存0件、監査ログフォルダ1件。通常ユーザーの`icacls`は終了コード5 | ログフォルダが適切なACLかどうかまでは確定できない |
| STATIC-LAUNCH | 信頼済み12ファイルのハッシュ確認、`REVIEW DRAFT HOLD`の存在確認 | 静的検査は実際の権限分離の証明ではない |

## 未検証事項

- v0.60の管理者権限による統合実行、ACL役割分離、240操作の試験。
- Windowsでの障害注入時・監査ログ書き込み失敗時の実際の後始末。
- シンボリックリンクの拒否試験（Windows側の作成権限不足でSKIP）。
- 最新ログ障害対策版そのものに対する全253件のWindows回帰。
- 導入先ごとの適用要求の確定、担当者認証、組織運用上の証拠。

**判定：** 試験に成功した範囲の動作については根拠になるが、「政府の全要求に準拠」「管理者実行までFULL PASS」とは主張しません。

---

# English version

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
