---
name: sdd-verify
description: タスクの完了・修正の成功・機能の完了を報告する前に、新しい証拠で確認する。
---

「完了した」「直った」と言う前に、実際に確認する。

1. 対象のテストと、全体(または影響範囲)のテストを実行し、結果を示す。
2. `VERIFIED` / `NOT_VERIFIED` / `MANUAL_VERIFY_REQUIRED` のいずれかで返す。手動確認が必要なら、その手順を書く。
3. `VERIFIED` で、かつレビューが `APPROVED` のときだけ、`tasks.md` のチェックを `[x]` にする。
