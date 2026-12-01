# ECSH-JP v0.60 — 政府AI方針との対応（自己評価）

これは製品が担う機能と公表されている方針の**対応関係**を示すものであり、政府による適合認定や全面準拠を表明する文書ではありません。DS-920の個別要件は利用目的、調達条件、組織運用によって適用判断が変わります。作成済みの33件の作業台帳を**33件PASSの証明として扱いません**。

| 方針・管理上の観点 | ECSH-JP側の対応 | 確認済み証拠 | 残る条件 |
| --- | --- | --- | --- |
| 人間の最終判断と責任 | AI候補と人間の承認を分離 | Windows関連試験PASS | 承認者の本人確認、保護された統合経路 |
| AI出力の信頼性 | 独立CSV検証と未検証出力の拒否 | 関連試験PASS | 導入用途の受入基準 |
| 説明責任・追跡性 | ハッシュ、検証記録、監査ログ | PIN・ハッシュ照合と記録処理の試験 | 保管期間・組織側の運用記録 |
| モデル変更管理 | 候補・モデル不一致の拒否 | 変更関連試験PASS | 実運用の変更承認手順 |
| 事故対応・安全停止 | インシデントHOLD、異常時の出力拒否 | 停止・競合関連試験PASS | 管理者経路の統合試験 |
| 情報保護 | ACL役割分離設計、リンク対策 | 静的コード検査。リンク拒否試験はWindowsでSKIP | 実機の役割分離・リンク拒否検証 |
| 教育・契約・責任体制 | 製品だけでは完結しない | ソフトウェア試験による立証対象外 | 導入先が担当者・規程・記録を整備 |
| 適用範囲 | 非機密CSVに限定 | 公開する仕様の宣言 | 利用先での用途確認 |

## 参照する公表資料

- デジタル庁 DS-920第2.0版に関する公開資料：https://www.digital.go.jp/councils/social-promotion-executive/8b8d1635-cea3-4d36-bb9a-bac732779d1e
- 防衛省 AI活用方針の公表ページ（2026年11月27日）：https://www.mod.go.jp/j/press/news/2026/11/27a.html

**現時点での適切な説明：** 「政府の生成AI利用・調達ガイドライン及び防衛省の公開AI活用方針を踏まえ、非機密CSVについて、独立検証、人間の最終承認、監査記録を支援する試作システム。」

**使用しない説明：** 「全面準拠」「防衛省公認」「政府認定」「機密の防衛業務に使用可能」。

---

# English version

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
