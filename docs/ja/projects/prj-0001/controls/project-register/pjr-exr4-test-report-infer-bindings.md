---
specdojo:
  id: prj-0001:pjr-exr4-test-report-infer-bindings
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-22T13:00:53Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-7WPD
---

# PJR-EXR4 テストのレポートで、新しいテストのファイルの対象を import から推す

## 1. 概要

viewpoints.yaml の bindings に書かなくても、テストのファイルが直接 import する実装から確かめる対象を推し、YAML には推せないものと例外だけを書けばよいようにする（区切り 6.5）

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の判断（2026-11-22、PJR-ZBG0 の案 B）: 新しいテストのファイルのたびに `viewpoints.yaml` の `bindings` を書く手間を減らすため、テストのファイルが直接 import する実装から確かめる対象を推す。区切り 6.5 でテストを多く足しながら、要るかと手間を確かめてから着手する。担当と期限は未定。
- 今の状態: `openfisca-japan:tools/test_report/report.py` は、ファイルごとの直接のローカル import を「テストの構成」に出している（`frontend.md`）。`bindings` はテストのファイルと名前の正規表現から対象を決める。

## 3. 完了条件

- _UNDECIDED_: 着手するか（区切り 6.5 で足したテストの数と、`bindings` を書いた手間で判断する）。推し方（直接の import だけか、複数の部品を import するファイルをどう扱うか）と、推した対象を YAML で上書き・除外する書き方。区切り 6.5 の途中で naoji と決めてから書く。
- 推した対象と今の `bindings` の差を、今あるテストのファイルで比べ、確認ケースの数が意図せず変わらないことを確かめる。

## 4. 作業内容

| No  | 作業                                            | 担当 | 状態 | メモ |
| --- | ----------------------------------------------- | ---- | ---- | ---- |
| 1   | 区切り 6.5 の手間を見て、着手と推し方を決める   | -    | open | -    |
| 2   | import から対象を推し、今の `bindings` と比べる | -    | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-zbg0-test-report-maintenance-guide|PJR-ZBG0]]・[[prj-0001:pjr-7wpd-test-note-overview|PJR-7WPD]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）
