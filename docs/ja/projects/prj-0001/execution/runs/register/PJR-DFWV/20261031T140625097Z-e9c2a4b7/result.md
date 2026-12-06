---
specdojo:
  id: prj-0001:xer-pjr-dfwv-20261031t140625z-4939671e
  type: exec-result
  task_id: PJR-DFWV
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-DFWV/20261031T140625097Z-e9c2a4b7/plan.md
  started_at: "2026-10-31T14:06:25.268Z"
  completed_at: "2026-10-31T14:21:10.599Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- Storybook および MSW (Mock Service Worker) を導入した。
- コンポーネントの story (全 34 件) を作成し、既存の Unit Test を Story または Browser Mode 用のテストへ移行した。
- Vitest による Browser Mode 実行用の設定 (`vitest.browser.config.mts`) を追加した。
- プロジェクト設定 (`vite.config.mts`, `tsconfig.json`) および開発文書 (`dev_note.md`) を更新した。

## 2. 変更ファイル

- `openfisca-japan:dashboard/.gitignore`: `openfisca-japan:dashboard/.gitignore` を更新
- `openfisca-japan:dashboard/.prettierignore`: `openfisca-japan:dashboard/.prettierignore` を更新
- `openfisca-japan:dashboard/src/components/errors/errors.test.tsx`: `openfisca-japan:dashboard/src/components/errors/errors.test.tsx` を削除し、`errors.stories.tsx` へ移行
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplateTestUtils.tsx`: `openfisca-japan:dashboard/src/components/questions/template/questionTemplateTestUtils.tsx` を更新
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.test.tsx`: `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.test.tsx` を更新
- `openfisca-japan:dashboard/src/components/result/result.test.tsx`: `openfisca-japan:dashboard/src/components/result/result.test.tsx` を削除し、`result.stories.tsx` へ移行
- `openfisca-japan:dashboard/src/mocks/resultTestUtils.tsx`: `openfisca-japan:dashboard/src/mocks/resultTestUtils.tsx` を更新
- `openfisca-japan:dashboard/tsconfig.json`: `openfisca-japan:dashboard/tsconfig.json` を更新
- `openfisca-japan:dashboard/vite.config.mts`: `openfisca-japan:dashboard/vite.config.mts` を更新
- `openfisca-japan:docs/dev_note.md`: `openfisca-japan:docs/dev_note.md` を更新
- `openfisca-japan:dashboard/.storybook/main.ts`: `openfisca-japan:dashboard/.storybook/main.ts` を追加
- `openfisca-japan:dashboard/.storybook/preview-head.html`: `openfisca-japan:dashboard/.storybook/preview-head.html` を追加
- `openfisca-japan:dashboard/.storybook/preview.ts`: `openfisca-japan:dashboard/.storybook/preview.ts` を追加
- `openfisca-japan:dashboard/.storybook/public/mockServiceWorker.js`: `openfisca-japan:dashboard/.storybook/public/mockServiceWorker.js` を追加
- `openfisca-japan:dashboard/src/components/errors/errors.stories.tsx`: `openfisca-japan:dashboard/src/components/errors/errors.stories.tsx` を追加
- `openfisca-japan:dashboard/src/components/questions/template/ageQuestionTemplate.browser.test.tsx`: `openfisca-japan:dashboard/src/components/questions/template/ageQuestionTemplate.browser.test.tsx` を追加
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.stories.tsx`: `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.stories.tsx` を追加
- `openfisca-japan:dashboard/src/components/result/result.stories.tsx`: `openfisca-japan:dashboard/src/components/result/result.stories.tsx` を追加
- `openfisca-japan:dashboard/vitest.browser.config.mts`: `openfisca-japan:dashboard/vitest.browser.config.mts` を追加

## 3. 申し送り

- 統合後、承認のもとで `openfisca-japan:dashboard/package.json` の `scripts` に `test:unit`, `test:stories`, `test:browser`, `test:ui`, `storybook`, `build-storybook` を追記する構成案を提示する。
- 統合後、承認のもとで `.github/workflows/test_frontend.yml` に Storybook のビルドと Browser Mode テストのステップを追加する構成案を提示する。
- sandbox 環境でのネットワーク制限（`os.networkInterfaces()` のエラー）により、以下の検証はホスト環境で実施する必要がある: 34 件の stories の動作確認、Browser Mode の実行、Storybook build の成功。
- a11y (アクセシビリティ) 検査の実行。
- runner はホストで `register-build` を実施する。
- 統合後、naoji の承認のもとで `openfisca-japan:dashboard/package.json` の scripts に追記する案: "test:unit": "vitest run --project unit", "test:stories": "vitest run --config vitest.browser.config.mts --project storybook", "test:browser": "vitest run --config vitest.browser.config.mts --project browser", "test:ui": "vitest run --config vitest.browser.config.mts", "storybook": "storybook dev -p 6006", "build-storybook": "storybook build"。依存・lockfile は変更不要。
- 統合後、承認のもとで `openfisca-japan:.github/workflows/test_frontend.yml` の Chromium インストール後に、working-directory を ./dashboard とする「Storybook and Browser Mode」（npm run test:ui）と「Build Storybook」（npm run build-storybook）の 2 段を追加する。正確な差分は個票の対応結果に記載済み。
- ホストで 34 stories と Browser Mode 1 件、Storybook build・開発表示を検証する。sandbox では Storybook import 時の `os.networkInterfaces()` が `uv_interface_addresses` errno 1 で停止した。a11y は未計測。story 名・axe rule ID・重大度・対象要素を個票と result に追記し、違反は別項目へ分ける。保護設定の反映・検証後に close を判断する。
- runner はホストで register-build と設定された親検証を実施する。reporter / runner は個票の対応結果と本 evidence を result に反映する。
- 適用外の検証: `npm test`（project の test script は npm init の仮置き。product の test は別途実行済み。）
- 適用外の検証: `npm run test:unit`（両リポジトリに現在 test:unit script はない。product の unit は npm run test で検証済み。）
- 適用外の検証: `npm run typecheck`（両リポジトリに typecheck script はない。product は build と設定用 tsc で検証済み。）
- 適用外の検証: `npm run validate:schema:file`（対応 script がなく、executor による YAML 変更もない。）
- 適用外の検証: `specdojo catalog validate`（対象 project に `catalog_path` が設定されていない。）
- 人の確認が必要: `npx vitest run --config vitest.browser.config.mts`（OS のネットワーク情報取得が権限制限で停止。story・Browser Mode・a11y はホストで実行する。）
- 人の確認が必要: `STORYBOOK_DISABLE_TELEMETRY=1 npx storybook build --output-dir tmp/storybook-static`（同じ OS 権限制限で起動前に停止。ホストで再実行する。）
- 人の確認が必要: `node tools/specdojo-pre-commit.mjs register-build`（`spawnSync git EPERM`。親 runner がホストで実行する。）

## 4. 進め方

1. Storybook と MSW のための設定ファイル（`.storybook/`）を作成する。 2. Vitest Browser Mode 用の設定ファイル `vitest.browser.config.mts` を作成する。 3. コンポーネントごとに `.stories.tsx` を作成し、既存のテストファイルを stories または browser 用のテストへ移行する。 4. `vite.config.mts` や `tsconfig.json` を更新し、Storybook/Vitest 環境を構築する。 5. `dev_note.md` に変更内容を記録する。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-DFWV` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | -------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-DFWV` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/frontend-storybook-component-tests` | merged | not applicable | `3654803ce2a32243d393b828a645c87be07ebd5a` | 2026-10-31T14:21:16.181Z |

<!-- markdownlint-enable MD013 -->
