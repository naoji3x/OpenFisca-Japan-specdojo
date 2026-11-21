---
specdojo:
  id: prj-0001:pjr-yrfe-workspace-dir-name
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: low
  owner: DEV
  registered_at: "2026-11-21T04:14:36Z"
  due_on: "2026-12-31"
---

# PJR-YRFE ワークスペースのディレクトリ名を OpenFisca-Japan-workspace にそろえる

## 1. 概要

Mac の側のフォルダーとコンテナの中のパス（devcontainer.json）の openfisca-japan-workspace を、同時に OpenFisca-Japan-workspace にそろえる。フロントエンドの PR（区切り 4〜6）がすべて merge され、作業中の run がないときに行う

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji が、ケバブケースを優先して小文字にした `openfisca-japan-workspace` がかえって分かりにくいと考えた（2026-11-21）。今は変えずに進め、区切りがついたところで変える（naoji の判断）。担当は DEV、期限は 2026-12-31。
- 今の名前（2026-11-21 に確かめた）。Mac の側は `/Users/naoto/workspaces/openfisca-japan-workspace`。コンテナの中は、`.devcontainer/devcontainer.json` の `workspaceMount` の `target` と `workspaceFolder` に固定の文字列で書いた `/workspaces/openfisca-japan-workspace`。
- 影響（2026-11-21 に specdojo-orchestrator が調べた）。
  - devcontainer は Mac の側のパスでコンテナを見分けるので、Mac の側の名前を変えると新しいコンテナが作られる。git・gh・Claude・codex・opencode・antigravity の設定は、名前が固定の Docker の volume（`openfisca-japan-specdojo-specdojo-*`）にあるので引き継がれる。
  - OpenFisca-Japan の `.venv/bin` には古い絶対パスが書かれていて（54 ファイル）、コンテナの中のパスを変えると壊れる。
  - Claude Code の履歴とメモリー（`~/.claude/projects/` の下）と opencode のデータは、パスごとに保存されているので、新しいパスからは見えなくなる。
  - specdojo の `worktree_base` は相対パスで、opencode の権限のパターンは先頭が `*` なので、影響しない。
  - macOS のファイルシステムは大文字と小文字を区別しないので、フォルダー名は別の名前を経由して 2 回に分けて変える。
- Mac の側の `~/bin/ofj-specdojo-tmux` の既定値は大文字の `OpenFisca-Japan-workspace` で、今の小文字のフォルダーと合わず、新しいコンテナが立ち上がったことがある。名前をそろえると、この食い違いもなくなる。

## 3. 完了条件

- Mac の側のフォルダーと、`devcontainer.json` の `workspaceMount` の `target`・`workspaceFolder` が、どちらも `OpenFisca-Japan-workspace` になっている。
- 作り直したコンテナで、OpenFisca-Japan の `.venv` を作り直したうえで、次が通る。
  - フロントエンドの `npm run test`。
  - バックエンドのテスト。
  - `bash e2e/visual/docker.sh compare`。
  - specdojo の `exec run --register` の 1 回。
- README のディレクトリの図を、新しい名前に直す。PJR-DT81 の確認結果や evidence のログなど、過去の記録は直さない。
- `devcontainer.json` と README の変更は `feature/prj-0001/<topic>` で commit し、利用者の承認のもとで反映する。

## 4. 作業内容

| No  | 作業                                                                | 担当 | 状態 | メモ                                |
| --- | ------------------------------------------------------------------- | ---- | ---- | ----------------------------------- |
| 1   | 作業中の run・PR・未 commit の変更がないことを確かめる              | DEV  | open | -                                   |
| 2   | Mac でフォルダー名を変える（2 回に分ける）                          | DEV  | open | Mac の側の作業                      |
| 3   | `devcontainer.json` と README を直し、コンテナを作り直す            | DEV  | open | -                                   |
| 4   | OpenFisca-Japan の `.venv` を作り直す                               | DEV  | open | -                                   |
| 5   | 必要なら、Claude Code の履歴のディレクトリの名前を変える            | DEV  | open | 公式に保証された方法ではない        |
| 6   | 完了条件のテストと `exec run --register` を流す                     | DEV  | open | -                                   |
| 7   | 古いコンテナを消し、Mac の側の wrapper と ssh の設定を確かめる      | DEV  | open | Mac の側の作業                      |
| 8   | OpenFisca-Japan の `docs/devcontainer_note.md` の例を直すかを決める | DEV  | open | 上流のリポジトリなので、直すなら PR |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 関連: [[prj-0001:pjr-akbt-specdojo-host-script|PJR-AKBT]]（tmux の起動スクリプト）、[[prj-0001:pjr-dt81-devcontainer-playwright-python|PJR-DT81]]（devcontainer の Playwright と Python）
