---
specdojo:
  id: prj-0001:xer-pjr-a06w-20261123t110052z-ad97880c
  type: exec-result
  task_id: PJR-A06W
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-A06W/pjr-a06w-20261123T110052Z-ad97880c/plan.md
  started_at: "2026-11-23T11:00:53.075Z"
  completed_at: "2026-11-23T11:09:45.347Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- フロントエンドのテストを作る skill `frontend-test` の全文を、個票の対応結果と handoff に記載しました。`.agents/skills/` と `.claude/` は保護された設定で executor が書けないため、skill の配置と symlink の追加は orchestrator に残しています。
- `openfisca-japan` の `docs/dev_note.md` と `docs/frontend_test_note.md` に skill へのリンクを足しました。`docs/add_frontend_question.md` のチェックリストには、テスト項目を 4 つ足しました。
- 既存の `add-question` skill の手順 5 を直す案を handoff に記載しました。このファイルも保護されているため、案を書くだけにして直接は編集していません。
- 検証では、`python -m pytest tools/test_report tools/make_docs` が 70 件通り、`--write-test-note` の再生成に差分は出ませんでした。`make test-report` は未分類 0 件・説明のないファイル 0 件でした。dashboard の `lint` と `pretty:check` も通りました。
- 個票に対する markdownlint は、sandbox の承認が必要で実行できず `requires_human` です。実行は親 runner か人間に委ねます。

## 2. 変更ファイル

- `tmp/frontend-test-SKILL.md`: 配置前の `frontend-test` skill 全文を作業用に置いた未追跡ファイルです。orchestrator が `.agents/skills/frontend-test/SKILL.md` へ置く元になります。
- `tmp/skill-body.txt`: skill 本文の作業用の下書きを置いた未追跡ファイルです。成果物ではありません。
- `openfisca-japan:docs/add_frontend_question.md`: チェックリストに 4 項目を足しました。行き先のテストと `skipUntil`、`reachable`、`bindings`、`make test-report` です。
- `openfisca-japan:docs/dev_note.md`: 節「テストを足すときに、テストのレポートの定義で直すこと」の末尾に、`frontend-test` skill へのリンクを足しました。
- `openfisca-japan:docs/frontend_test_note.md`: 手書きの「流し方」の節に `frontend-test` skill へのリンクを足しました。生成の区間は変えていません。

## 3. 申し送り

- orchestrator はユーザーの承認を得て、`.agents/skills/frontend-test/SKILL.md` を作り、`.claude/commands/frontend-test.md` から `../../.agents/skills/frontend-test/SKILL.md` への symlink を張る必要があります。これは個票の作業表の行 4 です。完了するまで、`docs/dev_note.md` と `docs/frontend_test_note.md` のリンクは切れたままです。
- `tmp/frontend-test-SKILL.md` と `tmp/skill-body.txt` は作業用の未追跡ファイルです。skill の配置後に、コミットへ含めるか削除するかを人間が判断してください。
- `make test-report` は、この環境では component（story と Browser Mode）のテストを列挙できませんでした（Vite の `configLoader` の警告）。そのため component の段階は数えていません。ブラウザーのある環境で再実行し、そこも未分類 0 件か確認してください。
- 個票に対する `npx markdownlint` は `requires_human` で、未実行です。親 runner か人間が実行してください。
- 見つけたものの直していない点があります。`docs/add_frontend_question.md` のチェックリストは「`npm run typecheck` が通る」と書いていますが、`dashboard/package.json` に `typecheck` script はありません。同じ文書の「コンポーネントファイルを作成した」の項目は、同文書の手順 4 や `add-question` skill の注記（コンポーネントファイルは要らない）と矛盾します。どちらも人間の判断に委ねます。
- Changed files: `openfisca-japan:docs/dev_note.md` (link to the skill at the end of the section 「テストを足すときに、テストのレポートの定義で直すこと」), `openfisca-japan:docs/frontend_test_note.md` (link to the skill in the hand-written 「流し方」 section; generated section untouched), `openfisca-japan:docs/add_frontend_question.md` (four test items added to the checklist: destination test and `skipUntil`, `reachable`, `bindings`, `make test-report`), project:docs/ja/projects/prj-0001/controls/project-register/pjr-a06w-frontend-test-skill.md (work table and response section).
- Orchestrator, with user approval: create `.agents/skills/frontend-test/SKILL.md` with the full text below (also in ticket section 5 and the worktree's `tmp/frontend-test-SKILL.md`), and add a symlink from `.claude/commands/frontend-test.md` to `../../.agents/skills/frontend-test/SKILL.md`. The links in `docs/dev_note.md` and `docs/frontend_test_note.md` stay broken until this is done.
- SKILL.md full text (1/3): --- name: frontend-test description: dashboard（フロントエンド）のテストを足す・直すときの手順。確かめたいことに合うテストの種類と置き場所、観点のタグの付け方、テストのレポートの定義（viewpoints.yaml）の直し方、質問を足すときのテスト、書いたあとに流す検査を順に示す。 --- あなたは `dashboard` のテストを作るのを手伝います。 ユーザーのリクエスト: $ARGUMENTS 細かい規則の正本は次の 2 つです。この skill は順番と入口だけを示すので、書く前に該当の節を Read してください。 - `docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」（作業ごとに直すところと、直さないとどうなるか） - `tools/test_report/README.md` の「`viewpoints.yaml` の構成」「タグと分類の正本」「対象と期待する条件の編集」「機能ごとの説明の文書」「状態機械の分岐と通過の記録」 機能ごとに何を保証しているかは `docs/frontend_test_note.md`、テストの種類ごとの流し方の詳細は `docs/dev_note.md` の「テスト、linter実行」「フロントエンドのテストの分担」「story の追加と検査」「画面の画像・ARIA スナップショットの比較」にあります。 --- ## 1. テストの種類を選ぶ 確かめたいことに合う種類を 1 つ選び、同じ確認を二つの種類に重ねて書きません（例: 数値の正規化・境界値は jsdom、ネイティブの選択操作・フォーカスはブラウザー）。パスは `dashboard` から、コマンドは `dashboard` で流します。 | 確かめたいこと | 種類 | 置き場所 | 流し方 | | --- | --- | --- | --- | | 状態・世帯の変換・進捗・共有データなどのロジック | 単体（node） | `src/**/*.test.ts` | `npm run test:unit` | | 入力欄の正規化と境界、日付による学年、API の hook | 単体（jsdom） | `src/**/*.test.tsx`（先頭に `// @vitest-environment jsdom`） | `npm run test:unit` | | 質問ごとの次の質問（行き先） | 状態の機械の行き先のテスト | `src/state/questionState.test.ts` | `npm run test:unit` | | どの回答の経路でも成り立つ性質（答えた値の保存、次へ進んでから戻る動き、モードごとに行ける質問） | 状態の機械の道すじのテスト | `src/state/questionState.model.test.ts` | `npm run test:unit` | | 選択操作と復元、結果とエラーの表示、自動 a11y | story | コンポーネントの隣の `*.stories.tsx` | `npm run test:stories` | | story にしない実ブラウザーの操作（実キーボード・フォーカス・画面幅・状態の機械への配線） | Browser Mode のコンポーネント | `src/**/*.browser.test.tsx` | `npm run test:browser` | | 状態に触れず、画面の操作だけで同意から結果までの流れ | 画面の操作だけで流れを確かめるテスト（Browser Mode） | `src/appFlow.browser.test.tsx` | `npm run test:browser` | | ホームと見積もりの固定経路を 5 つのブラウザー・端末で通す | E2E | `e2e/*.spec.ts` | `npm run build` のあと `npm run test:e2e` | | 画面の画像と ARIA スナップショット | 見た目の比較 | `e2e/visual/screens.spec.ts` | `bash e2e/visual/docker.sh compare`（Docker が要る） | - 計算の API は本物につながず、単体・story・Browser Mode は `src/mocks/handlers.ts` の handler、E2E と見た目の比較は `page.route` で固定の JSON を返します。 - story の描画と固定データは `src/components/questions/template/questionTemplateTestUtils.tsx` と `src/mocks/resultTestUtils.tsx` を使います（`docs/dev_note.md` の「story の追加と検査」）。 - `appFlow.browser.test.tsx` は状態の名前を読まず書かず、画面の操作だけで進めます。状態の機械の中身を確かめたいときは、行き先のテストか道すじのテストに書きます。 - `createActor(questionStateMachine` で状態の機械を動かす unit のテストのファイルを新しく足したときは、`tools/test_report/trace_files.mjs` の `traceTestFiles` にも足します（`python -m pytest tools/test_report` が食い違いを見つけます）。
- SKILL.md full text (2/3): ## 2. 観点のタグを選んで付ける 1. `tools/test_report/viewpoints.yaml` の `viewpoints` から、そのテストが確かめる観点と条件を選びます。タグは `観点:条件` の形（例: `input:empty`）です。 2. 結び付く対象の期待する条件（`applicability`・`file_cells`）に合うタグを選びます。合わないタグは「未分類」に出ます。 3. 宣言に文字列の配列リテラルで直接書きます。`describe` からの継承や変数のタグは読まれません。 - Vitest: `test('…', { tags: ['input:empty'] }, () =&gt; { … })` - Playwright: `test('…', { tag: ['@compatibility:smoke'] }, async () =&gt; { … })` - story: story のオブジェクトに `name` と `tags` 4. `classification_rules` で分類しているファイル（`questionState.test.ts` など）は、規則に合う名前ならタグは要りません。新しい名前の型なら、規則を足すかタグを書きます。 5. 合う観点や条件がないときは `viewpoints` に足し、`python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を作り直し、`dashboard` で `npx prettier --write testReportTags.ts` を流します。`testReportTags.ts` は生成物なので手で直しません。 ## 3. 新しいテストのファイルを足すときに `viewpoints.yaml` に書くこと | キー | 書くこと | 書かないと | | --- | --- | --- | | `bindings` | `file` と、確かめる対象の `targets`（複数の部品を扱うなら `name` の正規表現で絞る） | 対象に結び付かず、テストが「未分類」に出る | | `test_descriptions` | `verifies`（確かめていること）と `does_not_verify`（確かめていないこと） | 「説明のないファイル」に出る | | `features` | 説明を書いたファイルを、根拠としてどれかの機能の `files` に置く（品質の観点も確かめるなら `{file, qualities}`） | `test_descriptions` にあるのに機能に置いていないと `--write-test-note` がエラーで止まる | | `classification_rules` | タグを書かないテストの、ファイルと名前の正規表現と足すタグ（任意） | タグも規則もないテストは「未分類」に出る | 状態の機械のテストの質問名と E2E の project の端末は、`bindings` に書かなくても結びます。ファイルの名前を変える・消すときは、これらのキーの古いパスも直します。
- SKILL.md full text (3/3): ## 4. 質問を足すときのテスト 1. `src/state/questionState.test.ts` には行き先のテストだけを書きます。`skipUntil` に新しい質問のステップを足し、新しい質問の次の質問を確かめるテストを足し、遷移先が変わったテストを直します。 2. 答えた値の保存と、次へ進んでから戻る動きは、道すじのテストがすべての状態で確かめるため、質問ごとには書きません。 3. 新しい質問を、そのモードで行ける質問として次の 2 か所の両方に足します。片方だけだとエラーにならず、レポートに「テストなし」と出るだけなので、必ずそろえます。 - `src/state/questionState.model.test.ts` の `reachable` の、そのモードの一覧 - `tools/test_report/viewpoints.yaml` の `bindings` のうち、`file: src/state/questionState.model.test.ts` で `name` がそのモード（例: `'^くわしく見積もり &gt; (次へ進んでから戻ると|答えた値が)'`）の `targets` に `question:&lt;質問名&gt;` 4. `src/state/convert.test.ts` の `defaultContext()` に初期値を足し、`src/state/progress.test.ts` の手で並べたステップに新しい質問のステップを足します。 ## 5. 書いたあとに流すこと 1. テストの本体: 書いた種類の流し方（1 の表）と、`dashboard` で `npm run lint`・`npm run pretty:check`。 2. リポジトリのルートで `python tools/test_report/report.py --write-test-note`。`docs/frontend_test_note.md` の生成の区間が作り直されます。区間は手で直しません。 3. リポジトリのルートで `make test-report`。`tmp/test-report/frontend.md` で、未分類のテストと説明のないファイルが 0 件であることを確かめます。0 件でなければ 2・3 に戻ります。 4. 道具（`tools/test_report`・`tools/make_docs`）や `viewpoints.yaml` を変えたときは `python -m pytest tools/test_report tools/make_docs`。上流の CI はこれを流さないため、結果を pull request の本文に書きます。
- Proposed fix for the add-question skill (`.agents/skills/add-question/SKILL.md`; protected, not edited). Replace step 5 with: 5. テストファイルを更新する（順と理由は `/frontend-test` の「4. 質問を足すときのテスト」） - `dashboard/src/state/questionState.test.ts` には行き先のテストだけを書く。`skipUntil` に新質問のステップを追加し、新質問の次の質問を確かめるテストを足し、遷移先が変わったテストを修正する。答えた値の保存と戻る動きは書かない（`questionState.model.test.ts` がすべての状態で確かめる） - `dashboard/src/state/questionState.model.test.ts` の `reachable` の、新質問が出るモードの一覧に新質問を追加する - `tools/test_report/viewpoints.yaml` の `bindings` のうち、`file: src/state/questionState.model.test.ts` でそのモードの `name` を持つ要素の `targets` に `question:&lt;質問名&gt;` を追加する（`reachable` と同じ一覧にする） - `dashboard/src/state/convert.test.ts` の `defaultContext()` に初期値を追加 - `dashboard/src/state/progress.test.ts` の手動ステップシーケンスに新質問のステップを追加する Also add one sentence after the final check command: run `make test-report` at the repository root and confirm that `tmp/test-report/frontend.md` shows 0 unclassified tests.
- Run `make test-report` in this environment: 0 unclassified tests and no files without a description, but the component (story and Browser Mode) tests could not be listed (Vite `configLoader` warning), so that stage is not counted. Re-run in an environment with a browser to confirm the component stage also has 0 unclassified tests.
- Found but not fixed (human decision): the checklist in `docs/add_frontend_question.md` says 「`npm run typecheck` が通る」, but `dashboard/package.json` has no `typecheck` script. Its 「コンポーネントファイルを作成した」 item also contradicts Step 4 of the same document and the note in the add-question skill (no component file is needed).
- 適用外の検証: `npm run validate:history-links`（package.json has no validate:history-links script）
- 適用外の検証: `npm run validate:catalog`（package.json has no validate:catalog script and project prj-0001 does not set `catalog_path`）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-a06w-frontend-test-skill.md`（The sandbox required approval to run this command (the pre-commit wrapper too), so it was not run. The parent runner or a human needs to run markdownlint on the ticket）

## 4. 進め方

この環境では保護された設定に書き込めません。そのため executor は skill の全文と `add-question` の手順 5 の修正案を、個票の対応結果と handoff に記載しました。作業中の worktree には `tmp/` 配下に skill 全文を置いています。`openfisca-japan` 側では、手書きの文書 3 つに skill へのリンクとテスト項目を足しました。検証は、pytest、`--write-test-note` の再生成、`make test-report`、dashboard の lint と整形の確認です。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-A06W` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch            | exec branch                   | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------- | ----------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-A06W` | `openfisca-japan` | `feature/frontend-flow-tests` | `feature/frontend-test-skill` | merged | not applicable | `798994cbd978422d5d3c6afbfcb10438740dd8e8` | 2026-11-23T11:09:58.746Z |

<!-- markdownlint-enable MD013 -->
