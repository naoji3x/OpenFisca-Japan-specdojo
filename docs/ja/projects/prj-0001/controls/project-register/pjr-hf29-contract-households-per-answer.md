---
specdojo:
  id: prj-0001:pjr-hf29-contract-households-per-answer
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: hard
  owner: DEV
  registered_at: "2026-12-08T13:47:10Z"
  due_on: "2026-12-17"
  completed_at: "2026-12-10T13:48:04Z"
  conclusion: 3 回の実行で、状態機械を通して質問の答えを 1 つずつ差し替えた世帯の JSON 112 件の自動生成と /calculate・仕様の照合、条件の表の水準と質問の流れの照合、役割ごとのファイル分けと流れのコメント、開発ドキュメントとテストの文書を、#519 のブランチ（feature/frontend-backend-contract の 654eb1f・05b179f）に入れた
  derived_from:
    - PJR-1EB8
    - PJR-GMXA
  commit_type: test
---

# PJR-HF29 契約テストの世帯を、状態機械を通して質問の答えごとに自動で作る

## 1. 概要

上流の PR #519 のレビュー（Syuparn、2026-12-08）で、質問を足したときに契約テストの条件の表（`dashboard/contract/conditions.ts` の `factors`・`answerFor`）の直し漏れが起きると指摘された。条件の表の 32 の組み合わせとは別に、質問の状態機械を通して質問の答えを 1 つずつ差し替えた世帯の JSON を自動で作り、`/calculate` と仕様の照合に送る。質問を足しても、契約の側（送りうる JSON をバックエンドが受け付けるか）は手で直さずに確かめられるようにする。#519 のブランチに足す。

## 2. 入力

- Syuparn のレビュー（#519、2026-12-08、dashboard/contract/conditions.ts）: 質問を追加するときにこのファイルの改修漏れが起きるので、xstate の定義から factors や answersFor を自動生成できるとよい。難しければ、改修漏れをコンパイルエラーやテスト失敗で検知でき、`dev_note.md` を見れば何を足せばよいか分かる形でもよい。
- naoji の判断（2026-12-08）: 状態機械を通して答えを差し替えた世帯を自動で作る案（B）にする。#519 のブランチ（feature/frontend-backend-contract）に足す。担当は DEV、期限は 2026-12-17。
- naoji の確認（2026-12-08）: 実装から作るとテストにならないのでは、という問いに対し、自動で作るのは入力（送る世帯の JSON）で、正しさの判定はバックエンドの側（/calculate・/spec・変数の定義）が受け持つ。状態機械そのものの誤りは見つからず、フロントエンドの単体テストと状態機械のテストが受け持つ、という整理で進める。
- orchestrator の調べ（2026-12-08、#519 の head 64322c0）: 質問は 55 あり、answerFor で答えを明示しているのは 27。はい/いいえの 24 と複数選択の 4 は、決めていなければ「いいえ」「選ばない」を黙って使う。型ごとの代表の答えは約 160 通り。32 の世帯を /calculate に送るテストは約 5 秒、households は 32 ファイルで 284KB。
- factors（条件と水準）は制度の境目を狙った人の設計なので、自動にしない。32 の組み合わせは残す。
- executor はサンドボックスでプロダクトのリポジトリのコマンドを流せないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。npm ci は流さない。

## 3. 完了条件

1. 条件の表の 32 の組み合わせと、その世帯の JSON（`dashboard/contract/households/` の c01〜c32）は変えない。`cases.json` も変えない。
2. 32 の組み合わせとは別に、質問の答えを差し替えた世帯の JSON を自動で作る。作り方は次のとおりとする。
   - 答えの候補は、変数の名前の照合で使っている型ごとの代表の答え（`conditions.ts` の `representatives`）を使い回し、同じことを 2 か所に書かない。
   - 32 の組み合わせのうちその質問に着くものを起点に、画面と同じく状態機械に答えを送り、その質問の答えだけを候補に差し替えて結果の状態まで進め、`toOpenFiscaHousehold` で世帯の JSON を作る。状態機械の文脈へ直接値を入れて作らない（質問の流れで起こりえない世帯を作らないため）。
   - 差し替えた答えで初めて着く質問は、その差し替えた流れを起点に同じことを繰り返し、新しく着く質問と答えがなくなるまで続ける。
   - 起点の選び方と作る順は決まった順にし、同じコードからは同じ JSON ができるようにする。
3. 質問ごとに世帯員（あなた・配偶者・子ども・親）があるときに、どの世帯員の答えを差し替えるかは executor が決め、件数とあわせて理由を個票の対応結果に書く。
4. 質問の定義にある質問のうち、どの流れからも着かないものがあれば、テストを失敗させる。失敗の文面には、着かない質問の名前と、開発ドキュメントの「質問を足したとき」の節を見るよう書く。
5. `answerFor` で答えを決めていない質問は、エラーにせず代表の答えの先頭を使う。この変更で 32 の組み合わせの世帯の JSON が変わらないことを確かめる。質問を足しても `conditions.ts` を直さずに `make contract-households` が通るようにする。
6. 作った世帯の JSON をコミットする形（世帯ごとのファイルにするか、まとめるか、置き場と ID の付け方）は executor が決め、ファイルの数と大きさ、決めた理由を個票の対応結果に書く。フロントエンドの CI の `make check-contract-households` で、作り直した結果がコミットしたものと同じかを確かめる仕組み（表にない残りのファイルを見つけることを含む）は、作った世帯の JSON にも効くようにする。
7. バックエンドの側（`tests/contract/test_calculate.py`）で、作った世帯の JSON も、32 の組み合わせと同じく `/calculate` に送ってエラーにならず計算を頼んだ変数が値つきで返ることを確かめ、送るものと応答を `/spec` の仕様に照らす。`住宅入居費` の既知の食い違い（strict の `xfail`）は、作った世帯の JSON でもその変数を送るものに同じく効くようにする。
8. `make test-report` の「契約」の節に、作った世帯の JSON の数と、計算できた数、仕様に合わない数（うち既知の数）、着かない質問の数を出す。レポートの道具のテストと README も合わせる。
9. テストの文書（`docs/test_note.md`）の契約テストの節を直す。作った世帯の JSON の作り方と件数を書き、件数を数え直す。あわせて、答えは実装（状態機械と質問の定義）から作り、正しさはバックエンドの側（`/calculate`・`/spec`・制度の変数の定義）で判定するため、状態機械そのものの誤り（聞くべき質問を飛ばす、答えを別の変数に入れる）はこの確かめでは見つからず、フロントエンドの単体テストと状態機械のテストに要件から書いた期待値が受け持つ、と書く。
10. 開発ドキュメント（`docs/dev_note.md`）の契約テストの流し方の近くに、「質問を足したとき」の節を足す。質問を足すと契約の側は自動で確かめられること、人が書き足すのはフロントエンドの単体テストの期待値と状態機械のテストであること、32 の組み合わせの条件と水準を直すのは制度の境目になる新しい条件を足したいときであること、`make contract-households` で作り直してコミットすることを書く。
11. 次が通る: `make check-style`、`make test-contract`、`make check-calculate-mocks`、`make check-contract-households`、`python -m pytest tools/test_report tools/make_docs`、`dashboard` の `npx tsc --noEmit` と `npm run lint` と `npm run pretty:check`。`python tools/test_report/report.py --write-test-note` で作り直してもフロントエンドのテストの文書に差が出ない。`make test-report` で未分類のテストが 0 件。`make test-contract` にかかった時間を、変える前と後で個票の対応結果に書く。流せなかったものは対応結果に `requires_human` と書く。
12. アプリのコード（`dashboard/src/`）、モック、CI の設定は変えない。`住宅入居費` そのものは直さない。
13. 上流に出すもの（コード・文書・commit のメッセージの本文）に登録簿の ID を書かない。確かめたコマンドと結果、決めたことと理由は、個票の対応結果に書く。
14. 2 回目の実行（2026-12-10、orchestrator が統合のあとに確かめて見つけた点）: `make check-style` の flake8 が、1 回目で足したレポートの道具のテスト（`tools/test_report/test_report.py` の 505・506 行、`contract_answers.csv` の期待値の行）で `FS003 f-string missing prefix` を出して失敗する。文字列の中の `{"selection": 16}` のような波括弧が原因である。このファイルのほかの箇所と同じく行末の `# noqa: FS003` で抑えるか、文字列の組み立てを変えて、`flake8 --exclude=simulation/sample.py` を変更した Python のファイルに当てて通るようにする。上流の CI の `test_backend.yml` も同じ検査を流す。
15. 2 回目の実行（2026-12-10、naoji の依頼）: 条件の表の各行で、条件の水準が実際の質問の流れと合っているかを確かめるテストを `dashboard/contract/contract.test.ts` に足す。たとえば「年齢: 聞かない」の行で年齢の質問が聞かれたら失敗、「年齢: 25歳」の行で聞かれなければ失敗とする。モード・世帯の型・人数・年齢・災害の状況・病気・障害のように、水準が質問を聞くかどうかや人数に表れる条件を対象にし、どの条件をどの質問で確かめるかは executor が決めて理由を個票の対応結果に書く。失敗の文面には、行の ID・条件・水準・実際に聞かれたかどうかと、`conditions.ts` の `constraints` と `answerFor` を見直すよう書く。質問の流れが変わって `constraints` が実際と合わなくなったときに失敗することを、使い捨ての変更（たとえば一時的に制約か流れを変える）で確かめ、結果を対応結果に書く。この変更をコミットに残さない。c01〜c32 の世帯の JSON と `cases.json` は変えない。
16. 2 回目の実行（2026-12-10、naoji の依頼）: 開発ドキュメント（`docs/dev_note.md`）の「質問を足したとき」の節に、条件の表の条件と水準（`factors`・`constraints`）を見直すきっかけを書く。次の 4 つとする: 地域を限った制度が足されたとき（居住地の水準。答えを差し替えた世帯も同じ居住地を使うため自動にならない）、質問の流れが変わって起こりえない組み合わせが変わったとき（15 で足したテストが失敗して知らせる）、見積もりのモードが増えたとき、答えを 2 つ以上そろえないと着かない質問ができたとき（着かない質問として失敗して知らせる）。あわせて、質問を足すだけのときと、制度の金額や計算式が変わったときは見直さなくてよいことを書く。テストの文書（`docs/test_note.md`）の件数が変わる場合は数え直す。
17. 2 回目の実行の確かめ: 11 の検査をすべて流し直す。`make check-style` は executor が流せなければ `requires_human` とし、統合のあとに orchestrator が流す。
18. 3 回目の実行（2026-12-10、naoji の依頼）: `dashboard/contract/conditions.ts` を、役割ごとのファイルに分ける。動きは変えない。分け方は次を目安とし、ファイルの名前と境目は executor が決めて理由を個票の対応結果に書く。
    - 条件の表: `factors`・`constraints`・ペアワイズの選び方（`pairwiseCases`・`requiredPairs`・`coveredPairs`・`lowerBound`）
    - 世帯の JSON の作り方: 条件の表の行を答えに読み替える `answerFor`、画面と同じく状態機械で結果まで進める `runFlow` とその周り、答えを差し替える `answerVariants`
    - 型ごとの代表の答え: `representatives`。先頭が条件の表で決めていない質問の答えになること、変数の名前の収集では「はい」「すべて選ぶ」を起点にすること（`broadest`）を、同じファイルの中で読めるようにする
    - 変数の名前の収集: `variableNames`。状態機械を通さず文脈に値を直接入れる理由（起こりえない世帯でもよく、名前を漏れなく集めるため）を書く
19. 3 回目の実行（2026-12-10、naoji の依頼）: 分けた各ファイルの冒頭に、そのファイルの役割と、ほかのファイルとのつながりを書いたコメントを置く。少なくとも 1 か所（世帯の JSON の作り方のファイルなど、入口になるもの）には、条件の表 → 答えへの読み替え → 状態機械で結果まで進める → `toOpenFiscaHousehold` → 世帯の JSON（`households/`）、その流れの答えを 1 つ差し替える → `answers/`、変数の名前の収集 → `variable_names.json`、という全体の流れと、できたファイルを `contract.test.ts` が書き出してコミットし、バックエンドの pytest が読むことを書く。答えは実装（状態機械と質問の定義）から作り、正しさはバックエンドの側で判定することも書く。
20. 3 回目の実行の確かめ: 分けたあとも、`make contract-households` で作り直した `cases.json`・`households/`・`answers/`・`answers.json`・`variable_names.json` に差が出ない（`make check-contract-households` が通り、`git status` で生成物に変更がない）。`contract.test.ts` の import と、失敗の文面にある `conditions.ts` の名前を、分けたあとのファイルに合わせる。開発ドキュメント（`docs/dev_note.md`）とテストの文書（`docs/test_note.md`）で `conditions.ts` を指している箇所も、分けたあとのファイルに合わせる。`dashboard/contract/tsconfig.json` などの設定で、分けたファイルが型の検査と lint の対象に入っていることを確かめる。11 の検査をすべて流し直す。流せなかったものは対応結果に `requires_human` と書く。

## 4. 作業内容

| No  | 作業                                                                                                               | 担当 | 状態 | メモ                                                                                                                    |
| --- | ------------------------------------------------------------------------------------------------------------------ | ---- | ---- | ----------------------------------------------------------------------------------------------------------------------- |
| 1   | `conditions.ts` に流れの実行と答えの差し替えの生成（`answerVariants`）を足し、`answerFor` の既定を代表の先頭にする | DEV  | done | c01〜c32・`cases.json`・`variable_names.json` は変わらないことを `CI=true` の vitest で確かめた                         |
| 2   | `contract.test.ts` に着かない質問の失敗・一覧と世帯の JSON のスナップショット・残りのファイルの確かめを足す        | DEV  | done | 152 件が通る                                                                                                            |
| 3   | `tests/contract` で作った世帯の JSON を `/calculate` と `/spec` に送る                                             | DEV  | done | 378 passed・101 xfailed                                                                                                 |
| 4   | `make test-report` の「契約」の節・`contract_answers.csv`・道具のテスト・README を合わせる                         | DEV  | done | 未分類 0 件、`--write-test-note` で差なし                                                                               |
| 5   | `docs/test_note.md` の契約テストの節と、`docs/dev_note.md` の「質問を足したとき」の節を書く                        | DEV  | done | -                                                                                                                       |
| 6   | `make check-style`（flake8・ruff）と `make` 経由の実行                                                             | DEV  | open | executor のサンドボックスでは `make`・`flake8`・`ruff` の起動が承認待ちで流せなかった。統合のあとに orchestrator が流す |
| 7   | 2 回目: `test_report.py` の FS003（505・506 行）を `# noqa: FS003` で抑える                                        | DEV  | done | flake8 は 2 回目も起動できず、確かめは No 6 に含める                                                                    |
| 8   | 2 回目: `contract.test.ts` に、条件の表の各行の水準と実際に聞かれた質問を比べるテストを足す                        | DEV  | done | 32 件を足し 184 件が通る。使い捨ての流れの変更で 4 行が失敗することを確かめて戻した                                     |
| 9   | 2 回目: `docs/dev_note.md` に条件と水準を見直すきっかけを書き、`docs/test_note.md` の件数を数え直す                | DEV  | done | Vitest 152 → 184                                                                                                        |
| 10  | 3 回目: `conditions.ts` を役割ごとの 4 ファイルに分け、各ファイルの冒頭に役割とつながりのコメントを置く            | DEV  | done | 184 件が通り、`CI=true` の比較で生成物に差なし                                                                          |
| 11  | 3 回目: `contract.test.ts` の import と失敗の文面、`docs/dev_note.md`・`docs/test_note.md` のファイル名を合わせる  | DEV  | done | -                                                                                                                       |

## 5. 対応結果

製品のリポジトリ（`feature/frontend-backend-contract`）で、契約テストの世帯の JSON を、質問の状態機械を通して質問の答えを 1 つずつ差し替えて自動で作るようにした。上流に出すもの（コード・文書）には登録簿の ID を書いていない。

### 作り方（完了条件 2・3・5）

- 答えの候補は `conditions.ts` の `representatives`（変数の名前の照合と同じもの）を使い回した。`answerFor` で決めていない質問はエラーにせず `representatives(key)[0]` を答える。このため、はい/いいえの代表を `[false, true]`、複数選択の代表を `[[], すべて, 1 つずつ…]` の順にした。変数の名前の照合の起点はこれまでどおり「はい」「すべて選ぶ」にした（`broadest`）。起点を先頭にすると、結果の画面の名前の一覧から埼玉県・富士見市の制度などの 5 つの名前が抜けたためである。c01〜c32 の世帯の JSON・`cases.json`・`variable_names.json` は変わっていない。
- 質問ごとに、c01 から順に見て最初にその質問に着く流れを起点にした。その流れでその質問に最初に聞かれた世帯員の答えだけを差し替え（起点で答えたものと同じ代表は除く）、残りは条件の表の回答で状態機械を結果まで進め、`toOpenFiscaHousehold` で作る。差し替えで初めて着く質問は、その流れを起点に同じことを繰り返す（幅優先、決まった順）。状態機械の文脈に値は直接入れていない。
- 世帯員は、質問ごとに最初に聞かれた世帯員だけにした。112 件のうち、あなたは 105、1 人目の子どもは 6（高校の質問など、子どもにだけ聞く質問）、配偶者は 1 である。理由: 契約の側で確かめたいのは、その質問の答えの型と選択肢が送る JSON をバックエンドが受け付けるか、である。世帯員ごとに同じ答えを差し替えても変換の同じ分岐を通るものが多く、件数が数倍になる割に見つかるものが増えない。世帯員の違いによる変換の誤りは、フロントエンドの単体テストが受け持つ。
- 件数は 112（55 の質問のすべてを差し替える。差し替えを 2 段重ねたものが 18、3 段重ねたものが 5。どの流れからも着かない質問は 0）。調べの「約 160」より少ないのは、起点で答えたものと同じ代表を除いたためである。

### 置き場と ID（完了条件 6）

- 世帯ごとに 1 ファイルとし、`dashboard/contract/answers/a001.json`〜`a112.json`（112 ファイル、759,710 バイト）に置いた。何をどう差し替えたか（起点の組み合わせ・何番目・質問・世帯員・答え）と着かない質問は `dashboard/contract/answers.json`（44,735 バイト）にまとめた。c01〜c32 は 32 ファイルで 220,428 バイト。
- 理由: c01〜c32 と同じ形にすると、pytest の 1 件と 1 ファイルが対応し、失敗したときにどの世帯かがファイルの名前で分かる。1 つにまとめると、1 か所の変更で大きな 1 ファイルの差になり、レビューで読みにくい。ID は作る順の連番で、質問を足すと後ろの ID がずれるが、`make contract-households` で作り直せば揃う。
- `make check-contract-households` の vitest は、`answers.json` と各世帯の JSON をスナップショットで比べ、`answers/` にある一覧にないファイルも失敗にする（c01〜c32 と同じ `leftovers`）。

### バックエンドとレポート（完了条件 7・8）

- `tests/contract/test_calculate.py` に、作った世帯の JSON を `/calculate` に送るテストと `/spec` に照らすテストを足した（引数の名前は `answer_id`・`spec_answer_id`、結果の種類は「答えの差し替え」「答えの差し替えの仕様」）。`住宅入居費` の strict の `xfail` は、その変数を送る 89 件にも効く。一覧と `answers/` のファイルが対応し、着かない質問がないことも確かめる。
- `make test-report` の「契約」の節に、答えの差し替えの /calculate と仕様の行、件数・計算できた数・仕様に合わない数（うち既知）・着かない質問の数の文を足した。失敗したものと、既知でなく仕様に合わないものは一覧に出す。`contract_answers.csv` を足し、道具のテストと README を合わせた。今の結果は「答えの差し替え: 成功 112・失敗 0 / 112、仕様に合わない: 89（うち既知 89） / 112、着かない質問: 0」。

### 文書（完了条件 9・10）

- `docs/test_note.md`: 答えを差し替えた世帯の JSON の作り方と件数を書き、pytest の件数を 254 から 479 に、vitest を 37 から 152 に数え直した。残っていることに、状態機械そのものの誤りは契約テストでは見つからず、フロントエンドの単体テストと状態機械のテストが受け持つことを足した。
- `docs/dev_note.md`: 「質問を足したとき」の節を足した（契約の側は自動で確かめられること、人が書き足すのは単体テストの期待値と状態機械のテストであること、`factors` を直すのは制度の境目の新しい条件を足したいときであること、`make contract-households` で作り直してコミットすること、着かない質問があるときの直し方）。

### 確かめたこと（完了条件 11）

| 確かめ                                                                                                            | 結果                                                                                                          |
| ----------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- |
| `make check-contract-households` の中身（`CI=true npx vitest run --config vitest.contract.config.mts`）           | 152 passed                                                                                                    |
| `make test-contract` の中身（`python -m pytest tests/contract --maxfail=0 --no-showlocals --contract-results …`） | 378 passed・101 xfailed。かかった時間は、変える前 3.40 秒（242 passed・12 xfailed）、変えたあと 4.18〜5.00 秒 |
| `make check-calculate-mocks` の中身（spec と real の pytest）                                                     | 10 passed・5 passed                                                                                           |
| `python -m pytest tools/test_report tools/make_docs`                                                              | 72 passed                                                                                                     |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`                                         | 通る                                                                                                          |
| `python tools/test_report/report.py --write-test-note`                                                            | `docs/frontend_test_note.md` の差なし（前後の sha1 が同じ）                                                   |
| `python tools/test_report/report.py`（`make test-report` の中身）                                                 | 未分類のテスト 0 件                                                                                           |
| `make check-style`（flake8・ruff）                                                                                | `requires_human`: サンドボックスで `make`・`flake8`・`ruff` を起動できなかった                                |
| `make` の target そのものの起動                                                                                   | `requires_human`: 上の各 target は中身のコマンドを直接流した                                                  |

### 2 回目の実行（2026-12-10、完了条件 14〜17）

- 完了条件 14: `tools/test_report/test_report.py` の `contract_answers.csv` の期待値の 2 行（505・506 行）の末尾に、このファイルのほかの行と同じく `# noqa: FS003` を付けた。orchestrator の flake8 で見つかったのはこの 2 行だけである。flake8 は 2 回目もサンドボックスで起動できなかった（`requires_human`）。
- 完了条件 15: `conditions.ts` に、条件の表の回答で結果まで進めたときに聞かれた質問を返す `askedSteps` を足し、`FactorName` を export した。`contract.test.ts` に、行ごとのテスト「`<ID>` の条件の水準は、実際に聞かれた質問と合う」（32 件）を足した。条件と、確かめに使う質問は次のとおりで、どれもその水準でだけ聞かれる（または人数が決まる）質問を状態機械から選んだ。
  - モード: あなたの `預貯金`（くわしく見積もりでだけ聞く）と `被災前の年収`（地震被災者支援制度見積もりでだけ聞く）。どちらも聞かれなければかんたん見積もり。
  - 世帯の型: 配偶者に何か聞いたか（夫婦・夫婦と子どもでだけ聞く）。
  - 人数: 聞いた子どもの人数（ひとり親・夫婦と子どもでは 1 か 2、ほかは 0）と、聞いた親の人数（親と同居では 1 か 2、ほかは 0）。かんたん見積もりと親と同居の組み合わせのように、親の質問を聞かない流れもこれで分かる。
  - 年齢: あなたの `年齢` を聞いたか（「聞かない」でだけ聞かない）。
  - 災害の状況: あなたの `住宅が被害を受けていますか？`（「聞かない」以外で聞く）と `住宅被害の状況（…）`（全壊・中規模半壊でだけ聞く）。
  - 病気・障害: あなたの `入院中ですか？`（病気で入院でだけ聞く）と `身体障害者手帳を持っていますか？`（身体障害者手帳1級でだけ聞く）。
  - 収入の帯と居住地は、水準によらず同じ質問（`年収`・`被災前の年収`、`寝泊まりしている地域`）を聞くため対象にしない。
  - 失敗の文面は「`c01: 年齢=聞かない では「年齢（あなた）」を聞かないはずだが、実際は聞かれた`」の形で、`conditions.ts` の `constraints` と `answerFor` を見直すよう書く。
  - 使い捨ての変更で確かめた: `dashboard/src/state/questionState.ts` の `寝泊まりしている地域` のかんたん見積もりの分岐（`年収` へ進む）の guard を一時的に `false && isSimpleMode(...)` にし、かんたん見積もりでもあなたの年齢を聞くようにしたところ、新しいテストは c01・c10・c12・c21（年齢=聞かない の行）の 4 件が上の文面で失敗した。そのあと元に戻し、`false && isSimpleMode` が残っていないことを grep で確かめた。c01〜c32・`cases.json` は作り直していない（`CI=true` で比べて通る）。
- 完了条件 16: `docs/dev_note.md` の「質問を足したとき」の節に、`factors`・`constraints` を見直すきっかけの 4 つ（地域を限った制度、質問の流れの変化、見積もりのモードの追加、答えを 2 つ以上そろえないと着かない質問）を、見直すものと気づき方の表で書いた。質問を足すだけのときと、制度の金額や計算式が変わったときは見直さなくてよいことも書いた。`docs/test_note.md` の条件の表の説明に新しいテストを足し、Vitest の件数を 152 から 184 に数え直した（水準と質問の流れ 32・世帯の JSON 32・答えの差し替えの世帯の JSON 112・そのほか 8）。節の数の日付を 12 月 10 日にした。pytest の件数（479）は変わらない。

2 回目の確かめ（完了条件 17）:

| 確かめ                                                                                                  | 結果                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `make check-contract-households` の中身（`CI=true npx vitest run --config vitest.contract.config.mts`） | 184 passed                                                                                                                                           |
| `make test-contract` の中身                                                                             | 378 passed・101 xfailed、4.73 秒（`time` で 5.14 秒）                                                                                                |
| `make check-calculate-mocks` の中身（spec と real の pytest）                                           | 10 passed・5 passed                                                                                                                                  |
| `python -m pytest tools/test_report tools/make_docs`                                                    | 72 passed                                                                                                                                            |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`                               | 通る（`npx tsc --noEmit -p contract/tsconfig.json` も通る。`pretty:check` は 1 回目に `contract.test.ts` の形で失敗し、`prettier --write` で直した） |
| `python tools/test_report/report.py --write-test-note`                                                  | `docs/frontend_test_note.md` の差なし（前後の sha1 が同じ）                                                                                          |
| `python tools/test_report/report.py`                                                                    | 未分類のテスト 0 件。答えの差し替え 112 のうち 112 が計算でき、仕様に合わないもの 89（うち既知 89）、着かない質問なし                                |
| `make check-style`（flake8・ruff）                                                                      | `requires_human`: サンドボックスで `flake8`・`ruff`・`make` の起動が承認待ちで流せなかった                                                           |

### 3 回目の実行（2026-12-10、完了条件 18〜20）

`dashboard/contract/conditions.ts` を次の 4 つに分けた。関数の中身は移しただけで変えていない。

| ファイル             | 置いたもの                                                                                                                                         | 境目の理由                                                                                                                                                            |
| -------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `conditions.ts`      | `factors`・`constraints`・`pairwiseCases`・`requiredPairs`・`coveredPairs`・`lowerBound` と型（`FactorName`・`Conditions`・`ContractCase`）        | 人が制度の境目を狙って決める条件の表だけにする。名前は中身（条件と水準）に合い、`docs/test_note.md` の「選び方は `conditions.ts` にある」がそのまま正しい             |
| `householdFlow.ts`   | `answerFor`・`runFlow`・`answeredContext`・`askedSteps`・`householdFor`・`answerVariants`・`currentDate`、行の水準を値に読み替える表（年齢・年収） | 状態機械を通して世帯の JSON を作る入口。冒頭に完了条件 19 の全体の流れを書いた。`households.ts` は `households/` と紛らわしいため避けた                               |
| `representatives.ts` | `representatives`・`broadest`・`residences`                                                                                                        | 先頭が既定の答えになることと、名前の収集の起点が `broadest` であることを同じファイルで読めるようにした。`residences` は住所の代表と居住地の水準の両方に使うため置いた |
| `variableNames.ts`   | `variableNames` とその周り（`contextWith` など）                                                                                                   | 状態機械を通さず文脈に値を直接入れる理由（起こりえない世帯でもよく、名前を漏れなく集めるため）を冒頭に書いた                                                          |

- 依存の向きは `householdFlow.ts`・`variableNames.ts` → `representatives.ts`、`householdFlow.ts` → `conditions.ts`（型だけ）、`variableNames.ts` → `householdFlow.ts`（`currentDate` だけ）で、循環しない。
- `contract.test.ts` の import を 3 つのファイルに分け、冒頭に全体の流れは `householdFlow.ts` にあると書いた。条件の水準のテストの失敗の文面は「`conditions.ts の constraints（起こりえない組み合わせ）と householdFlow.ts の answerFor（水準からの回答）を見直す`」にした。
- `docs/dev_note.md` の「質問を足したとき」で `answerFor` を指す 2 か所を `householdFlow.ts`、代表の答えを `representatives.ts` に合わせ、`factors` は `dashboard/contract/conditions.ts` のままにした。`docs/test_note.md` の世帯の JSON・答えの差し替え・変数の名前の一覧の説明に、作り方のファイル（`householdFlow.ts`・`representatives.ts`・`variableNames.ts`）を足した。件数は変わらない。
- 設定の確かめ: `dashboard/contract/tsconfig.json` は `include: ["."]` のため、分けたファイルはどれも `npx tsc --noEmit -p contract/tsconfig.json` の対象に入る（通る）。prettier（`npm run pretty:check`、対象は `.`）も対象に入る。lint は `npm run lint` が `eslint src` で、`eslint.config.mjs` の `files` も `src/**` のため、分ける前の `conditions.ts` と同じく `contract/` は lint の対象外である。完了条件 12（CI の設定は変えない）と「動きは変えない」に従い、設定は変えずに残っていることに書いた。

3 回目の確かめ（完了条件 20）:

| 確かめ                                                                                                                  | 結果                                                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `make check-contract-households` の中身（`CI=true npx vitest run --config vitest.contract.config.mts`）                 | 184 passed（分けたあとのコードで作り直した結果が、ディスクの `cases.json`・`households/`・`answers/`・`answers.json`・`variable_names.json` と同じ） |
| `make contract-households` の中身（`npx vitest run --config vitest.contract.config.mts --update`）                      | 184 passed。上の `CI=true` の比較が通ったあとに流したため、生成物の中身は変わらない                                                                  |
| `make test-contract` の中身                                                                                             | 378 passed・101 xfailed、8.23 秒（生成物は変わらないため件数は 2 回目と同じ。時間は 2 回目の 4.73 秒より長いが、マシンの負荷の差とみている）         |
| `make check-calculate-mocks` の中身（spec と real の pytest）                                                           | 10 passed・5 passed                                                                                                                                  |
| `python -m pytest tools/test_report tools/make_docs`                                                                    | 72 passed                                                                                                                                            |
| `dashboard` の `npx tsc --noEmit`・`npx tsc --noEmit -p contract/tsconfig.json`・`npm run lint`・`npm run pretty:check` | 通る                                                                                                                                                 |
| `python tools/test_report/report.py --write-test-note`                                                                  | `docs/frontend_test_note.md` の差なし（前後の sha1 が同じ）                                                                                          |
| `python tools/test_report/report.py`                                                                                    | 未分類のテスト 0 件。答えの差し替え 112 のうち 112 が計算でき、仕様に合わないもの 89（うち既知 89）、着かない質問 0                                  |
| `make check-style`（flake8・ruff）                                                                                      | `requires_human`: サンドボックスで `flake8` の起動が承認待ちで流せなかった。3 回目は Python のファイルを変えていない                                 |
| 製品のリポジトリの `git status`                                                                                         | `requires_human`: サンドボックスで git を起動できなかった                                                                                            |

### 残っていること

- 3 回目の確かめ: 統合のあと、製品のリポジトリの `git status` で、生成物（`cases.json`・`households/`・`answers/`・`answers.json`・`variable_names.json`）に変更がなく、変更が `dashboard/contract/` の 5 つの `.ts`（うち新規 3）と `docs/dev_note.md`・`docs/test_note.md` だけであることを確かめる（`requires_human`）。
- `contract/` は `npm run lint` と CI の型の検査（`npx tsc --noEmit` は `src` だけ）の対象外である。lint と型の検査を CI で効かせるなら、`eslint.config.mjs` と `package.json` の `lint` に `contract` を足し、`test_frontend.yml` に `npx tsc --noEmit -p contract/tsconfig.json` を足す必要がある。CI の設定を変えるため、naoji の判断を待つ。
- `make check-style`・`make test-contract`・`make check-calculate-mocks`・`make check-contract-households` を、統合のあとに `make` で流す（`requires_human`）。`make check-style` では、2 回目に直した `tools/test_report/test_report.py` の FS003 が出ないことを確かめる。
- 製品のリポジトリの git の状態（変更したファイルの一覧）は、サンドボックスで git を起動できず確かめていない。製品の `tmp/hf29_summary.py`・`tmp/hf29_fs003.py` は調べのための一時ファイルで、`.gitignore` の `/tmp` に入る。統合のあと、`dashboard/src/state/questionState.ts` に差がないこと（使い捨ての変更を戻したこと）を `git diff` で確かめる。

## 6. 関連ドキュメント

- [[prj-0001:pjr-gmxa-contract-households-openapi-spec|PJR-GMXA 契約テストで、送る世帯の JSON と応答を OpenAPI の仕様に照らす]]: 仕様の照合と `住宅入居費` の既知の食い違いの由来。
- [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8 上流への PR の区切りごとの現行保証]]: #519 の区切りの保証。
