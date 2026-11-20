---
name: sdd-spec-init
description: 新しい機能の spec フォルダと spec.json を作成する。機能名と概要が指定されたときに使う。
---

ユーザーの入力から、機能名(英小文字とハイフン)と概要を読み取る。

1. `.sdd/specs/<feature>/` を作成する。`brief.md` があれば残す。
2. `spec.json` を次の内容で作成する。
   {
     "feature": "<feature>",
     "summary": "<概要>",
     "phase": "initialized",
     "approved": { "requirements": false, "design": false, "tasks": false }
   }
3. 次は `/sdd-spec-requirements <feature>` と案内して止まる。
