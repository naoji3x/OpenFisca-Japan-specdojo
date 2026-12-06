---
specdojo:
  id: prj-0001:xer-pjr-14rn-20261101t025227z-fa5f0f17
  type: exec-result
  task_id: PJR-14RN
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-14RN/20261101T025227683Z-33228c25/plan.md
  started_at: "2026-11-01T02:52:27.858Z"
  completed_at: "2026-11-01T02:57:48.096Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- 有効状態を更新する `effect` の依存配列に `formValidated` を追加し、人数の入力が空になった際に正しく再評価されるように修正した。あわせて、関連するテスト（`questionTemplates.test.tsx`）および Storybook（`questionTemplates.stories.tsx`）の期待値を新しい挙動に合わせて更新した。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/components/questions/template/personNumQuestionTemplate.tsx`: 有効状態を更新する `effect` の依存配列に `formValidated` を追加した。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.stories.tsx`: 新しい挙動に合わせて Story の内容を更新した。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.test.tsx`: 新しい挙動に合わせてテストの期待値を更新した。

## 3. 申し送り

- `requires_human`: 統合後に、`openfisca-japan:dashboard` で `npm run test:stories -- src/components/questions/template/questionTemplates.stories.tsx` を再実行すること。サンドボックス環境では `os.networkInterfaces()` が `` `uv_interface_addresses` `` エラーを返し、起動に失敗したため。
- 原因は、有効状態を更新する effect の依存配列に formValidated がなく、「はい」のまま空欄にした際の変更が Recoil に反映されなかったこと。個票の対応結果に記録済み。
- `requires_human`: 統合後、openfisca-japan:dashboard で npm run test:stories -- src/components/questions/template/questionTemplates.stories.tsx を再実行する。サンドボックスでは Storybook の設定読み込み時に os.networkInterfaces() が `uv_interface_addresses` エラーを返し、起動できなかった。
- 適用外の検証: `specdojo catalog validate`（対象プロジェクトに `catalog_path` が設定されていない。）
- 人の確認が必要: `npm run test:stories -- src/components/questions/template/questionTemplates.stories.tsx`（openfisca-japan:dashboard: サンドボックスの `uv_interface_addresses` エラーで起動不可。統合後にホスト側で再実行する。）

## 4. 進め方

原因は、有効状態を更新する `effect` の依存配列に `formValidated` が含まれていなかったため、入力内容の変更が Recoil に反映されなかったことである。これを解決するため、`effect` の依存配列に `formValidated` を追加し、入力内容の変更に伴って有効状態が再計算されるように修正を行った。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-14RN` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                   | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | ----------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-14RN` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/person-num-validity` | merged | not applicable | `0134bdac59b13e3f05262f5a23d3f10921933a1f` | 2026-11-01T02:57:53.461Z |

<!-- markdownlint-enable MD013 -->
