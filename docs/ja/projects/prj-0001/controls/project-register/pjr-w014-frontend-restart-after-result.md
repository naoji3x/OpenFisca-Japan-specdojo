---
specdojo:
  id: prj-0001:pjr-w014-frontend-restart-after-result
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
  registered_at: "2026-11-23T03:15:14Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-XE4E
---

# PJR-W014 結果のあとにトップから同じモードを選ぶと、前の結果に戻される

## 1. 課題内容

結果のあとにトップへ戻って同じ見積もりモードを選んでも、質問の状態の機械が結果の状態で reset を受け付けず、前の結果へ戻される。App.tsx の「ホームボタンを押したらリセットする」の TODO と同じ問題。appFlow.browser.test.tsx の it.fails で失敗を確かめた

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

-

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
