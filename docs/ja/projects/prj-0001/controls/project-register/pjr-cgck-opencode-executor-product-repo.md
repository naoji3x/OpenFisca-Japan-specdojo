---
specdojo:
  id: prj-0001:pjr-cgck-opencode-executor-product-repo
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: open
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-17T22:45:30Z"
  due_on: "2026-11-30"
  derived_from:
    - PJR-4NKN
---

# PJR-CGCK opencode の executor がプロダクトリポジトリを編集できず、空振りのまま review になる

## 1. 課題内容

easy の振り分け先の opencode-executor は external_directory が deny で、exec でもプロダクトの worktree の書き込みを渡されないため編集が拒まれる。それでも完了と報告し、runner は統合を飛ばして review にした（PJR-4NKN の 1 回目）

## 2. 入力

- PJR-4NKN の 1 回目（2026-11-17、gemma-executor）で、プロダクトリポジトリの worktree への Edit が `external_directory` の権限で 20 回拒まれ、executor は直したと報告し、runner は「[integrate] openfisca-japan: no changes; skipped」で review にした。
- specdojo 0.7.0 の dist/exec/task-repos.js の agentExtraRootArguments は、claude・codex・antigravity・copilot には書き込みの追加の root を渡すが、opencode には何も渡さない。配布の templates/opencode/agents/opencode-executor.md は `external_directory:` deny で、edit も docs・src・tests に限られる。
- 本家の specdojo にも issue を起票する（naoji の判断、2026-11-17）。

## 3. 影響範囲

| 観点         | 影響   |
| ------------ | ------ |
| スコープ     | _TODO_ |
| スケジュール | _TODO_ |
| コスト       | _TODO_ |
| 品質         | _TODO_ |
| 関係者       | _TODO_ |

## 4. 対応方針

| 項目     | 内容   |
| -------- | ------ |
| 原因     | _TODO_ |
| 対応策   | _TODO_ |
| 依存事項 | _TODO_ |
| 完了条件 | _TODO_ |

## 5. 対応結果

_TODO_: 解決内容、確認結果、再発防止策を記載する。未解決の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
