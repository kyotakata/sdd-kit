---
name: sdd-discovery
description: 新しい依頼を受けたとき、spec が必要か・1つか複数かを振り分け、brief.md(必要なら roadmap.md)を書いて次の手順を提案する。
---

1. `.sdd/steering/` と、関連する既存コードを読む。
2. 依頼を次のいずれかに振り分ける。
   - 既存 spec の拡張
   - spec 不要(直接実装)
   - 新規 spec 1つ
   - 複数 spec に分解
3. 範囲を整理し、不明点はユーザーに質問する。仮定で埋めない。
4. spec が必要な場合、`.sdd/specs/<feature>/brief.md` に背景・目的・範囲・対象外を書く。複数 spec の場合は `.sdd/specs/roadmap.md` に、spec の一覧・依存関係・着手順を書く。
5. 次に実行するスキル名を示して止まる。要件や設計は書かない。
