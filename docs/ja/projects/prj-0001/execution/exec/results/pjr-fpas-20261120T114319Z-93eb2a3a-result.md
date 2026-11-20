---
specdojo:
  id: prj-0001:xer-pjr-fpas-20261120t114319z-93eb2a3a
  type: exec-result
  task_id: PJR-FPAS
  mode: edit
  status: blocked
  project_id: prj-0001
  origin: register
  plan_ref: exec/plans/pjr-fpas-20261120T114319Z-93eb2a3a-plan.md
  started_at: "2026-11-20T11:44:16.458Z"
  completed_at: "2026-11-20T11:58:33.165Z"
  agent: gemma-executor
  block_reason: "integrate failed: project: git commit failed: markdownlint: docs/ja/projects/prj-0001/controls/project-register/pjr-fpas-frontend-welfare-council-url-data.md:59:1 error MD009/no-trailing-spaces Traili…"
---

# Edit Result

## 1. 実施内容

- 東京都羽村市と利島村の社会福祉協議会の Web サイト URL を修正しました。
- 修正に伴い、`resultDetails.browser.test.tsx` のテストケースを `it.fails` から `it` へ変更しました。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/components/result/resultDetails.browser.test.tsx`: 変更
- `openfisca-japan:dashboard/src/config/社会福祉協議会.ts`: 変更

## 3. 申し送り

- 特になし

## 4. 進め方

`dashboard/src/config/社会福祉協議会.ts` のデータを、正しい URL（東京都羽村市: `https://www.hamurashakyo.jp/`）および空の URL（東京都利島村: `''`）に更新しました。また、これに合わせて `dashboard/src/components/result/resultDetails.browser.test.tsx` 内の、不適切なリンク動作を検証していた `it.fails` のテストケースを、正常な動作を検証する `it` に変更しました。最後に、各種テストおよびビルドを実行して検証を行いました。
