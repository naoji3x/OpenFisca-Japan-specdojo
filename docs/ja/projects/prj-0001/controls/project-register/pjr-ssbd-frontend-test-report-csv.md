---
specdojo:
  id: prj-0001:pjr-ssbd-frontend-test-report-csv
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T04:43:18Z"
  due_on: "2026-11-30"
  block_reason: "integrate failed: project: git commit failed: markdownlint: docs/ja/projects/prj-0001/controls/project-register/pjr-ssbd-frontend-test-report-csv.md:62:152 error MD038/no-space-in-code Spaces inside c…"
  derived_from:
    - PJR-67TM
  depends_on:
    - PJR-DX50
  commit_type: feat
---

# PJR-SSBD テストのレポートの道具で、テストの一覧を CSV でも出す

## 1. 概要

`report.py` に、テスト 1 件を 1 行にした CSV の出力を足し、表計算のソフトで絞り込めるようにする

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の提案（2026-11-22）: テストのレポートは CSV のほうがよいのではないか。specdojo-orchestrator の案を naoji が採った: `frontend.md` は形の違う表と説明の文を含むので残し、テスト 1 件を 1 行にした CSV を足して、表計算のソフトで絞り込めるようにする。区切り 6 に入れる。難しさは medium。
- 今の `openfisca-japan:tools/test_report/report.py` の出力は `--output`（既定は `tmp/test-report/frontend.md`）だけで、CSV や JSON の出力はない。保存している JSON は、テストの一覧の取得の結果（`*.list.json`）と、人が採る実行の結果（`*.results.json`）だけ。
- PJR-DX50（`docs/test_note.md`）も `report.py` と `viewpoints.yaml` を触るので、統合で衝突しないよう DX50 の後に流す。
- 区切り 6 の `openfisca-japan:feature/frontend-test-report`（`bcd50c0`）で、`make test-report` は 1,248 件・対象 153、未分類 0 件、`python -m pytest tools/test_report` は 30 件が通る（2026-11-22、specdojo-orchestrator）。
- 担当は DEV、期限は 2026-11-30（naoji が決めた）。統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor の想定。
- PJR-YWDR・BPCC では、opus-executor がプロダクトの worktree で `make`・`python`・`npm` を承認待ちで実行できず、個票の書き込みも拒まれた（PJR-0P7B）。実行できなかったコマンドは、報告に書けば specdojo-orchestrator が worktree で流す。

## 3. 完了条件

- `report.py` に、テスト 1 件を 1 行にした CSV の出力を足す。出力先は `tmp/test-report/tests.csv` を既定にし、引数で変えられるようにする。`make test-report` で Markdown と一緒に出る。
- 列は少なくとも、段階・ファイル・テストの名前（`describe` を含む）・project・観点・条件（タグと規則の和集合）・対象・実行の結果（結果がなければ空、または「未実行」）を含む。列の名前と順番は executor が決め、README に書く。
- 1,248 件（今の一覧）が 1 行ずつ出る。値に `,`・改行・`"` があっても崩れない（標準の CSV の書き出しを使う）。Excel で開いても日本語が文字化けしないように、文字コード（UTF-8 の BOM の有無）を executor が決め、理由を対応結果に書く。
- CSV の出力に pytest を足す（件数、列、引用符の扱い、結果がないとき）。`python -m pytest tools/test_report` がすべて通り、`make test-report` の Markdown の出力は変わらない。
- `openfisca-japan:tools/test_report/README.md` に、CSV の出し方・列・使い方を書く。PJR-DX50 の `docs/test_note.md` の「レポートの読み方」にも CSV を足す。
- 実行できなかったコマンドがあれば、コマンドと理由を報告に書く。
- 変えるのは `openfisca-japan:tools/test_report/` と `docs/test_note.md` だけ。`Makefile` を変える場合は、変える理由を対応結果に書く。テストとアプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                            | 担当 | 状態 | メモ |
| --- | ------------------------------- | ---- | ---- | ---- |
| 1   | CSV の出力を足す                | DEV  | open | -    |
| 2   | pytest を足す                   | DEV  | open | -    |
| 3   | README と `test_note.md` に書く | DEV  | open | -    |
| 4   | 検査を流す                      | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 先行: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
