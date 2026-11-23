---
specdojo:
  id: prj-0001:xep-pjr-4k59-20261123t022005z-150b2987
  type: exec-plan
  rulebook: none
  task_id: PJR-4K59
  name: "質問の状態の機械を、定義から作った道すじで検証する"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-4K59 質問の状態の機械を、定義から作った道すじで検証する

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-4K59「質問の状態の機械を、定義から作った道すじで検証する」に対応する。

xstate/graph で状態の機械の定義から道すじを作り、すべての質問に行けること、どの道すじでも最後まで行けること、戻ったときに答えが残ることを確かめる。今の 546 件は残し、確かめる範囲を比べる。

## 2. 対象項目

- `id`: PJR-4K59
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-4k59-frontend-question-machine-model-tests.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-4K59/pjr-4k59-20261123T022005Z-150b2987/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji との検討（2026-11-03）: `src/state/questionState.test.ts`（546 件）は、XState の資料の基本の書き方（`createActor`・`send`・`getSnapshot()` を確かめる）に沿うが、`skipUntil` などが 1 本の決まった答えの道すじで目的の質問まで進めるため、ほかの答えの道すじを通らない（分かれ道は 10 件）。XState は、状態の機械の定義から道すじを作るモデルベースのテストの道具を `xstate/graph` として本体に持つ（`@xstate/test` は非推奨）。
- プロダクトの依存の XState 5.26（`dashboard/package.json` は `^5.26.0`）に `xstate/graph` があり、`getShortestPaths`・`getSimplePaths`・`getPathsFromEvents`・`getAdjacencyMap`・`toDirectedGraph`・`createTestModel` を使える（orchestrator が npm の登録情報で確かめた）。依存を足す必要はない。
- 状態の機械は `src/state/questionState.ts`（約 1,600 行、`guard` などが約 60 か所）。質問は約 160、モードは 3 つ（くわしく見積もり・かんたん見積もり・災害支援見積もり）。event は答えの値を持つ。
- 今の 546 件は回帰のテストとして残し、置き換えない。置き換えるかどうかは上流の判断で、この項目の比べた結果を相談の材料にする。
- PJR-DT1Q（レポートの手直し）の後に行い、足すテストには `tools/test_report/viewpoints.yaml` の観点が当たるようにする。
- executor はネットワークに出られず、サンドボックスではブラウザーや preview・開発サーバーを起動できないことがある（`listen EPERM`）。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。
- `make check-style` の前提の target `encode-jananese-filename` は `git config --local` を実行するため、Git の設定に触れない指示に従って `make -o encode-jananese-filename check-style` で流してよい。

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
