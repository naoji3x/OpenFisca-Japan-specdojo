---
specdojo:
  id: prj-0001:pjr-syk3-frontend-test-report-schema
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T07:11:00Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-12HT
  depends_on:
    - PJR-12HT
  commit_type: feat
---

# PJR-SYK3 テストのレポートの定義の YAML に、構成の説明とスキーマを足す

## 1. 概要

`viewpoints.yaml` のキーごとの説明を README と YAML のコメントに書き、JSON Schema で編集のときに補完と誤りを出し、依存を足さない小さな検査で知らないキーと必須の項目の漏れを止める

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の指摘（2026-11-22）: `viewpoints.yaml` の説明は不要か、スキーマも定義したほうがよいのではないか。naoji の判断で、specdojo-orchestrator の推奨（下の 1 + 2 + 3'）を採り、区切り 6 に入れる。担当は DEV、期限は 2026-11-30、難しさは medium。
- 今の状態（2026-11-22、`openfisca-japan:feature/frontend-test-report`、PJR-12HT の前に specdojo-orchestrator が確かめた）: `openfisca-japan:tools/test_report/viewpoints.yaml` はトップレベルのキーが 13 個（`version`・`viewpoints`・`stages`・`applicability`・`manual_targets`・`exclusions`・`bindings`・`file_cells`・`classification_rules`・`test_descriptions`・`responsibilities`・`qualities`・`features`）で、説明のコメントは先頭の 1 行だけ。README にはキーの名前が文章のあちこちに出るが、キーごとの一覧はなく、`version` の説明はない。`report.py` は中身の食い違い（存在しない対象・ファイル、知らないタグ、理由のない対象外など）を `ValueError` で止めるが、形（必須の項目・型・知らないキー・項目名の打ち間違い）は確かめない。
- 今の Python の環境に `jsonschema` は入っていない。依存を足すかは、区切り 6 の PR のレビューで相談する。この項目では依存を足さない。
- 推奨の中身: 1. README に「`viewpoints.yaml` の構成」の節を足し、YAML の各キーの頭にコメントを書く。2. JSON Schema を置き、YAML の先頭の `yaml-language-server` の modeline で VS Code の補完と誤りの表示を出す。3'. `report.py` に、依存を足さない小さな形の検査（知らないキーと必須の項目）を足し、スキーマと同じ規則であることを pytest で突き合わせる。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor（codex は 2026-11-23 09:21 まで使用量の上限）。PJR-12HT（`b583aa6`）の後に流す。

## 3. 完了条件

- `openfisca-japan:tools/test_report/README.md` に「`viewpoints.yaml` の構成」の節を足す。13 個のキーごとに、役割、項目（必須・任意、型）、短い例、関係するキー、どの出力（`frontend.md`・CSV・`docs/test_note.md`・`dashboard/testReportTags.ts`）に効くかを表か小節で書く。今の README の説明と重なる部分は、そこへの案内にして二重に書かない。
- `viewpoints.yaml` の各トップレベルのキーの頭に、役割を 1〜2 行のコメントで書く。値は変えない。
- `openfisca-japan:tools/test_report/viewpoints.schema.json`（JSON Schema。版は executor が決める）を足す。13 個のキーと、その下の項目の必須・型・`additionalProperties: false` を定め、各キーに `description` を書く。`viewpoints.yaml` の先頭に `# yaml-language-server: $schema=./viewpoints.schema.json` を書く。今の `viewpoints.yaml` がスキーマに合う。
- `report.py` に、依存を足さない形の検査を足す: トップレベルと主なキーの下の知らないキー、必須の項目の漏れ、主な型の誤りを、場所（キーの道すじ）つきの `ValueError` で止める。検査の規則はスキーマから読むか、スキーマと突き合わせる pytest を置き、2 か所が食い違わないようにする（どちらにするかは executor が決め、理由を対応結果に書く）。
- pytest に、正しい YAML が通ること、知らないキー・必須の漏れ・型の誤りの小さな例がそれぞれ止まること、スキーマと検査が食い違わないことを足す。`python -m pytest tools/test_report` がすべて通り、`make test-report` の出力（Markdown と CSV）は変わらない。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。依存は足さない。テストとアプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                           | 担当 | 状態 | メモ |
| --- | ---------------------------------------------- | ---- | ---- | ---- |
| 1   | README に構成の節を書き、YAML にコメントを足す | DEV  | open | -    |
| 2   | JSON Schema を足し、modeline を書く            | DEV  | open | -    |
| 3   | 依存なしの形の検査と pytest を足す             | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来・先行: [[prj-0001:pjr-12ht-frontend-test-report-summary|PJR-12HT]]
- 関連: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
