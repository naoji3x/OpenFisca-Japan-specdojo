---
specdojo:
  id: prj-0001:xer-pjr-yva9-20261110t231235z-37cbf413
  type: exec-result
  task_id: PJR-YVA9
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-YVA9/20261110T231235300Z-f6e9a16f/plan.md
  started_at: "2026-11-10T23:12:36.101Z"
  completed_at: "2026-11-10T23:26:24.787Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- 13画面×2の画像およびARIAスナップショットの比較テスト、専用設定、旧developからのDocker撮影・比較コマンド、および開発手順を実装した。
- 個票に検証結果とCI変更案を記録した。

## 2. 変更ファイル

- `openfisca-japan:dashboard/e2e/tsconfig.json`: dashboard/e2e/tsconfig.json の更新
- `openfisca-japan:dashboard/playwright.config.ts`: dashboard/playwright.config.ts の更新
- `openfisca-japan:docs/dev_note.md`: `docs/dev_note.md` の更新
- `openfisca-japan:dashboard/e2e/visual/baselines.ts`: dashboard/e2e/visual/baselines.ts の新規作成
- `openfisca-japan:dashboard/e2e/visual/docker.sh`: dashboard/e2e/visual/docker.sh の新規作成
- `openfisca-japan:dashboard/e2e/visual/screens.spec.ts`: dashboard/e2e/visual/screens.spec.ts の新規作成
- `openfisca-japan:dashboard/playwright.visual.config.ts`: dashboard/playwright.visual.config.ts の新規作成

## 3. 申し送り

- 期待値の撮影および比較の実行は、統合後に orchestrator が実施する。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-vite8-storybook`。統合後、orchestratorがホストのdashboardで `bash e2e/visual/docker.sh capture` を実行する。旧developの `6e5a6c6` を独立にbuildして撮影する。PNG26枚・ARIA26件・出典の `snapshots/source.json` をレビューし、naojiの承認後にcommitする。その後 `bash e2e/visual/docker.sh compare` で差がないことを確認する。差が出た場合はPJR-1EB8に記録し、naojiと扱いを決める。
- 保護設定の `dashboard/package.json` は変更不要。`.github/workflows/test_frontend.yml` への追加案は次の差分。個票の「5. 対応結果」にも記録済み。反映は統合後にnaojiの承認のもとで行う。 `diff --- a/.github/workflows/test_frontend.yml +++ b/.github/workflows/test_frontend.yml @@ -39,3 +39,37 @@ - name: Playwright smoke run: npm run test:e2e working-directory: ./dashboard + + visual: + runs-on: ubuntu-latest + container: + image: mcr.microsoft.com/playwright:v1.64.1-noble + options: --ipc=host + defaults: + run: + working-directory: dashboard + env: + HUSKY: '0' + steps: + - name: Checkout + uses: actions/checkout@v4 + - name: Set up Node + uses: actions/setup-node@v4 + with: + node-version: 26.4.0 + - name: Install packages + run: npm ci + - name: Check Playwright version + run: node -e "require('node:assert/strict').equal(require('@playwright/test/package.json').version, '1.64.1')" + - name: Build + run: npm run build + - name: Compare visual and ARIA snapshots + run: npx --no-install playwright test --config playwright.visual.config.ts + - name: Upload visual differences + if: failure() + uses: actions/upload-artifact@v4 + with: + name: playwright-visual-differences + path: tmp/playwright-visual/ + if-no-files-found: warn + retention-days: 14`
- 期待値撮影後、画像・ARIAの実際の差分検出、CI失敗時のexpected・actual・diff画像とtrace・HTML reportのartifact保存、通常E2Eの実走をホスト側で確認する。
- 変更ファイルは `openfisca-japan:dashboard/e2e/visual/{screens.spec.ts,baselines.ts,docker.sh}`、`openfisca-japan:dashboard/playwright.visual.config.ts`、`openfisca-japan:dashboard/playwright.config.ts`、`openfisca-japan:dashboard/e2e/tsconfig.json`、`openfisca-japan:docs/dev_note.md`、projectの対象個票。reporter / runnerが個票と本報告をresultへ反映する。executorはresultを編集していない。
- 適用外の検証: `specdojo catalog validate`（対象projectに `catalog_path` の設定がない。）
- 適用外の検証: `npm run validate:schema:file`（該当scriptがなく、executorによるYAML変更もない。）
- 人の確認が必要: `bash e2e/visual/docker.sh capture`（Docker・ブラウザー・サーバー・ネットワークが必要なため、指定どおり統合後にorchestratorが旧developから撮影する。）
- 人の確認が必要: `bash e2e/visual/docker.sh compare`（期待値撮影後、同じ公式Dockerイメージ内で区切り2との差がないことを確認する。）
- 人の確認が必要: `npm run test:e2e`（ブラウザーとpreviewサーバーを伴う実走は統合後にホスト側で確認する。）

## 4. 進め方

13画面×2の画像およびARIAスナップショットの比較テスト環境を構築するため、Playwright の Docker イメージを用いて `capture` および `compare` コマンドを実行するためのシェルスクリプト `docker.sh` を作成した。あわせて、専用のテスト設定ファイル `playwright.visual.config.ts` を導入することで、環境に依存しない一貫した視覚的・構造的な期待値の生成と検証を実現している。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-YVA9` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                 | exec branch                        | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------------- | ---------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-YVA9` | `openfisca-japan` | `feature/frontend-vite8-storybook` | `feature/frontend-visual-baseline` | merged | not applicable | `ef2f63c6d03ab46da1118715153182e0d4be9473` | 2026-11-10T23:26:31.756Z |

<!-- markdownlint-enable MD013 -->
