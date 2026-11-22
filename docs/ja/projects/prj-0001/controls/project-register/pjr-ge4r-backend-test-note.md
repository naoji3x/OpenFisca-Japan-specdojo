---
specdojo:
  id: prj-0001:pjr-ge4r-backend-test-note
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-22T11:36:56Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-7WPD
---

# PJR-GE4R バックエンドの制度のテストで保証していることと、変数ごとのテストの有無をまとめる

## 1. 概要

openfisca_japan/tests の YAML のテストが変数・制度ごとに何を確かめているかを道具で数えて一覧にし、バックエンドで保証していること・していないことを文書にまとめる（区切りは未定）

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の判断（2026-11-22、PJR-7WPD の推奨を採った）: 全体の入口の `test_note.md`（PJR-7WPD）では、バックエンドの状況を数え方つきの手で書いた数と、残っていることにとどめる。変数ごとのテストの有無を道具で数える件と、バックエンドで何を保証しているか・していないかを書く件は、この項目に分ける。担当は DEV、期限は 2026-11-30、難しさは hard。どの区切りに入れるかは未定。
- 今の状態（2026-11-22、specdojo-orchestrator の粗い数え方）: `openfisca-japan:openfisca_japan/tests/` に YAML のテストが 95 ファイル、`openfisca_japan/variables/` の `class …(Variable)` が 301 個で、テストの YAML に名前が出てくるのは 234 個。PJR-7WPD で数え直す。

## 3. 完了条件

- _UNDECIDED_: 入れる区切り、道具の置き場所（`tools/test_report/` を広げるか、別の道具にするか）、出力の形（CSV・文書の生成した区間）。PJR-7WPD の完了のあとに、naoji と決めてから書く。
- 変数ごとに、テストの YAML の `output` で確かめているか・入力に使うだけか・出てこないかを道具で数え、一覧を出せる。
- バックエンドの制度（変数のまとまり）ごとに、保証していること・していないことを文書にまとめ、全体の入口の `test_note.md` から案内する。手で書いた数を、道具の出力に置き換える。

## 4. 作業内容

| No  | 作業                                     | 担当 | 状態 | メモ |
| --- | ---------------------------------------- | ---- | ---- | ---- |
| 1   | 区切りと道具の形を決め、完了条件を詰める | DEV  | open | -    |
| 2   | 変数ごとのテストの有無を数える道具を作る | DEV  | open | -    |
| 3   | 制度ごとの保証をまとめる                 | DEV  | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-7wpd-test-note-overview|PJR-7WPD]]（全体の入口の `test_note.md`）
