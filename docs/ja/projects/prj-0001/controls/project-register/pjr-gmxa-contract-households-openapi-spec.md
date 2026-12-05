---
specdojo:
  id: prj-0001:pjr-gmxa-contract-households-openapi-spec
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-12-05T11:13:17Z"
  due_on: "2026-12-17"
  derived_from:
    - PJR-XBTJ
---

# PJR-GMXA 契約テストで、送る世帯の JSON と応答を OpenAPI の仕様に照らす

## 1. 概要

契約テストの 32 世帯の JSON とその応答を /spec の仕様に照らし、型の誤り（住宅入居費の真偽値など）を見つけられるようにする。区切り 6.6 の PR の前に入れる

## 2. 入力

- naoji の判断（2026-12-05）: 区切り 6.6 の PR を出す前に、区切り 6.6 のブランチに入れる（案 A）。担当は DEV、期限は 2026-12-17。
- orchestrator の試し（2026-12-05、ブランチには入れていない）: モックの仕様の検査の道具で 32 世帯を照らすと、送る JSON・応答とも 11 世帯で 住宅入居費 の True・False が number でないと出た。ほかの変数・型・選択肢はすべて仕様に合った。
- executor はサンドボックスでプロダクトのリポジトリのコマンドを流せないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。npm ci は流さない。

## 3. 完了条件

1. 契約テストの 32 の組み合わせごとに、送る世帯の JSON を `/spec` の `SituationInput` に、その応答を `SituationOutput` に照らし、合わない点を JSON の中の場所つきで失敗にする。計算を頼む null は、モックの仕様の検査と同じく送るものでだけ許す。照らす道具は、モックの仕様の検査のものを使い回し、同じことを 2 か所に書かない。
2. `住宅入居費` の型の食い違い（真偽値を金額の変数に送り、そのまま返る）は、理由をつけて既知の食い違い（`xfail`、strict）にする。名前の照合の既知の食い違いと同じく、直したら `xfail` が外れて失敗になる形にする。それ以外の組み合わせと変数は通る。
3. 壊した世帯の JSON（`住宅入居費` 以外の変数の型の誤り、知らない変数）で、照合が場所つきの失敗を出すことを確かめるテストを 1 つ足す。
4. 結果を `make test-report` の「契約」の節に出す（世帯の JSON・応答が仕様に合わない組み合わせの数と、うち既知の数）。レポートの道具のテストも合わせる。
5. テストの文書（`docs/test_note.md`）の契約テストの節を直す。「何があるか」に照合を足し、「どこまでか」の件数を数え直し、「残っていること」の 1（既知の食い違い）と 4（仕様で確かめられないこと）を、照合を足したあとの内容にする。
6. 次が通る: `make check-style`、`make test-contract`、`make check-calculate-mocks`、`make check-contract-households`、`python -m pytest tools/test_report tools/make_docs`。`python tools/test_report/report.py --write-test-note` で作り直してもフロントエンドのテストの文書に差が出ない。`make test-report` で未分類のテストが 0 件。流せなかったものは対応結果に `requires_human` と書く。
7. フロントエンドのコード、世帯の JSON、モックは変えない。`住宅入居費` そのものは直さない（別の項目で扱う）。
8. 上流に出すもの（コード・文書・commit のメッセージの本文）に登録簿の ID を書かない。確かめたコマンドと結果、決めたことと理由は、個票の対応結果に書く。

## 4. 作業内容

| No  | 作業   | 担当   | 状態 | メモ |
| --- | ------ | ------ | ---- | ---- |
| 1   | _TODO_ | _TODO_ | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
