---
specdojo:
  id: prj-0001:pjr-j6w1-frontend-back-from-result
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: open
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:15:10Z"
  due_on: "2026-12-10"
  derived_from:
    - PJR-XE4E
---

# PJR-J6W1 結果の画面からブラウザーで戻ると、質問に答え直せない

## 1. 課題内容

結果の画面からブラウザーの戻るで質問の画面に戻ると、状態の機械が結果の状態のまま開き、すぐ結果へ移るため答えを変えられない。appFlow.browser.test.tsx の it.fails で失敗を確かめた。直す時期（区切り 6.5 のあとか、Recoil の置き換えと合わせるか）を決める

## 2. 入力

- naoji の判断（2026-12-02）: この項目では原因を調べるところまでとし、プロダクトのコードは直さない。直す時期は、調べた結果をもとに naoji が決める。
- 統合先は `feature/frontend-backend-contract`（上流の `develop` の #517 の merge `c08192c` から 2026-12-02 に切った）。この不具合を残した `it.fails` は `dashboard/src/appFlow.browser.test.tsx` にある。
- PJR-W014 も、結果の状態で状態の機械が戻るや reset を受け付けないことに見える不具合で、同じ時期に別の実行で調べる。原因が同じかどうかは、この項目でも確かめる。
- executor はサンドボックスでブラウザーや開発サーバーを起動できないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。

## 3. 影響範囲

| 観点         | 影響   |
| ------------ | ------ |
| スコープ     | _TODO_ |
| スケジュール | _TODO_ |
| コスト       | _TODO_ |
| 品質         | _TODO_ |
| 関係者       | _TODO_ |

## 4. 対応方針

| 項目     | 内容   |
| -------- | ------ |
| 原因     | _TODO_ |
| 対応策   | _TODO_ |
| 依存事項 | _TODO_ |
| 完了条件 | _TODO_ |

## 5. 対応結果

_TODO_: 解決内容、確認結果、再発防止策を記載する。未解決の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
