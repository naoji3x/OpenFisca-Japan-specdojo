---
specdojo:
  id: prj-0001:xep-pjr-8ses-20261201t144504z-d24b49db
  type: exec-plan
  rulebook: none
  task_id: PJR-8SES
  name: "PR #517 のレビューを受けて、テストのレポートの README の遷移の記録の対象の書き方を直す"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-8SES PR #517 のレビューを受けて、テストのレポートの README の遷移の記録の対象の書き方を直す

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-8SES「PR #517 のレビューを受けて、テストのレポートの README の遷移の記録の対象の書き方を直す」に対応する。

`tools/test\_report/README.md` で、遷移の記録の対象の正本を `trace\_files.mjs` の traceTestFiles と言い切り、README に書き写した今のファイルの一覧を消す

## 2. 対象項目

- `id`: PJR-8SES
- `type`: todo
- `priority`: high
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-8ses-test-report-readme-trace-files-517.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-8SES/pjr-8ses-20261201T144504Z-d24b49db/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 区切り 6.5 の PR #517 に、Syuparn さんからコメント 11 件をいただいた（2026-11-30、どれも COMMENTED）。10 件はコードの読み解きのメモで、直す依頼ではない。
- 直す依頼は 1 件: `openfisca-japan:tools/test_report/README.md` の 389 行目の「正本は `trace_files.mjs` の `traceTestFiles`（今は `src/state/progress.test.ts`・`src/state/questionState.model.test.ts`・`src/state/questionState.test.ts`）」について、括弧の中の一覧があると正本がどちらか読み違えやすく、ファイルを足したときに README と実装がずれる。「正本は `trace_files.mjs` の `traceTestFiles` で指定されているファイル一覧」と書くとよい、という提案（<https://github.com/project-inclusive/OpenFisca-Japan/pull/517>）。
- naoji の判断（2026-12-01）: 指摘のとおり直す。
- 同じように一覧を書き写している文書は、ほかにない（`.agents/skills/frontend-test/SKILL.md` の 2 か所は `traceTestFiles` を指すだけ。2026-12-01 に specdojo-orchestrator が `grep` で確かめた）。
- executor の sandbox では、プロダクトのリポジトリで python・npm を流せないことがある。流せなかった検査は流せなかったと書く。統合のあとに specdojo-orchestrator が流す。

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
