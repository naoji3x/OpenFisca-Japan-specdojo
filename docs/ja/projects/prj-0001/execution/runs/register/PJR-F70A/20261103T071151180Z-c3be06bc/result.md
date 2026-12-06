---
specdojo:
  id: prj-0001:xer-pjr-f70a-20261103t071151z-276f45b3
  type: exec-result
  task_id: PJR-F70A
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-F70A/20261103T071151180Z-c3be06bc/plan.md
  started_at: "2026-11-03T07:11:51.432Z"
  completed_at: "2026-11-03T07:19:49.670Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- Browser Mode の一覧において、`it.each` の行のズレによって発生していた「未分類」の問題を、名前による照合ロジックの導入により解消しました。
- レポート内の「網羅率が低いファイル」の見出しが重複する問題を修正しました。

## 2. 変更ファイル

- `openfisca-japan:tools/test_report/README.md`: README を更新。
- `openfisca-japan:tools/test_report/report.py`: `it.each` の行のズレに対応するため、テスト名による照合ロジックを追加。
- `openfisca-japan:tools/test_report/source_index.mjs`: 変更内容に合わせて更新。
- `openfisca-japan:tools/test_report/test_report.py`: テストスイートを更新。

## 3. 申し送り

- 統合後、orchestrator がサンドボックス外で `make test-report` を実行し、UI を含め一覧未取得が0段階、未分類が0件、3種類のエラーのますに各画面幅のテストが入り、見出しが1回であることを確認する。今回の実行は Storybook 設定読込時の `uv_interface_addresses` エラーで UI 一覧を取得できなかった。個票にも記録済み。
- 適用外の検証: `npm run validate:schema:file`（プロジェクトの package.json に該当 script がない。）
- 適用外の検証: `npx specdojo catalog validate --project prj-0001`（対象プロジェクトに `catalog_path` が設定されていない。）
- 適用外の検証: `cd ../openfisca-japan && npm run typecheck`（プロダクトのルートに package.json がなく、該当 script がない。）
- 適用外の検証: `cd ../openfisca-japan && npm run test:unit`（プロダクトのルートに package.json がない。変更したレポートツールは pytest で検証した。）
- 適用外の検証: `cd ../openfisca-japan && npx markdownlint tools/test_report/README.md`（プロダクトに markdownlint の直接依存が宣言されていない。）
- 人の確認が必要: `cd ../openfisca-japan && make test-report`（終了コード0で964件・153対象を生成。取得分は未分類0件、見出し1回。UI は `uv_interface_addresses` エラーで一覧未取得のため、統合後にサンドボックス外で再確認が必要。）

## 4. 進め方

まず、`it.each` の使用により `line` と `callLine` の不一致が発生する状況を考慮し、`tools/test_report/report.py` にテスト名に基づいた照合ロジックを追加しました。これにより、Browser Mode の UI リストとソースインデックスの整合性を保てるようにしました。その後、`tools/test_report/source_index.mjs` と `tools/test_report/test_report.py` を更新し、`pytest` および `make test-report` を用いて、未分類のテストが 0 件であること、および見出しの重複が解消されていることを確認しました。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-F70A` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch              | exec branch                               | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------- | ----------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-F70A` | `openfisca-japan` | `feature/frontend-test-upgrade` | `feature/frontend-test-report-line-match` | merged | not applicable | `d9fa76332ddd9a216410601dec010c40eb90ffd5` | 2026-11-03T07:19:59.375Z |

<!-- markdownlint-enable MD013 -->
