---
specdojo:
  id: prj-0001:xer-pjr-49v3-20261031t110841z-dfd067ef
  type: exec-result
  task_id: PJR-49V3
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-49V3/20261031T113553973Z-d99a79b9/plan.md
  started_at: "2026-10-31T11:08:42.034Z"
  completed_at: "2026-10-31T11:45:02.762Z"
  agent: luna-executor
---

# Edit Result

## 1. 実施内容

- 質問テンプレート 8 種類の描画テスト基盤を整備し、35 ケースのテストを追加しました。
- `npm run test` により、追加分を含む計 940 件のテストが成功することを確認しました。
- 開発メモの更新および個票へのテストの詳細（ケース表、破壊テスト、検証結果）の記録を完了しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/vite.config.ts`: 設定の更新。
- `openfisca-japan:docs/dev_note.md`: フロントエンドの変更に関する開発メモの追記。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplateTestUtils.tsx`: 描画テスト用のユーティリティの作成。
- `openfisca-japan:dashboard/src/components/questions/template/questionTemplates.test.tsx`: 質問テンプレートの描画テストの実装。
- `openfisca-japan:dashboard/src/testSetup.ts`: テスト環境のセットアップファイルの整備。

## 3. 申し送り

- sandbox 環境において `node tools/specdojo-pre-commit.mjs register-build` を実行した際、`spawnSync git EPERM` エラーが発生しました。ホスト環境の runner で `register-build` が正常に動作するか確認が必要です。
- `personNum` 入力において、値を消去した直後に `true` の状態が保持される挙動を確認しました。今後の `form_validated` への依存関係の更新検討のための情報として記録します。
- project の `node tools/specdojo-pre-commit.mjs register-build` は sandbox 内で `spawnSync git EPERM` が再現した。ホスト側 runner で確認する。result の記入と状態遷移は reporter / runner に委ねる。
- `personNum` は正の人数を入力後、同じ「はい」のまま消去すると有効状態が直後には true のまま残り、「はい」の再クリックで false になる。既存挙動をテストと個票に記録した。別項目で effect の依存に `formValidated` を含める修正と期待値の更新を検討する。
- 適用外の検証: `specdojo catalog validate`（対象projectに `catalog_path` が設定されていない。）
- 適用外の検証: `npm run validate:schema:file`（projectのpackage.jsonに当該scriptがない。）
- 適用外の検証: `npm run typecheck`（projectとproduct/dashboardのpackage.jsonに当該scriptがない。）
- 適用外の検証: `npm run test:unit`（projectとproduct/dashboardのpackage.jsonに当該scriptがない。）
- 適用外の検証: `npm test`（projectのtest scriptはnpm initの仮置きである。）
- 適用外の検証: `npx markdownlint docs/dev_note.md`（productにmarkdownlint関連の依存が導入されていない。）
- 人の確認が必要: `node tools/specdojo-pre-commit.mjs register-build`（sandboxで試行したがstaged file確認時の `spawnSync git EPERM` により実行不可。ホスト側runnerで確認が必要。）

## 4. 進め方

描画テストの基盤構築のため、`questionTemplateTestUtils.tsx` によるユーティリティと `testSetup.ts` を整備しました。これを用いて、8 種類の質問テンプレートに対する 35 ケースの描画テストを実装し、既存のテストを含む計 940 件のテストがパスすることを確認しました。最後に、個票へ詳細なテスト内容と検証結果を記録しました。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-49V3` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                            | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | -------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-49V3` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/frontend-question-regression` | merged | not applicable | `363626003b80b2d4e012ccf37159844e3714cc4c` | 2026-10-31T11:45:08.252Z |

<!-- markdownlint-enable MD013 -->
