# ECSH-JP v0.60 — 安全性と公開範囲

**状態：REVIEW / HOLD。** この文書だけで製品を導入できるものではありません。起動前の事前検証PASSを根拠に、管理者用起動スクリプトのHOLDを解除してはいけません。

## 対象と制限

- 対象データは非機密CSVに限定します。機密情報、個人情報、顧客情報、安全保障上の保護情報をレビュー用リポジトリにアップロードしないでください。
- AI候補は独立検証まで信用しません。最終承認は人間が別の操作として実施します。
- 認証情報、個人識別情報、SID一覧、実機固有のパス、保護された検証用コード、非公開の実行ログ、本番環境設定は公開しません。
- 既存のECSH研究論文・出願関連資料の権利とは区別します。この文書からソフトウェア・特許の利用許諾は発生しません。

## 正式公開・運用開始前に必要な確認

1. 承認者の識別、ACL分離、インシデント停止、後始末、ログ保管、TOCTOU、モデル出所の検証。
2. 公開候補のソースと、試験を通したソースが**同一**であること。別候補のPASSを合算しない。
3. 公開ファイルに秘密情報・保護対象情報・余計な運用情報が含まれていないこと。
4. 著作権・特許・ライセンスの範囲を権利者が確認すること。
5. mainへの統合、製品公開、HOLD解除、Release作成は著者の明示的な承認後に行うこと。

脆弱性情報は公開Issueに書き込まず、既存の研究READMEに記載された連絡先へ非公開で連絡してください。

---

# English version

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
