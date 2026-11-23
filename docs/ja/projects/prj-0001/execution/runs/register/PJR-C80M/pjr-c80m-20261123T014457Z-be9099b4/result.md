---
specdojo:
  id: prj-0001:xer-pjr-c80m-20261123t014457z-be9099b4
  type: exec-result
  task_id: PJR-C80M
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-C80M/pjr-c80m-20261123T014457Z-be9099b4/plan.md
  started_at: "2026-11-23T01:46:26.249Z"
  completed_at: "2026-11-23T02:01:05.581Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 地震被災者支援モードの同意から結果までの通しを確かめる E2E を 1 本追加した。5 project で通した（初回 attempt で 2 回とも 30 件成功）。
- 再開指示に従い、PJR-93NG の後始末として `viewpoints.yaml` と関連 note から it.fails の既知の不具合の記述を除いた。
- `make test-report` は未分類 0 件、`python -m pytest tools/test_report` は 56 件成功。lint と pretty:check も通った。
- 今回の再開 attempt では、変更が report 設定と docs だけなので E2E は再実行していない。

## 2. 変更ファイル

- `openfisca-japan:dashboard/e2e/helpers.ts`: 災害モードの E2E で使う補助処理を追加・調整した。
- `openfisca-japan:dashboard/src/App.browser.test.tsx`: Browser Mode のテストを変更した。具体的な変更内容は evidence に記載がない。
- `openfisca-japan:docs/frontend_test_note.md`: `--write-test-note` で再生成した。「フロントエンドの計算結果だけが変わったときに、表示する制度が入れ替わらない」の項目と既知の不具合の項目を消した。リスク 3 は災害モードの通しを反映して書き換えた。
- `openfisca-japan:docs/test_note.md`: 「既知の不具合 1 件」を消した。`test:ui` の件数は 136 のまま、総数は 1,253 のまま。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: `classification_rules` の `applicable.browser.test.tsx` の名前を「uses the frontend household set before the backend result arrives」に置き換えた（タグは `display:present`・`display:absent` のまま）。`test_descriptions` から it.fails の記述を除き、フロントエンドの結果がバックエンドの結果より先に入る順序で最新のフロントエンドの制度だけが出ることを確かめる、と書いた。結果 feature の `risks` から同じ既知の不具合を消した。災害モード E2E の `does_not_verify` とリスクも追記した。
- `openfisca-japan:dashboard/e2e/DisasterCalculation.spec.ts`: 地震被災者支援モードの同意から結果までを通す E2E を新規追加した。既存の `loan-only.response.json` を再利用し、入口のボタンはリンク名「地震被災者支援制度見積もり」で選ぶ。

## 3. 申し送り

- 個票の対応結果には「PJR-93NG の後始末」の小見出しを立て、(1) `viewpoints.yaml`、(2) 説明とリスク、(3) note の 2 文書に分けて書いた（evidence の runner 管理変更による）。
- `dashboard/e2e/DisasterCalculation.spec.ts` は、配偶者・子・親のいる世帯や、災害で亡くなった家族・生計維持者の死亡に関する質問を通していない。この範囲は `does_not_verify` とリスクに記録されている。
- The ticket's input says risk item 3 is in `openfisca-japan:docs/test_note.md,` but it is in `openfisca-japan:docs/frontend_test_note.md,` which is also the default output of --write-test-note. Item 3 was rewritten there.
- The new E2E reuses src/mocks/calculate/loan-only.response.json and adds no fixture. The disaster entry button has no data-testid and app code must not change, so the test selects it by link name '地震被災者支援制度見積もり'.
- The new E2E does not cover households with spouse, children or parents, or the questions about family members who died in the disaster or the breadwinner's death. This is recorded in the `does_not_verify` field of `test_descriptions` and in the feature `risks`.
- PJR-93NG cleanup: (1) the `classification_rules` name for applicable.browser.test.tsx was changed to 'uses the frontend household set before the backend result arrives', keeping tags display:present and display:absent. (2) The it.fails sentence was removed from that file's `test_descriptions` and replaced with the new verification, and the same known bug was removed from the results feature's risks. (3) `frontend_test_note.md` item 6 and its known-bug evidence entry were removed (no renumbering needed), and '既知の不具合 1 件' was removed from `test_note.md.` test:ui is still 136 and the total is still 1,253.
- The E2E was not rerun in this resumed attempt because the cleanup touches only report config and docs. It passed twice (30 each) in attempt 1.
- 適用外の検証: `npm run validate:history-links`（package.json has no validate:history-links script）
- 適用外の検証: `npm run validate:catalog`（package.json has no validate:catalog script）

## 4. 進め方

executor evidence の変更一覧と報告だけを根拠に、ファイルごとの変更内容を整理した。ファイルの閲覧や追加調査はしていない。evidence にない変更内容は推測せず、その旨を書いた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-C80M` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch            | exec branch                          | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------- | ------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-C80M` | `openfisca-japan` | `feature/frontend-flow-tests` | `feature/frontend-e2e-disaster-mode` | merged | not applicable | `061dcc7e659fcb439764d8193517f3f6413f2f98` | 2026-11-23T02:01:17.818Z |

<!-- markdownlint-enable MD013 -->
