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
- 2 回目の run（2026-11-22、`f330c8f`）のあと、naoji の質問: 集計の「状態機械の遷移」が「通過 0 / 330（判定不能 330）」になるのはなぜか。specdojo-orchestrator の確かめ: 遷移の通過は、`tools/test_report/trace.config.mjs` で unit を流したときだけ `tmp/test-report/transitions.trace.json` に記録され、README の「実行結果と網羅率の追加」の手順はふつうの設定で unit を流すため、記録がなく全部が判定不能になる。trace の設定で流すと、unit は同じ 1,087 件がすべて通り、集計は「通過 269 / 330（未通過 61・判定不能 0）」になった。naoji の判断（2026-11-22）: 3 回目の条件として、はじめから trace の設定で流す形にする。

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

### 3 回目の完了条件（2026-11-22 に追加）

- `openfisca-japan:tools/test_report/README.md` の「実行結果と網羅率の追加」の手順で、unit の結果を、はじめから trace の設定（`npm run test -- --config ../tools/test_report/trace.config.mjs --reporter=json --outputFile=../tmp/test-report/unit.results.json`）で取る形にする。「状態機械の分岐と通過の記録」の節は、同じコマンドを繰り返さず、手順への案内と、記録の仕組み（SHA-256 の一致など）の説明にする。
- `report.py` が「未実行」や「判定不能」のときに出す再取得のコマンドも、unit は trace の設定のコマンドにする。
- `docs/test_note.md` の「レポートの読み方」など、ほかに unit の結果の取り方を書いた箇所があれば合わせる（生成の区間は `--write-test-note` で作り直す）。
- 手順のとおりに流すと、集計の「状態機械の遷移」の判定不能が 0 になることを確かめ、対応結果に数を書く。pytest がすべて通る。`dashboard/package.json` は変えない。
- 1 回目と 2 回目の完了条件は、引き続き満たす。`npm run lint`・`npm run pretty:check` が通る。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                                         | 担当          | 状態 | メモ                                                                                                           |
| --- | ------------------------------------------------------------ | ------------- | ---- | -------------------------------------------------------------------------------------------------------------- |
| 1   | 詳細を種類ごとの CSV に出す                                  | opus-executor | done | `cells.csv`・`transitions.csv`・`representatives.csv`・`coverage.csv`・`targets.csv` を `tests.csv` の隣に出す |
| 2   | Markdown をサマリーと集計にする                              | opus-executor | done | `frontend.md` は 1,238 行から 167 行（網羅率の JSON なし）                                                     |
| 3   | pytest と README・`test_note.md` を直す                      | opus-executor | done | `python -m pytest tools/test_report` は 38 件成功                                                              |
| 4   | 2 回目: 冒頭に集計を置き、テストの構成の表を折りたたむ       | opus-executor | done | 冒頭の「集計」、`<details>` の折りたたみ、説明の 2 列の削除、CSV の行の順。pytest は 54 件成功                 |
| 5   | 3 回目: unit の結果をはじめから trace の設定で取る手順にする | opus-executor | done | 手順・`viewpoints.yaml` の unit の `run`・再取得の案内を同じコマンドにした。判定不能 0、pytest は 55 件成功    |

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

### 2 回目の実施内容（2026-11-22）

PJR-SYK3 の後の `feature/frontend-test-report` を基にした task worktree で、次を変えた（テストとアプリのコードは変えていない。上流のコードと文書に登録簿の ID は書いていない）。

- `tools/test_report/report.py`: タイトルと 1 段落の説明の直後に「集計」の節を置いた。従来の「概要」（段階・project ごとの件数と一覧未取得の段階）をこの節に移し、その下に「項目・値・詳細」の短い表を置いた。表の行は、未分類のテスト、理由のない空きのます（計と観点ごと）、テストの実行結果（段階ごとの成功・失敗、結果がなければ未実行）、網羅率の全体（unit・ui の 4 指標、未計測を含む）、網羅率が基準を下回ったファイル、状態機械の遷移（通過・未通過・判定不能 / 分母）。「詳細」の列には、それぞれの節と CSV を書いた。
- 同じファイル: 「テストの構成」の表を `<details>` と `<summary>`（ファイル数とテストの件数）で折りたたみ、前後に空行を入れた（GitHub と VS Code のプレビューは、空行がないと中の表を描かない）。「確かめていること」「確かめていないこと」の 2 列を外し、`docs/test_note.md` の「機能ごとに保証していること」への案内の 1 文にした。従来の「説明なし」の代わりに、`test_descriptions` に説明がないファイルを表の上に並べる。短い「全体の受け持ち」の表は折りたたまない。
- 同じファイル: CSV の行を決まった順に並べた。`tests.csv` は段階（`stages` の定義の順）・ファイル・行（行のないテストは最後）・テスト名・project の順で、これが同じテストは残りの列の値の順。結果は並べ替えの前に一覧の順で結ぶので、並べ替えでどのテストにどの結果が付くかは変わらない。`cells.csv` は対象の ID の順のまま（同じ対象の中は条件の定義の順）で、`埋めたテスト` の中を `tests.csv` と同じ順にした。`transitions.csv` は状態機械の宣言の順のまま（同じ版のモデルからは同じ順）で、`通過したテスト` の中を名前の順にした。`targets.csv` は対象の ID の順を関数の中でも保証した。Markdown の「未分類のテスト」の一覧も `tests.csv` と同じ順にした。
- 同じファイル: 冒頭の集計と重なる 2 行を後ろの節から削った（「不足しているテスト」の「理由のない空きのます: N」と、遷移の数の表のすぐ上にあった「テストが通した遷移: N / 通していない遷移: M」の文）。後ろの節に残した集計の表は、冒頭にない列（埋まり・対象外、ファイル数など）を持つ。
- `tools/test_report/test_report.py`: `assert_csv_match_markdown` で、冒頭の表の未分類・空き（計と観点ごと）・遷移・網羅率の全体の値・基準を下回ったファイルが CSV と一致することも確かめるようにした。冒頭の集計の位置（タイトルと説明の直後、「概要」がない）、折りたたみの形（`<details>`・`<summary>`・空行、受け持ちの表は外）、2 列を外したこと、説明のないファイルの表示を確かめるテストに直した。収集の順を 4 通りに入れ替えた一覧から、`frontend.md` と 6 つの CSV が同じバイト列になり、`tests.csv` とますの中のテストが決まった順に並ぶことを確かめるテストを足した。行の並びが変わったテスト（結果の結び付け、Browser Mode の 9 件）は、行の集合と結果の対応が変わらないことを確かめる形に直した。
- `tools/test_report/README.md`: 「Markdown と CSV の分担」の表に「集計」の節を足し、「テストの構成」の行を直した。冒頭に置く集計と後ろの節に残す集計の分け方、CSV ごとの行の順の表、pytest が確かめることを足した。`test_descriptions` の効く出力と説明、「冒頭の構成と分類規則」を新しい形に合わせた。
- `docs/test_note.md`: 生成の区間の外の「レポートの読み方」に「集計」の項を足し、「テストの構成」の項を折りたたみと 2 列の削除に合わせた。CSV の項に行の順を足した。生成の区間は変えていないので `--write-test-note` は不要（pytest の一致の検査も通る）。

### 冒頭に置いた集計と後ろに残した集計（2 回目）

冒頭の表は「最初に見て、対処が要るかを決める数」だけにした。未分類（0 件を保つ）、理由のない空き（不足候補）、失敗、網羅率の全体と基準を下回ったファイル、遷移の通過である。観点ごとの空きは 1 つのセルに並べた（`input 6・transition 17・…`）。対処の判断の前に要らない数（観点ごとの埋まり・対象外、対象のグループごとの数、段階ごとのスキップ・未実行・suite エラーと一覧との差、網羅率のファイル数・両方で 0%・対象外、隣接探索の試行数、ガードありの数、代表回答の質問数）は後ろの節に残した。未分類のテストの一覧と、未実行・未計測・遷移が未取得のときの採取コマンドは、すぐ対処が要るので後ろの節で件数と一緒に出す（冒頭の表は「未実行」「未計測」と節の名前を示す）。

### 外した 2 列の情報が残る場所（2 回目）

「確かめていること」「確かめていないこと」の 2 列は、どちらも `viewpoints.yaml` の `test_descriptions` の `verifies` と `does_not_verify` から作っていた。この 2 つは `test_descriptions` にそのまま残り、`docs/test_note.md` の「機能ごとに保証していること」の、機能ごとの「根拠のファイル」の表の「確かめていること」「確かめていないこと」の列に出る。`test_descriptions` のファイルはどれかの機能に必ず置かれ（`--write-test-note` が置いていない説明をエラーにする）、pytest の `test_test_note_features_cover_every_description` が、すべてのファイルの 2 つの説明がこの表に出ることを確かめている。説明のないファイルは `frontend.md` の「テストの構成」に並べる。

### CSV の行の集合が変わらないことの確認（2 回目）

変える前の `report.py` で同じ一覧から作った CSV（`tmp/before-12ht/`）と新しい CSV を比べた。6 つの CSV すべてで、見出しの行と行数（`tests.csv` 1,248・`cells.csv` 454・`transitions.csv` 330・`representatives.csv` 55・`coverage.csv` 0・`targets.csv` 153）が同じだった。`tests.csv` は行の集合がそのままで、並びだけが変わった。`cells.csv` は `埋めたテスト` のセルの中の並びだけが変わった（セルの中の行を集合で比べると一致）。ほかの 4 つは、バイト単位で同じだった。

一覧を 2 回別々に取り直して比べた（`tmp/test-report/` と `tmp/collect2-12ht/`）。`unit.list.json` のテストの並びは 2 回で違ったが（集合は同じ）、`frontend.md` と 6 つの CSV はバイト単位で一致した。

### 2 回目の検証

- `python -m pytest tools/test_report`: 54 件成功。
- `make test-report`: 1,248 件、対象 153、未取得の一覧 0、未分類 0 件。`frontend.md` は 180 行（1 回目の 167 行から、冒頭の項目の表の 8 行と、折りたたみ・案内の行が増えた）。
- `dashboard` で `npm run lint`・`npm run pretty:check`: 通った。

### 3 回目の実施内容（2026-11-22）

テストとアプリのコード、`dashboard/package.json` は変えていない。上流のコードと文書に登録簿の ID は書いていない。

- `tools/test_report/README.md`: 「実行結果と網羅率の追加」の手順の unit の行を、`npm run test -- --config ../tools/test_report/trace.config.mjs --reporter=json --outputFile=../tmp/test-report/unit.results.json` にした。手順の前に、unit を trace の設定で流す理由（ふつうの設定では遷移がすべて「判定不能」になる）を 1 文足した。「状態機械の分岐と通過の記録」の節からコマンドのブロックを外し、手順への案内と、補助の設定が記録用のセットアップを足すだけであることの説明にした。SHA-256 の一致などの説明はそのまま残した。
- `tools/test_report/viewpoints.yaml`: unit の段階の `run` を同じコマンドにした。テストが「未実行」のときに `frontend.md` に出す再取得のコマンドはこの `run` から作るので、unit は trace の設定のコマンドになる。
- `tools/test_report/report.py`: 同じコマンドを定数 `TRACE_RUN` にし、遷移が「判定不能」（記録なし・版の不一致）のときに出す採取のコマンドを、これまでの `--config` だけのものから、unit の実行結果も同時に取る完全なコマンドにした。
- `tools/test_report/test_report.py`: unit の段階の `run` が `TRACE_RUN` と一致すること、README の手順に `TRACE_RUN` があってふつうの設定の unit のコマンドがないこと、「状態機械の分岐と通過の記録」の節がコマンドを繰り返さずに手順へ案内することを確かめるテストを足した。版の不一致のときの案内に `TRACE_RUN` が出ることも確かめる。
- `docs/test_note.md`: 生成の区間の外の「レポートの読み方」の「テストの状況・状態機械・網羅率」の項に、unit の結果は補助の設定で採ることを 1 文足した。生成の区間は変えていないので `--write-test-note` は不要（pytest の一致の検査も通る）。ほかにふつうの設定で unit の結果を取る手順を書いた箇所はなかった。README の `stages` の形の説明の例（`run: npm run test`）は形を示すための例なので変えていない。

### 3 回目の検証

- README の手順の unit の行（`dashboard` で上のコマンド）を流した: unit は 1,087 件がすべて成功し、`tmp/test-report/transitions.trace.json` が書かれた。続けて `make test-report` を流すと、冒頭の集計の「状態機械の遷移」は「通過 269 / 330（未通過 61・判定不能 0）」、後ろの節の表も分母 330・通過 269・未通過 61・判定不能 0 だった。1,248 件、対象 153、未取得の一覧 0、未分類 0 件。`frontend.md` は 178 行（ui・e2e は未実行、網羅率の JSON なし）。
- `python -m pytest tools/test_report`: 55 件成功。
- `dashboard` で `npm run lint`・`npm run pretty:check`: 通った。

### 残課題

- `flake8`・`ruff check`（`make check-style`）は executor の sandbox で実行の許可が得られず、1 回目から 3 回目まで実行していない。人が `make check-style` を実行して確かめる。
- 網羅率の JSON がある状態の実データでの出力は、この環境に `dashboard/coverage` がなく確かめていない（pytest の小さな入力で、網羅率ありの冒頭の表・集計と CSV の一致を確かめた）。
- `<details>` の開閉は、GitHub と VS Code のプレビューの実物では確かめていない（GitHub の Markdown が求める空行の置き方を pytest で確かめた）。人がプレビューで開閉を確かめる。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-ssbd-frontend-test-report-csv|PJR-SSBD]]（テストの一覧の CSV）
- 関連: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
