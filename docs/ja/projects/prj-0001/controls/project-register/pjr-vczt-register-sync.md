---
specdojo:
  id: prj-0001:pjr-vczt-register-sync
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: open
  priority: high
  owner: specdojo-orchestrator
  registered_at: "2026-11-29T09:42:25Z"
  commit_type: chore
  commit_scope: specdojo
---

# PJR-VCZT 登録簿の記帳を sync の専用ブランチへ載せる

## 1. 概要

0.10.0 の sync を有効にし、登録簿の記帳を project/prj-0001/sync/register へ、schedule の実行イベントを project/prj-0001/sync/exec-events へ載せ、develop へは branch-merge で一方向に取り込む

## 2. 入力

- 利用者が、オーケストレーターを実装者に指定した（2026-11-29）。
- 設定は `projects.prj-0001.sync` に `enabled: true` と `remote: origin` を書き、ブランチ名は既定（`project/prj-0001/sync/register`・`project/prj-0001/sync/exec-events`）を使う。
- 設定は `feature/prj-0001/register-sync` で書き、develop へ手元で merge する。
- 専用ブランチの作成（`register branch-push`）と、設定を含む develop の push は、push を伴うため利用者が行うか、0.10.0 の指示で再起動したオーケストレーターが行う。
- 直接の変更を止める hook（`register branch-guard`・`register branch-check`）は配布の雛形にないため、この項目では作らない。

## 3. 完了条件

- `.specdojo/specdojo.config.json` の `projects.prj-0001.sync.enabled` が `true` で、`npx specdojo config show` が通る。
- origin に `project/prj-0001/sync/register` と `project/prj-0001/sync/exec-events` がある。
- 有効にした後の `register ... --commit` の記帳 1 件が、`project/prj-0001/sync/register` に commit・push され、develop には直接 commit されない。
- `npx specdojo register branch-merge --project prj-0001` で、その記帳が develop に取り込まれる。

## 4. 作業内容

| No  | 作業                                                      | 担当                  | 状態     | メモ                                                                |
| --- | --------------------------------------------------------- | --------------------- | -------- | ------------------------------------------------------------------- |
| 1   | feature ブランチで `sync` を設定し、develop へ merge する | specdojo-orchestrator | done     | `946a772`、merge は `126bcf3`                                       |
| 2   | 設定を含む develop を push する                           | naoji                 | done     | origin の develop が `126bcf3`                                      |
| 3   | `register branch-push` で専用ブランチを作る               | naoji                 | done     | 2 本とも `126bcf3` から作成。専用 worktree 2 つで `npm ci` を流した |
| 4   | 記帳 1 件と `register branch-merge` で動きを確かめる      | specdojo-orchestrator | deferred | 1 件めの記帳が repos の相対パスの検査で止まった。sync を止めて待つ  |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
