---
specdojo:
  id: prj-0001:pjr-dx50-frontend-test-note
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-22T04:43:16Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-67TM
  commit_type: docs
---

# PJR-DX50 フロントエンドのテストで何を保証しているかを、機能ごとに docs/test_note.md にまとめる

## 1. 概要

テストの層と役割、機能ごとに保証していること、保証していないこと、レポートの読み方をまとめる。機能ごとの表は `viewpoints.yaml` から生成して差し込む

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の指摘（2026-11-22）: `make test-report` の出力だけでは、どのテストで何を保証しているかが分かりにくい。機能ごとに保証していることを人が読める文書にまとめたい。
- 今ある情報: テストの流し方は `openfisca-japan:docs/dev_note.md` の「フロントエンド」の節にある。ファイルごとの「確かめていること」「確かめていないこと」は `openfisca-japan:tools/test_report/viewpoints.yaml` の `test_descriptions`、段階ごとの受け持ちは `responsibilities` にある。レポートは `tmp/test-report/frontend.md` に生成される（生成物）。
- 作り方は naoji の判断（2026-11-22、案 C）: 方針・層と役割・保証していないこと・レポートの読み方は人が書き、機能ごとの表は `responsibilities` と `test_descriptions` から生成して、文書の決めた区間（目印のコメントの間）に差し込む。説明の正本は `viewpoints.yaml` のまま、二重に書かない。区切り 6 に入れる。難しさは hard。
- `openfisca-japan:docs/` は `jekyll-gh-pages.yml` でドキュメントサイトとして公開される。`openfisca-japan:docs/index.md` に開発ドキュメントへの案内がある。
- 文書の構成の案（specdojo-orchestrator、2026-11-22）: 1. テストの層と役割（単体・story と Browser Mode・E2E・見た目の比較）、2. 機能ごとに保証していること（質問の流れ・入力欄・結果と窓口・共有・エラーの画面・互換など。生成する）、3. 保証していないこと・既知の制約（E2E は API をモックし本物のバックエンドとつながない、網羅率の閾値はない、`it.fails` で残している不具合など）、4. レポートの読み方（`make test-report` の出し方、空きの扱い）、5. 流し方（`dev_note.md` への案内だけ）。
- 区切り 6 の `openfisca-japan:feature/frontend-test-report`（`bcd50c0`）で、`make test-report` は 1,248 件・対象 153、未分類 0 件、`python -m pytest tools/test_report` は 30 件が通る（2026-11-22、specdojo-orchestrator）。
- 担当は DEV、期限は 2026-11-30（naoji が決めた）。統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor の想定。
- PJR-YWDR・BPCC では、opus-executor がプロダクトの worktree で `make`・`python`・`npm` を承認待ちで実行できず、個票の書き込みも拒まれた（PJR-0P7B）。実行できなかったコマンドは、報告に書けば specdojo-orchestrator が worktree で流す。

## 3. 完了条件

- `openfisca-japan:docs/test_note.md` を足す。上の構成の 1〜5 を含み、既存の `docs/` の文体（である調）に合わせる。機能の分け方は executor が決め、理由を対応結果に書く。
- 2 の機能ごとの表は、`openfisca-japan:tools/test_report/` の道具で `viewpoints.yaml` から生成し、`test_note.md` の目印のコメントの間だけを書き換える。機能と、層・ファイル・確かめていること・確かめていないことを対応づける。機能の分け方を YAML に足す場合は、既存の `responsibilities`・`test_descriptions` と二重にならない形にする。生成のコマンドを README と `test_note.md` に書く。
- 生成の区間が `viewpoints.yaml` と食い違っていないこと（生成し直して差がないこと）を、`python -m pytest tools/test_report` のテストで確かめる。
- 3 の「保証していないこと」は、テストのファイルと `viewpoints.yaml` の `exclusions`・`test_descriptions` から事実を拾い、推測で書かない。
- `openfisca-japan:docs/dev_note.md` の「フロントエンド」の節と `docs/index.md` から `test_note.md` へ案内する。流し方の説明は `dev_note.md` に残し、`test_note.md` には書かない（案内だけ）。
- `make test-report` で未分類 0 件のまま、`python -m pytest tools/test_report` がすべて通る。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。
- 実行できなかったコマンドがあれば、コマンドと理由を報告に書く。
- 変えるのは `openfisca-japan:docs/test_note.md`（新規）・`docs/dev_note.md`・`docs/index.md`・`tools/test_report/`。テストとアプリのコードは変えない。上流の文書とコードに登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                               | 担当 | 状態 | メモ |
| --- | -------------------------------------------------- | ---- | ---- | ---- |
| 1   | 機能の分け方を決め、生成の仕組みを足す             | DEV  | open | -    |
| 2   | `test_note.md` を書き、生成の区間を差し込む        | DEV  | open | -    |
| 3   | `dev_note.md`・`index.md` から案内する             | DEV  | open | -    |
| 4   | 生成の食い違いを確かめる pytest を足し、検査を流す | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 関連: [[prj-0001:pjr-bpcc-frontend-test-report-classify|PJR-BPCC]]（テストの分類と説明）、[[prj-0001:pjr-ssbd-frontend-test-report-csv|PJR-SSBD]]（CSV の出力。この項目の後に流す）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
