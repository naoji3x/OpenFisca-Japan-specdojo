---
specdojo:
  id: prj-0001:xep-pjr-syk3-20261122t073126z-aa355acd
  type: exec-plan
  rulebook: none
  task_id: PJR-SYK3
  name: "テストのレポートの定義の YAML に、構成の説明とスキーマを足す"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-SYK3 テストのレポートの定義の YAML に、構成の説明とスキーマを足す

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-SYK3「テストのレポートの定義の YAML に、構成の説明とスキーマを足す」に対応する。

`viewpoints.yaml` のキーごとの説明を README と YAML のコメントに書き、JSON Schema で編集のときに補完と誤りを出し、依存を足さない小さな検査で知らないキーと必須の項目の漏れを止める

## 2. 対象項目

- `id`: PJR-SYK3
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-syk3-frontend-test-report-schema.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-SYK3/pjr-syk3-20261122T073126Z-aa355acd/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の指摘（2026-11-22）: `viewpoints.yaml` の説明は不要か、スキーマも定義したほうがよいのではないか。naoji の判断で、specdojo-orchestrator の推奨（下の 1 + 2 + 3'）を採り、区切り 6 に入れる。担当は DEV、期限は 2026-11-30、難しさは medium。
- 今の状態（2026-11-22、`openfisca-japan:feature/frontend-test-report`、PJR-12HT の前に specdojo-orchestrator が確かめた）: `openfisca-japan:tools/test_report/viewpoints.yaml` はトップレベルのキーが 13 個（`version`・`viewpoints`・`stages`・`applicability`・`manual_targets`・`exclusions`・`bindings`・`file_cells`・`classification_rules`・`test_descriptions`・`responsibilities`・`qualities`・`features`）で、説明のコメントは先頭の 1 行だけ。README にはキーの名前が文章のあちこちに出るが、キーごとの一覧はなく、`version` の説明はない。`report.py` は中身の食い違い（存在しない対象・ファイル、知らないタグ、理由のない対象外など）を `ValueError` で止めるが、形（必須の項目・型・知らないキー・項目名の打ち間違い）は確かめない。
- 今の Python の環境に `jsonschema` は入っていない。依存を足すかは、区切り 6 の PR のレビューで相談する。この項目では依存を足さない。
- 推奨の中身: 1. README に「`viewpoints.yaml` の構成」の節を足し、YAML の各キーの頭にコメントを書く。2. JSON Schema を置き、YAML の先頭の `yaml-language-server` の modeline で VS Code の補完と誤りの表示を出す。3'. `report.py` に、依存を足さない小さな形の検査（知らないキーと必須の項目）を足し、スキーマと同じ規則であることを pytest で突き合わせる。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor（codex は 2026-11-23 09:21 まで使用量の上限）。PJR-12HT（`b583aa6`）の後に流す。

## 3. 進め方

1. 個票（存在する場合）を読み、目的・完了条件・制約を把握する。登録簿の一覧は大きいため読まない。
2. 個票に完了条件がある場合はそれを作業の基準にする。無い場合はタイトルと説明から完了条件の仮説を立て、記録する。pipeline では個票の対応結果と executor の報告の `handoff` に書き、result を直接書ける実行形式では result に明記する。
3. 関連する成果物・設計書・実装を確認し、対象ファイルを特定して変更する。
4. 個票が存在する場合は、個票の作業内容・対応結果セクションを実施内容で更新する。作業内容の表は、各行の状態とメモを実績に合わせる。終えた行は状態を `done` にし、`_TODO_` を残さない。executor が実行できない行（grade の起動など）は状態を `open` のまま残し、その理由をメモに書く。理由のない `done` 以外の行や `_TODO_` の残る行があると、post-review と `register close` は完了にしない。
5. 個票の完了条件が result への記載を求める場合、pipeline の executor は個票の対応結果と報告の `handoff` の両方に書く。reporter と runner が result の申し送りへ反映する。executor は result を直接編集しない。
6. 判断に迷う箇所は _TODO_ / _ASSUMPTION_ で残し、根拠と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。

### grade result から展開された finding

- なし

plan に展開された finding は、message と同じ viewpoint ID の判定根拠に照らして解消する。未解消、根拠不足、または判断不能の場合は、理由と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。grade result サイドカーは再評価時に更新されるため、本タスクでは直接編集しない。

## 4. 完了手順

1. 「進め方」に従って対応を完了する。
2. 共通規約に従って、必要な整形・静的検査を実行する。
3. result に実施内容・変更ファイル・申し送りを記入する。pipeline では executor は実施内容・変更ファイル・検証結果を報告し、申し送りを `handoff` に記載する。reporter と runner が result を記入する。これはタスク完了に必須であり、_TODO_ を残したまま終了しない（詳細は共通規約を参照）。
4. 登録簿（`pjr-index.md`）の行と個票のステータス項目は変更しない。状態遷移（review / close など）は runner と人間が行う。

## 5. 異常終了の条件

- 前提不足・対象ファイル不明・静的検査未解消の場合は異常終了する（終了コード 1）。
- 標準エラー出力に理由を出力する（例: `blocked: <reason>; need=<next action>; ref=<path>`）。
- agent 自身は登録簿の状態を変更せず、終了コードと標準エラー出力で runner に結果を返す。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
