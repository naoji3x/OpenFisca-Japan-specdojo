---
specdojo:
  id: prj-0001:pjr-vczt-register-sync
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: deferred
  priority: high
  owner: specdojo-orchestrator
  registered_at: "2026-11-29T09:42:25Z"
  conclusion: specdojo 0.10.0 では sync の専用 worktree から repos の相対パスを解決できず記帳が止まるため、sync を止めて待つ。specdojo で直ったら enabled を true に戻して再開する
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

作業 1〜3 は終わり、4 で止まったため defer にした。

- 設定: `946a772`（merge `126bcf3`）で `sync.enabled: true` にした。origin の develop も `126bcf3`。
- 専用ブランチ: `register branch-push` で `project/prj-0001/sync/register` と `project/prj-0001/sync/exec-events` を `126bcf3` から作り、専用 worktree 2 つで `npm ci` を流した。
- 止まったこと: 最初の記帳（この個票の `register update --section 作業内容 --commit`）が、専用 worktree で読む設定の検査で止まった。`repos[0].path` の `../OpenFisca-Japan` が、専用 worktree（`.git/specdojo/sync/register/58dcb83dc5fcd08e/worktree`）から見て `.git/specdojo/sync/register/58dcb83dc5fcd08e/OpenFisca-Japan` を指し、存在しないため。記帳・commit・push は何も起きていない。
- 戻したこと: 利用者の判断で `sync.enabled` を `false` にした（`11e3e5c`、merge `75b0d59`）。記帳は develop への直接の commit に戻った。キーは残しているため、直ったら `true` に戻すだけで再開できる。
- 残したもの: origin の専用ブランチ 2 本と、専用 worktree 2 つ。
- 再開の条件: specdojo で、専用 worktree から repos の相対パスを解決できるように直ること（利用者が specdojo 側へ起票）。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
