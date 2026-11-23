---
specdojo:
  id: prj-0001:xer-pjr-xe4e-20261123t020202z-8be68ee0
  type: exec-result
  task_id: PJR-XE4E
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-XE4E/pjr-xe4e-20261123T020202Z-8be68ee0/plan.md
  started_at: "2026-11-23T02:02:02.565Z"
  completed_at: "2026-11-23T02:19:21.402Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- Recoil の状態に触れず、画面の操作だけで流れを確かめる Browser Mode テスト `appFlow.browser.test.tsx` を新規追加した（計算 API はスタブ）。
- 3 モードの同意から結果まで、途中で戻って答え直す流れ、コピーした共有 URL を新しい描画で開き直す流れを確かめる。
- アプリの不具合 2 件（結果からのブラウザー戻る、結果後にホームから新しく見積もる）は、正しい期待値で `it.fails` にした（区切り 2.5 の決まり）。
- 「結果のあとに答え直すと結果が変わる」という完了条件は、現状のアプリでは通らないため `it.fails` として記録した。
- テスト分類の `viewpoints.yaml` とテストノート `docs/frontend_test_note.md` を新テストに合わせて更新した。
- executor は sandbox の制限で npm・python・markdownlint を実行できず、これらは `requires_human` として残る。`test:ui` も統合後に orchestrator が 3 回流す。

## 2. 変更ファイル

- `openfisca-japan:docs/frontend_test_note.md`: `report.py` の生成結果に合わせて生成領域を手で更新し、既知の制限の項目を追加した。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: 新テストを分類するため、観点への紐付け、`test_descriptions`、`features` を更新した。
- `openfisca-japan:dashboard/src/appFlow.browser.test.tsx`: 新規。画面操作だけで流れを確かめる Browser Mode テスト 7 件。3 モードの同意から結果まで、途中で戻った際の復元、コピーした共有 URL を新しい描画で開き直す流れを含む。不具合 2 件（結果からのブラウザー戻る、ホームからの新規見積もり）は `it.fails` にした。

## 3. 申し送り

- `docs/frontend_test_note.md` の生成領域は手で `report.py` に合わせたため、ホスト側で `python tools/test_report/report.py --write-test-note` を流して差分がないことを確認すること。
- 個票の Markdown は prettier で整形済みだが markdownlint は未実行のため、親 runner の lint で確認すること。
- Run in dashboard: npm run test, npm run test:ui (3 times per ticket), npm run build, npm run lint, npm run pretty:check, npm run test:e2e. None could be executed by the executor (sandbox denied npm/node/python in the product repository).
- Run at the openfisca-japan root: python `tools/test_report/report.py` --write-test-note (expect no diff; `docs/frontend_test_note.md` generated region was hand-edited to match the generator), make test-report (expect 0 unclassified), python -m pytest `tools/test_report.`
- The two `it.fails` tests in appFlow.browser.test.tsx (browser back from the result; new estimate from the home button after a result) are based on reading the code (Question navigates to /result on mount when the machine is in `result`; the `result` state accepts only `back`, so TopPage's `reset` is ignored). If Vitest reports them as unexpectedly passing, the defect analysis is wrong and the expectations must be revisited.
- The 'answer again after the result changes the result' completion condition cannot pass in the current app; it is recorded as `it.fails` with the correct expectation, per the 2.5 rule. Fixing the app is outside this item (app code must not change).
- For PJR-B1ZQ: the only state dependency is the shared `TestProviders` (questionTemplateTestUtils.tsx). Replace its contents; keep each render starting from empty state (a module-level store must be recreated or reset per render), otherwise the share test's final assertion (consent asked again) fails by design.
- The ticket Markdown was formatted with prettier, but markdownlint could not be run (sandbox denied it); the parent runner should lint it.
- 適用外の検証: `make check-style`（The ticket requires make check-style only when Python files change; only TSX, YAML and Markdown changed.）
- 適用外の検証: `npm run validate:history-links`（The project package.json has no validate:history-links script.）
- 適用外の検証: `specdojo catalog validate`（Project prj-0001 in .specdojo/specdojo.config.json sets no `catalog_path.`）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-xe4e-frontend-state-flow-blackbox-tests.md`（Sandbox denied running markdownlint (also via tools/specdojo-pre-commit.mjs); run on the host.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run test`（Sandbox denied npm in the product repository; run on the host.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run test:ui`（Browser Mode needs Chromium and npm is denied in the sandbox; orchestrator runs it 3 times after integration.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run build`（Sandbox denied npm/tsc in the product repository; type-check on the host.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run lint`（Sandbox denied npm/eslint in the product repository.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run pretty:check`（Sandbox denied the product prettier 3.0.3; the new test passes the project's prettier 3.8 check with the product .prettierrc.）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run test:e2e`（Needs Playwright browsers and npm, both unavailable in the sandbox.）
- 人の確認が必要: `python tools/test_report/report.py --write-test-note`（Sandbox denied python in the product repository; generated region was hand-edited to match report.py, so verify there is no diff.）
- 人の確認が必要: `make test-report`（Sandbox denied product commands; confirm unclassified tests stay at 0.）
- 人の確認が必要: `python -m pytest tools/test_report`（Sandbox denied python in the product repository.）

## 4. 進め方

既存テストは準備で RecoilRoot に状態を直接入れているため、状態管理を置き換えると比較に使えない。そこで共有の `TestProviders` 以外では状態に触れず、画面の操作と計算 API のスタブだけで流れを確かめる Browser Mode テストを新規に足した。見つけた不具合は正しい期待値で `it.fails` にし、個票の作業内容と対応結果にも記録した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-XE4E` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch            | exec branch                                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------- | -------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-XE4E` | `openfisca-japan` | `feature/frontend-flow-tests` | `feature/frontend-state-flow-blackbox-tests` | merged | not applicable | `9cee1fe0218e2ad6861cac88c622eeb17a4af73c` | 2026-11-23T02:19:31.100Z |

<!-- markdownlint-enable MD013 -->
