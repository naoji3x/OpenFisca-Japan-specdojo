---
specdojo:
  id: prj-0001:xep-pjr-93ng-20261123t013406z-481a9675
  type: exec-plan
  rulebook: none
  task_id: PJR-93NG
  name: "フロントエンドの結果だけが変わったときに、制度の一覧が更新されないことがあるかを調べる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-93NG フロントエンドの結果だけが変わったときに、制度の一覧が更新されないことがあるかを調べる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-93NG「フロントエンドの結果だけが変わったときに、制度の一覧が更新されないことがあるかを調べる」に対応する。

applicable.tsx の制度の一覧を作る useEffect は、無限ループを避けるため依存を result だけにしている。フロントエンドの結果だけが変わる場面が実際に起き、一覧が古いまま残るのか、依存を足すと本当に無限ループになるのかを調べ、it.fails のテストの扱いを決める。

## 2. 対象項目

- `id`: PJR-93NG
- `type`: issue
- `priority`: low
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-93ng-frontend-applicable-refresh.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-93NG/pjr-93ng-20261123T013406Z-481a9675/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- PJR-R4TH の executor（sol-executor、2026-11-15）は、「`Applicable` は `frontendHouseholdResult` も受け取るが、一覧を更新する `useEffect` の依存が `result` だけのため、フロントエンドの結果だけが変わっても表示が更新されない」として、`dashboard/src/components/result/applicable.browser.test.tsx` の「refreshes programs when only the frontend calculation changes」を `it.fails` にした。
- `applicable.tsx` の該当の `useEffect` には、元の作者のコメント「NOTE: frontendHouseholdResultを指定するとuseEffectが無限ループするためresultのみ指定」があり、依存を `result` だけにしたのは意図した選択である。
- orchestrator が一時的に依存に `frontendHouseholdResult` を足すと、テストの中では無限ループにならず、この `it.fails` は「失敗しなくなった」と知らせ、ほかの 12 件は通った（2026-11-15）。テストでは結果に同じものを渡している。
- 実際のアプリでは、`frontendHouseholdResult` は Recoil の状態（`result.tsx` の `frontendHousehold`）から渡され、共有 URL から開いたときは状態をあとから入れ直している（`result.tsx` の 109 行目付近）。PJR-NPC4 の古い形式の共有 URL の story では、フロントエンドの制度も正しく表示された。
- naoji の判断（2026-11-15、案 A）: 要調査の issue とし、`it.fails` は調べた結果に合わせて残すか消す。担当は DEV、期限は 2026-11-30。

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
