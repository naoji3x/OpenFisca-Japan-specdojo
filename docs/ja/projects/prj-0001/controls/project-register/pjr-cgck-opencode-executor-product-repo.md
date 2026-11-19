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

| 項目     | 内容                                                                                                                                                                                        |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | specdojo 0.7.0 は exec の opencode に追加の root を渡さず、`.opencode/agents/opencode-executor.md` の `external_directory` が deny のため                                                   |
| 対応策   | `.opencode/agents/` の opencode-executor と opencode-review-executor の frontmatter に、exec の worktree の中のプロダクトの worktree だけを許す権限を足す（naoji の判断、2026-11-19、案 A） |
| 依存事項 | runner が空振りを成功として扱う点と、exec の opencode への権限の注入は本家の specdojo の対応を待つ                                                                                          |
| 完了条件 | opencode の executor で `exec run --register` を 1 回流し、プロダクトの worktree に差分が入って統合されることを確かめる                                                                     |

## 5. 対応結果

- `ba93c30`（`project/prj-0001/develop` へ `23820cf` で merge）で、次の権限を足した。
  - opencode-executor: `edit` に `"../OpenFisca-Japan/**": allow`、`external_directory` に `"*": deny` と `"*/OpenFisca-Japan-specdojo-worktrees/*/OpenFisca-Japan/**": allow`。本文の実行環境の制約にも、プロダクトの worktree を編集できることを書いた。
  - opencode-review-executor: `external_directory` だけを同じく許す。`edit` は deny のまま。
- opencode 1.19.5 で分かったこと（`opencode debug agent` と、gemma4 26b に実際に編集させて確認した）。
  - opencode.json の `agent.<name>.permission` は、`.opencode/agents/<name>.md` の frontmatter に上書きされる。そのため opencode.json ではなく .md を変えた。
  - `external_directory` は対象のディレクトリの絶対パスで、`edit` は起動場所（project の worktree）からの相対パス（`../OpenFisca-Japan/a.txt`）で照合される。`edit` に絶対パスのパターンを足しても拒まれた。
- 確認結果（scratchpad に worktree と同じ配置を作って確認した）。
  - worktree の中の project から、隣のプロダクトの worktree のファイルを編集できた。
  - 普段の checkout から、隣の OpenFisca-Japan 相当のファイルの編集は `external_directory` で拒まれた。
  - review-executor は、プロダクトの worktree のファイルを読めた。
- 未確認: 実際の `exec run --register` を opencode で流しての確認（完了条件）。
- 残る問題: executor が編集を拒まれたまま完了と報告しても、runner が成功として review にする点。本家の specdojo へ起票する。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
