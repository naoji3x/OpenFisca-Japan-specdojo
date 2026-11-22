---
specdojo:
  id: prj-0001:xep-pjr-zbg0-20261122t130146z-73f6cc0e
  type: exec-plan
  rulebook: none
  task_id: PJR-ZBG0
  name: "テストを足すときに viewpoints.yaml で直すことを、開発ドキュメントに書く"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
---

# Edit Plan: PJR-ZBG0 テストを足すときに viewpoints.yaml で直すことを、開発ドキュメントに書く

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-ZBG0「テストを足すときに viewpoints.yaml で直すことを、開発ドキュメントに書く」に対応する。

フロントエンドのテストを足す・名前を変える・消すときに、タグと viewpoints.yaml のどこを直す必要があり、直さないとどうなるかを `docs/dev\_note.md` に短く書く（区切り 6）

## 2. 対象項目

- `id`: PJR-ZBG0
- `type`: todo
- `priority`: medium
- `owner`: _TODO_
- `due`: _TODO_
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-zbg0-test-report-maintenance-guide.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-ZBG0/pjr-zbg0-20261122T130146Z-73f6cc0e/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の指摘（2026-11-22）: 今後テストを足すと `viewpoints.yaml` も直さないといけないので大変ではないか。
- naoji の判断（2026-11-22）: specdojo-orchestrator の推奨を採る。区切り 6 の PR（push の前）に、テストを足すときの手順を `docs/dev_note.md` に短く書いて入れる（案 A）。新しいファイルの `bindings` を import から推す改善は PJR-EXR4 に分ける（案 B）。ファイルごとの説明をテストのファイルに置く案（案 C）は、区切り 6 の PR で上流の意見を聞いてから決める。担当と期限は未定（naoji に確かめる）。
- specdojo-orchestrator が `openfisca-japan:tools/test_report/README.md` と `report.py` の `check_definitions` を読んで整理した事実（2026-11-22、`feature/frontend-test-report` の `13f419f`。executor が確かめ直す）:
  - 既にあるファイルにテストを足すときは、テストにタグ（`{ tags: ['input:empty'] }`、Playwright は `@` 付き、story は `tags`）を書けば YAML は直さなくてよい。`classification_rules` で名前の規則で分類しているファイルは、規則に合う名前ならタグも要らない。タグも規則もなければ「未分類」に出るが、エラーにはならない。
  - 新しいテストのファイルを足すときは、確認ケースを埋めるために `bindings` にファイルと対象を書く。書かなくてもテストは数えられ、説明のないファイルとして挙がるが、エラーにはならない。`test_descriptions` は任意。
  - 新しい観点・条件を使うときは `viewpoints` に足し、`python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を生成し直す。足さないと、知らないタグとして生成がエラーになる。
  - テストのファイルの名前を変える・消すときは、`bindings`・`classification_rules`・`test_descriptions` などの古いパスを直す。直さないと、古いパスとして生成がエラーになる。
  - 機能ごとの文書（`docs/frontend_test_note.md`）に載せるときは `features` と `test_descriptions` を書いて `--write-test-note` で生成し直す。説明があるのに機能に属さないファイルは、生成がエラーになる。
  - 上流の CI はレポートを流さないため、YAML を直し忘れても PR は止まらない。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。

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
