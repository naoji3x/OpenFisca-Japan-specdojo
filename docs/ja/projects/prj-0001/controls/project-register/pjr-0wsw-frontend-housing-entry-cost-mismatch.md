---
specdojo:
  id: prj-0001:pjr-0wsw-frontend-housing-entry-cost-mismatch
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
  registered_at: "2026-12-02T13:12:45Z"
  due_on: "2026-12-10"
  derived_from:
    - PJR-XBTJ
---

# PJR-0WSW 貸付の住宅入居費に、家を借りたいかの答えが金額として送られる

## 1. 課題内容

フロントエンドが「家を借りたいですか？」の答え（true・false）を住宅入居費の値として送るため、OpenFisca の式で計算されず、結果の画面がその値を金額として読む

## 2. 入力

- 契約テストの変数の名前の照合で見つかった。convert.ts は「家を借りたいですか？」の選択をそのまま世帯の 住宅入居費 に入れ、結果の画面の貸付制度がこの値を金額として読む。契約テストは既知の食い違いとして xfail（strict）で記録しており、直ると失敗して知らせる。
- naoji の判断（2026-12-02）: issue として起票する。直し方と時期は、原因を確かめてから決める。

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
