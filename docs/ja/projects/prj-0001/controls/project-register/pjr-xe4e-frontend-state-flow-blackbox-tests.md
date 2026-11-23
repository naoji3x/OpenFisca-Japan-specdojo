---
specdojo:
  id: prj-0001:pjr-xe4e-frontend-state-flow-blackbox-tests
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
  registered_at: "2026-11-15T01:56:39Z"
  due_on: "2026-11-30"
  block_reason: "executor reported incomplete: source_index.mjs が `it.fails` と変数を含むテンプレート文字列の名前のタグを読むようにし、test_report.py にテストを足し、docs/test_note.md の件数と要約を直した。結果と網羅率を取り直し、make test-report は 1,273 件成功・未分類 0 件、pytest は 6…"
  derived_from:
    - PJR-1EB8
  commit_type: test
---

# PJR-XE4E Recoil に依存しない、画面の操作だけで流れを確かめるテストを足す

## 1. 概要

今のテストの多くは準備で RecoilRoot に状態を直接入れており、状態管理の置き換えでテストも書き換えることになる。準備で状態に触れず、画面の操作だけで、答える・結果・戻って答え直す・共有 URL で開き直す流れを確かめるテストを足す。

## 2. 入力

- naoji の判断（2026-11-15）: 状態管理を Recoil から React 標準の `useSyncExternalStore` による小さな入れ物に置き換える（[[prj-0001:pjr-b1zq-frontend-recoil-to-jotai|PJR-B1ZQ]]）前に、状態に触れずに画面の操作だけで流れを確かめるテストを足す。B1ZQ はこの項目を先に終わっているべき項目にした。
- 今のテストの多くは、準備で `RecoilRoot` に状態を直接入れている（区切り 1 の `questionTemplateTestUtils.tsx`・`resultTestUtils.tsx`、区切り 2.5 の `calculate.test.tsx`・`shareResultTestUtils.tsx` など）。状態管理を置き換えると、これらのテストの準備も書き換えることになり、置き換えの前後の比較には使えない。
- 区切り 6 のあとに、上流への PR の区切りとして行う。統合先は、流す前に決める。
- executor はネットワークに出られず、サンドボックスではブラウザーや Docker を起動できないことがある。`test:ui` と見た目の比較は `requires_human` としてよく、統合のあとに orchestrator が 3 回流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。
- 描画のあとに現れる要素は `find…` か `expect.poll` で待って探す。子の要素と文字が混ざる要素は、役割と名前で探す。Chakra UI の内部の class 名や DOM の細かい構造には頼らない。アプリの不具合を見つけたら、正しい期待値で書いて Vitest の `it.fails` にし、「5. 対応結果」に書く（区切り 2.5 の決まり）。

## 3. 完了条件

- テストの準備で、状態（Recoil の `RecoilRoot` の初期値、`atom` の値など）に直接触れない。アプリ全体（ルーティングを含む `App` かそれに近いもの）を描画し、計算の API の応答だけを差し替えて、画面の操作だけで次の流れを確かめる（Browser Mode）。
  - かんたん・くわしく・災害の各モードで、トップから同意・答える・結果まで進み、結果の画面に期待する制度が出る。
  - 結果の画面から戻って答えを変え、もう一度結果まで進むと、結果が答えに合わせて変わる（前の答えや結果が残らない）。
  - 結果の画面の共有 URL を、新しい描画（状態が空の状態）で開くと、同じ結果とモードが出る。
  - 途中で戻ると、前の答えが入った状態で表示される。
- 状態管理の置き換え（PJR-B1ZQ）のあとも、**このテストを書き換えずに**通すことを前提にする。そのため、状態の名前・型・置き場所に依存するコードをテストに書かない（読み込む補助も含む）。依存してしまう箇所があれば、その理由を書く。
- 今のテストのうち、準備で状態に直接触れているものを一覧にし、「5. 対応結果」に書く（B1ZQ で書き換える対象になる）。
- `dashboard` で `npm run test`・`test:ui`・`build`・`lint`・`pretty:check`・`test:e2e` が通る。アプリのコードは変えない。
- 足したテストを、`openfisca-japan:tools/test_report/viewpoints.yaml` の観点のタグか規則（`bindings`）で分類し、`test_descriptions` に確かめていること・確かめていないことの説明を足す（手順は `openfisca-japan:docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」）。`python tools/test_report/report.py --write-test-note` で `docs/frontend_test_note.md` を作り直し、`make test-report` で未分類が 0 件のまま、`python -m pytest tools/test_report` が通る。Python を変えた場合は、リポジトリのルートで `make check-style` も通る。
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。保護された設定（`dashboard/package.json`・`.github/workflows/**` など）は書き換えず、変更が要る場合は変更案を「5. 対応結果」と報告の `handoff` に書く。

2 回目（2026-11-23、orchestrator の確かめで見つかったこと）:

- `openfisca-japan:tools/test_report/source_index.mjs` が、`it.fails(…)` と、名前が変数を含むテンプレート文字列（例: `` `shows … in ${mode.name}` ``）のテストのタグを読めるようにする。今は読む関数の形に `fails` がなく、名前が文字列でない宣言を読み飛ばすため、`appFlow.browser.test.tsx` の 5 件がタグを書いても未分類になる。行で突き合わせる今の仕組みは変えない。
- `openfisca-japan:tools/test_report/test_report.py` に、上の 2 つの書き方のタグが読まれることを確かめるテストを足す。`python -m pytest tools/test_report tools/make_docs` がすべて通る。
- 結果と網羅率を `openfisca-japan:tools/test_report/README.md` の手順で取り直し、`make test-report` で未分類が 0 件になる。
- `openfisca-japan:docs/test_note.md` のフロントエンドの件数を、今の数（単体 9 ファイル 1,100・コンポーネント 14 ファイル 143・E2E 4 ファイル 30、合わせて 1,273）とテストのない確認ケースの数に直し、要約の文の「起こりうること」に、結果から戻って答え直せないことを足す。`--write-test-note` で作り直しても差が出ない。
- テストのファイル（`appFlow.browser.test.tsx`）とアプリのコードは変えない。見つけた 2 件の不具合は別の issue で扱う。
- プロダクトのリポジトリでコマンドを流せない場合は、流せなかったコマンドを対応結果に書き、未完了と報告する。

## 4. 作業内容

| No  | 作業                                       | 担当 | 状態 | メモ                                                                                                                                                                     |
| --- | ------------------------------------------ | ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | 状態に直接触れているテストを一覧にする     | DEV  | done | 「5. 対応結果」の「状態に直接触れている今のテスト」                                                                                                                      |
| 2   | 画面の操作だけで流れを確かめるテストを足す | DEV  | done | `openfisca-japan:dashboard/src/appFlow.browser.test.tsx`。executor のサンドボックスでは製品リポジトリのコマンドを実行できず、検査は人が流す（「5. 対応結果」の「検査」） |

## 5. 対応結果

### 足したテスト

`openfisca-japan:dashboard/src/appFlow.browser.test.tsx`（Browser Mode、7 件）。準備では `TestProviders` に初期値を渡さずに `App` を描画し、`fetch` を差し替えて計算の API の応答だけを返す。テストのファイルは状態の名前・型・置き場所を読み込まない。

| 完了条件                                      | テスト                                                                                                                                                                                                              |
| --------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 3 モードで同意・答える・結果に期待する制度    | `shows the calculated result in <モード>`（3 件）。結果の貸付の制度とモードの表示、送った住所と子一覧を確かめる                                                                                                     |
| 途中で戻ると前の答えが入っている              | `restores earlier answers when going back in the middle of the questions`。前へで金額と住所が戻り、その答えで送ることを確かめる                                                                                     |
| 結果から戻って答えを変えると結果が変わる      | `it.fails` の 2 件（下の「見つけた不具合」）                                                                                                                                                                        |
| 共有 URL を新しい描画で開くと同じ結果とモード | `reopens the copied result link in a new render with the same result and mode`。コピーした URL を描画し直して開き、同じ制度・モード・送る住所と子一覧が出ること、同意が残らないこと（状態が空であること）を確かめる |

- 応答は `calculateFixtures` の `loan-only`（子どもなし）と `both`（子どもあり）を、送られた世帯の子一覧で選ぶ。答えで結果が変わることを画面で見分けるためである。
- 応答の日付は、送られた世帯の日付に置き換える。アプリは日付を状態の既定値（今日）から決めるため、状態に日付を入れずに固定の応答と合わせるには、時計を固定するか応答を合わせるかになる。時計の固定はモジュールを読み込む時点に依存するため、応答の側を合わせた。

### 状態への依存が残る箇所と、その理由

- `TestProviders`（`questionTemplateTestUtils.tsx`）。`App` は `main.tsx` と同じ provider がないと描画できず、アプリのコードは変えないため、既存の共有の provider を初期値なしで使う。PJR-B1ZQ ではこの部品の中身だけを置き換え、テストのファイルは書き換えない。
- PJR-B1ZQ の入れ物がモジュールに 1 つだけ置く形になる場合、描画ごとに状態が空から始まらないと、共有のテストの最後の確認（同意を求め直す）が落ちる。描画のたびに新しい入れ物を作るか、`TestProviders` で空に戻せるようにする必要がある。この確認は、状態が描画をまたいで残ることを見つけるために置いた。

### 見つけた不具合（`it.fails`）

- `changes an answer after going back from the result with the browser`: 結果の画面からブラウザーで戻ると、質問の画面が結果の状態のまま開き、すぐ結果へ移る。答えを変えられない。
- `starts a new estimate from the home button after a result`: 結果のあとにホームから同じモードを選んでも、質問の状態機械が結果の状態で `reset` を受け付けず、前の結果へ戻される（`App.tsx` の「ホームボタンを押したらリセットする」の TODO と同じ問題）。
- どちらも静的な読み取りによる判断で、まだ実行で確かめていない。`it.fails` が「通らない」と報告された場合は不具合でない可能性があり、期待値を見直す。

### 状態に直接触れている今のテスト（PJR-B1ZQ で書き換える対象）

| ファイル                                                          | 触れ方                                                                                                     |
| ----------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `src/components/questions/template/questionTemplateTestUtils.tsx` | `TestProviders`（`RecoilRoot` と `initializeState`）、`QuestionValidity` が `questionValidatedAtom` を読む |
| `src/mocks/resultTestUtils.tsx`                                   | `ResultTestPage` が `currentDateAtom`・`householdAtom` を入れる                                            |
| `src/mocks/shareResultTestUtils.tsx`                              | `SharedResultTestPage` が `currentDateAtom` を入れる                                                       |
| `src/mocks/resultDetailsTestUtils.tsx`                            | `ResultDetailsTestPage` が `currentDateAtom`・`householdAtom` を入れる                                     |
| `src/components/calculate/calculate.test.tsx`                     | `RecoilRoot` を直接使い、`currentDateAtom`・`householdAtom` を入れ、`frontendHouseholdAtom` を読む         |
| `src/App.browser.test.tsx`                                        | `currentDateAtom` を入れる                                                                                 |
| `src/components/questions/question.browser.test.tsx`              | `currentDateAtom` を入れ、`householdAtom`・`frontendHouseholdAtom` を読む                                  |
| `src/components/result/applicable.browser.test.tsx`               | `currentDateAtom`・`householdAtom` を入れる                                                                |
| `src/components/layout/uiCompatibility.browser.test.tsx`          | `currentDateAtom` を入れる                                                                                 |

上の補助を通して間接に触れるもの: `result.stories.tsx`・`errors.stories.tsx`（`resultTestUtils`）、`resultShare.browser.test.tsx`・`resultShare.stories.tsx`（`shareResultTestUtils`）、`resultDetails.browser.test.tsx`・`resultDetails.stories.tsx`（`resultDetailsTestUtils`）、`questionTemplates.test.tsx`・`questionTemplates.device.test.tsx`・`questionTemplates.input.browser.test.tsx`・`questionTemplates.stories.tsx`・`ageQuestionTemplate.browser.test.tsx`（`TestProviders`・`QuestionValidity`）。パスは `openfisca-japan:dashboard/` からの相対である。

### テストのレポートの定義

- 足したテストは宣言にタグを書き、`openfisca-japan:tools/test_report/viewpoints.yaml` の `bindings` で `file:src/App.tsx`・`route:/result`・3 つのモードとルート・`topPage.tsx`・`TermsModal.tsx`・`question.tsx`・`result.tsx` に結び付けた。`test_descriptions` に確かめていること・確かめていないことを足し、`features` の「質問」と「共有」に置いた。
- `openfisca-japan:docs/frontend_test_note.md` の生成の区間は、`report.py` の生成の規則に合わせて手で直した（コマンドを実行できなかったため）。人が書く「既知の制約」に答え直せない不具合を足した。

### 検査

- executor のサンドボックスでは、製品リポジトリでの `npm`・`node_modules/.bin`・`python` の実行が許可されず、`dashboard` の `npm run test`・`test:ui`・`build`・`lint`・`pretty:check`・`test:e2e`、`report.py --write-test-note`、`make test-report`、`python -m pytest tools/test_report` は流していない。統合のあとに人か orchestrator が流す。
- プロジェクトの prettier（3.8）で、足したテストの整形が合うことは確かめた（製品の prettier は 3.0.3）。
- アプリのコード・依存・保護された設定は変えていない。Python は変えていないため `make check-style` は不要である。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
- 後続の項目: [[prj-0001:pjr-b1zq-frontend-recoil-to-jotai|PJR-B1ZQ]]（状態管理の置き換え）
