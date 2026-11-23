---
specdojo:
  id: prj-0001:pjr-c80m-frontend-e2e-disaster-mode
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T06:53:14Z"
  due_on: "2026-11-30"
  block_reason: "checkpoint failed: Worktree preparation failed: specdojo build exited with 1 in /workspaces/openfisca-japan-workspace/OpenFisca-Japan-specdojo-worktrees/prj-0001-PJR-C80M/project. Generated docs are g…"
  derived_from:
    - PJR-DX50
  commit_type: test
---

# PJR-C80M 地震被災者支援のモードを、同意から結果まで E2E で通す

## 1. 概要

今の E2E はかんたん見積もりとくわしく見積もりしか通さない。地震被災者支援のモードの通しを、5 つの project で確かめる 1 本を足す

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- `openfisca-japan:docs/test_note.md`（PJR-DX50）の「テストがすべて通っても、本番では次のことが起こりうる」の 3 に、「地震被災者支援のモードで、同意から結果までの通しの操作が壊れる。E2E はかんたん見積もりとくわしく見積もりしか通さない」とある。`dashboard/e2e/` にあるのは `Homepage.spec.ts`・`SimpleCalculation.spec.ts`・`DetailedCalculation.spec.ts` だけ。
- 3 つのモードの画面を直接開いて始めることは `src/App.browser.test.tsx` が、最後の質問のあとに結果へ移ることは `src/components/questions/question.browser.test.tsx` が確かめている（Browser Mode）。通しの操作は確かめていない。
- naoji の判断（2026-11-22）: 区切り 6.5（質問の流れと通しを固める）に入れる。難しさは medium（specdojo-orchestrator の推奨を naoji が採った）。担当は DEV、期限は 2026-11-30（naoji が決めた）。

## 3. 完了条件

- `openfisca-japan:dashboard/e2e/` に、地震被災者支援のモードで、同意から質問に答えて結果を表示するまでを通す E2E を 1 本足す。既存の `SimpleCalculation.spec.ts`・`DetailedCalculation.spec.ts` と同じ書き方（`e2e/helpers.ts`、`page.route` による固定の応答、ブラウザーの日付の固定）に合わせる。応答の JSON は既存の `src/mocks/calculate/` のものを使うか、足す場合は理由を書く。
- 5 つの project（chromium・firefox・webkit・mobile-safari・mobile-chromium）で通る。`npm run build` のあと `npm run test:e2e` を続けて 2 回流し、2 回とも通る。
- 足したテストに、テストのレポートの観点のタグを付けるか `viewpoints.yaml` の規則で分類し、`make test-report` で未分類が 0 件のまま。`test_descriptions` に説明を足し、`python tools/test_report/report.py --write-test-note` で `docs/test_note.md` を作り直す。「起こりうること」の 3 を、確かめた範囲に合わせて書き直す。
- `python -m pytest tools/test_report`・`npm run lint`・`npm run pretty:check` が通る。アプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                                        | 担当 | 状態 | メモ |
| --- | ------------------------------------------- | ---- | ---- | ---- |
| 1   | 災害モードの E2E を足す                     | DEV  | open | -    |
| 2   | レポートの分類と説明、`test_note.md` を直す | DEV  | open | -    |
| 3   | E2E を 2 回流し、検査を流す                 | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）、[[prj-0001:pjr-1wnm-frontend-e2e-webkit-firefox|PJR-1WNM]]（E2E の 5 つの project）
