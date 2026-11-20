---
name: sdd-spec-requirements
description: 要件定義書(EARS 形式)を作成する。spec-init の後に使う。
---

ユーザーの入力から機能名を読み取る。

1. `spec.json` と `brief.md` を読む。無ければ `/sdd-spec-init` を案内して止まる。
2. `.sdd/steering/`、`.sdd/settings/templates/requirements.md`(あれば)、関連する既存コードを読む。
3. `.sdd/specs/<feature>/requirements.md` を作成する。
   - 背景と目的、範囲(対象 / 対象外)
   - 要件ごとに ID(R1, R2...)と、EARS 形式の受け入れ基準
     例: 「ユーザーがログインボタンを押したとき、システムは認証を実行しなければならない」
   - 未確定事項
4. 未確定事項があれば、質問して止まる。
5. `phase` を `requirements-generated` にし、レビューと承認を依頼する。承認は書き込まない。
