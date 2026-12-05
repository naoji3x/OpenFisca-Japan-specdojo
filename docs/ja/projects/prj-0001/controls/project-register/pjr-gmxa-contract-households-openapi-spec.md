---
specdojo:
  id: prj-0001:pjr-gmxa-contract-households-openapi-spec
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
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

- _TODO_: 完了と判断できる具体的な条件を記載する。

## 4. 作業内容

| No  | 作業   | 担当   | 状態 | メモ |
| --- | ------ | ------ | ---- | ---- |
| 1   | _TODO_ | _TODO_ | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
