---
specdojo:
  id: prj-0001:pjr-syk3-frontend-test-report-schema
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T07:11:00Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T07:52:01Z"
  conclusion: viewpoints.yaml の構成の説明（README とキーごとのコメント）と JSON Schema（modeline つき）を足し、依存なしの形の検査を入れた。出力は変わらない（OpenFisca-Japan 10589df、feature/frontend-test-report）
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

| No  | 作業                                           | 担当 | 状態 | メモ                                                                                                                                            |
| --- | ---------------------------------------------- | ---- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | README に構成の節を書き、YAML にコメントを足す | DEV  | done | README に「`viewpoints.yaml` の構成」の節（13 キーの一覧表と小節）を足し、YAML の各トップレベルのキーの頭にコメントを書いた（値は変えていない） |
| 2   | JSON Schema を足し、modeline を書く            | DEV  | done | `viewpoints.schema.json`（draft-07）を足し、YAML の 1 行目に modeline を書いた                                                                  |
| 3   | 依存なしの形の検査と pytest を足す             | DEV  | done | `report.py` の `check_shape` がスキーマを読んで検査する。pytest を 15 件足した（38 → 53 件、すべて通る）                                        |

## 5. 対応結果

- 実施内容（`openfisca-japan:feature/frontend-test-report` の上で、PJR-12HT の後）:
  - `openfisca-japan:tools/test_report/viewpoints.schema.json` を足した。JSON Schema draft-07 で、13 個のキーとその下の項目の必須・型・`additionalProperties: false`・`description` を定めた。必須のトップレベルのキーは、`report.py` が `config[...]` で直接読む `version`・`viewpoints`・`stages`・`applicability`・`bindings` にした。`features` は `--write-test-note` のときだけ要るため任意とした。draft-07 は `$ref` の横のキーワードを無視するため、`description` を付ける項目は型をその場に書いた（VS Code の hover に説明が出るように）。
  - `openfisca-japan:tools/test_report/viewpoints.yaml` の 1 行目に `# yaml-language-server: $schema=./viewpoints.schema.json` を書き、各トップレベルのキーの頭に役割のコメントを書いた。値は変えていない（コメントの行を足し、既存のコメントを分けただけ）。
  - `openfisca-japan:tools/test_report/report.py` に `load_schema`・`shape_errors`・`check_shape` を足し、`main` で YAML を読んだ直後（`--write-tags`・`--write-test-note` の前）に呼ぶ。知らないキー・必須の項目の漏れ・型の誤り・空の文字列と配列を、`(root).stages[1]: unknown key 'comand'` のようなキーの道すじつきの `ValueError` で止める。依存は足していない。
  - 規則の置き場所は「検査がスキーマを読む」を採った。理由: 規則が 1 か所だけになり、食い違いが起きない。突き合わせの pytest だと、規則を 2 か所に書いて比べることになる。スキーマに検査が扱えないキーワードを書くと、黙って無視せずに `load_schema` がエラーにする。pytest は、スキーマが使うキーワードが検査の扱うものに収まることを別の方法でも確かめる。
  - `openfisca-japan:tools/test_report/README.md` に「`viewpoints.yaml` の構成」の節を足した。13 キーの表（必須・役割・効く出力）と、キーごとの小節（項目の必須・型、短い例、関係するキー）を書き、今の README と重なる使い方は既存の節への案内にした。
  - `openfisca-japan:tools/test_report/test_report.py` に pytest を足した。正しい YAML が通ること、YAML のキー・スキーマ・README の小節・YAML のコメントがそろっていること、知らないキー・打ち間違い・必須の漏れ・型・空・`propertyNames`・`oneOf`・`enum` の 12 例がそれぞれキーの道すじつきで止まること、CLI が生成の前に止めること、検査が扱えないスキーマのキーワードをエラーにすること。
- 検証: `python -m pytest tools/test_report` は 53 件すべて通る。`make test-report` は通る（1248 tests、153 targets、取得できない一覧 0）。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。`npx prettier --check` は `viewpoints.schema.json` で通る。`docs/test_note.md` の生成した区間は、pytest（`test_test_note_region_matches_definitions`）で commit 済みの文書と一致する。
- 出力が変わらないことの根拠: YAML の変更はコメントだけで、読み込んだ値は変わらない。`check_shape` は `config` を変えず、描画のコードは変えていない。変更の前と後の `make test-report` の出力の diff は、executor の sandbox で製品リポジトリの `git` とスクリプトのコピーの実行に承認が要ったため取っていない。
- 残課題:
  - _ASSUMPTION_: `bindings` の `tags` は `check_definitions` が確かめるが、`bindings_for` は使わず、今の YAML にもない。このためスキーマに含めず、知らないキーとして止める。使う予定があればスキーマに足す。
  - `redhat.vscode-yaml` は `.devcontainer/devcontainer.json` の拡張にない。補完と誤りの表示を全員に出すなら、拡張に足すかを区切り 6 の PR で相談する（この項目では変えていない）。
  - `jsonschema` の依存を足すかは、予定どおり区切り 6 の PR のレビューで相談する。足すなら、検査を `jsonschema` に置き換えるか、pytest で同じ結果になることを突き合わせる。
  - `flake8`・`ruff check` は executor の sandbox で実行の承認が要り、走らせていない。PR の前に人が走らせる。`viewpoints.yaml` は前から Prettier の書式に合っていない（`dashboard` の `pretty:check` の範囲の外）。この項目では書式を変えていない。

### specdojo-orchestrator の確かめ（2026-11-22）

- 統合したあとの `openfisca-japan:feature/frontend-test-report`（`10589df`）で、`python -m pytest tools/test_report`（53 件）が通り、`dashboard` の `npm run lint`・`npm run pretty:check` が通った。`viewpoints.yaml` に知らないキー（`bogus_key`）を足すと、`report.py` が「(root): unknown key 'bogus_key'」で止まった。上流のコードと文書に登録簿の ID はない。
- 出力が変わらないこと: 変更の前（`b583aa6`）と後の `report.py` に、同じ一覧・結果・網羅率を与えて作り直し、`frontend.md` と 6 つの CSV がすべて一致した。一覧を取り直すと `tests.csv` の行の並びが変わる（同じ版で 2 回取っても変わる）が、行の集合は同じで、この項目より前からある性質である。
- naoji の判断（2026-11-22、PJR-XBTJ の案 A）: `jsonschema` は区切り 6.6 の PJR-XBTJ で `setup.py` の `dev` に足す。そのあと、この項目で足した依存なしの形の検査を、`viewpoints.schema.json` を使う検査に置き換えられる（別に起票する）。

## 6. 関連ドキュメント

- 由来・先行: [[prj-0001:pjr-12ht-frontend-test-report-summary|PJR-12HT]]
- 関連: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
