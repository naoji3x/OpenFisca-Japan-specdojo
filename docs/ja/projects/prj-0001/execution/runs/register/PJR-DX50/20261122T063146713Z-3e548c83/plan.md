---
specdojo:
  id: prj-0001:xep-pjr-dx50-20261122t063146z-f00471e8
  type: exec-plan
  rulebook: none
  task_id: PJR-DX50
  name: "フロントエンドのテストで何を保証しているかを、機能ごとに docs/test\\_note.md にまとめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-DX50 フロントエンドのテストで何を保証しているかを、機能ごとに `docs/test\_note.md` にまとめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-DX50「フロントエンドのテストで何を保証しているかを、機能ごとに `docs/test\_note.md` にまとめる」に対応する。

テストの層と役割、機能ごとに保証していること、保証していないこと、レポートの読み方をまとめる。機能ごとの表は `viewpoints.yaml` から生成して差し込む

## 2. 対象項目

- `id`: PJR-DX50
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md`
- `result`: `docs/ja/projects/prj-0001/execution/exec/results/pjr-dx50-20261122T063146Z-f00471e8-result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の指摘（2026-11-22）: `make test-report` の出力だけでは、どのテストで何を保証しているかが分かりにくい。機能ごとに保証していることを人が読める文書にまとめたい。
- 今ある情報: テストの流し方は `openfisca-japan:docs/dev_note.md` の「フロントエンド」の節にある。ファイルごとの「確かめていること」「確かめていないこと」は `openfisca-japan:tools/test_report/viewpoints.yaml` の `test_descriptions`、段階ごとの受け持ちは `responsibilities` にある。レポートは `tmp/test-report/frontend.md` に生成される（生成物）。
- 作り方は naoji の判断（2026-11-22、案 C）: 方針・層と役割・保証していないこと・レポートの読み方は人が書き、機能ごとの表は `responsibilities` と `test_descriptions` から生成して、文書の決めた区間（目印のコメントの間）に差し込む。説明の正本は `viewpoints.yaml` のまま、二重に書かない。区切り 6 に入れる。難しさは hard。
- `openfisca-japan:docs/` は `jekyll-gh-pages.yml` でドキュメントサイトとして公開される。`openfisca-japan:docs/index.md` に開発ドキュメントへの案内がある。
- 文書の構成の案（specdojo-orchestrator、2026-11-22）: 1. テストの層と役割（単体・story と Browser Mode・E2E・見た目の比較）、2. 機能ごとに保証していること（質問の流れ・入力欄・結果と窓口・共有・エラーの画面・互換など。生成する）、3. 保証していないこと・既知の制約（E2E は API をモックし本物のバックエンドとつながない、網羅率の閾値はない、`it.fails` で残している不具合など）、4. レポートの読み方（`make test-report` の出し方、空きの扱い）、5. 流し方（`dev_note.md` への案内だけ）。
- 区切り 6 の `openfisca-japan:feature/frontend-test-report`（`bcd50c0`）で、`make test-report` は 1,248 件・対象 153、未分類 0 件、`python -m pytest tools/test_report` は 30 件が通る（2026-11-22、specdojo-orchestrator）。
- 担当は DEV、期限は 2026-11-30（naoji が決めた）。統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor の想定。
- PJR-YWDR・BPCC では、opus-executor がプロダクトの worktree で `make`・`python`・`npm` を承認待ちで実行できず、個票の書き込みも拒まれた（PJR-0P7B）。実行できなかったコマンドは、報告に書けば specdojo-orchestrator が worktree で流す。
- 1 回目の run（2026-11-22、opus-executor、`2c99181`）のあと、naoji の指摘: 「機能」が、テストの機能なのか本番（アプリ）の機能なのか分からない。結論として、何が保証されていないかが分からない。
- specdojo-orchestrator の見立て: 9 つの見出しのうち、質問の流れ・入力欄・計算の送信・結果と窓口・共有・画面の移動とエラーはアプリの機能、画面幅と端末・通しの操作・見た目はテストの観点で、2 種類が混ざっている。`features` もテストのファイルをまとめただけである。「保証していないこと・既知の制約」はテストの作り方の制約の列挙で、「テストが通っても本番で起こりうること」になっていない。
- naoji の判断（2026-11-22、案 A）: この項目を `review` のまま、下の「2 回目の完了条件」を足して流し直す。生成の仕組み（`--write-test-note`・目印のコメント・pytest）は使い続ける。
- 2 回目の run（2026-11-22、`39eefcb`。naoji が commit のタイトルの `\_` を直して `36f2c01`・`31812b8` になった）のあと、naoji の指摘: 生成の区間がどこからどこまでかが分かりにくい。目印は HTML のコメント（`<!-- test-report:features:begin -->`・`end`）だけで、プレビューでは見えない。naoji の判断（2026-11-22、案 A）: 3 回目の完了条件を足して、`review` のまま流し直す。

## 3. 進め方

1. 個票（存在する場合）を読み、目的・完了条件・制約を把握する。登録簿の一覧は大きいため読まない。
2. 個票に完了条件がある場合はそれを作業の基準にする。無い場合はタイトルと説明から完了条件の仮説を立て、記録する。pipeline では個票の対応結果と executor の報告の `handoff` に書き、result を直接書ける実行形式では result に明記する。
3. 関連する成果物・設計書・実装を確認し、対象ファイルを特定して変更する。
4. 個票が存在する場合は、個票の作業内容・対応結果セクションを実施内容で更新する。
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

## 共通: 記法・成果物規約

作業を始める前に、共通の規約の詳細 `node_modules/specdojo/docs/ja/specdojo/exec-templates/xep-common-conventions-template.md` を読み、その内容に従う。次の箇条書きは、そのうち守らないと失敗に直結する要点である。

- result（review plan の場合は review result）への記入は、タスク完了に必須の作業である。成果物の編集とは別に、最後に必ず実施する。
- 終了コード 0 で完了する前に、result の必須セクションをすべて実際の内容で埋め、プレースホルダ（_TODO_ など）や未記入のセクションを残さない。
- 文書へのリンクは、対象文書が既に存在する場合は `[[id|title]]` 形式で記載する（`id` は project 修飾 doc id）。
- リンクを表（テーブル）のセル内に置く場合は、区切りの `|` を `[[id\|title]]` のようにエスケープする。エスケープしないと列がずれて表が壊れ、prettier 整形でセルが分割されて固定化される。
- まだ存在しない文書を参照する場合は、`[[...]]` ではなく `` `id` `` または `` `filename` `` のようにバッククォートで仮置きする。
- Markdown の自由記述では、`_` を含む識別子・フィールド名（例: `depends_on`）を必ずインラインコードで囲む。result に描画される executor evidence や reporter の自由記述も同じ記法にする。
- 成果物 frontmatter の `status` を `ready` に変更しない。`ready` への昇格は人間のみが行うため、`draft` のまま据え置く（exec のコミット時ガードでも昇格はブロックされる）。
- ファイルの読み取り・書き込み・編集は、作業ディレクトリ（カレントディレクトリ）からの相対パスで指定する。絶対パスを自分で組み立てたり、作業ディレクトリ名を推測して指定したりしない（作業ディレクトリ名の取り違えは外部パス扱いになり拒否される）。
- 検査を実行する前に、リポジトリの `package.json`、`.specdojo/specdojo.config.json`、hook 設定（`lefthook.yml` など）を読み、本共通規約の詳細にある検査表の適用条件で、実行する検査を決める。
- 適用条件を満たさない検査は実行せず、executor evidence の validations に `not_applicable` と非適用の理由を `reason` へ記録する。適用される検査が 1 つもない場合も同じく、該当する検査ごとに `not_applicable` と理由を記録する。
- `not_run` は、適用される検査を実行できたのに実行しなかった場合だけに使う。runner は `not_run` を検証失敗として扱い、タスクを先へ進めない。
- `pipeline.parent_validations` に設定された検査は executor evidence の validations に含めなくてよい。executor が同じ検査を `not_run` または `not_applicable` として含めても、同じリポジトリで実行した親 runner の結果を正とする。
