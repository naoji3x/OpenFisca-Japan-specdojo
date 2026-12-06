---
specdojo:
  id: prj-0001:xer-pjr-fbvp-20261110t230026z-f05f86b7
  type: exec-result
  task_id: PJR-FBVP
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-FBVP/20261110T230026358Z-9942b799/plan.md
  started_at: "2026-11-10T23:00:26.866Z"
  completed_at: "2026-11-10T23:08:55.203Z"
  agent: sol-executor
---

# Edit Result

## 1. 実施内容

- `dashboard/vite.config.mts` に Vite 2.9 と互換性のある `build.target` を設定し、ブラウザの互換性を維持しました。
- `docs/ja/projects/prj-0001/controls/project-register/pjr-fbvp-frontend-build-target.md` を更新して、実施内容と検証結果を記録しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/vite.config.mts`: `build.target` に Vite 2.9 と同等のブラウザ範囲（`es2019`, `edge88`, `firefox78`, `chrome87`, `safari13.1`）を指定し、理由コメントを追加しました。

## 3. 申し送り

- 変更ファイル: `openfisca-japan:dashboard/vite.config.mts`、`docs/ja/projects/prj-0001/controls/project-register/pjr-fbvp-frontend-build-target.md`。result は reporter / runner が記入する。
- result への記録事項: `build.cssTarget` は `build.target` を継承するため追加指定不要。通常・GitHub Pages 用の全出力 JS を Acorn 8.11.2 で ES2019 として解析でき、optional chaining・nullish coalescing・論理代入はいずれも 0 件。通常 bundle は 991,792 → 1,004,500 bytes（約 1.28% 増）、同一条件の gzip は 307,086 → 310,683 bytes（約 1.17% 増）。
- 統合後、orchestrator がホスト側の `dashboard` で `npm run test:ui` と `npm run test:e2e` を実行する。両検査はブラウザー・サーバー起動を必要とするため `requires_human`。保護設定の変更案はない。
- 適用外の検証: `npx --no-install specdojo catalog validate --project prj-0001`（対象 project に `catalog_path` が設定されていない。）
- 適用外の検証: `npm run validate:schema:file`（YAML の変更がなく、project に該当 script もない。）
- 適用外の検証: `npm test`（project の test script は npm init の仮置きである。）
- 人の確認が必要: `npm run test:ui`（product の dashboard で統合後にホスト側から実行。sandbox 外でブラウザー起動が必要。）
- 人の確認が必要: `npm run test:e2e`（product の dashboard で統合後にホスト側から実行。ブラウザーと preview サーバーが必要。）

## 4. 進め方

`dashboard/vite.config.mts` を編集して、Vite 8 の既定の `build.target` を上書きし、Vite 2.9 と同様のブラウザ互換性を維持するための設定（`es2019`, `edge88`, `firefox78`, `chrome87`, `safari13.1`）を追加しました。変更後、`node` を用いた検証スクリプトを実行し、出力された JavaScript が ES2019 構文であること、および対象の構文が含まれていないことを確認しました。最後に、個票である `docs/ja/projects/prj-0001/controls/project-register/pjr-fbvp-frontend-build-target.md` を更新しました。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-FBVP` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                 | exec branch                     | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------------- | ------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-FBVP` | `openfisca-japan` | `feature/frontend-vite8-storybook` | `feature/frontend-build-target` | merged | not applicable | `938caa0cff32ec4b53cafabc33e3b95b7e789f4c` | 2026-11-10T23:09:05.082Z |

<!-- markdownlint-enable MD013 -->
