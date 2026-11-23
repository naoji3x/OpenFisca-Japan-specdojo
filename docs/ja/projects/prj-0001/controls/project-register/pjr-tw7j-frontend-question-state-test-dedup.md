---
specdojo:
  id: prj-0001:pjr-tw7j-frontend-question-state-test-dedup
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: low
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:39:33Z"
  due_on: null
  derived_from:
    - PJR-4K59
  depends_on:
    - PJR-R2PW
  commit_type: test
---

# PJR-TW7J 状態の機械のテストで、道すじのテストと重なる 313 件を消す

## 1. 概要

questionState.test.ts の 546 件のうち、道すじのテスト（questionState.model.test.ts）が全部の状態で確かめる「値が設定されている」157 件と「next->back で元の質問に戻る」156 件を消し、行き先の 229 件とその他の 4 件は残す。上流の了解を得てから行う

## 2. 入力

- naoji の判断（2026-11-23、案 A）: 区切り 6.5 の PR で上流に相談し、了解が出てから流す。期限は相談の結果しだいで未定とする。
- 2026-11-03 の取り決めで、今の 546 件は回帰のテストとして残し、置き換えるかは上流の判断とした。PJR-4K59 の比較（330 の遷移のうち、両方 267・今のだけ 2・新しいだけ 4）が相談の材料である。
- 道すじのテストが通した遷移は、今のレポートに数えられていない（PJR-R2PW）。先に直さないと、消したあとにレポートの数が下がって見える。

## 3. 完了条件

- _TODO_: 完了と判断できる具体的な条件を記載する。

## 4. 作業内容

| No  | 作業   | 担当   | 状態 | メモ |
| --- | ------ | ------ | ---- | ---- |
| 1   | _TODO_ | _TODO_ | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
