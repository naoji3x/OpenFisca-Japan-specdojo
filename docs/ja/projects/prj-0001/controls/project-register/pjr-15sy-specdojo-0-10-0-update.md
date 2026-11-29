---
specdojo:
  id: prj-0001:pjr-15sy-specdojo-0-10-0-update
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  owner: specdojo-orchestrator
  registered_at: "2026-11-29T09:09:27Z"
  completed_at: "2026-11-29T12:01:50Z"
  conclusion: specdojo を 0.10.0 に上げ、配布ファイルを新しい版にそろえ、0.10.0 の exec run が 3 回とも期待どおりに動くことを確かめた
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
| 1   | feature ブランチで package を 0.10.0 に上げる                       | specdojo-orchestrator | done | -    |
| 2   | agy の member・provider・ファイルを消し、Copilot の起動の設定を直す | specdojo-orchestrator | done | -    |
| 3   | 配布ファイルを新しい版にそろえ、手で足した許可を戻す                | specdojo-orchestrator | done | -    |
| 4   | 検証のコマンドを流し、develop へ merge する                         | specdojo-orchestrator | done | -    |

## 5. 対応結果

オーケストレーターが `feature/prj-0001/specdojo-0-10-0` で行い、`6d07ff2` として commit し、develop へ merge した（`ca939c4`）。push はしていない。

実施内容:

- agy の member 3 件（`flash-executor`・`flash-review-executor`・`flash-reporter`）・`providers.antigravity`・`.specdojo/antigravity/` を消した。ほかの設定から agy の member への参照はなかった。
- `providers.copilot.command_template` を、0.10.0 の配布の雛形と同じ形にした（`--no-remote`・`--no-remote-export` を外し、`--sync-session=off` と guarded-push の禁止を足した）。
- `specdojo update --to 0.10.0 --no-interactive` で package を上げた。specdojo は `^0.10.0`、`@specdojo/docs-lint` は `^0.5.1`、`@specdojo/docs-site` は `^0.7.1` になった。
- 配布ファイルは、TTY がないと `update` が書き換えないため、`update` が示す `config scaffold --provider <claude|codex|copilot|opencode> --force` で新しい版にそろえた。「手で編集した」と示されたオーケストレーターの指示は、比べると 0.9.1 の雛形のままで、失った手の変更はない。新しい skill `specdojo-exec-in-session` が `.claude/skills/` と `.agents/skills/` に入った。
- 手で足した許可を戻した。`settings.edit.json` には `npx playwright test`・`make test-report`・`python -m pytest`・`python tools/test_report/report.py` の許可と `curl`・`wget` の禁止を残した。opencode の executor 2 つには、プロダクトの worktree の許可を残した。

確かめたこと:

- `npx specdojo --version` は 0.10.0。
- `npx specdojo update --to 0.10.0 --dry-run` が示す違いは、手で許可を足した 3 ファイル（`settings.edit.json`・`opencode-executor.md`・`opencode-review-executor.md`）だけ。
- `exec validate` は通った（警告は schedule と exec のイベントがないことだけで、上げる前と同じ）。`register build` と `config show` は通った。
- 完了条件の `npm run lint:md` は、このリポジトリに script がないため流せなかった。代わりに、変えた Markdown 8 ファイルに `npx markdownlint-cli2` を流して違反 0 を確かめ、commit の hook（markdownlint・prettier・register-build）も通った。

残課題:

- なし（0.10.0 での `exec run --register` の確かめは、下に書いた）。

0.10.0 での `exec run --register --worktree` の確かめ（2026-11-29）:

- [[prj-0001:pjr-bht7-frontend-test-skill-trial|PJR-BHT7]]: start から review まで止まらずに流れ、プロダクトのリポジトリの統合先（`--integration-branch openfisca-japan=try/frontend-test-skill`）へ `d7c0aa2` が統合され、記帳は `b7ce3eb` で develop に入った。
- [[prj-0001:pjr-486z-question-state-dedup-mutation-check|PJR-486Z]]: executor が未完了と報告した 1 回目は、commit も統合もせずに waiting で止まった。2 回目は `--resume --resume-from executor --resume-note` で続きを渡し、review まで流れて `ab8af0a` が統合された。
- 3 回とも、Claude の executor と reporter の起動、プロダクトの worktree の準備と後片付けに問題はなかった。

## 6. 関連ドキュメント

- specdojo 0.10.0 の CHANGELOG の「移行の注意」（`node_modules/specdojo/CHANGELOG.md`）
