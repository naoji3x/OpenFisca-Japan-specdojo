---
specdojo:
  id: prj-0001:pjr-bpcc-frontend-test-report-classify
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-22T04:04:55Z"
  due_on: "2026-11-30"
  block_reason: "executor reported incomplete: Classified the 233 untagged tests via `classification_rules` and `bindings` in `openfisca-japan:tools/test_report/viewpoints.yaml`. Added `file_cells` for `calculate.ts` …"
  derived_from:
    - PJR-67TM
  commit_type: test
---

# PJR-BPCC 区切り 2.5 で足したテストをレポートの観点で分類し、レポートの道具の説明を今の状態に合わせる

## 1. 概要

区切り 6 の `feature/frontend-test-report` に `develop` を取り込んだあと、`make test-report` で未分類のテストが 233 件（区切り 2.5 の 10 ファイル）ある。分類と説明を足し、道具の README の切れたリンクと古い件数を直す

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- 区切り 5 の PR #513 が merge された（2026-11-21）あと、specdojo-orchestrator が区切り 6 の `openfisca-japan:feature/frontend-test-report` に `develop`（`942ba23`）を merge した（`5adae63`、2026-11-22）。`dashboard/playwright.config.ts` の衝突は、`testIgnore` とレポート用の `metadata` の両方を残して解いた。いつもの確認（`test` 1,087 件、`test:ui` 135 件と `it.fails` 1 件、E2E 25 件、lint、build など）は通った。
- `make test-report`（2026-11-22、specdojo-orchestrator）で、1,248 件・対象 153 のうち、未分類が 233 件あった。どれも区切り 2.5 で足したテストで、「確かめていること」「確かめていないこと」の説明もない。区切り 2.5 では、タグを付けずに足すと決めていた（PJR-1EB8 の区切り 6 の計画）。
  - `src/components/questions/template/questionTemplates.device.test.tsx`（121 件）、`src/components/calculate/calculate.test.tsx`（27 件）、`src/components/result/resultShare.browser.test.tsx`（16 件）、`src/App.browser.test.tsx`（15 件）、`src/components/result/resultDetails.browser.test.tsx`（14 件）、`src/components/result/applicable.browser.test.tsx`（13 件）、`src/components/result/resultDetails.stories.tsx`（9 件）、`src/components/result/resultShare.stories.tsx`（6 件）、`src/components/questions/template/questionTemplates.input.browser.test.tsx`（6 件）、`src/components/questions/question.browser.test.tsx`（6 件）。パスは `openfisca-japan:dashboard/` からの相対。
- `python -m pytest tools/test_report` は 11 件が通り、`test_current_target_inventory_and_definition_consistency`（すべてのテストが分類されていること）の 1 件が失敗した。
- E2E の 5 つの project は、レポートで project ごとに 5 件ずつ数えられ、説明も 5 設定になっている。`e2e/visual/screens.spec.ts` は、区切り 5 で通常の E2E の設定から外れた（`testIgnore: '**/visual/**'`）ため、件数 0・説明なしで表に出ている。
- `openfisca-japan:tools/test_report/README.md` は、区切り 5 のレビューで消した `dashboard/COVERAGE.md` へリンクしている（説明は `docs/dev_note.md` の「テストの網羅率」に移った）。「単体では 919 件」「939 件に展開する」という件数の例も、今の数と合わない。
- 分類のしかたは `openfisca-japan:tools/test_report/README.md` の「タグと分類の正本」「冒頭の構成と分類規則」にある。タグはテストの宣言に直接書き、ファイル名と名前の規則は `viewpoints.yaml` の `classification_rules`、説明は `test_descriptions` に書く。
- 担当は DEV、期限は 2026-11-30、難しさは hard（naoji が決めた）。executor は opus-executor。統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。
- PJR-YWDR では、opus-executor がプロダクトの worktree で `rm`・`npm run` などのコマンドを承認待ちで実行できなかった。実行できなかったコマンドは、対応結果に書けば specdojo-orchestrator が worktree で流す。

## 3. 完了条件

- 未分類の 233 件を、テストの宣言のタグか `openfisca-japan:tools/test_report/viewpoints.yaml` の `classification_rules` で分類する。どちらを使うかは、README の規約と既存の書き方に合わせ、ファイルごとに理由を対応結果に書く。テストの名前・手順・期待値は変えない。
- 観点や条件が足りずに分類できないテストがあれば、`viewpoints.yaml` に足す。足した場合は `python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を作り直し、`npx prettier --write testReportTags.ts` をかける。足したものと理由を対応結果に書く。
- 10 ファイルの「確かめていること」「確かめていないこと」を `test_descriptions` に書く。テストの中身を読んで書き、テストにないことを書かない。
- `e2e/visual/screens.spec.ts` を、レポートで正しく扱う。外すか説明を足すかは executor が決め、理由を対応結果に書く。
- `openfisca-japan:tools/test_report/README.md` の `dashboard/COVERAGE.md` へのリンクを、`docs/dev_note.md` の「テストの網羅率」への説明に直す。件数の例（919 件・939 件）を、今の一覧で数え直した値にするか、件数を書かない書き方にする。
- `make test-report` で「未分類のテスト」が 0 件になり、`python -m pytest tools/test_report` がすべて通る。`dashboard` で `npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui` が通り、`test` と `test:ui` の件数（1,087 件、135 件と `it.fails` 1 件）は変わらない。
- 実行できなかったコマンドがあれば、コマンドと理由を対応結果に書く。
- 変えるのは `openfisca-japan:tools/test_report/`・`dashboard/testReportTags.ts`・未分類のテストのファイル（タグを足す場合だけ）。アプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                               | 担当 | 状態 | メモ |
| --- | ---------------------------------- | ---- | ---- | ---- |
| 1   | 未分類の 233 件を分類する          | DEV  | open | -    |
| 2   | 10 ファイルの説明を足す            | DEV  | open | -    |
| 3   | 見た目の比較の spec の扱いを決める | DEV  | open | -    |
| 4   | 道具の README を直す               | DEV  | open | -    |
| 5   | レポートと検査を流す               | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）、[[prj-0001:pjr-ywdr-frontend-coverage-doc-move|PJR-YWDR]]（網羅率の説明の移動）
