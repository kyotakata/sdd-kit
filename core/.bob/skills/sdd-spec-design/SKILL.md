---
name: sdd-spec-design
description: 設計書を作成する。要件が承認済みのときに使う。
---

ユーザーの入力から機能名を読み取る。

1. `spec.json` の approved.requirements が true か確認する。false なら止まる。
2. `requirements.md`、steering、既存コードを読む。`.sdd/settings/templates/` と `rules/` に該当ファイルがあれば、それに従う。
3. `design.md` を作成する。
   - 設計判断(採用理由と却下した代替案)
   - アーキテクチャ図(Mermaid)
   - File Structure Plan: 作成・変更するファイルと、それぞれの責務と境界(依存してよい範囲)
   - データモデルとインターフェース
   - 要件トレーサビリティ(要件 ID と担当コンポーネントの対応)
   - エラー処理とテスト方針
4. `phase` を `design-generated` にし、承認を依頼する。
