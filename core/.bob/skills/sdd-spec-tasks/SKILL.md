---
name: sdd-spec-tasks
description: 実装タスクを分解する。設計が承認済みのときに使う。
---

ユーザーの入力から機能名を読み取る。

1. `spec.json` の approved.design が true か確認する。false なら止まる。
2. `requirements.md` と `design.md` を読む。`.sdd/settings/templates/` と `rules/` に該当ファイルがあれば、それに従う。
3. `tasks.md` を作成する。
   - 形式: `- [ ] 1.1 タスク名(対応要件: R1, R2)`
   - 各タスクに `_Boundary:_ <触ってよいファイルやコンポーネント>` と `_Depends:_ <先行タスク>` を付ける。境界は design.md の File Structure Plan と一致させる。
   - 1タスクは、単独でテストまで確認できる大きさにする。
   - 末尾に `## Implementation Notes` の見出しを置く。実装中の学びを書く場所にする。
4. すべての要件がいずれかのタスクに対応していることを確認する。
5. `phase` を `tasks-generated` にし、承認を依頼する。
