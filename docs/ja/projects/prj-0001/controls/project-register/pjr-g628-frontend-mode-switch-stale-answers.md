---
specdojo:
  id: prj-0001:pjr-g628-frontend-mode-switch-stale-answers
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
  registered_at: "2026-12-02T13:12:50Z"
  due_on: "2026-12-10"
  derived_from:
    - PJR-KZF3
---

# PJR-G628 モードを選び直すと、前のモードの答えが計算に混ざる

## 1. 課題内容

見積もりモードを選び直しても前の答えが残り、新しいモードで聞かない答え（くわしく見積もりの年齢・預貯金・仕事など）が計算に送る世帯に入る

## 2. 入力

- PJR-KZF3 で、結果のあとにモードを選び直しても答えを残すと決めたうえで、executor がコードで確かめた（対応結果の「前の答えの混ざり」）。toOpenFiscaHousehold は見積もりモードで分けずに context のすべての答えを読み、地震被災者支援だけの項目だけを分ける。質問の途中でモードを選び直すときにも以前から起きる。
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
