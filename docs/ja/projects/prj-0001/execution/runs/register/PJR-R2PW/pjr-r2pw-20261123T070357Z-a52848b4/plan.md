---
specdojo:
  id: prj-0001:xep-pjr-r2pw-20261123t070357z-a52848b4
  type: exec-plan
  rulebook: none
  task_id: PJR-R2PW
  name: "テストのレポートの遷移の数に、状態の機械の道すじのテストの分が入らない"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-R2PW テストのレポートの遷移の数に、状態の機械の道すじのテストの分が入らない

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-R2PW「テストのレポートの遷移の数に、状態の機械の道すじのテストの分が入らない」に対応する。

道すじのテスト（questionState.model.test.ts）は新しく 4 つの遷移を通すと個票に書いたが、make test-report の通過は 269 / 330 のまま変わらない。trace の設定で記録されない理由を調べ、レポートに入るようにするか、入らない理由を文書に書く

## 2. 対象項目

- `id`: PJR-R2PW
- `type`: issue
- `priority`: low
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-r2pw-frontend-test-report-model-transitions.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-R2PW/pjr-r2pw-20261123T070357Z-a52848b4/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- PJR-4K59 の道すじのテスト（`dashboard/src/state/questionState.model.test.ts`）は、xstate/graph の比較で「今の 546 件が通らない 4 つの遷移を通す」と個票に書いた。PJR-XE4E のあとの `make test-report` では、遷移の通過は 330 のうち 269 のままだった（2026-11-23）。
- specdojo-orchestrator の下調べ（2026-11-23、`feature/frontend-flow-tests` の `7f21aa4`）：`dashboard/testReportTrace.mjs` は `xstate` の `createActor` を差し替えて、どのテストファイルでも `@xstate.microstep` を記録する。道すじのテストも `createActor(questionStateMachine, { snapshot })` で遷移を送るため、記録はされている。しかし `afterAll` は、テストファイルが `state/questionState.test.ts` のときだけ `tmp/test-report/transitions.trace.json` を書き、ほかのファイルの記録は捨てる。テストファイルごとに別の worker で流れるため、記録の `Map` はファイルの間で共有されない。
- 記録を採用するかの照合（`fingerprint`）は、`questionState.ts`・`questionDefinition.ts`・`questionState.test.ts` の 3 つだけから作っている（`testReportTrace.mjs` と `tools/test_report/machine_graph.cjs`）。道すじのテストを変えても照合は変わらない。
- PJR-TW7J（重なる 313 件を消す）は、この項目のあとに、消す前と後のレポートの数を比べる。上流の了解は 2026-11-23 に得た。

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
