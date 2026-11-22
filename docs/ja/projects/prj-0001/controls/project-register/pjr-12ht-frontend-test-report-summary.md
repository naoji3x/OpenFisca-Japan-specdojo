---
specdojo:
  id: prj-0001:pjr-12ht-frontend-test-report-summary
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T07:06:45Z"
  due_on: "2026-11-30"
  conclusion: frontend.md を件数の集計と CSV の案内だけ（1,380 行 → 171 行）にし、詳細を tests・cells・transitions・representatives・coverage・targets の 6 つの CSV に分けた（OpenFisca-Japan b583aa6、feature/frontend-test-report）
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
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。executor は opus-executor。担当は DEV、期限は 2026-11-30（naoji が決めた）。
- 1 回目の run（2026-11-22、opus-executor、`b583aa6`）のあと、naoji の指摘: `frontend.md` の最初の「テストの構成」の表が長い。集計を最初に置き、表は折りたたみでよいのではないか。naoji の判断（2026-11-22）で、specdojo-orchestrator の推奨を採り、この項目を開き直して 2 回目の完了条件を足す。PJR-SYK3（`report.py`・README を触る）の後に流す。
- 今の冒頭: 「テストの構成」の表（25 ファイル × 7 列。「確かめていること」「確かめていないこと」の 2 列は 1 行が長い）がいちばん上にあり、件数の「概要」はその後に来る。2 つの列は `docs/test_note.md` の表と同じ `test_descriptions` から作っている。

## 3. 完了条件

- `openfisca-japan:tools/test_report/report.py` が、詳細を種類ごとの CSV に出す。少なくとも、対象×観点×条件のます（対象・観点・条件・状態〔埋まり／空き／対象外〕・埋めたテスト・対象外の理由）、状態機械の遷移（状態・event・分岐・到着先・通過）、ファイルごとの網羅率（ファイル・段階・Statements・Branches・Functions・Lines・対象外）を含む。対象の抽出根拠を CSV にするか Markdown に残すかは executor が決め、理由を対応結果に書く。ファイルの名前・列の名前と順番も executor が決め、README に書く。文字コードと書き出し方は `tests.csv` とそろえる。
- `tmp/test-report/frontend.md` を、サマリーと集計だけにする。少なくとも、段階・project ごとの件数、ファイルごとの構成、観点ごとの「埋まり／空き／対象外」の件数、状態機械の遷移の分母・通過・未通過の件数、網羅率の全体の値と基準を下回ったファイルの数、未分類の件数、出した CSV の一覧とそれぞれの絞り方の例を含む。未分類のテストと、網羅率が未計測・テストが未実行のときの案内は、件数だけにせず Markdown にも出す（すぐ対処が要るため）。
- 今の Markdown の詳細の情報が、どれかの CSV か Markdown に必ず残る（落ちる情報がない）ことを、対応結果に節ごとに書く。
- `python -m pytest tools/test_report` に、CSV ごとの件数・列・空きの数が Markdown の集計と一致することを足し、すべて通る。`make test-report` で未分類 0 件のまま。
- `openfisca-japan:tools/test_report/README.md` と `docs/test_note.md` の「レポートの読み方」を、Markdown と CSV の分担に合わせて直す（`test_note.md` の生成の区間の外。生成の区間を変える場合は `--write-test-note` で作り直す）。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。テストとアプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

### 2 回目の完了条件（2026-11-22 に追加）

- `frontend.md` の冒頭（タイトルと 1 段落の説明の直後）に、集計を置く。少なくとも、段階・project ごとの件数（今の「概要」）、未分類の件数、観点ごとの空きの合計、網羅率の全体の値、状態機械の遷移の通過の件数を、1 つの節か短い表にまとめる。どの集計を冒頭に置き、どれを後ろの節に残すかは executor が決め、理由を対応結果に書く。
- 「テストの構成」の表を `<details>` と `<summary>` で折りたたむ（GitHub と VS Code のプレビューで開閉できる形）。`<summary>` にファイル数と件数を書く。
- 「テストの構成」の表から「確かめていること」「確かめていないこと」の 2 列を外し、`docs/test_note.md` への案内の 1 文にする。外した情報が `test_note.md` と `test_descriptions` に残ることを対応結果に書く。
- CSV の行を決まった順に並べる（たとえば段階・ファイル・行・テスト名。CSV ごとの順は executor が決め、README に書く）。一覧を取り直すと `tests.csv` の行の並びが変わる（specdojo-orchestrator が 2026-11-22 に、同じ版で 2 回取って確かめた）ため、前の回と比べたときに差が出て見えないようにする。同じ入力から作れば、何度作っても同じバイト列になることを pytest で確かめる。
- pytest を、冒頭の集計・折りたたみ・列の変更に合わせて直し、すべて通る。CSV の行の集合と列は変えない（並びだけを変える）。README と `docs/test_note.md` の「レポートの読み方」を新しい形に合わせる。
- 1 回目の完了条件と、PJR-SYK3 で足した形の検査は、引き続き満たす。`npm run lint`・`npm run pretty:check` が通る。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                                   | 担当          | 状態 | メモ                                                                                                           |
| --- | ------------------------------------------------------ | ------------- | ---- | -------------------------------------------------------------------------------------------------------------- |
| 1   | 詳細を種類ごとの CSV に出す                            | opus-executor | done | `cells.csv`・`transitions.csv`・`representatives.csv`・`coverage.csv`・`targets.csv` を `tests.csv` の隣に出す |
| 2   | Markdown をサマリーと集計にする                        | opus-executor | done | `frontend.md` は 1,238 行から 167 行（網羅率の JSON なし）                                                     |
| 3   | pytest と README・`test_note.md` を直す                | opus-executor | done | `python -m pytest tools/test_report` は 38 件成功                                                              |
| 4   | 2 回目: 冒頭に集計を置き、テストの構成の表を折りたたむ | DEV           | open | -                                                                                                              |

## 5. 対応結果

### 実施内容

`openfisca-japan` の `feature/frontend-test-report` を基にした task worktree で、次を変えた（テストとアプリのコードは変えていない。上流のコードと文書に登録簿の ID は書いていない）。

- `tools/test_report/report.py`: 詳細を種類ごとの CSV に出し、`frontend.md` をサマリーと集計だけにした。CSV は `--csv` で指定した `tests.csv` と同じディレクトリに毎回すべて書き直す。文字コードと書き出し方は `tests.csv` と同じ（BOM 付きの UTF-8、Python 標準の `csv`、CRLF）。
- `tools/test_report/test_report.py`: CSV ごとの列・行数と、ますの状態（観点ごと・対象のグループごと・計）・空き・未分類・遷移の分母と通過・網羅率の判定（基準未満・両方で 0%・対象外）・対象の抽出の数が Markdown の集計と一致することを確かめる `assert_csv_match_markdown` と、それを使うテストを足した。網羅率・状態機械の実行記録ありとなしの両方を小さな入力で確かめる。既存のテストも新しい出力に合わせた。
- `tools/test_report/README.md`: 「Markdown と CSV の分担」の節を足し、節ごとに Markdown に載せるものと詳細の CSV を表にした。CSV ごとの 1 行の単位・列の名前と順番・内容を書いた。網羅率・対象外・遷移の記述を CSV に合わせた。
- `docs/test_note.md`: 生成の区間の外の「レポートの読み方」を、Markdown と CSV の分担に合わせて直した（生成の区間は変えていないので `--write-test-note` は不要。pytest の一致の検査も通る）。

### 出した CSV

| CSV                   | 1 行                       | 列（順番どおり）                                                                                     |               今の行数 |
| --------------------- | -------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------: |
| `tests.csv`           | 一覧のテスト 1 件（従来）  | 段階・project・ファイル・行・テスト名・観点・条件・対象・未分類・結果                                |                  1,248 |
| `cells.csv`           | 対象×観点・条件のます 1 つ | 対象・対象のグループ・観点・条件・状態（埋まり／空き／対象外）・テスト数・埋めたテスト・対象外の理由 |                    454 |
| `transitions.csv`     | 宣言された遷移 1 つ        | 遷移ID・状態・event・分岐・到着先・ガード・通過（通過／未通過／判定不能）・通過したテスト            |                    330 |
| `representatives.csv` | 代表回答を決めた質問 1 つ  | 質問・代表回答の数・代表回答（JSON）                                                                 |                     55 |
| `coverage.csv`        | ファイル×段階（unit・ui）  | ファイル・段階・Statements・Branches・Functions・Lines・対象外・基準未満の指標・両方で0%             | 網羅率の JSON なしで 0 |
| `targets.csv`         | 対象 1 つ                  | 対象・グループ・ソース・抽出（構文・ファイル／手動）・手動定義の理由                                 |                    153 |

対象の抽出根拠は CSV（`targets.csv`）にした。対象 1 つにつき 1 行の情報で 153 行あり、Markdown の表では長くなるうえ、`抽出` や `グループ` で絞るほうが確かめやすいためである。Markdown には、グループごとの構文・ファイルからの対象と手動の対象の数と計を残した。

代表回答の表は、完了条件の例にはないが状態機械の節の詳細なので、遷移とは 1 行の単位が違う `representatives.csv` に分けた。

### 落ちる情報がないことの確認（節ごと）

従来の `frontend.md`（同じ一覧で 1,238 行。網羅率の JSON がないため網羅率の表はない）と比べた。

| 従来の節                           | 移した先                                                                                                                                                                                                                                                                                      |
| ---------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| テストの構成                       | Markdown にそのまま残した（ファイルごとの構成と全体の受け持ち）                                                                                                                                                                                                                               |
| 概要                               | Markdown にそのまま残した（段階・project ごとの件数、一覧未取得の段階）                                                                                                                                                                                                                       |
| 観点×条件（454 行の表）            | `cells.csv` の 1 行が表の 1 行に当たる（454 行で一致）。埋めたテストは同じ `段階 / project / 名前 (ファイル:行)` の形で改行区切り、「対象外: 理由」は `状態` と `対象外の理由`、「空き（不足候補）」は `状態` の「空き」。Markdown には観点ごと・対象のグループごとの埋まり／空き／対象外の数 |
| テストの状況（段階ごとの結果）     | Markdown にそのまま残した（未実行の採取コマンドと、一覧との件数の差を含む）。テストごとの結果は従来どおり `tests.csv`                                                                                                                                                                         |
| 状態機械の分かれ道（説明の文）     | Markdown にそのまま残し、ガードありの数と代表回答を決めた質問の数を足した。実行記録がないときの採取コマンドも残した                                                                                                                                                                           |
| 状態機械の分かれ道（代表回答の表） | `representatives.csv`（55 行で一致）。JSON の値は従来と同じ                                                                                                                                                                                                                                   |
| 状態機械の分かれ道（遷移の表）     | `transitions.csv`（330 行で一致）。遷移ID・到着・ガードはそのまま、ID を状態・event・分岐に分けた列を足した。「テストの通過」は `通過` と `通過したテスト` に分けた（従来の「記録未取得」は「判定不能」）。Markdown には分母・通過・未通過・判定不能の数                                      |
| 網羅率（unit・ui のファイルの表）  | `coverage.csv` の 1 行が表の 1 行に当たる（`total` の行も含む）。従来の「（対象外）」は `対象外` の列。Markdown には段階ごとの全体の値とファイル数、未計測の段階の採取コマンド                                                                                                                |
| 不足しているテスト（基準の説明）   | Markdown の「網羅率」の節に移した                                                                                                                                                                                                                                                             |
| 理由のない空きのます（123 件）     | `cells.csv` の `状態` が「空き」の行（123 行で一致）。Markdown には数                                                                                                                                                                                                                         |
| テストのない観点                   | Markdown にそのまま残した                                                                                                                                                                                                                                                                     |
| 未分類のテスト                     | Markdown に一覧のまま残した（すぐ対処が要るため）。`tests.csv` の `未分類` にもある                                                                                                                                                                                                           |
| 網羅率が低いファイル               | `coverage.csv` の `基準未満の指標`（従来と同じ `指標=値%` の形）。Markdown には判定したファイル・基準を下回ったファイルの数。両段階がそろわないときは「判定できない」と出す                                                                                                                   |
| unit と UI の両方で 0% のファイル  | `coverage.csv` の `両方で0%`。Markdown には数、または「判定できない」                                                                                                                                                                                                                         |
| 対象の抽出根拠（153 行の表）       | `targets.csv`（153 行で一致）。従来の「構文・ファイルから抽出」は `抽出` の「構文・ファイル」、手動の理由は `手動定義の理由`。Markdown にはグループごとの数                                                                                                                                   |

新しい `frontend.md` の最後に「詳細の CSV」の節を置き、CSV ごとの 1 行の単位・行数・絞り方の例を表にした。

### 検証

- `python -m pytest tools/test_report`: 38 件成功。
- `make test-report`: 1,248 件、対象 153、未取得の一覧 0、未分類 0 件。`frontend.md` は 167 行（網羅率の JSON があると 4 行ほど増える）。見込みの 100〜150 行より少し多いのは、観点ごとと対象のグループごとの集計の表（計 25 行）を足したためである。
- `dashboard` で `npm run lint`・`npm run pretty:check`: 通った。

### 残課題

- `flake8`・`ruff check`（`make check-style`）は executor の sandbox で実行の許可が得られず、実行していない。人が `make check-style` を実行して確かめる。
- 網羅率の JSON がある状態の実データでの出力は、この環境に `dashboard/coverage` がなく確かめていない（pytest の小さな入力で、網羅率ありの集計と CSV の一致を確かめた）。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-ssbd-frontend-test-report-csv|PJR-SSBD]]（テストの一覧の CSV）
- 関連: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
