---
name: sdd-validate-impl
description: 機能全体の実装を、要件・設計との整合と、タスク間の結合の観点で検証する。全タスクの完了後に使う。
---

ユーザーの入力から機能名を読み取る。

1. `requirements.md`、`design.md`、`tasks.md`、実装を読む。
2. 次を確認する。
   - タスク間の結合
   - 要件の網羅(要件 ID ごとに、満たす実装とテストを示す)
   - 設計との整合(File Structure Plan から外れていないか)
   - 全体テストの実行結果
3. `GO` / `NO-GO` / `MANUAL_VERIFY_REQUIRED` のいずれかで返し、根拠を示す。
