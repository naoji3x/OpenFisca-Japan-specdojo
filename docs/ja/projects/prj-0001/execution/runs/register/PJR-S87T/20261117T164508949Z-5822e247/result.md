---
specdojo:
  id: prj-0001:xer-pjr-s87t-20261117t164508z-b00c2fea
  type: exec-result
  task_id: PJR-S87T
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-S87T/20261117T164508949Z-5822e247/plan.md
  started_at: "2026-11-17T16:45:09.260Z"
  completed_at: "2026-11-17T16:50:04.688Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- 状態が渡されずに `/response-error` を直接開いた場合の例外を防ぎ、再入力を促す表示と見積もりへ戻る導線を追加しました。
- 回帰テストを通常のテストとして有効化しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/App.browser.test.tsx`: 直接アクセス時の回帰テストを `it.fails` から通常の `it` に変更しました。
- `openfisca-japan:dashboard/src/components/errors/FormResponseError.tsx`: location.state がない場合の処理を追加し、既存の戻り先の優先順位を維持しました。

## 3. 申し送り

- ホスト環境で npm --prefix ../openfisca-japan/dashboard run test:ui を再実行し、直接アクセスの回帰テストと既存の戻り先・優先順位の Storybook テストの成功を確認する。サンドボックスでは Storybook 設定読込時の `uv_interface_addresses` エラーで停止した。
- 適用外の検証: `npx specdojo catalog validate --project prj-0001`（対象プロジェクトに `catalog_path` の設定がない。）
- 適用外の検証: `npm run validate:schema:file`（該当 script がなく、今回 YAML ファイルを変更していない。）
- 適用外の検証: `npm run typecheck`（プロジェクト・dashboard ともに該当 script がない。製品の型検査は build で成功した。）
- 人の確認が必要: `npm --prefix ../openfisca-japan/dashboard run test:ui`（サンドボックス制限による `uv_interface_addresses` エラーで起動不可。ホスト環境で再実行が必要。）

## 4. 進め方

変更は2ファイルです。テスト、lint、整形チェック、本番ビルド、登録簿の dry-run 検証が成功しました。Storybook UI テストはサンドボックスの `uv_interface_addresses` エラーで起動できず、ホスト環境での再実行が必要です。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-S87T` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                 | exec branch                                   | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------------- | --------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-S87T` | `openfisca-japan` | `feature/frontend-a11y-person-num` | `feature/frontend-response-error-direct-open` | merged | not applicable | `a4bf8c10b483aa66296d1334ac582d8afecee518` | 2026-11-17T16:50:14.406Z |

<!-- markdownlint-enable MD013 -->
