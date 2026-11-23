---
specdojo:
  id: prj-0001:xer-pjr-edts-20261123t072357z-d8e92a54
  type: exec-result
  task_id: PJR-EDTS
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-EDTS/pjr-edts-20261123T072357Z-d8e92a54/plan.md
  started_at: "2026-11-23T07:23:58.322Z"
  completed_at: "2026-11-23T07:41:54.533Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- spike として、dashboard の Recoil を `useSyncExternalStore` ベースの自前ストア（`atomStore.tsx`）に置き換えた。オーケストレーターが `npm uninstall recoil` で依存を外した。
- 変更後の検査はすべて、期待値を変えずに通った。内訳は、unit 1,100 件、ui 141 件（`it.fails` の 2 件は期待どおり失敗）、e2e 30 件、visual compare の通過、`make test-report` 1,273 件（未分類 0 件）、build、lint、prettier、storybook、`tsc --noEmit`。
- 今回の再開では個票だけを更新した。作業内容の 2 と 3 を `done` にし、対応結果の検査結果・依存の前後・PR 時の残課題を事実に合わせて書き直した。

## 2. 変更ファイル

- `tmp/replace-recoil.mjs`: 最初の試行で機械置換に使った一時スクリプト。`tmp/` 配下でコミット対象外であり、成果物ではない。
- `openfisca-japan:dashboard/package-lock.json`: `recoil` の削除に伴い、lock の 38 行を削除した。
- `openfisca-japan:dashboard/package.json`: `npm uninstall recoil` により、依存 `recoil` ^0.7.7 の 1 行を削除した。
- `openfisca-japan:dashboard/src/App.tsx`: Recoil の hook の利用を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/TermsModal.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/calculate/calculate.test.tsx`: テストの Recoil 利用を、自前ストアに置き換えた。ただしテスト名に Recoil が残っており、PR 時に `viewpoints.yaml` と合わせて直す必要がある。
- `openfisca-japan:dashboard/src/components/calculate/calculate.ts`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/forms/validation/ErrorMessage.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/homeButton.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/question.browser.test.tsx`: テストの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/components/questions/question.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/addressQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/ageQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/amountOfMoneyQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/childrenAgeQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/multipleSelectionQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/personNumQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/questionFrame.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplateTestUtils.tsx`: テスト用ユーティリティの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.device.test.tsx`: テストの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/selectionQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/questions/template/yesNoQuestionTemplate.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/applicable.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/benefit.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/emptyResults.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/helpDesk.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/loan.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/result/result.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/components/top/topPage.tsx`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/hooks/calculate.ts`: Recoil の状態参照を、自前ストアの hook に置き換えた。
- `openfisca-japan:dashboard/src/main.tsx`: `RecoilRoot` を、自前ストアのプロバイダに置き換えた。
- `openfisca-japan:dashboard/src/mocks/resultDetailsTestUtils.tsx`: モックの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/mocks/resultTestUtils.tsx`: モックの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/mocks/shareResultTestUtils.tsx`: モックの Recoil 利用を、自前ストアに置き換えた。
- `openfisca-japan:dashboard/src/state.ts`: Recoil の atom 定義を、自前ストアの atom に置き換えた。
- `openfisca-japan:dashboard/src/atomStore.tsx`: 新規ファイル。Recoil の atom 相当を `useSyncExternalStore` で提供する自前ストア。単体テストはまだない。

## 3. 申し送り

- PR にする前に、次の残課題を解消する必要がある。(1) テスト名に Recoil が残っている。`tools/test_report/viewpoints.yaml` がその名前に一致するため、テスト名と同時に直す。(2) `atomStore.tsx` の単体テストがない。追加するときは `make test-report` を未分類 0 件に保つため、`viewpoints.yaml` への分類も要る。(3) `docs/dev_note.md` と `docs/add_frontend_question.md` が Recoil のままである。
- XState と重なる 4 つの atom（`questionKeyAtom`、`nextQuestionKeyAtom`、`defaultNextQuestionKeyAtom`、`questionKeyHistoryAtom`）を削除するかは、別に判断する。PR の分け方の案は、(1) `atomStore` と単体テスト、(2) 機械的な置換、(3) `package.json` と lock からの `recoil` 削除、(4) docs の更新である。
- executor は product repo のコマンドを実行できなかった。そのため、検査結果はオーケストレーターが報告した値である。worktree が `spike/frontend-upgrade-all` にあることも未確認である。
- The executor could not run commands in the openfisca-japan repo, so dependency removal and all product checks were run by the orchestrator (2026-11-23): npm ci, npx tsc --noEmit, npm run build, npm run test (9 files / 1,100), npm run test:ui (14 files / 141 passed, 2 it.fails expected failures), npm run lint, npm run pretty:check, npm run build-storybook, npm run test:e2e (30), bash e2e/visual/docker.sh compare (passed, expectations unchanged), make test-report (1,273, 0 unclassified).
- Dependency: recoil ^0.7.7 removed via `npm uninstall recoil` (package.json -1 line, package-lock.json -38 lines). No other dependency changes.
- Remaining issue for PR: a test name still says Recoil (calculate.test.tsx 'uses the residence at the selected Recoil date ...'). `tools/test_report/viewpoints.yaml` matches on it, so rename both together.
- Remaining issue for PR: no unit tests for atomStore.tsx; adding them needs viewpoints.yaml classification to keep make test-report at 0 unclassified.
- Remaining issue for PR: `docs/dev_note.md` and `docs/add_frontend_question.md` still describe Recoil.
- Not verified by executor: that the openfisca-japan worktree is on spike/frontend-upgrade-all (git commands required approval).
- Decide separately: remove the 4 atoms that overlap XState (questionKeyAtom, nextQuestionKeyAtom, defaultNextQuestionKeyAtom, questionKeyHistoryAtom). Suggested PR split: (1) atomStore + unit tests, (2) mechanical replacement, (3) remove recoil from package.json/lock, (4) docs update.
- 対象 `tmp/replace-recoil.mjs` は未変更: Scratch helper script under tmp/ used by the first attempt for mechanical replacement; tmp/ is excluded from commits and is not a deliverable
- 適用外の検証: `npm test`（package.json test script is the npm init placeholder）
- 適用外の検証: `npm run validate:schema:file`（No validate:schema:file script in project package.json and no YAML deliverable changed by executor）
- 適用外の検証: `npm run validate:history-links`（No validate:history-links script in project package.json）
- 適用外の検証: `npm run validate:catalog`（No validate:catalog script in project package.json）

## 4. 進め方

executor が実行できなかった product repo の検査は、オーケストレーターの実行結果を根拠にした。今回の再開では、コードを変えずに個票だけを更新した。個票の更新内容は evidence の説明のみを根拠にしており、個票そのものは確認していない。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-EDTS` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch           | exec branch                    | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------- | ------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-EDTS` | `openfisca-japan` | `spike/frontend-upgrade-all` | `feature/spike-recoil-removal` | merged | not applicable | `ae69e02aec6d197749ef3463dd16fef12d851298` | 2026-11-23T07:42:04.983Z |

<!-- markdownlint-enable MD013 -->
