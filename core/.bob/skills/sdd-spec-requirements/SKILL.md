---
name: sdd-spec-requirements
description: 要件定義書(EARS 形式)を作成する。spec-init の後に使う。既存システムの刷新では、現行仕様(.sdd/specs/_as-is/)を踏まえて書く。
---

ユーザーの入力から機能名を読み取る。

1. `spec.json` と `brief.md` を読む。無ければ `/sdd-spec-init` を案内して止まる。
2. `.sdd/steering/`、`.sdd/settings/templates/requirements.md`(あれば)、関連する既存コードを読む。
3. `.sdd/specs/_as-is/`(既存システムの現行仕様の復元結果)があれば読み、現行仕様を踏まえて要件を書く。無ければ、この手順は飛ばす。
4. `.sdd/specs/<feature>/requirements.md` を作成する。
   - 背景と目的、範囲(対象 / 対象外)
   - 要件ごとに ID(R1, R2...)と、EARS 形式の受け入れ基準
     例: 「ユーザーがログインボタンを押したとき、システムは認証を実行しなければならない」
   - 未確定事項
   - 現行仕様がある場合は、各要件に「現行との関係」(維持 / 変更 / 廃止 / 新規のいずれか)と、参照する現行の業務ルール ID(BR-...)を書く。
5. 未確定事項があれば、質問して止まる。
6. `phase` を `requirements-generated` にし、レビューと承認を依頼する。承認は書き込まない。
