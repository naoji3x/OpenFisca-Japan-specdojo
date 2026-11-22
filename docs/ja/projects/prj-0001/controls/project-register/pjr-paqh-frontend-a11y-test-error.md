---
specdojo:
  id: prj-0001:pjr-paqh-frontend-a11y-test-error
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
  registered_at: "2026-11-22T06:53:15Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-DX50
  depends_on:
    - PJR-BN8W
  commit_type: test
---

# PJR-PAQH a11y の自動の検査を、警告ではなく合否にする

## 1. 概要

今の Storybook の a11y の検査は警告だけで、違反があってもテストは失敗しない。違反を 0 件にしたうえで、`a11y.test` を `error` にする

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- `openfisca-japan:docs/test_note.md`（PJR-DX50）の「起こりうること」の 5 に、「a11y の違反がある。自動の検査は違反を警告として報告するだけで、テストは失敗しない」とある。`openfisca-japan:dashboard/.storybook/preview.ts` は `a11y: { test: 'todo' }`。
- [[prj-0001:pjr-bn8w-a11y-contrast-landmark|PJR-BN8W]] で見つかった違反（ボタンと外部リンクのコントラスト不足、トーストの入れ物のランドマークの重複）は、Chakra UI 3（PJR-ERDK）のあとで直す計画。違反が残ったまま `error` にすると、テストが失敗する。
- naoji の判断（2026-11-22）: 区切り 9.5（a11y の違反を直し、検査を合否にする）に入れ、BN8W の後に流す（`depends_on`）。難しさは medium（specdojo-orchestrator の推奨を naoji が採った）。担当は DEV、期限は 2026-11-30（naoji が決めた）。

## 3. 完了条件

- 着手の時点で、`npm run test:ui` の a11y の検査の違反を数え、0 件であることを確かめる。残っている違反があれば、直すか、規則ごとに対象外にする理由を対応結果に書く（対象外は最小限にする）。
- `openfisca-japan:dashboard/.storybook/preview.ts` の `a11y.test` を `error` にし、違反があれば `test:ui` が失敗するようにする。story ごとの上書きがあれば、残す理由を書く。
- 違反を 1 件わざと入れた状態で `test:ui` が失敗することを確かめ、戻す（確かめた手順を対応結果に書く）。
- `npm run test:ui` を 3 回流して 3 回とも通る。`npm run test`・`lint`・`pretty:check`・`build-storybook` が通る。`docs/test_note.md` の「起こりうること」の 5 と、a11y の観点の説明を、`viewpoints.yaml` を直して作り直す。
- CI の `test_frontend.yml` を変える必要があれば、保護された設定なので案を対応結果に書き、反映は naoji の承認のもとで行う。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                             | 担当 | 状態 | メモ |
| --- | -------------------------------- | ---- | ---- | ---- |
| 1   | 違反が 0 件であることを確かめる  | DEV  | open | -    |
| 2   | `a11y.test` を `error` にする    | DEV  | open | -    |
| 3   | 失敗することを確かめ、検査を流す | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（`docs/test_note.md`）
- 先行: [[prj-0001:pjr-bn8w-a11y-contrast-landmark|PJR-BN8W]]
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 9.5）、[[prj-0001:pjr-erdk-frontend-chakra-ui-v3|PJR-ERDK]]（Chakra UI 3）
