# SDD ツールキット(IBM Bob IDE 向け)

仕様駆動開発(要件 → 設計 → タスク → 実装 → 検証)を、IBM Bob IDE の Skills とルールで進めるためのファイル一式です。

- 構成の根拠と背景は、手順書「IBM Bob で作る仕様駆動開発ツール 構築手順」を参照してください。
- cc-sdd(OSS)は設計の参考にしただけで、本キットの文面はすべて独自に書き下ろしたものです。OSS のコードや文書は含みません。
- 仕様の置き場所は、特定の製品名を避けて `.sdd/` としています。

## 1. 構成

```
sdd-bob-kit/
├── README.md
├── core/                          通常の開発フロー(必須)
│   ├── .bob/
│   │   ├── rules/01-sdd.md
│   │   └── skills/                11個のスキル
│   └── .sdd/                      仕様の置き場所(空のフォルダ)
└── optional/                      任意の拡張(必要なときだけ配置)
    ├── legacy-analysis/           既存・レガシーシステムの解析用
    │   └── .bob/skills/           sdd-reverse-survey / sdd-reverse-module /
    │                              sdd-reverse-consolidate / sdd-validate-gap
    ├── multi-spec/                複数 spec をまとめて作る場合
    │   └── .bob/skills/sdd-spec-batch/
    └── review-mode/               レビュー専用モード
        └── .bob/custom_modes.yaml
```

`core/` と `optional/` の各フォルダは、プロジェクトのルートと同じ構造になっています。中の `.bob/` や `.sdd/` を、プロジェクトのルートにそのままコピーしてください。

## 2. 配置の手順

1. `core/.bob` と `core/.sdd` を、プロジェクトのルートにコピーする。
2. `.bob/rules/01-sdd.md` の末尾にある「プロジェクト情報」を記入する。
3. Bob の Settings → Skills で、11個のスキルが一覧に出ることを確認する。
4. `optional/` の中身は、必要になったときだけ、同じようにルートにコピーする(後述)。
5. 全体用に使いたいスキルは `~/.bob/skills/` に置いてもよい。同名ならプロジェクト側が優先される。

## 3. 基本の開発フロー(core)

ファイルを作成・編集するスキルは、Agent モードで実行します。

```
/sdd-discovery <依頼の内容>
/sdd-spec-init <feature> <概要>
/sdd-spec-requirements <feature>        → 確認して、チャットで「要件を承認します」
/sdd-spec-design <feature>              → 確認して、チャットで「設計を承認します」
/sdd-spec-tasks <feature>               → 確認して、チャットで「タスクを承認します」
```

以降は、タスクごとに次を繰り返します。実装・レビュー・デバッグの文脈を分けるため、**新しいタスクウィンドウ**(チャット上の + ボタン)を使います。

1. 新しいタスクウィンドウで `/sdd-impl <feature>`(実装とテストまで。完了とは言わず止まる)
2. もう1つ新しいタスクウィンドウで `/sdd-review <feature> <タスク番号>`
3. `APPROVED` なら `/sdd-verify <feature> <タスク番号>`。`VERIFIED` でタスクが完了する
4. `REJECTED` なら、指摘を伝えて新しいウィンドウで `/sdd-impl` をやり直す。2回続けて `REJECTED` なら `/sdd-debug`
5. 全タスクの完了後に `/sdd-validate-impl <feature>`

学びは `tasks.md` の `## Implementation Notes` に残り、ウィンドウをまたいで引き継がれます。

## 4. 任意の拡張

### 4-1. 既存・レガシーシステムの解析(optional/legacy-analysis)

通常の開発フローとは別に、既存ソースから現行仕様を起こしたいときに使います。コードから起こせるのは現行の挙動です。業務上の意図や、バグか仕様かの判断は、人の確認が必要です。

| スキル | 役割 | 入力 | 出力 |
|---|---|---|---|
| sdd-reverse-survey | 資産の棚卸し。モジュール一覧と依存関係を作る | 対象ディレクトリ | `.sdd/specs/_as-is/inventory.md` |
| sdd-reverse-module | 1モジュールの現行仕様を復元する | モジュール名、inventory.md | `.sdd/specs/_as-is/modules/<module>.md` |
| sdd-reverse-consolidate | モジュール別仕様を統合し、横断で整理する | inventory.md、modules/*.md | `business-rules.md`、`data-model.md`、`open-questions.md` |
| sdd-validate-gap | 要件と既存コードを突き合わせ、ギャップを整理する | requirements.md(または brief.md)、既存コード、`_as-is/` | `.sdd/specs/<feature>/gap.md` |

流れは、解析と刷新の2段階です。

```
【解析】 sdd-steering → sdd-reverse-survey → sdd-reverse-module(モジュールごと)
         → sdd-reverse-consolidate → 業務担当者のレビュー(open-questions.md への回答)

【刷新】 刷新の目的を決める
         → sdd-discovery → sdd-spec-init(spec ごと)→ sdd-spec-requirements(承認)
         → sdd-validate-gap → sdd-spec-design → sdd-spec-tasks → sdd-impl
```

- `sdd-spec-requirements` は、`.sdd/specs/_as-is/` があれば読み、要件を「現行仕様との差分」(維持 / 変更 / 廃止 / 新規)として書きます。
- `sdd-validate-gap` は、承認済みの要件を入力にするため、要件の承認後に使います。
- 刷新後の機能のまとまりが複数ある場合は、`sdd-discovery` が `roadmap.md` を作り、spec ごとに `sdd-spec-init` 以降を繰り返します。

### inventory.md の「仕様ファイル」列

`inventory.md` の各行には、「仕様ファイル」の列があります。`sdd-reverse-consolidate` は、この列と、各 `modules/*.md` の先頭の「対象ファイル」を使って、仕様の有無を判定します(モジュール名の食い違いで、誤って「仕様なし」と判定されることを防ぐためです)。

| 「仕様ファイル」の値 | 意味 |
|---|---|
| `modules/<module>.md` | 仕様を作成済み |
| 未作成 | これから作成する |
| 対象外(理由) | 解析しないと決めたもの(自動生成コードなど) |
| 未確認 | 旧形式の `inventory.md` に列を追加したとき、まだ対応を確認していない行 |

**すでに作成済みの `inventory.md` を使う場合**(この列がない旧形式)は、新しいスキルに置き換えたあと、Bob に次のように依頼して、列を追加してください。

```
inventory.md に「仕様ファイル」の列を追加してください。
- modules/ にある各ファイルの先頭の「対象ファイル」と、inventory.md の「主なファイル」を突き合わせ、
  対応する行に modules/<ファイル名>.md を記入する。
- 自動生成コードなど、解析しないと決めた行は「対象外(理由)」と記入する。
- どれにも対応しない行は「未作成」と記入する。
```

追加した結果は、必ず目で確認してください(突き合わせは、パス表記の違いでずれる場合があります)。確認できたら、`/sdd-reverse-consolidate` を実行します。

運用上の注意:
- 大規模な場合は、重要な業務領域から順に、モジュール単位で進めます。
- 業務担当者が重要なモジュールを数本レビューし、誤読の傾向をスキルに反映します。
- ソースや設定に個人情報・認証情報が含まれる場合は、Bob に渡す範囲と社内ポリシーを事前に確認します。

### 4-2. 複数 spec の作成(optional/multi-spec)

`roadmap.md` にもとづいて、複数 spec の要件までをまとめて作ります。承認は spec ごとに行います。

### 4-3. レビュー専用モード(optional/review-mode)

**通常のフローとの違い**

- 通常のフロー(3章)では、Agent モードの新しいタスクウィンドウで `/sdd-review` を実行します。Agent モードはファイルを編集できるため、レビュー中に編集しないことは、スキルの指示に頼っています。
- レビュー専用モード `sdd-reviewer` は、読み取りとコマンド実行だけを許可するモードです。レビュー中に実装ファイルが編集されないことを、モードの権限で保証するための任意の追加です。

**使い方(案)**

1. `optional/review-mode/.bob/custom_modes.yaml` を、プロジェクトの `.bob/` にコピーする。
2. 新しいタスクウィンドウで、モードを `sdd-reviewer` に切り替える。
3. `/sdd-review <feature> <タスク番号>` を実行する。
4. `APPROVED` なら、Agent モードに戻して `/sdd-verify` を実行する。`sdd-verify` は `tasks.md` のチェックを書き換えるため、レビュー専用モードでは実行しない。

**未検証の項目**(使う前に、実機で確認してください)

- `custom_modes.yaml` を置いたあと、モードの一覧に `sdd-reviewer` が表示されるか
- `/sdd-reviewer` のようなスラッシュコマンドでの切り替え(公式ドキュメントの記載にもとづくもので、この環境では未確認)
- カスタムモードでスキルが起動するか(スキルの起動は、Agent・Plan・Ask の3モードでのみ確認済み)
- `read` と `command` だけで、差分の確認とテストの実行ができるか

確認できるまでは、通常のフロー(Agent モード)を使ってください。

## 5. サブエージェントの扱い

**確認済み**
- Settings → Modes に、モードごとの Allowed subagents の設定がある(Agent は All、Plan と Ask は Explore)。
- Agent モードから Explore タイプのサブエージェントを起動し、プロジェクトのディレクトリ構成・主要ソースコード・技術スタックを読み取り専用で調査させて、結果が返ってくる。

**未検証**
- サブエージェントによる独立したコードレビュー、実装、デバッグ
- Explore 以外のタイプの動作

そのため、本キットの基本の方式は、新しいタスクウィンドウで文脈を分ける方法です。サブエージェントは、`sdd-reverse-survey` での既存コードの調査のように、読み取り専用の調査にだけ使います。独立レビューへの適用は、検証してから判断します。

## 6. 確認済みの事項と未検証の事項

| 項目 | 状況 |
|---|---|
| スキルの引数 | 確認済み: スキル名の後ろの文字列を、スペースを含めて渡せる。未検証: `$ARGUMENTS` などの変数での参照、複数引数の個別解析 |
| モード名 | 確認済み: Agent / Plan / Ask。3つすべてでスキルの起動を確認。未検証: ファイルを編集するスキルが Plan・Ask で動くか |
| frontmatter | `name` と `description` のみを使う |
| モード別ルール | 実機確認済み(本キットでは使っていない) |
| サブエージェント | 5章のとおり |
| レビュー専用モード | 4-3 のとおり、未検証の項目あり |
| OSS ポリシー | cc-sdd のコードをコピーせず、設計思想を参考に独自のスキルとルールを作成する方針 |
