---
specdojo:
  id: prj-0001:pjr-akbt-specdojo-host-script
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: medium
  difficulty: easy
  owner: DEV
  registered_at: "2026-11-15T11:12:14Z"
  due_on: "2026-11-30"
  commit_type: chore
  commit_scope: devcontainer
---

# PJR-AKBT specdojo 0.7.0 のホスト用 tmux 起動スクリプトへ移行する

## 1. 概要

specdojo 0.7.0 で、ホストから devcontainer 内の tmux へ入るスクリプトの本体が `.specdojo/host/devcontainer-tmux.sh` へ書き出されるようになった。ホスト側のスクリプトは、本体を呼び出す数行のラッパーで済む。このリポジトリは specdojo 0.6.0 のままで、`.devcontainer/remote-host/specdojo-tmux.sh.sample` も旧方式の長いスクリプトのため、0.7.0 の方式へ移行する。

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- 他のリポジトリでは、ホスト側のラッパーから `exec bash "$workspace_dir/.specdojo/host/devcontainer-tmux.sh" "$workspace_dir"` で呼び出して使えている。
- sample の既定のワークスペースのパスは実際のパスにせず、配布物どおり `$HOME/<path-to-workspace>/<repo-name>` とする。
- 範囲は tmux の起動スクリプトの移行に限る。0.7.0 のほかの変更（antigravity の役割別の設定など）は取り込まない。
- 実装は specdojo-orchestrator が `feature/prj-0001/specdojo-host-script` で行い、`git push` と PR の作成は利用者が行う。
- ホストの `~/bin/specdojo-tmux.sh` の差し替えは利用者が行う。

## 3. 完了条件

- `package.json` の `specdojo` が `^0.7.0` で、`npx specdojo --version` が 0.7.0 を返す。
- `.specdojo/host/devcontainer-tmux.sh` が `npx specdojo devcontainer host-script` で生成され、実行権限付きで git 管理下にある。
- `.devcontainer/remote-host/specdojo-tmux.sh.sample` が、0.7.0 の配布物と同じ本体を呼び出すラッパーになっている。
- `.devcontainer/remote-host/ssh-config.sample` の説明が 0.7.0 の起動方式に合い、`LocalForward 5177` が残っている。
- 2 つのシェルスクリプトが `bash -n` と shellcheck を通る。
- ホストから ssh で接続し、devcontainer 内の tmux セッションへ入れることを利用者が確かめる。

## 4. 作業内容

| No  | 作業                                                         | 担当                  | 状態 | メモ |
| --- | ------------------------------------------------------------ | --------------------- | ---- | ---- |
| 1   | specdojo を 0.7.0 に上げる                                   | specdojo-orchestrator | open | -    |
| 2   | `devcontainer host-script` で本体を生成する                  | specdojo-orchestrator | open | -    |
| 3   | remote-host の sample 2 件を更新する                         | specdojo-orchestrator | open | -    |
| 4   | ホストの `~/bin/specdojo-tmux.sh` を差し替えて接続を確かめる | 利用者                | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
