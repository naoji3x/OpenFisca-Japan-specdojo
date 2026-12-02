---
specdojo:
  id: prj-0001:xep-pjr-kzf3-20261202t115403z-8b238264
  type: exec-plan
  rulebook: none
  task_id: PJR-KZF3
  name: "結果のあとにブラウザーで戻ったときとモードを選び直したときに、答え直せるようにする"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-KZF3 結果のあとにブラウザーで戻ったときとモードを選び直したときに、答え直せるようにする

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-KZF3「結果のあとにブラウザーで戻ったときとモードを選び直したときに、答え直せるようにする」に対応する。

結果の画面からブラウザーで戻ると答え直せない不具合と、結果のあとにトップから同じモードを選ぶと前の結果に戻される不具合を、両方の調査の案 A で 1 つの変更として直す

## 2. 対象項目

- `id`: PJR-KZF3
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-kzf3-frontend-result-back-restart-fix.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-KZF3/pjr-kzf3-20261202T115403Z-8b238264/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の判断（2026-12-02）: PJR-J6W1（結果の画面からブラウザーで戻ると答え直せない）と PJR-W014（結果のあとにトップから同じモードを選ぶと前の結果に戻される）を、1 つの変更で、両方の対応結果の案 A で直す。直す時期は区切り 6.5 のすぐあとで、区切り 6.6 とは別の小さな PR にする。
- naoji の判断（2026-12-02）: 結果のあとにモードを選び直したとき、前の回の答えは消さずに残す（質問の途中でモードを選び直すときの今の動きと同じ）。
- 原因と行の位置は、PJR-J6W1 と PJR-W014 の対応結果の「原因」と「直し方の案」にある。状態の機械は App で 1 つだけ作られ、結果の状態は `back` だけを受け付ける。質問の画面の effect は、状態が結果なら、結果へ移ったときだけでなく開き直したときにも結果の画面へ移す。
- プロダクトのリポジトリの統合先は、`develop`（上流の #517 の merge `c08192c`）から 2026-12-02 に切ったこの項目用のブランチである。
- executor はサンドボックスで、プロダクトのリポジトリの npm・node・make・git や、ブラウザーを流せないことがある。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。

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
