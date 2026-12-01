# ECSH-JP v0.60 — 政府のAI利用方針を踏まえた運用支援試作システム

**著者：** Ryutaro Yonezu（米津隆太郎）  
**状態：** レビュー用／導入・正式公開はHOLD  
**対象：** 非機密CSVの業務利用に限定

> **既存のECSH研究との区別：** ECSH-JPはAI利用の検証・承認を支援する運用試作品であり、このリポジトリ本来の「構造的能力の誕生の認証」に関するECSH研究論文とは別の成果です。研究論文・特許・権利・ライセンスを変更するものではありません。

## 目的

AIの出力をそのまま採用せず、**AIによる候補作成 → 独立した機械的検証 → 人間による最終判断 → 制御された出力 → 監査記録**を分離します。改ざん、モデル変更、異常発生時には安全側に停止する設計です。

**処理イメージ：** `非機密CSV → AI候補 → 独立検証 → 人間の確認・承認 → 出力制御 → 監査記録`

AIが自己申告するモデル識別情報やダイジェストは、第三者による真正性保証としては扱いません。無条件の自動承認も行いません。

## 2026年12月1日時点の検証状況

| 確認事項 | 結果・注意点 |
| --- | --- |
| Windows全回帰 | Windows 10 Pro / Python 3.12.10上で**253件中252件PASS、1件SKIP、失敗0件**。初期化・後始末修正版での結果 |
| SKIPの理由 | Windowsの権限不足（WinError 1314）でシンボリックリンク作成ができず、拒否試験は未実施 |
| より新しいログ障害対策版 | PowerShell 5.1構文、PIN、信頼済み12ファイル、安全HOLDの事前検証はPASS。ただし**この最新版で全253件を再実行した結果ではない** |
| 信頼済みファイル | Windows事前検証で12/12件PASS。権限分離全体の証明ではない |
| 監査ログの保護 | 通常権限で閲覧・ACL照会が拒否された。ACL設定の正当性自体は未確定 |
| 管理者権限での統合試験 | v0.60では未実施。起動はHOLD |
| 政府ガイドライン | 自己評価段階。政府認定・全面準拠の立証は未完了 |

詳細：[検証証拠](EVIDENCE.md)／[政府方針との対応](POLICY_ALIGNMENT.md)／[安全性と制限](SECURITY.md)

## 政府方針との関係

デジタル庁のDS-920第2.0版や、防衛省の公開AI活用方針を**参考に設計**しています。これらの参照は、政府による承認、認証、調達適格性、全面準拠を意味しません。調達・利用条件への適合は導入先の用途と運用を含めて判断します。

## 今回の公開範囲

このレビュー用ブランチに含まれるのは**説明文書のみ**です。実行可能な製品一式、認証情報、非公開の監査ログ、個人情報、アカウントSID、保護付き起動コードは登録していません。製品コードの公開や起動HOLD解除には別途安全性・権利の確認が必要です。

著作権 © 2026 Ryutaro Yonezu。無断利用を許諾するソフトウェアライセンスは本書から発生しません。

---

# English version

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
