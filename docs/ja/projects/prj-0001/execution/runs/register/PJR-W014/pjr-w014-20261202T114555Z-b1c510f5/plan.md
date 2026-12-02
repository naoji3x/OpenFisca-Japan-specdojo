---
specdojo:
  id: prj-0001:xep-pjr-w014-20261202t114555z-b1c510f5
  type: exec-plan
  rulebook: none
  task_id: PJR-W014
  name: "結果のあとにトップから同じモードを選ぶと、前の結果に戻される"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-W014 結果のあとにトップから同じモードを選ぶと、前の結果に戻される

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-W014「結果のあとにトップから同じモードを選ぶと、前の結果に戻される」に対応する。

結果のあとにトップへ戻って同じ見積もりモードを選んでも、質問の状態の機械が結果の状態で reset を受け付けず、前の結果へ戻される。App.tsx の「ホームボタンを押したらリセットする」の TODO と同じ問題。appFlow.browser.test.tsx の it.fails で失敗を確かめた

## 2. 対象項目

- `id`: PJR-W014
- `type`: issue
- `priority`: medium
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-w014-frontend-restart-after-result.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-W014/pjr-w014-20261202T114555Z-b1c510f5/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の判断（2026-12-02）: この項目では原因を調べるところまでとし、プロダクトのコードは直さない。直す時期は、調べた結果をもとに naoji が決める。
- この項目はプロダクトのコードを変えないため、区切り 6.6 のブランチとは別に、プロダクトのリポジトリの `develop`（上流の #517 の merge `c08192c`）を統合先にして流す。この不具合を残した `it.fails` は、画面の操作で流れを確かめる Browser Mode のテストのファイルにある。
- PJR-J6W1 も、結果の状態で状態の機械が戻るや reset を受け付けないことに見える不具合で、同じ時期に別の実行で調べる。原因が同じかどうかは、この項目でも確かめる。
- executor はサンドボックスでブラウザーや開発サーバーを起動できないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。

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

## 変更範囲による実行待ち

- 2026-12-02T11:41:33.176Z: `PJR-W014` は `PJR-J6W1` の統合を待った。重複: `project:it.fails <> project:it.fails`。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
