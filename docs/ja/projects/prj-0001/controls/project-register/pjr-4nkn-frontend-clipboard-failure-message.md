---
specdojo:
  id: prj-0001:pjr-4nkn-frontend-clipboard-failure-message
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: in-progress
  priority: medium
  difficulty: easy
  owner: DEV
  registered_at: "2026-11-14T22:41:23Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-NPC4
  commit_type: fix
---

# PJR-4NKN 結果のリンクのコピーが拒まれても、コピーしましたと表示される

## 1. 課題内容

結果の画面で「結果のリンクをコピー」を押したとき、ブラウザーがクリップボードへの書き込みを拒んでも「クリップボードにコピーしました」と表示される。clipBoard が例外を中で握りつぶし、呼び出し側が成功として扱うため。

## 2. 入力

- PJR-NPC4 の executor（sol-executor、2026-11-14）が、結果の画面の共有のテストを足しているときに見つけた。再現: 新しい形式の共有 URL を開き、ブラウザーのクリップボードへの書き込みを拒んだ状態で「結果のリンクをコピー」を押すと、「クリップボードにコピーしました」と表示される。
- 原因の見当: `dashboard/src/components/result/` の `clipBoard` が、クリップボードの API の例外を中で捕まえて（`console` に `Failed to copy text:` を出して）正常に終わるため、呼び出し側が成功として表示する。
- 区切り 2.5 のテスト（`resultShare.browser.test.tsx`）は、この場面を正しい期待値（拒まれたら成功の表示を出さない）で書き、Vitest の `it.fails` で「今は失敗する」ことを期待する形にする（naoji の判断、2026-11-14）。不具合を直したら `.fails` を外す。

## 3. 影響範囲

| 観点         | 影響                                                                         |
| ------------ | ---------------------------------------------------------------------------- |
| スコープ     | `dashboard` の結果の画面の共有リンクのコピー                                 |
| スケジュール | なし                                                                         |
| コスト       | 小さい                                                                       |
| 品質         | 利用者が、コピーできていないのに「コピーしました」と受け取り、共有に失敗する |
| 関係者       | 結果を共有する利用者                                                         |

## 4. 対応方針

| 項目     | 内容                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | `clipBoard` が例外を握りつぶし、呼び出し側が成否を知れない                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| 対応策   | `clipBoard` が成否を返す（または例外を投げる）ようにし、拒まれたときは失敗の表示を出す                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 依存事項 | 区切り 2.5 の `resultShare.browser.test.tsx`（`it.fails` の形のテスト）                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| 完了条件 | 拒まれたときに成功の表示が出ず、失敗が分かる表示になる。失敗の表示の文言は未決のため executor が決め、文言と理由を個票の対応結果に書く。同じ `clipBoard` を使う環境の情報のコピーも同じ扱いにする。拒まれたときに `console.error('Failed to copy text:', …)` を出す動きは残す（テストが確かめている）。`resultShare.browser.test.tsx` の該当の `it.fails` を外したテストが通り、ほかの `it.fails` は変えない。`npm run test`・`test:ui`・`lint`・`pretty:check`・`build` が通る。上流の文書・コードに登録簿の ID を書かない |

## 5. 対応結果

- `openfisca-japan:dashboard/src/components/result/result.tsx` の `clipBoard` が成功時に `true`、例外時に `false` を返すよう変更した。共有リンクと環境情報の両方で、戻り値に応じて成功・失敗の表示を切り替える。例外時の `console.error('Failed to copy text:', …)` は維持した。
- 失敗文言は「クリップボードにコピーできませんでした」とし、`openfisca-japan:dashboard/src/config/app_config.json` に追加した。権限拒否や API が使えない場合など、原因を断定せずコピーに失敗したことを伝えるため、この文言を採用した。成功・失敗の表示はいずれも 3 秒後に元のボタンの文言へ戻り、再試行できる。
- `openfisca-japan:dashboard/src/components/result/resultShare.browser.test.tsx` のクリップボード拒否テストの `.fails` を外し、失敗文言の表示も検証する形にした。環境情報のコピー拒否、成功表示が出ないこと、エラーログ、コピー内容、成功する再試行、元の文言への復帰の回帰テストを追加した。ほかの `it.fails` は変更していない。
- 検証: `openfisca-japan` の `dashboard/` で `npm run test`（8 ファイル・1,087 件）、`npm run lint`、`npm run pretty:check`、`npm run build` が成功した。ビルドではバンドルサイズの警告が出たが終了コードは 0。変更した製品ファイルを Prettier で整形した。
- 申し送り: `dashboard/` の `npm run test:ui` は、sandbox 内で Storybook がネットワーク情報を取得する際に `uv_interface_addresses` エラーで起動できず、ブラウザーテストは未実行。`requires_human` とし、sandbox 外で同じコマンドを実行して、今回変更したテストを含む全件の成功を確認する必要がある。製品コードと上流文書には登録簿 ID を追加していない。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-npc4-frontend-result-share-tests|PJR-NPC4]]
