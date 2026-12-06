---
specdojo:
  id: prj-0001:xer-pjr-4sm2-20261101t024514z-1f2912a8
  type: exec-result
  task_id: PJR-4SM2
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-4SM2/20261101T024514379Z-f9db81a5/plan.md
  started_at: "2026-11-01T02:45:14.564Z"
  completed_at: "2026-11-01T02:49:14.903Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- 人数の入力欄に `aria-label="人数"` を追加し、トップへ戻るリンクに `aria-label="トップへ戻る"` を追加することで、a11y 違反を解消しました。
- 見た目に影響を与えないよう、視覚的なラベルの追加ではなく `aria-label` を使用して名前を付与しました。
- 個票 `docs/ja/projects/prj-0001/controls/project-register/pjr-4sm2-a11y-form-link-names.md` の実施内容を更新しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/components/homeButton.tsx`: ホームボタンに `aria-label="トップへ戻る"` を追加し、アクセシビリティを向上させました。
- `openfisca-japan:dashboard/src/components/questions/template/personNumQuestionTemplate.tsx`: 人数の入力欄に `aria-label="人数"` を追加し、アクセシビリティを向上させました。

## 3. 申し送り

- 統合後、orchestrator は `npm run test:ui` および `npm run test:e2e` を再実行して、Storybook の a11y report で `label` と `link-name` の違反が解消されたこと、および実画面での動作を確認してください。
- なお、サンドボックス環境では `uv_interface_addresses` エラー等によりブラウザベースのテスト（`test:ui`, `test:e2e`）が起動不能であったため、本環境での検証結果は未確認です。
- 変更ファイル: openfisca-japan:dashboard/src/components/questions/template/personNumQuestionTemplate.tsx に aria-label="人数"、openfisca-japan:dashboard/src/components/homeButton.tsx に aria-label="トップへ戻る" を追加。見た目を保つため見えない名前を採用した。docs/ja/projects/prj-0001/controls/project-register/pjr-4sm2-a11y-form-link-names.md に実施内容・検証結果・申し送りを記録した。
- 統合後、orchestrator が dashboard で npm run test:ui と npm run test:e2e を再実行する。Storybook の a11y report で人数欄の 2 story の label と、ホームリンクの 6 story の link-name が解消したこと、および実画面の表示を確認する。sandbox ではブラウザー検証を起動できず、違反解消は未確認。
- 適用外の検証: `npm run typecheck`（dashboard/package.json に typecheck script がない。）
- 適用外の検証: `npm run validate:schema:file`（executor による YAML ファイルの変更がなく、project/package.json に該当 script もない。）
- 適用外の検証: `specdojo catalog validate`（prj-0001 に `catalog_path` が設定されていない。）
- 人の確認が必要: `npm run test:ui`（openfisca-japan/dashboard: sandbox 内で Storybook 設定読み込みが `uv_interface_addresses` エラーとなり起動不能。統合後に再実行が必要。）
- 人の確認が必要: `npm run test:e2e`（openfisca-japan/dashboard: preview サーバー起動不能。同じサーバーコマンドで listen EPERM 0.0.0.0:30000 を確認。統合後に再実行が必要。）

## 4. 進め方

a11y 違反（人数の入力欄の `label` 不足、およびホームリンクの `link-name` 不足）を解消するため、対象の `personNumQuestionTemplate.tsx` と `homeButton.tsx` に `aria-label` を追加しました。これにより、見た目を変更せずにアクセシビリティを確保しています。作業完了後、静的検査（lint, build）および登録簿用個票の更新を行いました。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-4SM2` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                    | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | ------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-4SM2` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/a11y-form-link-names` | merged | not applicable | `700fc34fe3dd347ab8ed8ffc17194e6209dbbbf7` | 2026-11-01T02:49:20.497Z |

<!-- markdownlint-enable MD013 -->
