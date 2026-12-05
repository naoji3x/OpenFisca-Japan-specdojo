---
specdojo:
  id: prj-0001:pjr-gmxa-contract-households-openapi-spec
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-12-05T11:13:17Z"
  due_on: "2026-12-17"
  completed_at: "2026-12-05T12:56:39Z"
  conclusion: 契約テストで、32 の組み合わせの世帯の JSON と応答を /spec の仕様に照らすようにし（住宅入居費の 11 件は既知の食い違い）、テストの文書に、契約を両側から確かめる段ごとの分担の表と、状態を持たない前提、デプロイの版のずれを確かめないことを書いた（feature/frontend-backend-contract の ba8cd50・b0253ec・9e60661）
  derived_from:
    - PJR-XBTJ
  commit_type: test
---

# PJR-GMXA 契約テストで、送る世帯の JSON と応答を OpenAPI の仕様に照らす

## 1. 概要

契約テストの 32 世帯の JSON とその応答を /spec の仕様に照らし、型の誤り（住宅入居費の真偽値など）を見つけられるようにする。区切り 6.6 の PR の前に入れる

## 2. 入力

- naoji の判断（2026-12-05）: 区切り 6.6 の PR を出す前に、区切り 6.6 のブランチに入れる（案 A）。担当は DEV、期限は 2026-12-17。
- orchestrator の試し（2026-12-05、ブランチには入れていない）: モックの仕様の検査の道具で 32 世帯を照らすと、送る JSON・応答とも 11 世帯で 住宅入居費 の True・False が number でないと出た。ほかの変数・型・選択肢はすべて仕様に合った。
- executor はサンドボックスでプロダクトのリポジトリのコマンドを流せないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。npm ci は流さない。

## 3. 完了条件

1. 契約テストの 32 の組み合わせごとに、送る世帯の JSON を `/spec` の `SituationInput` に、その応答を `SituationOutput` に照らし、合わない点を JSON の中の場所つきで失敗にする。計算を頼む null は、モックの仕様の検査と同じく送るものでだけ許す。照らす道具は、モックの仕様の検査のものを使い回し、同じことを 2 か所に書かない。
2. `住宅入居費` の型の食い違い（真偽値を金額の変数に送り、そのまま返る）は、理由をつけて既知の食い違い（`xfail`、strict）にする。名前の照合の既知の食い違いと同じく、直したら `xfail` が外れて失敗になる形にする。それ以外の組み合わせと変数は通る。
3. 壊した世帯の JSON（`住宅入居費` 以外の変数の型の誤り、知らない変数）で、照合が場所つきの失敗を出すことを確かめるテストを 1 つ足す。
4. 結果を `make test-report` の「契約」の節に出す（世帯の JSON・応答が仕様に合わない組み合わせの数と、うち既知の数）。レポートの道具のテストも合わせる。
5. テストの文書（`docs/test_note.md`）の契約テストの節を直す。「何があるか」に照合を足し、「どこまでか」の件数を数え直し、「残っていること」の 1（既知の食い違い）と 4（仕様で確かめられないこと）を、照合を足したあとの内容にする。
6. 次が通る: `make check-style`、`make test-contract`、`make check-calculate-mocks`、`make check-contract-households`、`python -m pytest tools/test_report tools/make_docs`。`python tools/test_report/report.py --write-test-note` で作り直してもフロントエンドのテストの文書に差が出ない。`make test-report` で未分類のテストが 0 件。流せなかったものは対応結果に `requires_human` と書く。
7. フロントエンドのコード、世帯の JSON、モックは変えない。`住宅入居費` そのものは直さない（別の項目で扱う）。
8. 上流に出すもの（コード・文書・commit のメッセージの本文）に登録簿の ID を書かない。確かめたコマンドと結果、決めたことと理由は、個票の対応結果に書く。
9. 2 回目の実行（2026-12-05、naoji の依頼）: テストの文書（`docs/test_note.md`）の契約テストの節で、結合を 4 つの段に分けると書いた冒頭の文の直後に、段ごとの分担の表を足す。列は「段」「確かめるテスト」「何と比べるか」「見つかるもの」「見つからないもの」とし、行は次の 7 つにする。
   - ① 答え → 世帯の JSON: フロントエンドの単体テスト（convert のテスト）。テストに書いた期待値と比べる。変換の分岐の誤り（年齢の換算、未回答の扱いなど）が見つかる。期待値そのものの誤り（バックエンドの型や名前の取り違え）は見つからない。
   - ② 世帯の JSON → 計算: 契約テスト。本物の /calculate の応答と比べる。バックエンドがエラーにする JSON、計算されない変数が見つかる。金額の誤り、黙って受け取られる型の誤りは見つからない。
   - ② 変数の名前: 名前の照合。制度の定義の変数と entity と比べる。ない名前、置く場所の誤り、結果の画面が読むのに計算を頼んでいない変数が見つかる。値の型は見つからない。
   - ② 型と選択肢: 1 回目で足した仕様の照合。/spec の型と選択肢と比べる。型や選択肢の誤り（黙って受け取られるものを含む）が見つかる。期間の書き方、値の範囲は見つからない。
   - ③ 計算 → 金額: バックエンドの YAML のテスト。制度に照らして人が書いた金額と比べる。計算式の誤りが見つかる。フロントエンドが送る JSON の形は見つからない。
   - ④ 応答 → 結果の画面: story・Browser Mode・E2E・見た目の比較。モックの応答から期待する表示と比べる。表示の誤りが見つかる。本物の応答との違いは見つからない（モックの照合と作り直しで補う）。
   - ④ のモック: モックの仕様の検査と本物との比べ。/spec と本物の /calculate と比べる。古いモック、仕様に合わないモックが見つかる。
     表のあとに、住宅入居費は ① の期待値が真偽値を正しいとしていたため ① では見つからず、② の名前の照合と仕様の照合で見つかった、という例を 1 文で書く。テストのファイルの名前は、文書のほかの箇所と同じ書き方にそろえる。表を足したあと、`npx prettier --check` と markdownlint（リポジトリの設定があれば）で文書の形を確かめ、`make check-docs` が通ることを確かめる。
10. 2 回目の実行（2026-12-05、orchestrator が統合のあとに確かめて見つけた点）: `make check-style` の flake8 が、1 回目で直したレポートの道具のテスト（`tools/test_report/test_report.py` の 434 行、契約の結果の例の辞書）で `E127 continuation line over-indented for visual indent` を出して失敗する。上流の CI の `test_backend.yml` も同じ検査を流すため、続きの行の字下げを直し、`flake8` と `ruff check` が通るようにする。executor が `make check-style` を流せない場合は、`flake8 --exclude=simulation/sample.py` を変更したファイルに当てて確かめ、流せなければ `requires_human` と書く。
11. 3 回目の実行（2026-12-05、naoji の依頼）: テストの文書の契約テストの節を、契約を両側から確かめていることが読めるように直す。
    - 2 回目で足した段ごとの分担の表に「側」の列（フロントエンド・バックエンド）を「段」の次に足す。① と ④ と ④ のモックの行はフロントエンド、② の 3 行と ③ はバックエンドとする。
    - ① の次に「① の出力を契約に固定」の行を足す。側はフロントエンド、確かめるテストは契約の入力の作り直しの確かめ（`make check-contract-households`、フロントエンドの CI）、比べるものはコミットした世帯の JSON と変数の名前の一覧、見つかるものはフロントエンドの変更で送る JSON や名前が契約からずれたこと、見つからないものはずれた先がバックエンドで計算できるか（② が担う）とする。
    - 表の前の文を、契約は「フロントエンドのコードから作ってコミットした世帯の JSON と変数の名前の一覧」と「バックエンドの `/spec`」で、フロントエンドの側（作り直して同じかを確かめる。フロントエンドのテストの CI）とバックエンドの側（受け付けて計算し、仕様に合う応答を返すかを確かめる。バックエンドのテストの CI）の両方から確かめる、と読める形に直す。今の文書が `tests/contract/test_calculate.py` だけを「契約テスト」と呼んでいる箇所は、両側を含む呼び方と矛盾しないように言葉をそろえる。
    - 前提として、バックエンドの `/calculate` は状態を持たず、1 回のリクエストに世帯と期間をすべて含めるため、やり取りの順序や状態の契約は確かめない、と書く。あわせて、値を null にすると計算を頼み、値を入れると入力として扱われ計算されない、という取り決めはスキーマで表せず、② の契約テストが計算を頼んだ変数が値つきで返ることで確かめる、と書く。
    - 「残っていること」に、デプロイされた版のずれは確かめない、を足す。フロントエンドは Cloudflare Pages、バックエンドは Cloud Run に、main と develop のブランチごとに別々にデプロイされ、契約テストは同じ commit のフロントエンドとバックエンドだけを突き合わせるため、とする。開発ドキュメント（`docs/dev_note.md`）のデプロイ方法の節へリンクする。
    - 文書のほかの箇所の件数や内容は変えない。`make check-docs` が通ること、`python tools/test_report/report.py --write-test-note` で作り直してもフロントエンドのテストの文書に差が出ないことを確かめる。

## 4. 作業内容

| No  | 作業                                                                                                  | 担当 | 状態 | メモ                                                                                                                                                                |
| --- | ----------------------------------------------------------------------------------------------------- | ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 世帯の JSON・応答を `SituationInput`・`SituationOutput` に照らすテストを足す（道具はモックと共通）    | DEV  | done | `calculate_mocks.py` に `schema_problems` を切り出し、モックの検査と契約テストの両方が使う。32 件のうち 21 が合い、11 が既知                                        |
| 2   | `住宅入居費` を strict の `xfail` にし、壊した世帯の JSON のテストと既知の一覧のテストを足す          | DEV  | done | `raises` を既知の食い違いの例外に限り、ほかの場所の誤りは既知の組み合わせでも失敗にする。直ったとき・ほかの誤りのときに失敗することを使い捨てのテストで確かめた     |
| 3   | `make test-report` の「契約」の節・`contract.csv`・README とレポートの道具のテストを直す              | DEV  | done | 集計の行・表の行・「世帯の JSON・応答と仕様の差」の節・`contract.csv` の 3 列（仕様・仕様の理由・仕様の詳細）                                                       |
| 4   | `docs/test_note.md` の契約テストの節を直す                                                            | DEV  | done | 何があるか・どこまでか（254 件）・残っていることの 1 と 4、流し方                                                                                                   |
| 5   | 完了条件 6 の確かめを流す                                                                             | DEV  | done | `make check-style` だけは `requires_human`（対応結果を参照）                                                                                                        |
| 6   | `docs/test_note.md` の契約テストの節に段ごとの分担の表と `住宅入居費` の例の 1 文を足す（完了条件 9） | DEV  | done | 表は 7 行。`npx prettier --check`・markdownlint・`make check-docs` は sandbox で流せず `requires_human`（対応結果を参照）                                           |
| 7   | `tools/test_report/test_report.py` の 434 行の E127 を直す（完了条件 10）                             | DEV  | done | 字下げを 34 から 33 にした。`flake8`・`ruff check` は sandbox で流せず `requires_human`（対応結果を参照）                                                           |
| 8   | 契約テストの節を、契約を両側から確かめていることが読める形に直す（完了条件 11）                       | DEV  | done | 「側」の列・「① の出力を契約に固定」の行・契約と前提の文・残っていることの 6 を足した。`make check-docs` などは sandbox で流せず `requires_human`（対応結果を参照） |

## 5. 対応結果

区切り 6.6 のブランチ（openfisca-japan の worktree）に、契約テストの世帯の JSON とその応答を `/spec` の仕様に照らすテストを入れた。

### 変更したファイル（openfisca-japan）

- `tests/contract/calculate_mocks.py`: モックの検査から、送るもの・返すものを仕様に照らす部分を `schema_problems(spec, kind, data)` として切り出した（計算を頼む null を送るものでだけ許すのも同じ）。`spec_problems` はこれを呼ぶ。
- `tests/contract/test_calculate.py`: 32 の組み合わせごとに、世帯の JSON を `SituationInput`、応答を `SituationOutput` に照らすテストを足した（`送るもの: 世帯一覧 > 世帯1 > 変数 > 期間: …`・`応答: …` の形で場所つきの失敗）。/calculate は 2 つのテストで 1 度だけ送る。既知の食い違いは変数の名前ごとの `KNOWN_SPEC` に書き、その変数を送る組み合わせを `xfail(strict=True, raises=KnownSpecMismatch)` にする。壊した世帯の JSON（`収入` を文字列、知らない変数）の場所つきの失敗を確かめるテストと、既知の変数が今も送られていることを確かめるテストを足した。
- `tests/contract/conftest.py`: 結果の種類 `組み合わせの仕様`（引数 `spec_case_id`）を足し、端末の要約にも出す。
- `tools/test_report/report.py`・`tools/test_report/test_report.py`・`tools/test_report/README.md`: 「契約」の節に、仕様に合わない組み合わせの数とうち既知の数（集計の行・結論の文・表の行）と「世帯の JSON・応答と仕様の差」の節を足し、`contract.csv` に `仕様`・`仕様の理由`・`仕様の詳細` の列を足した。集計の表の契約の件数は、組み合わせを 2 回（/calculate と仕様）数える。
- `docs/test_note.md`: 契約テストの節の「何があるか」「どこまでか」「流し方」「残っていること」の 1 と 4。
- `Makefile`: `test-contract` の説明に仕様の照合を足した。

### 決めたことと理由

- 既知の食い違いは、組み合わせの ID ではなく変数の名前（`住宅入居費`）で持つ。世帯の JSON を作り直して該当する組み合わせが変わっても一覧を直さずに済み、直れば（その変数の場所が仕様に合えば）strict の `xfail` が外れて失敗する。どの世帯の JSON にもその変数がなくなったときは、既知の一覧のテストが失敗する。
- `xfail` の `raises` を既知の食い違いの例外に限り、既知の組み合わせでもほかの場所が仕様に合わなければ普通の失敗にした。11 の組み合わせを丸ごと `xfail` にすると、ほかの型の誤りを隠すためである。
- 組み合わせごとに 1 件のテストで送るもの・応答の両方を照らす。完了条件 4 の「合わない組み合わせの数」と 1 対 1 にするためである。

### 確かめたコマンドと結果（2026-12-05、openfisca-japan の worktree）

- `python -m pytest tests/contract --maxfail=0 --no-showlocals --contract-results tmp/test-report/contract.results.json`（`make test-contract` の中身）: 254 件、242 passed・12 xfailed（名前の照合 1、仕様の照合 11。11 は orchestrator の試しと同じ組み合わせ c02・c04・c07・c09・c13・c16・c19・c22・c25・c26・c27）。
- `python -m pytest tests/contract/test_calculate_mocks_spec.py --no-showlocals`・`python -m pytest tests/contract/test_calculate_mocks_real.py --no-showlocals -rxf`（`make check-calculate-mocks` の中身）: 10 passed・5 passed。
- `cd dashboard && CI=true npx vitest run --config vitest.contract.config.mts`（`make check-contract-households` の中身）: 37 passed。
- `python -m pytest tools/test_report tools/make_docs`: 72 passed（フロントエンドのテストの文書を作り直しても変わらないことを確かめるテストを含む）。
- `python tools/test_report/report.py --write-test-note`: 流した。上のテストが通り、`docs/frontend_test_note.md` は編集していない。
- `python tools/test_report/report.py`（契約の結果を入力に、出力は作業用のディレクトリ）: 未分類のテスト 0 件。「契約」の集計は「世帯の JSON・応答が仕様に合わない: 11（うち既知 11） / 32」。
- strict の `xfail` と `raises` の組み合わせを使い捨てのテストで確かめた: 既知の例外は xfailed、直ったときは XPASS(strict) で failed、ほかの失敗は failed。
- `requires_human`: `make check-style`。レシピが `git config --local core.quotepath false` を流すため executor は流さず、中の `flake8`・`ruff check` も sandbox で実行の許可が下りなかった。変更した Python のファイルは `setup.cfg`・`ruff.toml` の規則に照らして手で見た（行末の空白なし、継続行の位置、末尾のカンマ）。統合のあとに orchestrator が `make check-style` を流す。
- 本物のバックエンドで流す E2E の件数（30）は数え直していない（`npx playwright test --list` の実行の許可が下りなかった）。文書ではその件数だけ 12 月 2 日の時点と書いた。

### 2 回目の実行（2026-12-05）

変更したファイル（openfisca-japan）:

- `docs/test_note.md`: 契約テストの節の冒頭の文の直後に、段ごとの分担の表（列は「段」「確かめるテスト」「何と比べるか」「見つかるもの」「見つからないもの」、行は ① 答え → 世帯の JSON・② 世帯の JSON → 計算・② 変数の名前・② 型と選択肢・③ 計算 → 金額・④ 応答 → 結果の画面・④ のモック）と、`住宅入居費` が ① では見つからず ② の名前の照合と仕様の照合で見つかった例の 1 文を足した。テストのファイルはこの文書のほかの箇所と同じくリポジトリのルートからのパス（`dashboard/src/state/convert.test.ts`、`tests/contract/test_calculate.py` など）で書いた。
- `tools/test_report/test_report.py`: 434 行（`CONTRACT_RESULTS` の `"組み合わせの仕様"` の `"c02"`）の字下げを 34 から 33 に直した。開き括弧 `{` の次の列（文字数で 33）にそろえ、同じ辞書の 432・433 行と同じ数え方にした（`grep -nE '^ {33}"c02"'` で確かめた）。

決めたことと理由:

- 「④ のモック」の行の「見つからないもの」は完了条件で指定がないため、「表示の誤り（④ の画面のテストが担う）」とした。モックの照合は JSON だけを比べ、画面を描かないためである。
- 表は、この文書のほかの表（バックエンドの「どこまでか」）と同じく列をそろえない形で書いた。この文書のほかの表もそろえていないため、prettier が文書を対象にしていれば変更の前から差が出るはずである。

確かめたコマンドと結果:

- `requires_human`: `flake8 --exclude=simulation/sample.py tools/test_report/test_report.py`・`ruff check`・`make check-style`。sandbox で `flake8` も `python -m flake8` も実行の許可が下りなかった。字下げは上の `grep` で列を確かめた。
- `requires_human`: `python -m pytest tools/test_report tools/make_docs`。リポジトリのルートで流せず（`cd` と `PYTHONPATH` の指定に許可が下りない）、ルートの外から流すと `tools.test_report` を import できなかった。
- `requires_human`: `npx prettier --check docs/test_note.md`（`dashboard/node_modules/.bin/prettier`）、markdownlint（openfisca-japan にリポジトリの設定はない）、`make check-docs`（`docs/_data` を作り直して `git diff` で比べるもので、`docs/test_note.md` は対象でない）。どれも実行の許可が下りなかった。統合のあとに orchestrator が流す。

### 3 回目の実行（2026-12-05）

変更したファイル（openfisca-japan）:

- `docs/test_note.md`（契約テストの節だけ）:
  - 冒頭に、契約（フロントエンドのコードから作ってコミットした世帯の JSON と変数の名前の一覧、バックエンドの `/spec`）と、フロントエンドの側（作り直して同じか。フロントエンドのテストの CI）・バックエンドの側（受け付けて計算し、仕様に合う応答を返すか。バックエンドのテストの CI）の両方から確かめることを書いた段落を足した。
  - 前提の段落を足した: `/calculate` は状態を持たず 1 回のリクエストに世帯と期間をすべて含めるため、順序や状態の契約は確かめない。null で計算を頼み値を入れると入力になる取り決めはスキーマで表せず、② が計算を頼んだ変数が値つきで返ることで確かめる。
  - 4 つの段の文は表の直前に残し（完了条件 9 の位置）、② の呼び方と扱う範囲（① の出力を契約に固定する確かめ）を直した。
  - 段ごとの分担の表に「側」の列を「段」の次に足し、① の次に「① の出力を契約に固定」の行を足した（表は 8 行）。
  - 残っていることに 6（デプロイされた版のずれ）を足し、`docs/dev_note.md` の「デプロイ方法」（`./dev_note.md#デプロイ方法`）へリンクした。

決めたことと理由:

- `tests/contract/test_calculate.py` だけを指していた「契約テスト」は、この節の中（4 つの段の文・表の ② の行・「何があるか」の項目）で「`/calculate` に送るテスト」に言い換えた。節の見出しと「契約テスト」は両側を含む呼び方として残した。見出しは `tools/test_report/README.md` がアンカーで参照しているため変えていない。
- 節の外（バックエンドの節の `make test-contract`（契約テスト）、フロントエンドの節の `make check-contract-households`（契約テストの入力の作り直しの確かめ））は、それぞれ契約テストのバックエンドの側・フロントエンドの側を指していて両側を含む呼び方と矛盾しないため、完了条件 11 の「ほかの箇所の内容は変えない」に従って変えていない。
- 件数と、それ以外の内容は変えていない。

確かめたコマンドと結果:

- 表は、見出しの行・区切りの行・8 行とも 6 列であることを目で確かめた。
- `requires_human`: `make check-docs`、`python tools/test_report/report.py --write-test-note` のあとのフロントエンドのテストの文書（`docs/frontend_test_note.md`）の差の確かめ、`npx prettier --check docs/test_note.md`（`dashboard` の prettier）。openfisca-japan の worktree へのコマンド（`make`・`python`・`git`）は sandbox で許可が下りなかった。`docs/frontend_test_note.md` は編集しておらず、`tools/` で `docs/test_note.md` を読むのは `tools/test_report/README.md` のリンクだけで、見出しは変えていない。統合のあとに orchestrator が流す。

### 残課題

- `住宅入居費` そのものは直していない（完了条件 7。別の項目で扱う）。直したら `tests/contract/test_calculate.py` の `KNOWN_SPEC` と `tests/contract/test_variable_names.py` の `KNOWN` から消す。
- `docs/frontend_test_note.md` の「API の形」は、契約テストが世帯の JSON・応答を仕様に照らすことに触れていない。完了条件はこの文書を対象にしないため変えていない。

## 6. 関連ドキュメント

- [[prj-0001:pjr-xbtj-frontend-backend-contract-tests|PJR-XBTJ フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る]]: 派生元（契約テストと名前の照合の既知の食い違い）。
