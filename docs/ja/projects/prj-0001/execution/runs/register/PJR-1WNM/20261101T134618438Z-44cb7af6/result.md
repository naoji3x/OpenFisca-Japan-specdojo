---
specdojo:
  id: prj-0001:xer-pjr-1wnm-20261101t134618z-e7159eb7
  type: exec-result
  task_id: PJR-1WNM
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-1WNM/20261101T134618438Z-44cb7af6/plan.md
  started_at: "2026-11-01T13:46:18.829Z"
  completed_at: "2026-11-01T13:53:31.099Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- Playwright の設定に Firefox, WebKit, およびモバイル環境 (iPhone 13, Pixel 7) のプロジェクトを追加しました。
- E2E テストのセレクタを `getByLabel` を用いる形式に更新し、異なるブラウザやデバイス間での互換性を高めました。
- 個票 `docs/ja/projects/prj-0001/controls/project-register/pjr-1wnm-frontend-e2e-webkit-firefox.md` の内容を更新しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/e2e/DetailedCalculation.spec.ts`: 年齢・人数入力を `getByLabel` に変更し、端末依存を解消。
- `openfisca-japan:dashboard/playwright.config.ts`: Firefox, WebKit, iPhone 13, および Pixel 7 のプロジェクトを追加。

## 3. 申し送り

- 統合後、orchestrator が openfisca-japan:dashboard で npm run test:ui と、npm run build 後の npm run test:e2e を再実行する。UI は `uv_interface_addresses` のシステムエラー、E2E は preview server の `listen EPERM: operation not permitted 0.0.0.0:30000` により sandbox 内で実行できなかった。全5 project・25件の成功確認が必要。
- 保護された `openfisca-japan:.github/workflows/test_frontend.yml` の変更案（未反映）: - - name: Install Playwright Chromium - run: npx playwright install --with-deps chromium + - name: Install Playwright browsers + run: npx playwright install --with-deps chromium firefox webkit working-directory: ./dashboard 利用者の承認を得て設定変更の統合時に反映する。現在の CI は Chromium のみ導入するため、未反映では Firefox・WebKit が起動できない。package.json の変更は不要。
- CI は3エンジン・5 project 全件を実行する方針。workers は既存の1を維持し、テスト件数は5件から25件へ増える。ブラウザーとOS依存の取得時間も増えるため、統合後の初回CIでインストール・E2E各stepの時間を確認する。
- スマートフォン project は端末設定と isMobile の数値入力分岐を確認するため採用。金額入力は既存の getByTestId('amount-input') が端末に依存しないため変更不要。.devcontainer/post-create.sh の自動導入追加は取得量と承認待ちを理由に今回は見送る。再作成時は orchestrator が dashboard の依存導入後に npx playwright install --with-deps chromium firefox webkit を実行する。
- 適用外の検証: `specdojo catalog validate`（prj-0001 に `catalog_path` の設定がない。）
- 適用外の検証: `npm run validate:schema:file`（今回YAMLを編集しておらず、対象リポジトリに当該scriptもない。）
- 適用外の検証: `npm run typecheck`（対象package.jsonにtypecheck scriptがない。dashboardのbuildでtscは成功。）
- 適用外の検証: `npm test`（project/package.jsonのtestはnpm init由来の仮置きscript。）
- 人の確認が必要: `npm run test:ui`（Storybook設定読み込みで `uv_interface_addresses` のシステムエラー。sandbox外でorchestratorによる再実行が必要。）
- 人の確認が必要: `npm run test:e2e`（preview server起動失敗。単独起動でも listen EPERM を確認。sandbox外で全25件を確認する。）

## 4. 進め方

Playwright の設定を変更して多ブラウザ環境に対応させ、テストコードのセレクタを `getByLabel` に書き換えることで、環境に依存しない E2E テストを実行可能にしました。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-1WNM` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                           | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | ------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-1WNM` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/frontend-e2e-webkit-firefox` | merged | not applicable | `ca1723a902da63de2de6e7d5295db1d87a7e005b` | 2026-11-01T13:53:38.897Z |

<!-- markdownlint-enable MD013 -->
