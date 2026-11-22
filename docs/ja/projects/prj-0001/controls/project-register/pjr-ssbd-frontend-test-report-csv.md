---
specdojo:
  id: prj-0001:pjr-ssbd-frontend-test-report-csv
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T04:43:18Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T06:53:05Z"
  conclusion: テスト 1 件を 1 行にした CSV（UTF-8 の BOM 付き、1,248 行）を make test-report で tmp/test-report/tests.csv に出すようにした。Markdown の出力は変わらない（OpenFisca-Japan cf569f3、feature/frontend-test-report）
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

| No  | 作業                            | 担当 | 状態 | メモ                                      |
| --- | ------------------------------- | ---- | ---- | ----------------------------------------- |
| 1   | CSV の出力を足す                | DEV  | done | `--csv`、既定 `tmp/test-report/tests.csv` |
| 2   | pytest を足す                   | DEV  | done | 37 件が通る                               |
| 3   | README と `test_note.md` に書く | DEV  | done | -                                         |
| 4   | 検査を流す                      | DEV  | done | `flake8`・`ruff` は承認待ちで未実行       |

## 5. 対応結果

- 実施内容（`openfisca-japan:tools/test_report/report.py`）: `--csv`（既定は `tmp/test-report/tests.csv`）を足し、Markdown と同じ実行で、一覧のテスト 1 件を 1 行にした CSV を出すようにした。`Makefile` は変えていない（`make test-report` は既定の引数で `report.py` を呼ぶので、そのまま CSV も出る）。
- 列（README に記載）: 段階、project、ファイル、行、テスト名（`describe` を `>` でつないだ名前）、観点、条件（タグと `classification_rules` の和集合）、対象（「観点×条件」のますを埋めた対象）、未分類（はい / いいえ）、結果。複数の値は `;` と空白 1 つで区切る。
- 結果の列: その段階の結果 JSON がなければ空。JSON があるときは、Markdown の「テストの状況」と同じ最終試行の判定（成功・失敗・スキップ・未実行）を出す。E2E はファイル・名前・project で、Vitest はファイルと `ancestorTitles` + `title` を `>` でつないだ名前で結ぶ。結ぶ結果がなければ「未実行」。数え方を 1 か所にまとめるために、Playwright の最終試行の判定を `playwright_outcome` に切り出した。Markdown の件数は変わらない。
- 文字コード: BOM 付きの UTF-8（`utf-8-sig`）にした。理由: 日本語版の Excel は BOM のない CSV をダブルクリックで開くと Shift_JIS として読むため、テスト名が文字化けする。BOM があれば UTF-8 として開き、LibreOffice、Google スプレッドシート、Python（`utf-8-sig`）も読める。書き出しは Python 標準の `csv.writer`（RFC 4180 の引用、行の区切りは CRLF）。
- pytest（`openfisca-japan:tools/test_report/test_report.py`）: 引用符・`,`・改行の往復と BOM、列名と順番、結果 JSON がないときの空、最終試行と一覧のキーによる結果の対応（同じキーの順番、未知の状態、結果がないときの「未実行」）、`--offline` の CLI で 9 件が 9 行になり、結果 JSON を置くと結果の列が埋まることを足した。既存の `--offline` のテストも `--csv` を `tmp_path` に向けた。
- 文書: `openfisca-japan:tools/test_report/README.md` に「テストの一覧の CSV」の節（出し方・列・結果の対応・文字コード・使い方）を足した。`openfisca-japan:docs/test_note.md` の「レポートの読み方」に CSV の項目を足した（生成した区間の外）。
- 検証: `python -m pytest tools/test_report` は 37 件が通った。`make test-report` は `frontend.md: 1248 tests; 153 targets; 0 unavailable lists`、`tests.csv: 1248 rows` を出した。CSV はヘッダーと合わせて 1,249 行で、先頭は BOM（`ef bb bf`）。未分類が `はい` の行は 0 件で、Markdown の「未分類のテスト（0）」と一致する。Markdown を作る `render` は変えていない。
- 実行できなかったコマンド: `flake8 tools/test_report/report.py tools/test_report/test_report.py`、`ruff check tools/test_report`（承認待ちで実行できなかった）、変更前の `report.py` の出力との `frontend.md` の比較（プロダクトの worktree で `git show` が承認待ちになった）。specdojo-orchestrator が worktree で流す。
- 残課題: Vitest の結果を一覧に結ぶキー（`ancestorTitles` + `title`）は、本物の `unit.results.json`・`ui.results.json` ではまだ確かめていない（このタスクではテストを実行していない）。結果を採ったあとに `結果` の列に「未実行」がないかを確かめる。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 先行: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
