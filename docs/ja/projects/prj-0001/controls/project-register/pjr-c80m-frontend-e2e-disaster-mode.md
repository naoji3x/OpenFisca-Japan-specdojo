---
specdojo:
  id: prj-0001:pjr-c80m-frontend-e2e-disaster-mode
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
  registered_at: "2026-11-22T06:53:14Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T03:14:46Z"
  conclusion: 地震被災者支援のモードで、同意から結果までを通す E2E（DisasterCalculation.spec.ts）を足し、5 つの project で 2 回とも通った。レポートの分類・説明・保証のまとめを直した（OpenFisca-Japan 061dcc7）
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

| No  | 作業                                        | 担当 | 状態 | メモ                                                                                                                                                                              |
| --- | ------------------------------------------- | ---- | ---- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 災害モードの E2E を足す                     | DEV  | done | `dashboard/e2e/DisasterCalculation.spec.ts` を足し、`e2e/helpers.ts` の `startCalculation` に `disaster` を足した                                                                 |
| 2   | レポートの分類と説明、`test_note.md` を直す | DEV  | done | `viewpoints.yaml` の `bindings`・`test_descriptions`・`features` を直し、`--write-test-note` で作り直した。「起こりうること」の 3 とその根拠、`test_note.md` の件数と要約を直した |
| 3   | E2E を 2 回流し、検査を流す                 | DEV  | done | E2E 2 回（30 件ずつ）・`npm run lint`・`npm run pretty:check` が通った。後始末のあと、`make test-report`（未分類 0 件）と `python -m pytest tools/test_report`（56 件）も通った   |
| 4   | PJR-93NG の後始末                           | DEV  | done | オーケストレーターの指示（2026-11-23）に従い、分類の規則・説明・文書から既知の失敗（`it.fails`）の記述を消した                                                                    |

## 5. 対応結果

- 実施内容: 地震被災者支援見積もりの E2E を 1 本足した。トップの入口から 2 つの同意をして始め、家族のいない世帯・住宅被害あり（全壊・建設または購入・家財の損害あり）の回答をたどる。送信した世帯 JSON の共通項目と被害の項目（`被災している`・`住宅被害`・`住宅再建方法`・`家財の損害`・`災害で死亡した世帯員の人数`）を確かめ、貸付の結果・モードの表示・災害支援ナビゲーターへのリンクまでを見る。書き方は既存の E2E（`e2e/helpers.ts`、`page.route` の固定の応答、`page.clock.setFixedTime`）に合わせた。
- 応答の JSON: 既存の `src/mocks/calculate/loan-only.response.json` を使い、新しい fixture は足していない。この応答は結果の画面を出すためだけに使い、災害の制度の金額は確かめない。
- 入口: 災害モードのボタンには `data-testid` がない。アプリのコードは変えない条件なので、リンクの名前（`地震被災者支援制度見積もり`）で選んだ。
- レポート: `bindings` に新しいファイルの `mode:地震被災者支援制度見積もり` と `route:/calculate-disaster`・`route:/result` を足し、`test_descriptions` に説明を足した。`DetailedCalculation.spec.ts` の `does_not_verify` から「災害モードの通し」を外した。4 つの機能の `files` に新しいファイルを足した。「質問」の機能の `guarantees`・`risks` を、確かめた範囲（家族のいない世帯だけ）に合わせて書き直した。新しいテストは 5 件とも分類された（`tests.csv` の `未分類` は「いいえ」）。不足の候補は 123 か所のままだった。
- 文書: 「起こりうること」の 3 は `docs/frontend_test_note.md` にあった（入力にある `docs/test_note.md` ではなく、`--write-test-note` の既定の出力先もこちら）。3 を「家族のいる世帯の通しの操作が壊れる」に書き直し、根拠・API の形・E2E の制約の各項目も直した。`docs/test_note.md` は件数（1,253 件、E2E 4 ファイル 30 件）と要約の一文を直した。`src/App.browser.test.tsx` の、E2E は 2 つのモードしか通さないとするコメントも直した（テストのコードで、アプリのコードではない）。
- 検証: `npm run build` のあと `npm run test:e2e` を続けて 2 回流し、2 回とも 30 件すべて通った（5 つの project ×6 本）。`npm run lint` と `npm run pretty:check` は通った。`make test-report` は通った。
- 検証（後始末のあと）: `--write-test-note` で作り直したあと、`make test-report` は未分類 0 件、`python -m pytest tools/test_report` は 56 件すべて通った。`npm run lint` と `npm run pretty:check` も通った。

### PJR-93NG の後始末

最初の試行で未分類として残った 1 件は、前からあったテストではなかった。PJR-93NG が `it.fails` の「refreshes programs when only the frontend calculation changes」を消して足した「uses the frontend household set before the backend result arrives」だった。オーケストレーターの判断で、この項目の中で次のように片づけた。

1. 分類の規則: `openfisca-japan:tools/test_report/viewpoints.yaml` の `classification_rules` で、`applicable.browser.test.tsx` の `name` にあった古いテスト名を新しいテスト名に置き換えた。タグは元のまま（`display:present`・`display:absent`）。
2. 説明と機能: 同じファイルの `test_descriptions` の `applicable.browser.test.tsx` から既知の失敗（`it.fails`）の一文を消し、フロントの結果がバックエンドの結果より先に入る順序で、最新のフロントの制度だけが出ることを確かめる、と書いた。機能「結果（給付・貸付・窓口）」の `risks` からも同じ既知の不具合の記述を消した（`guarantees` にこの記述はなかった）。
3. 文書: `openfisca-japan:docs/frontend_test_note.md` の手で書いた部分から「起こりうること」の 6（フロントエンドの計算結果だけが変わったときに制度が入れ替わらない）と、根拠の「既知の不具合」の項目を消した。6 が最後だったので、番号は 1〜5 のままでずれない。`openfisca-japan:docs/test_note.md` から「既知の不具合 1 件」を消した。test:ui（コンポーネント）の件数を数え直すと 136 件で、文書の値と同じだった。古いテスト 1 件が新しいテスト 1 件に置き換わっただけで、合計は 1,253 件のまま。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）、[[prj-0001:pjr-1wnm-frontend-e2e-webkit-firefox|PJR-1WNM]]（E2E の 5 つの project）
