---
specdojo:
  id: prj-0001:xer-pjr-0p60-20261114t225321z-6e49a3e9
  type: exec-result
  task_id: PJR-0P60
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-0P60/20261114T225321861Z-890b59f0/plan.md
  started_at: "2026-11-14T22:53:22.328Z"
  completed_at: "2026-11-14T23:11:44.755Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- App.browser.test.tsx に、トップ画面の部品、同意モーダルの操作、および各モードへの導線とルーティングを検証する 15 ケースのテストを追加した。また、発見した不具合に関するテストも追加した。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/App.browser.test.tsx`: 同意の取り消し・再表示、各モードの入口、トップの部品とリンク先、直接URLのルーティングを検証する 15 ケースのテストを追加した。

## 3. 申し送り

- 統合後、サンドボックス外の openfisca-japan:dashboard で npm run test:ui を実行する。今回は Storybook の設定読み込み時に os.networkInterfaces() が `uv_interface_addresses` のシステムエラー (errno 1) となり、Browser Mode は実行できなかった。追加15ケース（期待失敗1ケースを含む）と既存テストの成功を確認する。
- 不具合を別項目として起票する。/response-error を直接開くと FormResponseError が null の location.state を参照して例外になる。期待する動きは再入力の案内と /calculate へ戻るリンクの表示。正しい期待値の it.fails を追加済み。修正後は通常の it に戻す。
- 区切り5のPR後、orchestrator が対象6ファイルの追加前後の網羅率を個票に追記する。今回は計画の例外に従い計測依存を追加していない。観点の分類は区切り6のPR前に行う。
- 区切り3の依存更新後も、追加テストの期待値を変えずに npm run test:ui が通ることを確認する。
- 統合後、サンドボックス外の openfisca-japan:dashboard で npm run test:ui を実行する。今回は Storybook の設定読み込み時に os.networkInterfaces() が `uv_interface_addresses` のシステムエラー（errno 1）となり、Browser Mode は実行できなかった。追加15ケース（期待失敗1ケースを含む）と既存テストの成功を確認する。
- 適用外の検証: `specdojo catalog validate`（対象projectに `catalog_path` の設定がない。）
- 適用外の検証: `npm run validate:schema:file`（今回の変更にYAMLファイルはなく、projectに当該scriptもない。）
- 適用外の検証: `npm run typecheck`（project・dashboardに当該scriptがない。dashboardの型検査は npm run build で成功済み。）
- 人の確認が必要: `npm run test:ui`（openfisca-japan:dashboard で設定読み込み中にネットワークインターフェース取得が制限され停止。サンドボックス外で再実行が必要。）

## 4. 進め方

Browser Mode での検証を行うために `App.browser.test.tsx` に新しいテストケースを追加した。画面上の要素を、CSS クラスではなく、役割（role）や名前（name）などのアクセシビリティ属性を用いて取得するように実装した。同意表示の取り消しと再表示、各モードへの導線、および URL による直接遷移の動作を網羅した。また、`/response-error` への直接アクセス時に `location.state` が存在しない場合に発生する例外（不具合）を検出し、正しい期待値に基づいた `it.fails` としてテストを追加した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-0P60` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch          | exec branch                              | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | --------------------------- | ---------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-0P60` | `openfisca-japan` | `feature/frontend-ui-tests` | `feature/frontend-top-terms-entry-tests` | merged | not applicable | `b8c57563f79174b19ea6af8fbcb7c7ddbf1db800` | 2026-11-14T23:11:55.927Z |

<!-- markdownlint-enable MD013 -->
