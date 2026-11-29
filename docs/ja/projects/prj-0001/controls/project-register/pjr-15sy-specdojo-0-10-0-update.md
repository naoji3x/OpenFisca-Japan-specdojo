---
specdojo:
  id: prj-0001:pjr-15sy-specdojo-0-10-0-update
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: high
  owner: specdojo-orchestrator
  registered_at: "2026-11-29T09:09:27Z"
  commit_type: chore
  commit_scope: specdojo
---

# PJR-15SY specdojo を 0.10.0 に上げ、配られた設定ファイルを新しい版にそろえる

## 1. 概要

specdojo を 0.9.2 から 0.10.0 に上げ、agy の member など移行の注意に従って設定を直し、specdojo update で示された配布ファイルを、手で足した許可を残して新しい版にそろえる

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- 利用者が、オーケストレーターを実装者に指定した（2026-11-29）。
- 配布ファイルは `specdojo update` の仕組みで新しい版にそろえる（利用者の指示）。
- 作業は `feature/prj-0001/specdojo-0-10-0` で行い、確かめたあと develop へ手元で merge する。push はしない。
- 配布ファイルのうち手で足した許可（`.specdojo/claude/settings.edit.json` の検証のコマンドと `curl`・`wget` の禁止、`.opencode/agents/` の executor のプロダクトの worktree の許可）は残す。

## 3. 完了条件

- `package.json` と `package-lock.json` で、specdojo が `^0.10.0`、`@specdojo/docs-lint` が `^0.5.1`、`@specdojo/docs-site` が `^0.7.1` になり、`npx specdojo --version` が 0.10.0 を出す。
- `.specdojo/agent-members.yaml` に provider が `antigravity` の member がなく、`.specdojo/exec-defaults.yaml` に `providers.antigravity` がなく、`.specdojo/antigravity/` がない。
- `.specdojo/exec-defaults.yaml` の `providers.copilot.command_template` に `--no-remote`・`--no-remote-export` がない。
- `npx specdojo update --to 0.10.0 --dry-run` が、手で足した許可を残したファイル以外に、新しい版と違う配布ファイルを示さない。
- 入力に書いた手で足した許可が、更新の後も残っている。
- `npx specdojo exec validate --project prj-0001`・`npx specdojo register build --project prj-0001`・`npm run lint:md` が通る。

## 4. 作業内容

| No  | 作業                                                                | 担当                  | 状態 | メモ |
| --- | ------------------------------------------------------------------- | --------------------- | ---- | ---- |
| 1   | feature ブランチで package を 0.10.0 に上げる                       | specdojo-orchestrator | open | -    |
| 2   | agy の member・provider・ファイルを消し、Copilot の起動の設定を直す | specdojo-orchestrator | open | -    |
| 3   | 配布ファイルを新しい版にそろえ、手で足した許可を戻す                | specdojo-orchestrator | open | -    |
| 4   | 検証のコマンドを流し、develop へ merge する                         | specdojo-orchestrator | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
