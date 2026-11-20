---
specdojo:
  id: prj-0001:pjr-fpas-frontend-welfare-council-url-data
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: medium
  difficulty: easy
  owner: BA
  registered_at: "2026-11-14T23:51:32Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-20T12:13:20Z"
  conclusion: 羽村市の WebサイトURL を公式サイトの https://www.hamurashakyo.jp/ に、専用の Web サイトがない利島村を空にした。it.fails 2 件を it に戻した（OpenFisca-Japan 9b26fb6、feature/frontend-a11y-person-num）
  derived_from:
    - PJR-N0FE
  commit_type: fix
---

# PJR-FPAS 東京都羽村市と利島村の社会福祉協議会の Web サイトの URL に、施設の名前が入っている

## 1. 課題内容

社会福祉協議会.ts の羽村市と利島村の「WebサイトURL」に URL ではなく施設の名前が入っており、窓口の名前のリンクがアプリの中の存在しないページを指す。正しい URL にするか、URL がなければリンクにしない。

## 2. 入力

- PJR-N0FE の executor（opus-executor、2026-11-14）が、窓口の表示のテストを足しているときに見つけた。
- 再現: 居住地を東京都羽村市か利島村にして、社会福祉協議会の窓口を表示する（例: 貸付の結果の生活福祉資金貸付制度）。窓口の名前のリンクの `href` が相対パスになり、押すとアプリの中の存在しないページに移る。
- 原因: `dashboard/src/config/社会福祉協議会.ts` の東京都羽村市と利島村の `WebサイトURL` に、URL ではなく施設の名前（「羽村市社会福祉協議会」「利島村社会福祉協議会」）が入っている。
- 区切り 2.5 の `dashboard/src/components/result/resultDetails.browser.test.tsx` に、正しい期待値（URL のときだけ名前をリンクにする）で書いた `it.fails` が 2 件ある（`does not link the facility name to a non-URL value (hamura)`・`(toshima)`）。データを直したら、ふつうの `it` に戻す。
- 担当は BA、期限は 2026-11-30（naoji が決めた）。正しい URL の確かめは、社会福祉協議会の公式の情報による。
- 正しい URL（specdojo-orchestrator が 2026-11-20 に確かめた。executor は Web の検索をせず、この値を使う）。
  - 東京都羽村市: `https://www.hamurashakyo.jp/`。公式サイト（<https://www.hamurashakyo.jp/>）と、福ナビの事業所情報（社会福祉法人羽村市社会福祉協議会）のホームページの欄で確かめた。
  - 東京都利島村: 社会福祉協議会の専用の Web サイトは見つからなかった。福ナビの利島村のページ（<https://www.fukunavi.or.jp/fukunavi/anata/55_tosimamura.html>）にも記載がない。対応策のとおり `WebサイトURL` を空（`''`）にする。
- 1 回目の run（2026-11-20、opencode-executor）は、executor が Web の検索を 1 時間ほど繰り返したまま編集に進まなかったため、specdojo-orchestrator が止めた。

## 3. 影響範囲

| 観点         | 影響                                                                  |
| ------------ | --------------------------------------------------------------------- |
| スコープ     | `dashboard/src/config/社会福祉協議会.ts` の 2 件（データ）            |
| スケジュール | なし                                                                  |
| コスト       | 小さい（正しい URL の確かめが要る）                                   |
| 品質         | 利用者が窓口の Web サイトを開けず、アプリの中の存在しないページに移る |
| 関係者       | 東京都羽村市・利島村に住む利用者                                      |

## 4. 対応方針

| 項目     | 内容                                                                                                                                                                                                                                              |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | データの入力の誤り（URL の欄に施設の名前）                                                                                                                                                                                                        |
| 対応策   | 公式の Web サイトの URL を確かめて直す。URL がなければ空にする（URL が空のときは、名前はリンクにならない）                                                                                                                                        |
| 依存事項 | 区切り 2.5 の `resultDetails.browser.test.tsx`（`it.fails` の形のテスト）                                                                                                                                                                         |
| 完了条件 | 2 件の `WebサイトURL` が `http://` か `https://` で始まる URL か、空になる。`it.fails` の 2 件をふつうの `it` に戻したテストが通る。`npm run test`・`test:ui`・`lint`・`pretty:check`・`build` が通る。上流の文書・コードに登録簿の ID を書かない |

## 5. 対応結果

- 東京都羽村市社会福祉協議会の `WebサイトURL` を `https://www.hamurashakyo.jp/` に修正した。
- 東京都利島村社会福祉協議会の `WebサイトURL` を空（`''`）に修正した。
- `dashboard/src/components/result/resultDetails.browser.test.tsx` の当該 2 件のテストを `it.fails` から `it` に戻し、パスすることを確認した。
- `npm run test:browser`、`lint`、`pretty:check`、`build` が通ることを確認した。
- specdojo-orchestrator の確認（2026-11-20）。OpenFisca-Japan の `feature/frontend-a11y-person-num` に `9b26fb6` で統合された。
  - 差分は `社会福祉協議会.ts` の 2 件の `WebサイトURL` と、`resultDetails.browser.test.tsx` の `it.fails` 2 件を `it` に戻したところだけで、期待値は変わっていない。コードに登録簿の ID はない。
  - 統合したあとのブランチで、`npm ci`、`npm run test`（1,087 件がすべて通る）、`lint`、`pretty:check`、`build` が通った。`test:ui` は 3 回とも 135 件が通り、PJR-93NG の `it.fails` 1 件が期待どおりに失敗した。`test:e2e`（5 件）と `bash e2e/visual/docker.sh compare`（終了コード 0）も通った。
  - executor は opencode-executor（gemma4 31b）。1 回目の run は Web の検索を繰り返して編集に進まなかったため止め、確かめた URL を入力に書いて流し直した。2 回目は、executor が書いた対応結果の行末の空白で統合の commit が markdownlint に止まり、`--resume` で再開した。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-n0fe-frontend-helpdesk-benefit-loan-tests|PJR-N0FE]]
