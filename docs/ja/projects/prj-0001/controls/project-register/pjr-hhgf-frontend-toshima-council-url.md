---
specdojo:
  id: prj-0001:pjr-hhgf-frontend-toshima-council-url
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: medium
  owner: BA
  registered_at: "2026-11-21T05:54:07Z"
  completed_at: "2026-11-21T05:56:05Z"
  conclusion: 利島村の WebサイトURL を https://toshimamura-csw.main.jp/ にした（OpenFisca-Japan db5d5bb、feature/frontend-a11y-person-num）
  derived_from:
    - PJR-FPAS
---

# PJR-HHGF 東京都利島村の社会福祉協議会の Web サイトの URL が空になっている

## 1. 課題内容

PJR-FPAS で専用の Web サイトがないとして空にした利島村の WebサイトURL を、#512 のレビューで示された <https://toshimamura-csw.main.jp/> にする

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- #512 のレビューで「利島村の社協の URL はおそらく <https://toshimamura-csw.main.jp/> なので設定をお願いします」という返信があった（2026-11-21、naoji が共有した）。
- PJR-FPAS では、福ナビの利島村のページに記載がなかったため、専用の Web サイトはないとして `WebサイトURL` を空にしていた。
- specdojo-orchestrator が 2026-11-21 にサイトを開いて確かめた。サイト名は「利島村社会福祉協議会 – 協働でつくる としまの ふくし」で、ロゴと本文から社協が運営していると読み取れる。「公式サイト」とは書かれていない。最新の投稿は 2026-11-20 付。
- 実装者は specdojo-orchestrator（naoji が指定した）。区切り 4 の `feature/frontend-a11y-person-num`（#512）で直す。
- 気づいたこと（この項目では直さない）: データの電話番号 `04992-9-0018` は、このサイトでは「利島村こども家庭センター」の番号として載っており、社協の番号は載っていない。
  - 確かめた結果（2026-11-21、naoji が教えたサイトの「利島村社会福祉協議会について」のページ）: 電話 04992-9-0018、〒100-0301 東京都利島村105番地と載っていた。データの電話番号・郵便番号・所在地と一致したので、この気づきは誤りだった（トップページの記載だけを見て、社協の番号は載っていないと決めつけていた）。

## 3. 影響範囲

| 観点         | 影響                                                                |
| ------------ | ------------------------------------------------------------------- |
| スコープ     | `dashboard/src/config/社会福祉協議会.ts` の 1 件（データ）          |
| スケジュール | なし（#512 のレビューの中で直す）                                   |
| コスト       | 小さい                                                              |
| 品質         | 利用者が利島村の社会福祉協議会の Web サイトを窓口の表示から開けない |
| 関係者       | 東京都利島村に住む利用者                                            |

## 4. 対応方針

| 項目     | 内容                                                                                                                                                                          |
| -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | PJR-FPAS で確かめた情報源（福ナビ）に、社協のサイトの記載がなかった                                                                                                           |
| 対応策   | `WebサイトURL` を `https://toshimamura-csw.main.jp/` にする                                                                                                                   |
| 依存事項 | PJR-FPAS（`9b26fb6`）                                                                                                                                                         |
| 完了条件 | 利島村の `WebサイトURL` が `https://toshimamura-csw.main.jp/` になる。`npm run test`・`test:ui`・`lint`・`pretty:check`・`build` が通る。上流のコードに登録簿の ID を書かない |

## 5. 対応結果

- specdojo-orchestrator が直接直した（2026-11-21）。OpenFisca-Japan の `feature/frontend-a11y-person-num`（#512）の `db5d5bb`。
  - 差分は `dashboard/src/config/社会福祉協議会.ts` の利島村の `WebサイトURL` の 1 行（`''` から `https://toshimamura-csw.main.jp/`）だけ。コードに登録簿の ID はない。
  - `npm run lint`・`pretty:check`・`test`（1,087 件がすべて通る）・`build` が通った。`test:ui` は 135 件が通り、PJR-93NG の `it.fails` 1 件が期待どおりに失敗した。`resultDetails.browser.test.tsx` の利島村のテストは、URL へのリンクでも、リンクではない文字でも通る書き方なので、変えていない。
- 電話番号（`04992-9-0018`）の気づきは誤りで、データは合っていた（2. 入力を参照）。直すものはない。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-fpas-frontend-welfare-council-url-data|PJR-FPAS]]
