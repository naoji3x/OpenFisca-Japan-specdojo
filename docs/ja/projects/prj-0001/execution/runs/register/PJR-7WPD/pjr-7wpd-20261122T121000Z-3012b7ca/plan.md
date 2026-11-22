---
specdojo:
  id: prj-0001:xep-pjr-7wpd-20261122t121000z-3012b7ca
  type: exec-plan
  rulebook: none
  task_id: PJR-7WPD
  name: "テストの文書を frontend\\_test\\_note.md に改め、全体の状況と残りを書いた test\\_note.md を置く"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-7WPD テストの文書を `frontend\_test\_note.md` に改め、全体の状況と残りを書いた `test\_note.md` を置く

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-7WPD「テストの文書を `frontend\_test\_note.md` に改め、全体の状況と残りを書いた `test\_note.md` を置く」に対応する。

フロントエンドのテストの文書を `docs/frontend\_test\_note.md` に改名し、バックエンド・フロントエンド・道具・契約テストの今の状況と残っていることを書いた全体の入口 `docs/test\_note.md` を新しく置く（区切り 6）

## 2. 対象項目

- `id`: PJR-7WPD
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-7wpd-test-note-overview.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-7WPD/pjr-7wpd-20261122T121000Z-3012b7ca/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の指摘（2026-11-22）: `docs/test_note.md` はフロントエンドのテストを書いているので `frontend_test_note.md` にしたほうがよい。`test_note.md` にはバックエンドと契約テストも含め、全部のテストを網羅した記載が要る。さらに、バックエンドがどこまで実装されていて何が残りか、契約テストの何が残っているかなど、現状と今後を書く。
- naoji の判断（2026-11-22）: specdojo-orchestrator の推奨を採る。区切り 6 で改名し、全体の入口として `test_note.md` を新しく置く。「今後」は予定や期限ではなく、残っていること（事実としての空き）として書く。バックエンドの数は、数え方のコマンドと時点を添えて手で書き、変数ごとの一覧の道具化と、何を保証しているかの中身は PJR-GE4R に分ける。担当は DEV、期限は 2026-11-30、難しさは medium。
- 今の状態（2026-11-22、`openfisca-japan:feature/frontend-test-report` の `4ae1587`、specdojo-orchestrator が確かめた）:
  - `test_note` を参照するファイルは、`openfisca-japan:docs/dev_note.md`・`docs/index.md`・`tools/test_report/README.md`・`report.py`（`--test-note` の既定のパスと `frontend.md` の案内の文）・`test_report.py`・`viewpoints.schema.json`・`viewpoints.yaml`（`git grep -l test_note`）。
  - バックエンド: `openfisca-japan:openfisca_japan/tests/` に YAML（`*.yaml`・`*.yml`）のテストが 95 ファイルある（`generated/` を含む）。`make test`（`openfisca test`）で流れ、CI は `.github/workflows/test_backend.yml`（`make build`・`make check-style`・`make test`・`make check-docs`）。`openfisca_japan/variables/` の `class …(Variable)` は 301 個で、テストの YAML に名前が出てくるのは 234 個（名前の部分一致による粗い数え方。入力に使うだけのものも数えている）。`docs/dev_note.md` に流し方はあるが、何を保証しているかの記載はない。
  - フロントエンド: 単体 1,087・コンポーネント 136・E2E 25 の 1,248 件。CI は `.github/workflows/test_frontend.yml`。保証の中身は今の `docs/test_note.md`。
  - 道具: `tools/make_docs/test_make_docs.py` と `tools/test_report/test_report.py`（56 件）の pytest がある。`Makefile` と CI に `pytest` はない。
  - 契約テスト（フロントエンドが送る世帯の JSON・モックの応答と、本物の API・`/spec` の突き合わせ）はない。今の `docs/test_note.md` の「保証していないこと」に「ない」と書いてある。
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

## 再開の指示（2026-11-22T12:16:32.887Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- 2 回目の文書の書き換えは済んでいる。executor の環境で流せなかった検証は specdojo-orchestrator が流してすべて通った（個票の「2 回目の specdojo-orchestrator の確かめ」）。文書と個票を確かめ、追加の変更が要らなければ変えずに complete として報告する。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
