---
specdojo:
  id: prj-0001:xer-pjr-ywdr-20261121t121127z-81f871cf
  type: exec-result
  task_id: PJR-YWDR
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-YWDR/20261121T122337101Z-93f9efef/plan.md
  started_at: "2026-11-21T12:12:14.418Z"
  completed_at: "2026-11-21T12:24:48.353Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- フロントエンドの網羅率の説明を `openfisca-japan:docs/dev_note.md` に移し、`openfisca-japan:dashboard/COVERAGE.md` を削除した。
- `dev_note.md` の E2E の説明を、`playwright.config.ts` の 5 つの project と、`chromium firefox webkit` の 3 つのブラウザーの導入に合わせた。
- `grep -rn "COVERAGE.md"` で参照が 0 件であることを executor が確認した。lint・pretty:check・build と個票への prettier・markdownlint は executor の sandbox では承認待ちで流せず、`requires_human` のまま残る。

## 2. 変更ファイル

- `openfisca-japan:dashboard/COVERAGE.md`: 内容を `docs/dev_note.md` に移したため削除した。ドキュメントサイトから相対リンクがたどれない問題をなくす。
- `openfisca-japan:docs/dev_note.md`: 「フロントエンド」の節に `COVERAGE.md` から移した網羅率の説明を加えた。E2E の説明を「Chromium だけ」から 5 つの project（`chromium`・`firefox`・`webkit`・`mobile-safari`・`mobile-chromium`）で実行する内容に直し、初回の導入コマンドを 3 つのブラウザー向けに直した。

## 3. 申し送り

- executor の sandbox では lint・pretty:check・build と、個票への `npx prettier --check`・`npx markdownlint` が流せず、`requires_human` のままである。個票によると specdojo-orchestrator が承認を得て lint・pretty:check・build を流し、通っている。個票の整形と検査は人間または runner が流してほしい。
- 「フロントエンドのテストの分担」の節の `npx playwright install --with-deps chromium` は、Vitest のブラウザー検査（Chromium だけを使う）の説明なので、executor はそのままにした（`_ASSUMPTION_`）。
- sandbox が承認を求めるため、この再開の executor は、プロダクトリポジトリの `npm run lint`・`npm run pretty:check`・`npm run build` と `git grep` を流せなかった。個票によると、specdojo-orchestrator が naoji の承認を得て流し、すべて通っている（`git grep -n "COVERAGE.md"` は 0 件）。
- 個票 `docs/ja/projects/prj-0001/controls/project-register/pjr-ywdr-frontend-coverage-doc-move.md` を今回また書き換えた。`npx prettier --write` と `npx markdownlint` で整形と検査をかけてほしい（sandbox の承認待ちで流せなかった）。
- `_ASSUMPTION_:` 「#### フロントエンドのテストの分担」の節にある `npx playwright install --with-deps chromium` は、Vitest のブラウザー検査（Chromium だけを使う）の説明なので、そのままにした。
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run lint`（executor の sandbox では承認待ちで流せなかった。個票によると、specdojo-orchestrator が承認を得て流し、通っている。）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run pretty:check`（executor の sandbox では承認待ちで流せなかった。個票によると、specdojo-orchestrator が承認を得て流し、通っている。）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run build`（executor の sandbox では承認待ちで流せなかった。個票によると、specdojo-orchestrator が承認を得て流し、通っている。）
- 人の確認が必要: `npx prettier --check docs/ja/projects/prj-0001/controls/project-register/pjr-ywdr-frontend-coverage-doc-move.md docs/ja/projects/prj-0001/controls/project-register/events/pjr-ywdr.yaml`（executor の sandbox では npx が承認待ちになり、流せなかった。）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-ywdr-frontend-coverage-doc-move.md`（executor の sandbox では npx が承認待ちになり、流せなかった。）

## 4. 進め方

個票の入力に従い、`COVERAGE.md` の内容を `dev_note.md` に移して `COVERAGE.md` を削除した。続いて `dev_note.md` の E2E の説明を #513 の `playwright.config.ts` と CI の設定に合わせた。最後に `grep` で `COVERAGE.md` への参照が残っていないことを確かめた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-YWDR` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                       | exec branch                          | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------------------- | ------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-YWDR` | `openfisca-japan` | `feature/frontend-e2e-browsers-coverage` | `feature/frontend-coverage-doc-move` | merged | not applicable | `1736140b6f676161cc4ccce55fcca340028d50b5` | 2026-11-21T12:25:00.756Z |

<!-- markdownlint-enable MD013 -->
