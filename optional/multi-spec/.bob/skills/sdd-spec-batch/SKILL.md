---
name: sdd-spec-batch
description: (任意)roadmap.md にもとづいて、複数 spec の要件を依存順に作成し、spec 間の矛盾を検出する。
---

1. `.sdd/specs/roadmap.md` を読み、依存関係から作成順を決める。
2. 依存の少ない spec から、`/sdd-spec-init` と `/sdd-spec-requirements` と同じ手順で、要件までを作成する。承認は書き込まない。
3. 全 spec を横断して、矛盾、責務の重複、インターフェースの不一致を一覧にする。
4. 指摘を示し、spec ごとの承認を依頼して止まる。設計以降は各 spec で通常の手順に進む。
