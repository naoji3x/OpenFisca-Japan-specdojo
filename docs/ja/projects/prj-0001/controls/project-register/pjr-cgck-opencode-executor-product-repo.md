---
specdojo:
  id: prj-0001:pjr-cgck-opencode-executor-product-repo
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-17T22:45:30Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-20T12:13:45Z"
  conclusion: opencode-executor と opencode-review-executor の .md に、exec の worktree の中のプロダクトの worktree だけを許す権限を足した（051a993）。PJR-FPAS の run でプロダクトの差分が統合されることを確かめた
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

- 次の権限を足した。`ba93c30`（`23820cf` で merge）で足し、パターンのディレクトリ名を `051a993`（`8cfba39` で merge）で実際の名前に直した。
  - opencode-executor: `edit` に `"../openfisca-japan/**": allow`、`external_directory` に `"*": deny` と `"*/OpenFisca-Japan-specdojo-worktrees/*/openfisca-japan/**": allow`。本文の実行環境の制約にも、プロダクトの worktree を編集できることを書いた。
  - opencode-review-executor: `external_directory` だけを同じく許す。`edit` は deny のまま。
- opencode 1.19.5 で分かったこと（`opencode debug agent` と、gemma4 26b に実際に編集させて確認した）。
  - opencode.json の `agent.<name>.permission` は、`.opencode/agents/<name>.md` の frontmatter に上書きされる。そのため opencode.json ではなく .md を変えた。
  - `external_directory` は対象のディレクトリの絶対パスで、`edit` は起動場所（project の worktree）からの相対パス（`../openfisca-japan/a.txt`）で照合される。`edit` に絶対パスのパターンを足しても拒まれた。
  - パターンの照合は大文字と小文字を区別する。
- 最初のパターンの誤り。exec はプロダクトの worktree を、specdojo.config.json の `repos` の `name`（小文字の `openfisca-japan`）のディレクトリに作る。最初はリポジトリの名前（`OpenFisca-Japan`）で書いたため当たらず、PJR-FPAS の 1 回目の run では小文字のパスの読み取りが 5 回拒まれた。大文字のパスで開き直すと通ったのは、devcontainer のマウントが大文字と小文字を区別しないためで、たまたまだった。事前の確認では配置を `OpenFisca-Japan` の名前で作っていたため、気づけなかった。
- 確認結果。
  - scratchpad に小文字の名前で worktree と同じ配置を作り、worktree の中の project から隣のプロダクトの worktree を編集できること、普段の checkout から隣の `openfisca-japan` 相当の編集が `external_directory` で拒まれること、review-executor がプロダクトの worktree を読めることを確かめた。
  - 完了条件: PJR-FPAS の 2 回目の run（2026-11-20、opencode-executor・gemma4 31b）で、executor はプロダクトの worktree の 2 ファイルを小文字のパスで読み、編集した。権限による拒否は 0 回だった。プロダクトの差分は OpenFisca-Japan の `feature/frontend-a11y-person-num` に `9b26fb6` で統合された。
- 残る問題（本家の specdojo へ起票する。この項目の範囲の外）。
  - executor が編集を拒まれたまま完了と報告しても、runner が成功として review にする点。
  - exec の opencode に、プロダクトの worktree の権限を注入しない点。今はこのリポジトリの .md で許している。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
