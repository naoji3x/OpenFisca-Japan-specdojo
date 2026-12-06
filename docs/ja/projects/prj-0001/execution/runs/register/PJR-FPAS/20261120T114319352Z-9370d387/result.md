---
specdojo:
  id: prj-0001:xer-pjr-fpas-20261120t114319z-93eb2a3a
  type: exec-result
  task_id: PJR-FPAS
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-FPAS/20261120T114319352Z-9370d387/plan.md
  started_at: "2026-11-20T11:44:16.458Z"
  completed_at: "2026-11-20T11:59:25.738Z"
  agent: gemma-executor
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

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-FPAS` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                 | exec branch                                 | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------------- | ------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-FPAS` | `openfisca-japan` | `feature/frontend-a11y-person-num` | `feature/frontend-welfare-council-url-data` | merged | not applicable | `9b26fb66860d68532736433be1d6ad71767f0730` | 2026-11-20T11:59:40.546Z |

<!-- markdownlint-enable MD013 -->
