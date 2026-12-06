---
specdojo:
  id: prj-0001:xer-pjr-bzgg-20261031t120132z-bb977a53
  type: exec-result
  task_id: PJR-BZGG
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-BZGG/20261031T120132269Z-b593adc0/plan.md
  started_at: "2026-10-31T12:01:32.439Z"
  completed_at: "2026-10-31T12:10:59.028Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- API・結果・エラー画面の回帰テストを実装するためのモックデータ、ハンドラー、およびテストコードを追加しました。
- これにより、給付のみ、貸付のみ、両方、および対象なしの各シナリオにおける計算 API の応答と、それに基づく結果・エラー画面の表示を単体テストで検証できるようになりました。
- 追加されたテストケースは合計 27 件です。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/components/questions/template/questionTemplateTestUtils.tsx`: テスト用のユーティリティを更新。
- `openfisca-japan:dashboard/src/testSetup.ts`: テスト環境のセットアップを更新。
- `openfisca-japan:docs/dev_note.md`: 開発メモを作成。
- `openfisca-japan:dashboard/src/components/errors/errors.test.tsx`: エラー画面の回帰テストを追加。
- `openfisca-japan:dashboard/src/components/result/result.test.tsx`: 結果画面の回帰テストを追加。
- `openfisca-japan:dashboard/src/hooks/calculate.test.tsx`: 計算 API の回帰テストを追加。
- `openfisca-japan:dashboard/src/mocks/calculate/benefit-only.request.json`: 給付のみの計算リクエスト用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/benefit-only.response.json`: 給付のみの計算レスポンス用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/both.request.json`: 両方の計算リクエスト用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/both.response.json`: 両方の計算レスポンス用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/loan-only.request.json`: 貸付のみの計算リクエスト用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/loan-only.response.json`: 貸付のみの計算レスポンス用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/none.request.json`: 対象なしの計算リクエスト用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculate/none.response.json`: 対象なしの計算レスポンス用 JSON を作成。
- `openfisca-japan:dashboard/src/mocks/calculateFixtures.ts`: 計算用フィクスチャを作成。
- `openfisca-japan:dashboard/src/mocks/handlers.ts`: MSW ハンドラーを実装。
- `openfisca-japan:dashboard/src/mocks/resultTestUtils.tsx`: 結果表示用のテストユーティリティを作成。
- `openfisca-japan:dashboard/src/mocks/server.ts`: MSW サーバの設定を作成。

## 3. 申し送り

- 統合後、orchestrator は `docs/dev_note.md` の手順で4件の固定リクエストをローカルAPIへ送り、実応答を記録して画面が読むフィールドと照合する。固定応答は手作りで実APIとは未照合。違いがあればAPIの版と差分を記録し、別項目で対応する。
- runner は sandbox 外で `node tools/specdojo-pre-commit.mjs register-build` を確認する。executor 内では `spawnSync git EPERM` により実行できなかった。resultの記入とステータス項目は
- 統合後、orchestrator は `openfisca-japan:docs/dev_note.md` の手順で4件の固定リクエストをローカルAPIへ送り、実応答を記録して画面が読むフィールドと照合する。固定応答は手作りで実APIとは未照合。違いがあればAPIの版と差分を記録し、別項目で対応する。
- runner は sandbox 外で `node tools/specdojo-pre-commit.mjs register-build` を確認する。executor 内では `spawnSync git EPERM` により実行できなかった。resultの記入と状態遷移はreporter / runnerが行う。
- 適用外の検証: `specdojo catalog validate --project prj-0001`（対象projectに `catalog_path` が設定されていない。）
- 適用外の検証: `npm run validate:schema:file`（該当scriptがなく、executorによるYAML変更もない。）
- 適用外の検証: `npm run typecheck`（projectとdashboardにtypecheck scriptがない。）
- 適用外の検証: `npm run test:unit`（projectとdashboardに `test:unit` scriptがない。）
- 適用外の検証: `npm test`（projectのtest scriptはnpm初期化時の仮置き。）
- 適用外の検証: `npx markdownlint ../docs/dev_note.md`（dashboardにMarkdown lintの依存がない。開発メモの追加節は導入済みPrettierで整形済み。）
- 人の確認が必要: `node tools/specdojo-pre-commit.mjs register-build`（sandbox内でspawnSync git EPERM。ホスト側runnerでの実行が必要。）

## 4. 進め方

1. モックデータとなる計算 API の各種リクエストおよびレスポンスの JSON ファイルを作成。 2. MSW (Mock Service Worker) を使用した API ハンドラーとサーバ設定を実装。 3. `dashboard/src/components/errors/errors.test.tsx`、`dashboard/src/components/result/result.test.tsx`、`dashboard/src/hooks/calculate.test.tsx` に、作成したモックを利用して、結果・エラー画面および計算 API の回帰テストを追加。 4. 開発メモ `docs/dev_note.md` に、後続の検証（orchestrator による実機検証）のための手順を記述。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-BZGG` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                                | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | ------------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-BZGG` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/frontend-result-error-regression` | merged | not applicable | `a99c1c9e55807103de9738089913f964a7c4d40e` | 2026-10-31T12:11:04.788Z |

<!-- markdownlint-enable MD013 -->
