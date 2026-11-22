---
specdojo:
  id: prj-0001:xep-pjr-12ht-20261122t084726z-2e9d7f6d
  type: exec-plan
  rulebook: none
  task_id: PJR-12HT
  name: "テストのレポートの Markdown をサマリーと集計だけにし、詳細を CSV に分ける"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-12HT テストのレポートの Markdown をサマリーと集計だけにし、詳細を CSV に分ける

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-12HT「テストのレポートの Markdown をサマリーと集計だけにし、詳細を CSV に分ける」に対応する。

`frontend.md`（1,380 行）の詳細のうち、観点×条件・状態機械の分かれ道・網羅率・空きを、種類ごとの CSV に出し、Markdown は件数の集計と CSV の案内だけにする

## 2. 対象項目

- `id`: PJR-12HT
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-12ht-frontend-test-report-summary.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-12HT/pjr-12ht-20261122T084726Z-2e9d7f6d/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の提案（2026-11-22）: `frontend.md` はサマリーと集計だけにして、詳細は CSV で確かめればよいのではないか。naoji の判断（案 A）で、区切り 6 に入れる。人が最初に読む文書は `docs/test_note.md`（PJR-DX50）にある。
- 今の `openfisca-japan:tmp/test-report/frontend.md`（`feature/frontend-test-report` の `cf569f3`、2026-11-22）は 1,380 行。節の行数は、テストの構成 37・概要 14・観点×条件 460・テストの状況 410（うち状態機械の分かれ道 402）・網羅率 139（unit 67・ui 67）・不足しているテスト 155（うち理由のない空きのます 123 件の一覧 125）・対象の抽出根拠 156。
- CSV は、テスト 1 件を 1 行にした `tmp/test-report/tests.csv`（PJR-SSBD、UTF-8 の BOM 付き、1,248 行）だけがある。観点×条件・状態機械・網羅率・空きはテスト 1 件ごとの情報ではないので、`tests.csv` では受け止められない。
- specdojo-orchestrator の案: 詳細の種類ごとに CSV を分ける（例: 対象×観点×条件のます、状態機械の遷移、ファイルごとの網羅率、対象の抽出根拠）。Markdown には、件数の集計と、それぞれの CSV の絞り方の例を残す（100〜150 行の見込み）。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor。担当は DEV、期限は 2026-11-30（naoji が決めた）。
- 1 回目の run（2026-11-22、opus-executor、`b583aa6`）のあと、naoji の指摘: `frontend.md` の最初の「テストの構成」の表が長い。集計を最初に置き、表は折りたたみでよいのではないか。naoji の判断（2026-11-22）で、specdojo-orchestrator の推奨を採り、この項目を開き直して 2 回目の完了条件を足す。PJR-SYK3（`report.py`・README を触る）の後に流す。
- 今の冒頭: 「テストの構成」の表（25 ファイル × 7 列。「確かめていること」「確かめていないこと」の 2 列は 1 行が長い）がいちばん上にあり、件数の「概要」はその後に来る。2 つの列は `docs/test_note.md` の表と同じ `test_descriptions` から作っている。
- 2 回目の run（2026-11-22、`f330c8f`）のあと、naoji の質問: 集計の「状態機械の遷移」が「通過 0 / 330（判定不能 330）」になるのはなぜか。specdojo-orchestrator の確かめ: 遷移の通過は、`tools/test_report/trace.config.mjs` で unit を流したときだけ `tmp/test-report/transitions.trace.json` に記録され、README の「実行結果と網羅率の追加」の手順はふつうの設定で unit を流すため、記録がなく全部が判定不能になる。trace の設定で流すと、unit は同じ 1,087 件がすべて通り、集計は「通過 269 / 330（未通過 61・判定不能 0）」になった。naoji の判断（2026-11-22）: 3 回目の条件として、はじめから trace の設定で流す形にする。
- 3 回目の run（2026-11-22、`1cd3cb7`）のあと、naoji の指摘: `frontend.md` の文がテストの内容を報告する文章になっていない。たとえば「集計」の最初の文「一覧はテスト本体を実行せず収集する」は、注記に書く作り方の説明を最初に書いている。specdojo-orchestrator の確かめ: 「テストの状況」「状態機械の分かれ道」「網羅率」「対象の抽出根拠」も、最初の文が作り方・数え方・読み方の注意で、結論（何件か・通ったか・何が残っているか）が文になっていない。naoji の判断（2026-11-22）: 4 回目の条件として、報告の文章に書き直す。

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
