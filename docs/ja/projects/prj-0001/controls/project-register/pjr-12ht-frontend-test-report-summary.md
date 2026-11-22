---
specdojo:
  id: prj-0001:pjr-12ht-frontend-test-report-summary
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: medium
  registered_at: "2026-11-22T07:06:45Z"
  derived_from:
    - PJR-SSBD
  commit_type: feat
---

# PJR-12HT テストのレポートの Markdown をサマリーと集計だけにし、詳細を CSV に分ける

## 1. 概要

`frontend.md`（1,380 行）の詳細のうち、観点×条件・状態機械の分かれ道・網羅率・空きを、種類ごとの CSV に出し、Markdown は件数の集計と CSV の案内だけにする

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の提案（2026-11-22）: `frontend.md` はサマリーと集計だけにして、詳細は CSV で確かめればよいのではないか。naoji の判断（案 A）で、区切り 6 に入れる。人が最初に読む文書は `docs/test_note.md`（PJR-DX50）にある。
- 今の `openfisca-japan:tmp/test-report/frontend.md`（`feature/frontend-test-report` の `cf569f3`、2026-11-22）は 1,380 行。節の行数は、テストの構成 37・概要 14・観点×条件 460・テストの状況 410（うち状態機械の分かれ道 402）・網羅率 139（unit 67・ui 67）・不足しているテスト 155（うち理由のない空きのます 123 件の一覧 125）・対象の抽出根拠 156。
- CSV は、テスト 1 件を 1 行にした `tmp/test-report/tests.csv`（PJR-SSBD、UTF-8 の BOM 付き、1,248 行）だけがある。観点×条件・状態機械・網羅率・空きはテスト 1 件ごとの情報ではないので、`tests.csv` では受け止められない。
- specdojo-orchestrator の案: 詳細の種類ごとに CSV を分ける（例: 対象×観点×条件のます、状態機械の遷移、ファイルごとの網羅率、対象の抽出根拠）。Markdown には、件数の集計と、それぞれの CSV の絞り方の例を残す（100〜150 行の見込み）。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor。担当と期限は未定。

## 3. 完了条件

- `openfisca-japan:tools/test_report/report.py` が、詳細を種類ごとの CSV に出す。少なくとも、対象×観点×条件のます（対象・観点・条件・状態〔埋まり／空き／対象外〕・埋めたテスト・対象外の理由）、状態機械の遷移（状態・event・分岐・到着先・通過）、ファイルごとの網羅率（ファイル・段階・Statements・Branches・Functions・Lines・対象外）を含む。対象の抽出根拠を CSV にするか Markdown に残すかは executor が決め、理由を対応結果に書く。ファイルの名前・列の名前と順番も executor が決め、README に書く。文字コードと書き出し方は `tests.csv` とそろえる。
- `tmp/test-report/frontend.md` を、サマリーと集計だけにする。少なくとも、段階・project ごとの件数、ファイルごとの構成、観点ごとの「埋まり／空き／対象外」の件数、状態機械の遷移の分母・通過・未通過の件数、網羅率の全体の値と基準を下回ったファイルの数、未分類の件数、出した CSV の一覧とそれぞれの絞り方の例を含む。未分類のテストと、網羅率が未計測・テストが未実行のときの案内は、件数だけにせず Markdown にも出す（すぐ対処が要るため）。
- 今の Markdown の詳細の情報が、どれかの CSV か Markdown に必ず残る（落ちる情報がない）ことを、対応結果に節ごとに書く。
- `python -m pytest tools/test_report` に、CSV ごとの件数・列・空きの数が Markdown の集計と一致することを足し、すべて通る。`make test-report` で未分類 0 件のまま。
- `openfisca-japan:tools/test_report/README.md` と `docs/test_note.md` の「レポートの読み方」を、Markdown と CSV の分担に合わせて直す（`test_note.md` の生成の区間の外。生成の区間を変える場合は `--write-test-note` で作り直す）。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。テストとアプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                    | 担当 | 状態 | メモ |
| --- | --------------------------------------- | ---- | ---- | ---- |
| 1   | 詳細を種類ごとの CSV に出す             | -    | open | -    |
| 2   | Markdown をサマリーと集計にする         | -    | open | -    |
| 3   | pytest と README・`test_note.md` を直す | -    | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-ssbd-frontend-test-report-csv|PJR-SSBD]]（テストの一覧の CSV）
- 関連: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
