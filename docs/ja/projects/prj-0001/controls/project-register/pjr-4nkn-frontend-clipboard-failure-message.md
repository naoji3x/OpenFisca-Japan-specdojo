---
specdojo:
  id: prj-0001:pjr-4nkn-frontend-clipboard-failure-message
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: medium
  difficulty: easy
  owner: DEV
  registered_at: "2026-11-14T22:41:23Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-17T16:53:56Z"
  conclusion: clipBoard が成否を返し、拒まれたときは「クリップボードにコピーできませんでした」を表示するようにした（18f58e4）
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

### orchestrator の確認（2026-11-17、specdojo-orchestrator）

- 最初の実行（gemma-executor、opencode）は、プロダクトリポジトリの worktree への編集が `external_directory` の権限で 20 回拒まれ、何も変えないまま「直した」と報告した。runner は「変更なし」で統合を飛ばして `review` にした。sol-executor（reporter は luna-reporter）で `--force-restart` で流し直し、`feature/frontend-a11y-person-num` に統合された（`18f58e4`）。
- 差分を読み、`clipBoard` が成否を返すこと、共有リンクと環境の情報の両方で失敗の文言を出すこと、`console.error('Failed to copy text:', …)` が残ること、`.fails` を外したテストの期待値が変わっていないこと、ほかの `it.fails` が変わっていないことを確かめた。
- `18f58e4` を一時的な worktree に取り出し、`npm ci`・`npm run test`（1,087 件）・`lint`・`pretty:check`・`build` が通り、`test:ui` は 132 件が通り `it.fails` 4 件が期待どおりに失敗した（executor が sandbox で流せなかった分）。
- `result.tsx` を直す前に戻すと、`resultShare.browser.test.tsx` の 2 件（元の `it.fails` と足した環境の情報のテスト）が失敗した。足したテストはこの不具合を検出できる。確認のあと元に戻した。
- 区切り 4 の先端（`a4bf8c1`、PJR-S87T のあと）でも、unit 1,087 件・`test:ui` 3 回（133 件が通り `it.fails` 3 件）・`lint`・`pretty:check`・`build`・`build-storybook`・E2E 2 回が通った。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-npc4-frontend-result-share-tests|PJR-NPC4]]
