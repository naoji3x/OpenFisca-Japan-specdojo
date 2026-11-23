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
  block_reason: "executor reported incomplete: Added the disaster-mode E2E (consent → answers → request check → result). It passed twice across all 5 projects. Updated the report bindings, descriptions and features, r…"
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

| No  | 作業                                        | 担当 | 状態 | メモ                                                                                                                                                                                                                              |
| --- | ------------------------------------------- | ---- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 災害モードの E2E を足す                     | DEV  | done | `dashboard/e2e/DisasterCalculation.spec.ts` を足し、`e2e/helpers.ts` の `startCalculation` に `disaster` を足した                                                                                                                 |
| 2   | レポートの分類と説明、`test_note.md` を直す | DEV  | done | `viewpoints.yaml` の `bindings`・`test_descriptions`・`features` を直し、`--write-test-note` で作り直した。「起こりうること」の 3 とその根拠、`test_note.md` の件数と要約を直した                                                 |
| 3   | E2E を 2 回流し、検査を流す                 | DEV  | open | E2E 2 回（30 件ずつ）・`npm run lint`・`npm run pretty:check` は通った。`python -m pytest tools/test_report` は 1 件失敗（作業前からある未分類のテストが原因で、今回の範囲外）。そのテストの分類を決めてもらう必要があるため open |

## 5. 対応結果

- 実施内容: 地震被災者支援見積もりの E2E を 1 本足した。トップの入口から 2 つの同意をして始め、家族のいない世帯・住宅被害あり（全壊・建設または購入・家財の損害あり）の回答をたどる。送信した世帯 JSON の共通項目と被害の項目（`被災している`・`住宅被害`・`住宅再建方法`・`家財の損害`・`災害で死亡した世帯員の人数`）を確かめ、貸付の結果・モードの表示・災害支援ナビゲーターへのリンクまでを見る。書き方は既存の E2E（`e2e/helpers.ts`、`page.route` の固定の応答、`page.clock.setFixedTime`）に合わせた。
- 応答の JSON: 既存の `src/mocks/calculate/loan-only.response.json` を使い、新しい fixture は足していない。この応答は結果の画面を出すためだけに使い、災害の制度の金額は確かめない。
- 入口: 災害モードのボタンには `data-testid` がない。アプリのコードは変えない条件なので、リンクの名前（`地震被災者支援制度見積もり`）で選んだ。
- レポート: `bindings` に新しいファイルの `mode:地震被災者支援制度見積もり` と `route:/calculate-disaster`・`route:/result` を足し、`test_descriptions` に説明を足した。`DetailedCalculation.spec.ts` の `does_not_verify` から「災害モードの通し」を外した。4 つの機能の `files` に新しいファイルを足した。「質問」の機能の `guarantees`・`risks` を、確かめた範囲（家族のいない世帯だけ）に合わせて書き直した。新しいテストは 5 件とも分類された（`tests.csv` の `未分類` は「いいえ」）。不足の候補は 123 か所のままだった。
- 文書: 「起こりうること」の 3 は `docs/frontend_test_note.md` にあった（入力にある `docs/test_note.md` ではなく、`--write-test-note` の既定の出力先もこちら）。3 を「家族のいる世帯の通しの操作が壊れる」に書き直し、根拠・API の形・E2E の制約の各項目も直した。`docs/test_note.md` は件数（1,253 件、E2E 4 ファイル 30 件）と要約の一文を直した。`src/App.browser.test.tsx` の、E2E は 2 つのモードしか通さないとするコメントも直した（テストのコードで、アプリのコードではない）。
- 検証: `npm run build` のあと `npm run test:e2e` を続けて 2 回流し、2 回とも 30 件すべて通った（5 つの project ×6 本）。`npm run lint` と `npm run pretty:check` は通った。`make test-report` は通った。
- 残課題: `python -m pytest tools/test_report` は 55 件が通り、`test_current_target_inventory_and_definition_consistency` の 1 件が失敗した。原因は `src/components/result/applicable.browser.test.tsx` の「uses the frontend household set before the backend result arrives」にタグも分類の規則もないことで、作業前の `make test-report` で既に未分類 1 件として出ていた。今回のテストが原因ではない。そのテストの観点（タグ）を決めて規則を足すか宣言にタグを書く必要があり、担当の判断を待つ。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）、[[prj-0001:pjr-1wnm-frontend-e2e-webkit-firefox|PJR-1WNM]]（E2E の 5 つの project）
