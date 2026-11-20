---
name: sdd-impl
description: 承認済みの tasks.md から未完了タスクを1つ実装する。タスク番号を指定することもできる。
---

ユーザーの入力から、機能名と、あればタスク番号を読み取る。

1. `spec.json` の approved.tasks が true か確認する。false なら止まる。
2. 対象を決める。指定があればそのタスク、なければ最初の未完了タスクで、`_Depends:_` がすべて完了済みのもの。
3. `requirements.md`、`design.md`、`tasks.md` の `## Implementation Notes` を読み、タスクの作業メモ(目的・対象ファイル・受け入れ条件・注意点)を作る。
4. TDD で実装する。先に失敗するテストを書いて失敗を確認し(RED)、次に通す(GREEN)。`_Boundary:_` の外は編集しない。
5. テストを実行し、結果を示す。
6. 他のタスクにも効く発見(ビルドの注意点など)は、`## Implementation Notes` に追記する。
7. 完了とは言わず、レビューを依頼して止まる。1回の実行で進めるのは1タスクまで。
