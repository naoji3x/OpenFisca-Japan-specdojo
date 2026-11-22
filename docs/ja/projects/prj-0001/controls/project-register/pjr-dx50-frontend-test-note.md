---
specdojo:
  id: prj-0001:pjr-dx50-frontend-test-note
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-22T04:43:16Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T06:41:34Z"
  conclusion: docs/test_note.md を足し、アプリの機能を軸に、保証していることと保証していないことを viewpoints.yaml から生成するようにした。生成の区間はプレビューでも見える文で示す（OpenFisca-Japan 36f2c01・31812b8・78ce323・73ceecd、feature/frontend-test-report）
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
- 1 回目の run（2026-11-22、opus-executor、`2c99181`）のあと、naoji の指摘: 「機能」が、テストの機能なのか本番（アプリ）の機能なのか分からない。結論として、何が保証されていないかが分からない。
- specdojo-orchestrator の見立て: 9 つの見出しのうち、質問の流れ・入力欄・計算の送信・結果と窓口・共有・画面の移動とエラーはアプリの機能、画面幅と端末・通しの操作・見た目はテストの観点で、2 種類が混ざっている。`features` もテストのファイルをまとめただけである。「保証していないこと・既知の制約」はテストの作り方の制約の列挙で、「テストが通っても本番で起こりうること」になっていない。
- naoji の判断（2026-11-22、案 A）: この項目を `review` のまま、下の「2 回目の完了条件」を足して流し直す。生成の仕組み（`--write-test-note`・目印のコメント・pytest）は使い続ける。
- 2 回目の run（2026-11-22、`39eefcb`。naoji が commit のタイトルの `\_` を直して `36f2c01`・`31812b8` になった）のあと、naoji の指摘: 生成の区間がどこからどこまでかが分かりにくい。目印は HTML のコメント（`<!-- test-report:features:begin -->`・`end`）だけで、プレビューでは見えない。naoji の判断（2026-11-22、案 A）: 3 回目の完了条件を足して、`review` のまま流し直す。

## 3. 完了条件

- `openfisca-japan:docs/test_note.md` を足す。上の構成の 1〜5 を含み、既存の `docs/` の文体（である調）に合わせる。機能の分け方は executor が決め、理由を対応結果に書く。
- 2 の機能ごとの表は、`openfisca-japan:tools/test_report/` の道具で `viewpoints.yaml` から生成し、`test_note.md` の目印のコメントの間だけを書き換える。機能と、層・ファイル・確かめていること・確かめていないことを対応づける。機能の分け方を YAML に足す場合は、既存の `responsibilities`・`test_descriptions` と二重にならない形にする。生成のコマンドを README と `test_note.md` に書く。
- 生成の区間が `viewpoints.yaml` と食い違っていないこと（生成し直して差がないこと）を、`python -m pytest tools/test_report` のテストで確かめる。
- 3 の「保証していないこと」は、テストのファイルと `viewpoints.yaml` の `exclusions`・`test_descriptions` から事実を拾い、推測で書かない。
- `openfisca-japan:docs/dev_note.md` の「フロントエンド」の節と `docs/index.md` から `test_note.md` へ案内する。流し方の説明は `dev_note.md` に残し、`test_note.md` には書かない（案内だけ）。
- `make test-report` で未分類 0 件のまま、`python -m pytest tools/test_report` がすべて通る。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。
- 実行できなかったコマンドがあれば、コマンドと理由を報告に書く。
- 変えるのは `openfisca-japan:docs/test_note.md`（新規）・`docs/dev_note.md`・`docs/index.md`・`tools/test_report/`。テストとアプリのコードは変えない。上流の文書とコードに登録簿の ID を書かない。

### 2 回目の完了条件（2026-11-22 に追加）

- 文書の軸を**アプリの機能**にし、冒頭に「機能」の定義を書く（利用者が画面で使う、アプリの機能である。テストのファイルのまとまりではない）。機能の案: トップと同意、質問（3 つの見積もりモード）、入力欄、計算の依頼、結果（給付・貸付・窓口）、共有、エラーの画面。足す・分ける・まとめる場合は理由を対応結果に書く。
- 互換（画面幅・ブラウザー・端末）・a11y・見た目・通しの操作は、機能ではなく**品質の観点**として分け、機能ごとの表で、どの観点をどの層で確かめているかが分かるようにする（列にするか、表を分けるかは executor が決め、理由を書く）。
- 機能ごとに、表の上に結論を書く: 「保証していること」と「保証していないこと（テストが通っても本番で起こりうること）」を、それぞれ 1〜3 文で。ファイルごとの表は根拠として残す。結論の文も、`viewpoints.yaml` を正本にして生成するか、人が書く区間に置くかを executor が決め、二重にならない形にする。
- 「保証していないこと・既知の制約」の節を、本番の危険の言い方に書き直し、冒頭に結論の短い一覧を置く。少なくとも次を含め、テストのファイルと設定から根拠を示す: 給付・貸付の金額と受けられるかの判定（フロントエンドのテストはモックの応答で、計算はバックエンドのテストに任せる）、本物の API との形の一致（契約テストがない）、災害モードの通し、実機の端末と OS の IME、a11y の違反（自動の検査は警告だけ）、既知の不具合（`it.fails` の 1 件）。今後の計画は、上流の文書に登録簿の ID を書かずに「今後の課題」として書くか、書かないかを executor が決める。
- `viewpoints.yaml` の `features` を、アプリの機能を軸にした形に作り直す。生成し直して差が出ないことを pytest で確かめる。
- 1 回目の完了条件（`make test-report` で未分類 0 件、`python -m pytest tools/test_report` がすべて通る、`npm run lint`・`npm run pretty:check`、変えるファイルの範囲、登録簿の ID を書かない）は、引き続き満たす。

### 3 回目の完了条件（2026-11-22 に追加）

- 生成の区間の最初と最後に、プレビューでも見える文を `report.py` に出させる。最初の文には、区間がどこまでか（最後の機能の節の名前。生成のときに `features` から作り、機能が増えてもずれない）、正本が `tools/test_report/viewpoints.yaml` であること、作り直すコマンド（`python tools/test_report/report.py --write-test-note`）、手で直さないことを書く。最後の文には、生成した区間がここまでで、ここから下は人が書くことを書く。書き方（引用のブロックなど）は executor が決める。
- 「機能ごとに保証していること」の節の、人が書く説明の文に、この節のどの見出しからどの見出しまでが生成の区間かを 1 文で足す。
- 機械が区間を見つけるための目印のコメント（`begin`・`end`）は残す。
- pytest に、見える文が区間の最初と最後に出ることと、最初の文の「どこまで」が最後の機能の名前と一致することを足す。生成し直して差が出ないことを、引き続き確かめる。
- 1 回目と 2 回目の完了条件は、引き続き満たす。

## 4. 作業内容

| No  | 作業                                                               | 担当 | 状態 | メモ                              |
| --- | ------------------------------------------------------------------ | ---- | ---- | --------------------------------- |
| 1   | 機能の分け方を決め、生成の仕組みを足す                             | DEV  | done | `features` と `--write-test-note` |
| 2   | `test_note.md` を書き、生成の区間を差し込む                        | DEV  | done | 9 機能                            |
| 3   | `dev_note.md`・`index.md` から案内する                             | DEV  | done | -                                 |
| 4   | 生成の食い違いを確かめる pytest を足し、検査を流す                 | DEV  | done | pytest 33 件                      |
| 5   | 2 回目: 軸をアプリの機能にし、結論と保証していないことを書き直す   | DEV  | done | 7 機能・4 観点、pytest 34 件      |
| 6   | 3 回目: 生成の区間の始まりと終わりを、プレビューでも見える文で示す | DEV  | done | 引用の文 2 つ、pytest 35 件       |

## 5. 対応結果

### 実施内容（2026-11-22、opus-executor）

- `openfisca-japan:docs/test_note.md` を新規に足した。構成は 1. テストの層と役割（単体・story・Browser Mode・E2E・見た目の比較）、2. 機能ごとに保証していること（生成）、3. 保証していないこと・既知の制約、4. レポートの読み方、5. 流し方（`dev_note.md` への案内だけ）。前に「方針」の節を置き、正本が `viewpoints.yaml` であることを書いた。文体はである調。
- `openfisca-japan:tools/test_report/viewpoints.yaml` に `features`（機能の名前とテストのファイルの一覧だけ）を足した。説明は持たせず、`test_descriptions` から引くため二重にならない。
- `openfisca-japan:tools/test_report/report.py` に `--write-test-note`（と `--test-note` の出力先）を足した。`<!-- test-report:features:begin -->` と `<!-- test-report:features:end -->` の間だけを、`responsibilities` の表と機能ごとの表（層・ファイル・確かめていること・確かめていないこと）で書き換える。テストの一覧も実行も使わない。機能に置いていない `test_descriptions`、説明のないファイル、存在しないファイル、目印の不足は生成エラーにした。層はファイルの置き場所（`e2e/visual/`・`e2e/`・`.stories.`・`.browser.test.`・それ以外）から決める。
- `openfisca-japan:tools/test_report/test_report.py` に 3 件を足した。生成し直して commit 済みの `docs/test_note.md` と差がないこと、`test_descriptions` の全ファイルが表に出ること、区間の外を変えず不整合をエラーにすること。
- 生成のコマンドを `tools/test_report/README.md`（「機能ごとの説明の文書」の節）と `test_note.md` に書いた。`docs/dev_note.md` の「テスト、linter実行」と `docs/index.md` の目次から `test_note.md` へ案内した。

### 機能の分け方と理由

利用者が画面で行うこと（質問に答える・入力する・計算を送る・結果を見る・共有する・画面を移る）と、画面の外側の条件（画面幅と端末・通しの操作・見た目）で 9 つに分けた。`viewpoints.yaml` の観点（入力・遷移など）で分けると、1 つのファイルが多くの観点にまたがり表が重なるため、ファイル単位の説明と合う機能単位にした。

- 質問の流れと回答の保存: `questionState.test.ts`・`progress.test.ts`・`question.browser.test.tsx`
- 入力欄: 質問テンプレートの 5 ファイル
- 計算の送信: `convert.test.ts`・`hooks/calculate.test.tsx`・`components/calculate/calculate.test.tsx`（送る世帯 JSON、送信と失敗、候補にする制度）
- 結果と窓口: `applicable.browser.test.tsx`・`resultDetails.browser.test.tsx`・`result.stories.tsx`・`resultDetails.stories.tsx`
- 共有: `shareLink.test.ts`・`resultShare.browser.test.tsx`・`resultShare.stories.tsx`
- 画面の移動・同意とエラーの画面: `App.browser.test.tsx`・`errors.stories.tsx`
- 画面幅と端末（互換）: `uiCompatibility.browser.test.tsx`・`questionTemplates.device.test.tsx`（入力欄にも置く。2 つの機能に置くことを許した）
- 通しの操作: E2E の 3 ファイル
- 見た目: `e2e/visual/screens.spec.ts`

### 「保証していないこと」の根拠

推測で書かず、次から拾った。E2E の `page.route` による固定応答（`e2e/SimpleCalculation.spec.ts`・`DetailedCalculation.spec.ts`）、`testSetup.ts` の `onUnhandledRequest: 'error'`、`playwright.config.ts` の `retries: 0` と `testIgnore`、`.storybook/preview.ts` の `a11y: { test: 'todo' }`、`applicable.browser.test.tsx` の `it.fails`、`viewpoints.yaml` の `exclusions` と `test_descriptions`、`dev_note.md` の網羅率の閾値なし・固定データは手作り。

### 検証

- `make test-report`: 1,248 件・対象 153・未取得 0、未分類 0 件。
- `python -m pytest tools/test_report`: 33 件が通る（既存 30 件と追加 3 件）。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。
- 実行できなかったコマンド: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` と `python -m ruff check tools/test_report` は承認待ちで実行できなかった。specdojo-orchestrator が worktree で流す。

### 残課題

- `docs/` は prettier の対象外（`dashboard` の `pretty` だけ）のため、生成の表は桁をそろえない。`docs/` に整形をかけると生成の区間と差が出て pytest が失敗するので、その場合は `--write-test-note` で戻す。

### 2 回目の実施内容（2026-11-22、opus-executor）

- `openfisca-japan:tools/test_report/viewpoints.yaml` の `features` をアプリの機能を軸に作り直し、品質の観点の `qualities`（`compatibility`・`a11y`・`visual`・`journey`）を足した。各機能は `name`・`guarantees`・`risks`・`files` を持つ。`files` の要素が文字列なら機能の振る舞いを確かめるファイル、`{file, qualities}` ならその機能についてどの観点を確かめるか（振る舞いも確かめるときは `behavior` を並べる）を示す。
- `openfisca-japan:tools/test_report/report.py` の `feature_lines` を書き直した。生成の区間は、品質の観点の表、段階ごとの受け持ち、機能ごとの観点と層の表（機能 × 振る舞い・互換・a11y・見た目・通しの操作。ますは層、確かめていなければ「なし」）、機能ごとの結論 2 つ（保証していること・保証していないこと）と根拠のファイルの表（層・ファイル・観点・確かめていること・確かめていないこと）である。結論のない機能、知らない観点、`{file, qualities}` の形の誤りは生成エラーにした。
- `openfisca-japan:docs/test_note.md` の人が書く部分を書き直した。冒頭に「機能と品質の観点」の節を置き、機能を「利用者が画面で使う、アプリの機能である。テストのファイルのまとまりではない」と定義し、7 機能の一覧と観点の分け方の理由を書いた。「保証していないこと・既知の制約」は冒頭に本番の危険の 6 項目の一覧を置き、項目ごとの根拠（ファイルと設定）、テストの作り方による制約の順にした。
- `openfisca-japan:tools/test_report/test_report.py` に 1 件を足し（機能に結論があり、観点が機能と別の軸であること）、既存の 1 件を新しい形に合わせて直した（`behavior` と観点、結論の文の結合、知らない観点・結論のない機能のエラー）。
- `openfisca-japan:tools/test_report/README.md`・`docs/dev_note.md`・`docs/index.md` の案内を新しい構成に合わせた（`index.md` に「機能と品質の観点」を足した）。

### 2 回目の機能の分け方と理由

案の 7 つ（トップと同意、質問（3 つの見積もりモード）、入力欄、計算の依頼、結果（給付・貸付・窓口）、共有、エラーの画面）をそのまま使い、足す・分ける・まとめることはしなかった。

- 計算の依頼には、フロントエンドで困りごとから候補にする制度を選ぶこと（`components/calculate/calculate.test.tsx`）も含めた。結果の正しさの前提であり、契約テストがない危険がここに集まるため、結果とは分けた。
- プライバシーポリシーの画面は `exclusions` で対象外の説明だけの画面なので、別の機能にせずトップと同意に含めた。
- 1 つのファイルが複数の機能にまたがる場合は、それぞれの機能に置いた（`App.browser.test.tsx`・`uiCompatibility.browser.test.tsx`・`result.stories.tsx`・E2E・見た目の比較など）。

### 品質の観点の示し方と理由

互換・a11y・見た目・通しの操作は `qualities` に分け、機能ではない軸にした。示し方は、機能 × 観点の表を 1 つ（ますは層）と、根拠のファイルの表の「観点」の列の 2 段にした。観点ごとに表を分けると、同じ機能が 4 つの表に散らばり、機能ごとの空き（例: 共有の互換・見た目・通しの操作が「なし」、計算の依頼の a11y が「なし」）が読み取りにくくなるため、列にした。

### 結論の文の置き場所と理由

機能ごとの結論（保証していること・保証していないこと）は `features` の `guarantees`・`risks` を正本にして生成する。結論は機能単位の要約だけを書き、ファイルごとの説明は `test_descriptions` から引くので二重にならない。人が書く区間に置くと、`features` の根拠のファイルを変えたときに結論と表がずれても pytest で見つからないため、生成側に置いた。

### 「保証していないこと」の根拠（2 回目）

冒頭の一覧の 6 項目と根拠は次のとおりで、推測では書いていない。

- 給付・貸付の金額と判定: `src/mocks/calculate/*.response.json` は手作り、`src/mocks/calculateFixtures.ts` のコメント（表示のための固定データで適格性の主張ではない）、結果のファイルの `does_not_verify`。計算は `openfisca_japan/tests` の YAML のテスト（`make test`）に任せる。
- 本物の API との形の一致（契約テストなし）: `src/testSetup.ts` の `onUnhandledRequest: 'error'`、E2E と `e2e/visual/screens.spec.ts` の `page.route`、`hooks/calculate.test.tsx`・`state/convert.test.ts` の `does_not_verify`、`dev_note.md` の再記録の手順（人の確認）。
- 地震被災者支援のモードの通し: `e2e/` の spec が 3 つだけであること、`DetailedCalculation.spec.ts` の `does_not_verify`。
- 実機の端末と OS の IME: `questionTemplates.device.test.tsx`（jsdom で UA）と `does_not_verify`、`playwright.config.ts` の `devices` による模倣。
- a11y の違反: `.storybook/preview.ts` の `a11y: { test: 'todo' }`。
- 既知の不具合: `applicable.browser.test.tsx` の `it.fails` の 1 件。

今後の課題の計画は、上流の文書に登録簿の ID を書かないため、`test_note.md` には書かないことにした。

### 2 回目の検証

- `python tools/test_report/report.py --write-test-note` で区間を生成した。
- `make test-report`: 1,248 件・対象 153・未取得 0、未分類 0 件。
- `python -m pytest tools/test_report`: 34 件が通る。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。
- 上流の変えたファイルに登録簿の ID がないことを grep で確かめた。
- 実行できなかったコマンド: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` と `python -m ruff check tools/test_report` は、1 回目と同じく承認待ちで実行できなかった。specdojo-orchestrator が worktree で流す。

### 3 回目の実施内容（2026-11-22、opus-executor）

- `openfisca-japan:tools/test_report/report.py`: 生成の区間の最初にあった HTML のコメントを、プレビューでも見える引用のブロックに替えた。最初の文は `note_start` で作り、「ここから生成した区間（「品質の観点」から「<最後の機能>」の節まで）」、正本が `tools/test_report/viewpoints.yaml` であること、作り直すコマンド（`python tools/test_report/report.py --write-test-note`）、手で直さないことを書く。最後の機能の名前は生成のときに `features[-1]` から取るので、機能が増えてもずれない。区間の最後には `NOTE_FINISH`（「生成した区間はここまで。ここから下は人が書く。」）を出す。目印のコメント（`begin`・`end`）は残し、機械が区間を見つけるのは引き続きこれだけである。
- 書き方は引用のブロック（`>` と太字）にした。HTML のコメントと違ってプレビューで見え、見出しや表と見分けやすい。また見出しにしないので、`index.md` の目次やページ内の見出しの並びを変えない。
- `openfisca-japan:docs/test_note.md`: 「機能ごとに保証していること」の人が書く説明に、「この節のうち、「品質の観点」の見出しから最後の機能の見出しの節までが生成の区間」である旨の 1 文を足した。人が書く文には最後の機能の名前を書かず（機能が増えたときに人の文だけ古くならないように）、具体の名前は生成の最初の文に任せた。区間は `--write-test-note` で生成し直した。
- `openfisca-japan:tools/test_report/test_report.py`: `test_test_note_region_shows_visible_start_and_finish` を足した。区間の最初と最後の行が見える文（`>` で始まる）であること、最初の文の「どこまで」が `features` の最後の機能の名前と一致し、その名前が区間の最後の見出しであること、正本・コマンド・「手で直さない」を含むこと、commit 済みの `docs/test_note.md` の区間でも最初と最後がその文であること、機能を足すと「どこまで」が新しい最後の機能に変わることを確かめる。生成し直して差が出ないことは既存の `test_test_note_region_matches_definitions` が引き続き確かめる。
- `openfisca-japan:tools/test_report/README.md`: 「機能ごとの説明の文書」の節に、見える文の中身と、目印のコメントが機械のための区切りであることを足した。

### 3 回目の検証

- `python tools/test_report/report.py --write-test-note` で区間を生成し直した。
- `python -m pytest tools/test_report`: 35 件が通る（2 回目の 34 件と追加 1 件）。
- `make test-report`: 1,248 件・対象 153・未取得 0、未分類 0 件。
- `dashboard` で `npm run lint`・`npm run pretty:check` が通る。
- 上流の `docs/`・`tools/test_report/` に登録簿の ID がないことを grep で確かめた。
- 実行できなかったコマンド: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` と `python -m ruff check tools/test_report` は、承認待ちで実行できなかった。`setup.cfg` で E501 は無視されており、import の並びは既存の順に合わせた。specdojo-orchestrator が worktree で流す。

### specdojo-orchestrator の確かめと直し（2026-11-22）

- naoji が、runner が付けた commit のタイトルの `docs/test\_note.md` を `docs/test_note.md` に直した（`git rebase -i` の `reword` と `git commit --amend`）。中身は変わらず、hash は `2c99181` → `36f2c01`、`39eefcb` → `31812b8`、`1d45949` → `78ce323` になった。
- naoji の指摘を受け、specdojo-orchestrator が `docs/test_note.md` の「方針」の 1 文を直した（`73ceecd`、naoji の承認）。「『機能ごとに保証していること』の節は、生成した区間であり」を、「節のうち『品質の観点』から最後の機能の節までは生成した区間であり（中略）節の頭の説明は人が書く」にした。生成の区間の外で、生成し直しても区間は変わらない。
- 統合したあとの `feature/frontend-test-report`（`73ceecd`）で、`make test-report`（未分類 0 件）、`python -m pytest tools/test_report`（35 件）、`dashboard` の `npm run lint`・`npm run pretty:check` が通り、生成し直して差が出ないことを確かめた。上流の文書とコードに登録簿の ID はない。3 回の run とも、executor のコマンドは承認待ちで止まらず、個票の対応結果は executor が書いた（PJR-0P7B の直しの確かめ）。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 関連: [[prj-0001:pjr-bpcc-frontend-test-report-classify|PJR-BPCC]]（テストの分類と説明）、[[prj-0001:pjr-ssbd-frontend-test-report-csv|PJR-SSBD]]（CSV の出力。この項目の後に流す）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
