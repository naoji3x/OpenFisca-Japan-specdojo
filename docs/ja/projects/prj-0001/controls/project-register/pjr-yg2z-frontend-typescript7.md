---
specdojo:
  id: prj-0001:pjr-yg2z-frontend-typescript7
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: deferred
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-23T10:14:33Z"
  conclusion: typescript-eslint（peer が typescript <6.1.0）と、テストのレポートの道具（tools/test_report/source_index.mjs が TypeScript の JavaScript の API を読む）が TypeScript 7 に対応するまで、6 に残す
  derived_from:
    - PJR-HFQX
    - PJR-4V0A
  commit_type: build
---

# PJR-YG2Z TypeScript 7 に上げる（typescript-eslint とテストのレポートの道具が対応してから）

## 1. 概要

TypeScript 7 には JavaScript の API がなく、typescript-eslint とテストのレポートの道具（source_index.mjs）が止まるため、対応を待って上げる

## 2. 入力

- 2026-11-23 の naoji の判断（S5 の案 A）：4-14 を、ESLint 10 と @eslint-react（PJR-6KV3）・テストと道具の依存・pako 3 の 3 つの PR に分け、TypeScript 7 は見送る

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
