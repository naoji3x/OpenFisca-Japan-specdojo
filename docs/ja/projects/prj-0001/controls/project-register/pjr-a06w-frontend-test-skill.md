---
specdojo:
  id: prj-0001:pjr-a06w-frontend-test-skill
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
  registered_at: "2026-11-23T04:53:15Z"
  due_on: null
  completed_at: "2026-11-23T11:33:14Z"
  conclusion: フロントエンドのテストを作る skill（.agents/skills/frontend-test/SKILL.md と .claude/commands からの symlink）を足し、テストの文書からリンクし、質問を足す skill と手順の文書を重なるテストの整理のあとの手順に合わせた（feature/frontend-flow-tests の 798994c・9db7207・c4e660c）
  derived_from:
    - PJR-0WJH
  commit_type: docs
---

# PJR-A06W フロントエンドのテストを作る skill を足し、テストの文書からリンクする

## 1. 概要

タグの選び方、新しいファイルの bindings と test_descriptions、テストの文書の作り直し、未分類が 0 件かの確認までの手順を skill にし、区切り 6.5 のテストの種類を含めて frontend_test_note.md と dev_note.md からリンクする

## 2. 入力

- 2026-11-23 の PR #514 のレビュー（Syuparn）：生成の文書には適切なタグが要るので、フロントエンドのテストを作る skill を作り、文書からリンクしてはどうか
- 2026-11-23 の naoji の判断：XState のテストの整理（PJR-TW7J）もあるため、#514 ではなく区切り 6.5 の PR に入れる

- 2026-11-23 の naoji の判断：XState の重なるテストの整理（PJR-TW7J）のあとに、整理したあとの手順で skill を作る。TW7J は完了した（`feature/frontend-flow-tests` の `3574dcf`）。
- TW7J の申し送り：既にある `add-question` の skill（`.agents/skills/add-question/SKILL.md`）の 5 の手順（テストファイルを更新する）が、消したテストを書く前提のままである。道すじのテストの `reachable` と、`tools/test_report/viewpoints.yaml` の `bindings` の質問の一覧をそろえる手順も、どこにも手順として書かれていない（漏れても誤りにならず、レポートに「テストなし」と出るだけ）。
- `.agents/skills/` と `.claude/` は保護された設定で、executor は書けない。既にある skill は `.agents/skills/<名前>/SKILL.md` に置き、`.claude/commands/<名前>.md` から symlink を張っている（例: `openfisca-test`。先頭に `name` と `description` を持つ）。

## 3. 完了条件

- 作業は `openfisca-japan` の `feature/frontend-flow-tests` に積む。アプリのコード（`dashboard/src` のテスト以外）とテストの本体は変えない。
- フロントエンドのテストを作る skill の全文を、`.agents/skills/frontend-test/SKILL.md` に置く形で作る。保護された設定のため、executor はファイルを作らず、全文を「5. 対応結果」と報告の `handoff` に書く（オーケストレーターが、利用者の承認のもとで置き、`.claude/commands/frontend-test.md` から symlink を張る）。先頭は既にある `openfisca-test` の skill と同じく `name` と `description` を持つ。
- skill には、次を順に書く。細かい規則は `docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」と `tools/test_report/README.md` へリンクし、同じ説明を二度書かない。
  1. 確かめたいことごとに、どの種類のテストを書くか（単体の node・jsdom、Browser Mode のコンポーネント、story、E2E、見た目の比較、状態の機械の行き先のテストと道すじのテスト、画面の操作だけで流れを確かめるテスト）。それぞれのファイルの場所と流し方。
  2. 観点のタグの選び方と付け方（`viewpoints.yaml` の観点と条件、`観点:条件` の形、`dashboard/testReportTags.ts` は生成物であること、観点や条件を足したときの `--write-tags`）。
  3. 新しいテストのファイルを足すときに `viewpoints.yaml` で書くこと（`bindings`・`test_descriptions`・`features`・`classification_rules`）と、書かないとどうなるか。
  4. 質問を足すときのテスト：`questionState.test.ts` には行き先のテストだけを書き、答えの保存と戻る動きは道すじのテストに任せる。新しい質問を、道すじのテストのそのモードの `reachable` と、`viewpoints.yaml` の `bindings` の両方に足す。
  5. 書いたあとに流すこと：テストの本体、`python tools/test_report/report.py --write-test-note`、`make test-report`（未分類のテストと説明のないファイルが 0 件）、道具を変えたときの `python -m pytest tools/test_report tools/make_docs`。
- skill に書くファイルの場所・コマンド・キーの名前は、`feature/frontend-flow-tests` の今のファイルを読んで、実在することを確かめる。確かめられないものは書かない。
- `docs/frontend_test_note.md` の人が書く部分（生成の区間の外）と、`docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」の節から、skill（`.agents/skills/frontend-test/SKILL.md`）へリンクする。生成の区間は手で直さない。
- 既にある `add-question` の skill の 5 の手順を、上の 4 に合わせて直す案を、「5. 対応結果」と報告の `handoff` に書く（保護された設定のため、executor は書き換えない）。`docs/add_frontend_question.md` のチェックリストに、テストの項目（行き先のテスト、`reachable`、`bindings`、`make test-report`）を足す。
- 次の検査が通る：`python -m pytest tools/test_report tools/make_docs`、`python tools/test_report/report.py --write-test-note` のあとに `docs/frontend_test_note.md` の差がない、`make test-report`（未分類 0）、`dashboard` で `npm run lint`・`npm run pretty:check`。executor の環境で流せない検査は、流せなかったことを「5. 対応結果」に書く。
- 上流の文書・コード・コメントと skill に、登録簿の ID やリンクを書かない。`*`・`_` を含む語はコードの書式にする。

## 4. 作業内容

| No  | 作業                                                                   | 担当 | 状態 | メモ                                                                                                                                         |
| --- | ---------------------------------------------------------------------- | ---- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | skill の全文を書く                                                     | DEV  | done | 全文を「5. 対応結果」に載せた。ファイルの場所・コマンド・キーは `feature/frontend-flow-tests` の今のファイルで確かめた                       |
| 2   | 文書から skill へリンクし、質問を足す手順のチェックリストを直す        | DEV  | done | `docs/frontend_test_note.md` の「流し方」（生成の区間の外）、`docs/dev_note.md` の該当の節、`docs/add_frontend_question.md` のチェックリスト |
| 3   | `add-question` の skill の直しの案を書く                               | DEV  | done | 案を「5. 対応結果」に載せた                                                                                                                  |
| 4   | skill を置き、symlink を張る（オーケストレーター、利用者の承認のもと） | DEV  | done | `9db7207` で当てた。`add_frontend_question.md` の直しは `c4e660c`                                                                            |

## 5. 対応結果

- `openfisca-japan` で変えたファイル（アプリのコードとテストの本体は変えていない）:
  - `docs/dev_note.md`: 「テストを足すときに、テストのレポートの定義で直すこと」の節の終わりに、skill（`../.agents/skills/frontend-test/SKILL.md`）へのリンクを足した。
  - `docs/frontend_test_note.md`: 人が書く「流し方」の節に、skill へのリンクを足した。生成の区間は手で直していない。
  - `docs/add_frontend_question.md`: チェックリストに、行き先のテストと `skipUntil`、`reachable`、道すじのテストの `bindings`、`make test-report`（未分類と説明のないファイルが 0 件）の 4 項目を足した。
- 検査（`openfisca-japan` で流した）:
  - `python -m pytest tools/test_report tools/make_docs`: 70 件が通った。
  - `python tools/test_report/report.py --write-test-note`: 生成の区間に差は出なかった。生成し直した結果と commit 済みの文書を比べる pytest が通ったことで確かめた。
  - `make test-report`: 未分類のテストは 0 件、説明のないファイルもなかった。executor の環境では、コンポーネント（story・Browser Mode）の一覧を取れなかった（Vite の `configLoader` の警告が出た）。このため、その段階の件数はレポートに入っていない。ブラウザーのある環境で `make test-report` を流し直し、コンポーネントの段階でも未分類が 0 件か確かめる必要がある。
  - `dashboard` で `npm run lint`・`npm run pretty:check`: どちらも通った。
- skill の全文。`.agents/skills/frontend-test/SKILL.md` に置き、`.claude/commands/frontend-test.md` から `../../.agents/skills/frontend-test/SKILL.md` へ symlink を張る（オーケストレーターが、利用者の承認のもとで行う）。同じ全文を作業用に `tmp/frontend-test-SKILL.md` にも置いた（commit されない）:

```markdown
---
name: frontend-test
description: dashboard（フロントエンド）のテストを足す・直すときの手順。確かめたいことに合うテストの種類と置き場所、観点のタグの付け方、テストのレポートの定義（viewpoints.yaml）の直し方、質問を足すときのテスト、書いたあとに流す検査を順に示す。
---

あなたは `dashboard` のテストを作るのを手伝います。
ユーザーのリクエスト: $ARGUMENTS

細かい規則の正本は次の 2 つです。この skill は順番と入口だけを示すので、書く前に該当の節を Read してください。

- `docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」（作業ごとに直すところと、直さないとどうなるか）
- `tools/test_report/README.md` の「`viewpoints.yaml` の構成」「タグと分類の正本」「対象と期待する条件の編集」「機能ごとの説明の文書」「状態機械の分岐と通過の記録」

機能ごとに何を保証しているかは `docs/frontend_test_note.md`、テストの種類ごとの流し方の詳細は `docs/dev_note.md` の「テスト、linter実行」「フロントエンドのテストの分担」「story の追加と検査」「画面の画像・ARIA スナップショットの比較」にあります。

---

## 1. テストの種類を選ぶ

確かめたいことに合う種類を 1 つ選び、同じ確認を二つの種類に重ねて書きません（例: 数値の正規化・境界値は jsdom、ネイティブの選択操作・フォーカスはブラウザー）。パスは `dashboard` から、コマンドは `dashboard` で流します。

| 確かめたいこと                                                                                   | 種類                                                 | 置き場所                                                     | 流し方                                               |
| ------------------------------------------------------------------------------------------------ | ---------------------------------------------------- | ------------------------------------------------------------ | ---------------------------------------------------- |
| 状態・世帯の変換・進捗・共有データなどのロジック                                                 | 単体（node）                                         | `src/**/*.test.ts`                                           | `npm run test:unit`                                  |
| 入力欄の正規化と境界、日付による学年、API の hook                                                | 単体（jsdom）                                        | `src/**/*.test.tsx`（先頭に `// @vitest-environment jsdom`） | `npm run test:unit`                                  |
| 質問ごとの次の質問（行き先）                                                                     | 状態の機械の行き先のテスト                           | `src/state/questionState.test.ts`                            | `npm run test:unit`                                  |
| どの回答の経路でも成り立つ性質（答えた値の保存、次へ進んでから戻る動き、モードごとに行ける質問） | 状態の機械の道すじのテスト                           | `src/state/questionState.model.test.ts`                      | `npm run test:unit`                                  |
| 選択操作と復元、結果とエラーの表示、自動 a11y                                                    | story                                                | コンポーネントの隣の `*.stories.tsx`                         | `npm run test:stories`                               |
| story にしない実ブラウザーの操作（実キーボード・フォーカス・画面幅・状態の機械への配線）         | Browser Mode のコンポーネント                        | `src/**/*.browser.test.tsx`                                  | `npm run test:browser`                               |
| 状態に触れず、画面の操作だけで同意から結果までの流れ                                             | 画面の操作だけで流れを確かめるテスト（Browser Mode） | `src/appFlow.browser.test.tsx`                               | `npm run test:browser`                               |
| ホームと見積もりの固定経路を 5 つのブラウザー・端末で通す                                        | E2E                                                  | `e2e/*.spec.ts`                                              | `npm run build` のあと `npm run test:e2e`            |
| 画面の画像と ARIA スナップショット                                                               | 見た目の比較                                         | `e2e/visual/screens.spec.ts`                                 | `bash e2e/visual/docker.sh compare`（Docker が要る） |

- 計算の API は本物につながず、単体・story・Browser Mode は `src/mocks/handlers.ts` の handler、E2E と見た目の比較は `page.route` で固定の JSON を返します。
- story の描画と固定データは `src/components/questions/template/questionTemplateTestUtils.tsx` と `src/mocks/resultTestUtils.tsx` を使います（`docs/dev_note.md` の「story の追加と検査」）。
- `appFlow.browser.test.tsx` は状態の名前を読まず書かず、画面の操作だけで進めます。状態の機械の中身を確かめたいときは、行き先のテストか道すじのテストに書きます。
- `createActor(questionStateMachine` で状態の機械を動かす unit のテストのファイルを新しく足したときは、`tools/test_report/trace_files.mjs` の `traceTestFiles` にも足します（`python -m pytest tools/test_report` が食い違いを見つけます）。

## 2. 観点のタグを選んで付ける

1. `tools/test_report/viewpoints.yaml` の `viewpoints` から、そのテストが確かめる観点と条件を選びます。タグは `観点:条件` の形（例: `input:empty`）です。
2. 結び付く対象の期待する条件（`applicability`・`file_cells`）に合うタグを選びます。合わないタグは「未分類」に出ます。
3. 宣言に文字列の配列リテラルで直接書きます。`describe` からの継承や変数のタグは読まれません。
   - Vitest: `test('…', { tags: ['input:empty'] }, () => { … })`
   - Playwright: `test('…', { tag: ['@compatibility:smoke'] }, async () => { … })`
   - story: story のオブジェクトに `name` と `tags`
4. `classification_rules` で分類しているファイル（`questionState.test.ts` など）は、規則に合う名前ならタグは要りません。新しい名前の型なら、規則を足すかタグを書きます。
5. 合う観点や条件がないときは `viewpoints` に足し、`python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を作り直し、`dashboard` で `npx prettier --write testReportTags.ts` を流します。`testReportTags.ts` は生成物なので手で直しません。

## 3. 新しいテストのファイルを足すときに `viewpoints.yaml` に書くこと

| キー                   | 書くこと                                                                                                        | 書かないと                                                                              |
| ---------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| `bindings`             | `file` と、確かめる対象の `targets`（複数の部品を扱うなら `name` の正規表現で絞る）                             | 対象に結び付かず、テストが「未分類」に出る                                              |
| `test_descriptions`    | `verifies`（確かめていること）と `does_not_verify`（確かめていないこと）                                        | 「説明のないファイル」に出る                                                            |
| `features`             | 説明を書いたファイルを、根拠としてどれかの機能の `files` に置く（品質の観点も確かめるなら `{file, qualities}`） | `test_descriptions` にあるのに機能に置いていないと `--write-test-note` がエラーで止まる |
| `classification_rules` | タグを書かないテストの、ファイルと名前の正規表現と足すタグ（任意）                                              | タグも規則もないテストは「未分類」に出る                                                |

状態の機械のテストの質問名と E2E の project の端末は、`bindings` に書かなくても結びます。ファイルの名前を変える・消すときは、これらのキーの古いパスも直します。

## 4. 質問を足すときのテスト

1. `src/state/questionState.test.ts` には行き先のテストだけを書きます。`skipUntil` に新しい質問のステップを足し、新しい質問の次の質問を確かめるテストを足し、遷移先が変わったテストを直します。
2. 答えた値の保存と、次へ進んでから戻る動きは、道すじのテストがすべての状態で確かめるため、質問ごとには書きません。
3. 新しい質問を、そのモードで行ける質問として次の 2 か所の両方に足します。片方だけだとエラーにならず、レポートに「テストなし」と出るだけなので、必ずそろえます。
   - `src/state/questionState.model.test.ts` の `reachable` の、そのモードの一覧
   - `tools/test_report/viewpoints.yaml` の `bindings` のうち、`file: src/state/questionState.model.test.ts` で `name` がそのモード（例: `'^くわしく見積もり > (次へ進んでから戻ると|答えた値が)'`）の `targets` に `question:<質問名>`
4. `src/state/convert.test.ts` の `defaultContext()` に初期値を足し、`src/state/progress.test.ts` の手で並べたステップに新しい質問のステップを足します。

## 5. 書いたあとに流すこと

1. テストの本体: 書いた種類の流し方（1 の表）と、`dashboard` で `npm run lint`・`npm run pretty:check`。
2. リポジトリのルートで `python tools/test_report/report.py --write-test-note`。`docs/frontend_test_note.md` の生成の区間が作り直されます。区間は手で直しません。
3. リポジトリのルートで `make test-report`。`tmp/test-report/frontend.md` で、未分類のテストと説明のないファイルが 0 件であることを確かめます。0 件でなければ 2・3 に戻ります。
4. 道具（`tools/test_report`・`tools/make_docs`）や `viewpoints.yaml` を変えたときは `python -m pytest tools/test_report tools/make_docs`。上流の CI はこれを流さないため、結果を pull request の本文に書きます。
```

- `add-question` の skill（`.agents/skills/add-question/SKILL.md`）の 5 の手順を直す案。保護された設定なので、executor は書き換えていない。今の 5 の手順を、次に置き換える:

```markdown
5. テストファイルを更新する（順と理由は `/frontend-test` の「4. 質問を足すときのテスト」）
   - `dashboard/src/state/questionState.test.ts` には行き先のテストだけを書く。`skipUntil` に新質問のステップを追加し、新質問の次の質問を確かめるテストを足し、遷移先が変わったテストを修正する。答えた値の保存と戻る動きは書かない（`questionState.model.test.ts` がすべての状態で確かめる）
   - `dashboard/src/state/questionState.model.test.ts` の `reachable` の、新質問が出るモードの一覧に新質問を追加する
   - `tools/test_report/viewpoints.yaml` の `bindings` のうち、`file: src/state/questionState.model.test.ts` でそのモードの `name` を持つ要素の `targets` に `question:<質問名>` を追加する（`reachable` と同じ一覧にする）
   - `dashboard/src/state/convert.test.ts` の `defaultContext()` に初期値を追加
   - `dashboard/src/state/progress.test.ts` の手動ステップシーケンスに新質問のステップを追加する
```

あわせて、最後の確認のコマンドのあとに、次の 1 文を足す。リポジトリのルートで `make test-report` を流し、`tmp/test-report/frontend.md` の未分類のテストが 0 件であることを確かめる。

- 別に気づいたこと（このタスクでは直していない）: `docs/add_frontend_question.md` のチェックリストの「`npm run typecheck` が通る」は、`dashboard/package.json` に `typecheck` の script がない。また「コンポーネントファイルを作成した」は、同じ文書の Step 4 と `add-question` の skill の注意書き（今は汎用の描画のため作らない）に合わない。直すかどうかは人が決める。

### オーケストレーターが当てたもの（2026-11-23）

- naoji の承認のもと、`feature/frontend-flow-tests` に `9db7207` で当てた：`.agents/skills/frontend-test/SKILL.md`（上の全文のとおり）、`.claude/commands/frontend-test.md` から `../../.agents/skills/frontend-test/SKILL.md` への symlink（既にある skill と同じ形。symlink にするかは naoji が判断した）、`.agents/skills/add-question/SKILL.md` の 5 の手順と最後の 1 文（上の案のとおり）。
- naoji の依頼で、`docs/add_frontend_question.md` の古い手順を `c4e660c` で直した：概要の表からもうないディレクトリの行を外し、Step 4 を「画面のコンポーネントは作らない」に置き換え、チェックリストの「コンポーネントファイルを作成した」を回答の変換（`convert.ts`）の項目に、`npm run typecheck`（script がない）を `npx tsc --noEmit` にした。
- skill に書いたコマンド（`test:unit`・`test:stories`・`test:browser`・`test:e2e`）、ファイル、`trace_files.mjs` の `traceTestFiles`、README と `dev_note.md` の節の名前が実在することを確かめた。
- executor の環境でコンポーネントの一覧が取れなかったのは、オーケストレーターが spike で Playwright 1.65 のブラウザーを入れたときに 1.64.1 のブラウザーが消えていたためだった。入れ直したあとの `make test-report` は 960 件（単体 787・コンポーネント 143・E2E 30）を集め、未分類 0 件、説明のないファイルなしだった。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-0wjh-frontend-test-report-review-514|PJR-0WJH]]（#514 のレビューの提案）
- 先行: [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]（重なるテストの整理）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5 の PR）
