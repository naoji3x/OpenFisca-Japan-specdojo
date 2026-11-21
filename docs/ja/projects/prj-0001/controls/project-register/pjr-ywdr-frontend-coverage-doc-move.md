---
specdojo:
  id: prj-0001:pjr-ywdr-frontend-coverage-doc-move
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-21T11:42:40Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-21T12:34:02Z"
  conclusion: 網羅率の説明を docs/dev_note.md に移して dashboard/COVERAGE.md を消し、E2E の説明を 5 つの project に合わせた（OpenFisca-Japan 1736140、feature/frontend-e2e-browsers-coverage）
  derived_from:
    - PJR-MS7F
  commit_type: docs
---

# PJR-YWDR フロントエンドの網羅率の説明を開発ドキュメントに移し、E2E の説明を 3 つのブラウザーに合わせる

## 1. 概要

PR #513 のレビューを受け、`dashboard/COVERAGE.md` の内容を `docs/dev_note.md` に移して消す。`dev_note.md` の E2E の説明を 5 つの project に合わせる

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- 区切り 5 の PR #513 に、Syuparn さんから `openfisca-japan:dashboard/COVERAGE.md` へのレビューがあった（2026-11-21）。「docs/dev_note.md に転記するかこのページへのリンクを貼っていただけると、開発者ドキュメントからも辿れて使いやすいと思いました。」
- `openfisca-japan:docs/` は `jekyll-gh-pages.yml` でドキュメントサイトとして公開されるので、`dev_note.md` から `../dashboard/COVERAGE.md` への相対リンクはサイトの上ではたどれない。フロントエンドのテストの説明は、ほかはすべて `dev_note.md` の「フロントエンド」の節にある。naoji の判断（2026-11-21）で、内容を `dev_note.md` に移し、`COVERAGE.md` は消す。
- specdojo-orchestrator が、#513 で `dev_note.md` の E2E の説明を直し忘れていたことに気づいた。「Chromium だけで実行する」と書かれ、初回の導入のコマンドが `npx playwright install --with-deps chromium` のままになっている。#513 では `playwright.config.ts` の 5 つの project（`chromium`・`firefox`・`webkit`・`mobile-safari`（iPhone 13）・`mobile-chromium`（Pixel 7））で流し、CI（`test_frontend.yml`）でも `npx playwright install --with-deps chromium firefox webkit` を実行する。
- 統合先は #513 のブランチ（`--integration-branch openfisca-japan=feature/frontend-e2e-browsers-coverage`）。担当は DEV、期限は 2026-11-30、難しさは medium（naoji が決めた）。
- PR 本文の直しと、レビューへの返信は、specdojo-orchestrator が別に用意する。この項目では扱わない。

## 3. 完了条件

- `openfisca-japan:docs/dev_note.md` の「### フロントエンド」の節に、`#### テストの網羅率` の見出しを足す。置く場所は「#### テスト、linter実行」の節の後、「#### 画面の画像・ARIA スナップショットの比較」の前とする。
- `openfisca-japan:dashboard/COVERAGE.md` の内容を、意味を変えずにすべて移す。測り方のコマンド（`npm run test:unit -- --coverage`・`npm run test:ui -- --coverage`）、出力先（`coverage/unit/`・`coverage/ui/`）と生成物、`.gitignore` での除外、対象と除外するファイル、unit と UI の値を足さないこと、E2E の網羅率を含まないこと、story と Browser Mode を分けて測るコマンド、閾値や CI での強制を設けないこと、数値の使い方。
- `openfisca-japan:dashboard/COVERAGE.md` を消す。`git grep -n "COVERAGE.md"` で、プロダクトリポジトリに参照が残っていない。
- `dev_note.md` の E2E の説明を `openfisca-japan:dashboard/playwright.config.ts` に合わせる。「Chromium だけで実行する」を、5 つの project（`chromium`・`firefox`・`webkit`・`mobile-safari`（iPhone 13）・`mobile-chromium`（Pixel 7））で実行する、に直す。初回の導入のコマンドを `npx playwright install --with-deps chromium firefox webkit` にする。
- 変えるのは `openfisca-japan:docs/dev_note.md` と `openfisca-japan:dashboard/COVERAGE.md` だけ。既存の文体（である調）と見出しの深さに合わせ、ほかの節の文は変えない。上流の文書に登録簿の ID を書かない。
- 作業を終える前に、`dashboard` で `npm run lint`・`npm run pretty:check`・`npm run build` を流して通す。

## 4. 作業内容

| No  | 作業                                                              | 担当 | 状態 | メモ                                          |
| --- | ----------------------------------------------------------------- | ---- | ---- | --------------------------------------------- |
| 1   | `COVERAGE.md` の内容を `dev_note.md` に移し、`COVERAGE.md` を消す | DEV  | done | 転記は executor、削除は specdojo-orchestrator |
| 2   | `dev_note.md` の E2E の説明を 5 つの project に合わせる           | DEV  | done | -                                             |
| 3   | 検査を流す                                                        | DEV  | done | specdojo-orchestrator が流した                |

## 5. 対応結果

- `openfisca-japan:docs/dev_note.md` の「#### テスト、linter実行」の後、「#### 画面の画像・ARIA スナップショットの比較」の前に `#### テストの網羅率` を足し、`openfisca-japan:dashboard/COVERAGE.md` の本文を文言を変えずにすべて転記した（元の h1 見出しは `####` の見出しに置き換えた）。
- 同じファイルの E2E の説明を `openfisca-japan:dashboard/playwright.config.ts` に合わせ、5 つの project（`chromium`・`firefox`・`webkit`・`mobile-safari`（iPhone 13）・`mobile-chromium`（Pixel 7））で実行する、とした。初回の導入のコマンドを `npx playwright install --with-deps chromium firefox webkit` にした。「#### フロントエンドのテストの分担」の節にある `npx playwright install --with-deps chromium` は Vitest のブラウザー検査のための記述なので、ほかの節は変えないという条件に従ってそのままにした。
- 読み取り専用の `grep -rn "COVERAGE.md"`（`node_modules`・`.git` を除く）で、プロダクトリポジトリにほかの参照はなかった。
- executor の初回の試行では、sandbox の承認待ちで `openfisca-japan:dashboard/COVERAGE.md` の削除（`rm`・`git rm`・node のいずれも）と、`dashboard` での `npm run lint`・`npm run pretty:check`・`npm run build`、`git grep` を実行できなかった（次の項目で解消）。
- specdojo-orchestrator が、naoji の承認のもと exec の worktree で残りを行った（2026-11-21）。`git rm` で `openfisca-japan:dashboard/COVERAGE.md` を消し、`git grep -n "COVERAGE.md"` で参照がないことを確かめた（0 件）。`dashboard` で `npm run lint`・`npm run pretty:check`・`npm run build` が通った。
- 再開した executor で、`openfisca-japan:dashboard/COVERAGE.md` がないこと、`grep -rn "COVERAGE.md"`（`node_modules`・`.git`・`dist` を除く）で参照が 0 件であること、`openfisca-japan:docs/dev_note.md` に `#### テストの網羅率` と 5 つの project・3 つのブラウザーの導入の説明があることを確かめた。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-ms7f-frontend-test-coverage|PJR-MS7F]]（網羅率）
- 関連: [[prj-0001:pjr-1wnm-frontend-e2e-webkit-firefox|PJR-1WNM]]（E2E を 3 つのブラウザーで流す）、[[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 5）
