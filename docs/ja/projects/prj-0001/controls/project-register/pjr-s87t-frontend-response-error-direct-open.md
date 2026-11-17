---
specdojo:
  id: prj-0001:pjr-s87t-frontend-response-error-direct-open
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: low
  difficulty: easy
  owner: DEV
  registered_at: "2026-11-14T23:16:17Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-17T16:54:01Z"
  conclusion: location.state がないときは空の状態として扱い、再入力の案内と /calculate への「戻る」を出すようにした（a4bf8c1）
  derived_from:
    - PJR-0P60
  commit_type: fix
---

# PJR-S87T 応答エラーの画面（/response-error）を URL から直接開くと例外になる

## 1. 課題内容

FormResponseError.tsx が null の location.state から値を取り出すため、/response-error を新しいタブなどで直接開くと例外になる。もう一度入力してほしい旨と、見積もりへ戻るリンクを出すのが期待する動き。

## 2. 入力

- PJR-0P60 の executor（sol-executor、2026-11-14）が、画面の入口のテストを足しているときに見つけた。再現: 新しいタブで `/response-error` を開く。
- 原因の見当: `dashboard/src/components/errors/FormResponseError.tsx` が、ふつうは遷移のときに渡される `location.state` から値を取り出す。URL から直接開くと `location.state` が `null` になり、例外になる。
- 区切り 2.5 の `dashboard/src/App.browser.test.tsx` に、正しい期待値（もう一度入力してほしい旨と、見積もりへ戻るリンクを出す）で書いた `it.fails` がある。不具合を直したら、ふつうの `it` に戻す。
- 担当は DEV、期限は 2026-11-30（naoji が決めた）。

## 3. 影響範囲

| 観点         | 影響                                                                                 |
| ------------ | ------------------------------------------------------------------------------------ |
| スコープ     | `dashboard` の応答エラーの画面                                                       |
| スケジュール | なし                                                                                 |
| コスト       | 小さい                                                                               |
| 品質         | エラーの画面のアドレスを開き直した利用者が、さらに別のエラー（予期せぬエラー）を見る |
| 関係者       | 計算の応答のエラーに当たった利用者                                                   |

## 4. 対応方針

| 項目     | 内容                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | `FormResponseError.tsx` が `location.state` が `null` の場合を扱っていない                                                                                                                                                                                                                                                                                                                                                              |
| 対応策   | `location.state` がないときの既定の戻り先（`/calculate` など）と文言を決めて表示する                                                                                                                                                                                                                                                                                                                                                    |
| 依存事項 | 区切り 2.5 の `App.browser.test.tsx`（`it.fails` の形のテスト）                                                                                                                                                                                                                                                                                                                                                                         |
| 完了条件 | `/response-error` を直接開いても例外にならず、期待する画面（「お手数ですがもう一度情報を入力してください。」と、`/calculate` への「戻る」）が出る。遷移で `location.state` を渡したときの戻り先は変えない。`App.browser.test.tsx` の該当の `it.fails` をふつうの `it` に戻したテストが通り、ほかの `it.fails` は変えない。`npm run test`・`test:ui`・`lint`・`pretty:check`・`build` が通る。上流の文書・コードに登録簿の ID を書かない |

## 5. 対応結果

- `FormResponseError.tsx` で `location.state` が `null` または `undefined` のときに空の状態を使うようにし、各フィールドの型を省略可能にした。直接アクセス時にも既存の再入力案内と `/calculate` への「戻る」を表示する。状態を渡す遷移では、かんたん見積もり・地震被災者支援見積もり・指定された戻り先の優先順位を維持した。
- `App.browser.test.tsx` の直接アクセスの回帰テストを `it.fails` から通常の `it` に戻し、不具合を説明する古いコメントを削除した。ほかの `it.fails` は変更していない。製品側のコード・コメントに登録簿の ID は追加していない。
- 検証: `dashboard` の `npm run test`（8 ファイル・1,087 テスト）、`npm run lint`、`npm run pretty`、`npm run pretty:check`、`npm run build` が成功した。個票の Prettier 整形・markdownlint も成功した。登録簿の検証・生成は `npx specdojo register build --project prj-0001 --dry-run` で成功し、登録簿の行・個票のステータス・result ファイルは変更していない。
- UI テストの申し送り: `npm --prefix ../openfisca-japan/dashboard run test:ui` は、Storybook の設定読込時にサンドボックスの制限による `uv_interface_addresses` のエラーで停止し、テスト本体を実行できなかった。ホスト環境で同じコマンドを再実行し、直接アクセスの回帰テストと既存の戻り先・優先順位の Storybook テストの成功を確認する。

### orchestrator の確認（2026-11-17、specdojo-orchestrator）

- sol-executor（reporter は luna-reporter）で流し、`feature/frontend-a11y-person-num` に統合された（`a4bf8c1`）。PJR-4NKN の最初の実行で easy の振り分け先（opencode）がプロダクトリポジトリを編集できなかったため、初めから sol-executor を指定した。
- 差分を読み、`location.state` が `null` のときに空の状態として扱い `/calculate` へ戻すこと、状態を渡す遷移の戻り先の優先順位が変わっていないこと、`.fails` を外したテストの期待値が変わっていないこと、ほかの `it.fails` が変わっていないことを確かめた。
- `a4bf8c1` を一時的な worktree に取り出し、`npm ci`・`npm run test`（1,087 件）・`lint`・`pretty:check`・`build`・`build-storybook` が通り、`test:ui` を 3 回流して 3 回とも 133 件が通り `it.fails` 3 件が期待どおりに失敗し、E2E 5 件が 2 回とも通った。出力の JS は ES2019 として読めた（executor が sandbox で `test:ui` を流せなかった分を含む）。
- `FormResponseError.tsx` を直す前に戻すと、`App.browser.test.tsx` の直接開くテストが失敗した。確認のあと元に戻した。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-0p60-frontend-top-terms-entry-tests|PJR-0P60]]
