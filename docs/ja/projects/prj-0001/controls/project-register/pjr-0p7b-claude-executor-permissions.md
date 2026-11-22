---
specdojo:
  id: prj-0001:pjr-0p7b-claude-executor-permissions
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: medium
  owner: ARC
  registered_at: "2026-11-14T23:51:45Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T06:41:40Z"
  conclusion: settings.edit.json に、Bash の作業場所を project の worktree に戻す設定と、検査に要るコマンドだけの許可を足した（bca58d1）。PJR-DX50 の run で、承認待ちなしに検査と個票の記入ができた。SpecDojo への要望の文案も用意した
  derived_from:
    - PJR-N0FE
  commit_type: chore
---

# PJR-0P7B exec の Claude の executor が、検査のコマンドを流し、個票を書けるようにする

## 1. 概要

exec が Claude の executor に渡す .specdojo/claude/settings.edit.json は編集だけを許し、Bash を許していない。PJR-N0FE で npm・npx・node が承認の待ちで止まり、project の個票も書けなかった。許すコマンドと範囲を決め、SpecDojo の側への要望も含めて直す。

## 2. 入力

- PJR-N0FE の 1 回目の run（opus-executor、2026-11-14）で、executor の中の `npm`・`npx`・`node` がすべて承認の待ちで止まり、project の worktree の個票への書き込みも拒まれた。executor は「未完了」と報告し、sol-executor で executor の段から再開して完了した。
- exec が Claude の executor に渡す `.specdojo/claude/settings.edit.json` は、`permissions.allow` が `Edit(**)` だけで、`Bash` を許していない（`deny` には保護された設定の編集と `git push`・`gh` がある）。Codex の executor はサンドボックスでコマンドを流せるため、この問題が起きない。
- 個票を書けなかったのは、`Edit(**)` が executor の作業ディレクトリ（プロダクトの worktree）の中に限られ、project の worktree がその外にあるためと見ている（確かめていない）。
- naoji の判断（2026-11-14、案 C）: 区切り 2.5 の残りは sol-executor で流し、この設定の直しは別の項目にする。
- `.specdojo/**` は保護された設定で、変更は naoji の承認のもとで行う。設定は SpecDojo が作ったもので、本来は SpecDojo の側で直すべきかもしれない。
- 担当は ARC、期限は 2026-11-30（naoji が決めた）。
- PJR-YWDR・BPCC（2026-11-21〜22、opus-executor）でも、プロダクトの worktree での `rm`・`git rm`・`npm run`・`make`・`python` が承認待ちで止まり、BPCC では個票の書き込みも拒まれた。検査と個票の記入は specdojo-orchestrator が代わりに行った。naoji の判断（2026-11-22）で、PJR-DX50 を流す前にこの項目を直す。実装者は specdojo-orchestrator。

## 3. 完了条件

- exec の Claude の executor が、検査のコマンド（例: `npm run test`・`lint`・`pretty:check`・`build`、`npx vitest`・`npx playwright test --list` など）を、承認の待ちで止まらずに流せる。許すコマンドは、検査に要るものに絞り、任意のコードを動かせる広い許可（`Bash(*)`・`Bash(node *)` など）は避けるか、避けられない理由を書く。
- Claude の executor が、project の worktree の個票を書ける。
- 直し方（このリポジトリの設定を直すか、SpecDojo の側に要望するか、その両方か）を決め、理由を「5. 対応結果」に書く。SpecDojo の側に要望する場合は、要望の文案を書く。
- 直したあと、Claude の executor で短い項目を 1 件流し、コマンドが止まらずに流れ、個票が書けることを確かめる。

## 4. 作業内容

| No  | 作業                                  | 担当                  | 状態 | メモ                        |
| --- | ------------------------------------- | --------------------- | ---- | --------------------------- |
| 1   | 許すコマンドと範囲を決める            | ARC                   | done | specdojo-orchestrator       |
| 2   | 設定を直すか、SpecDojo の側に要望する | ARC                   | done | 両方。specdojo-orchestrator |
| 3   | Claude の executor で流して確かめる   | specdojo-orchestrator | open | -                           |

## 5. 対応結果

- 原因（specdojo-orchestrator が 2026-11-22 に、exec と同じ起動のしかた（`claude -p --agent claude-executor --settings .specdojo/claude/settings.edit.json --add-dir <product> --allowedTools Edit(//<product>/**)`）を小さな worktree で再現して確かめた）。
  - `settings.edit.json` の `allow` が `Edit(**)` だけで、Bash を許していないため、`npm run`・`rm` などは承認待ちで拒まれる。
  - Bash で `cd <product>` すると、作業場所が次の呼び出しにも残る。相対パスの規則（`Edit(**)`、`deny` の `Edit(.specdojo/**)` など）はそのときの作業場所から照合されるので、project の worktree の個票への Edit が拒まれる。`Edit(/**)` のように `/` から書いても、`cd` のあとは効かなかった。入力の「`Edit(**)` が project の worktree の外にあるため」という見立ては誤りで、`cd` しなければ project の worktree の個票は書けた。
- 直し方（このリポジトリの設定を直し、SpecDojo の側にも要望する）。`.specdojo/claude/settings.edit.json` に次を足した。
  - `env` の `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR: "1"`。Bash のコマンドのたびに作業場所を project の worktree に戻し、相対パスの規則がずれないようにする。
  - `allow` に、検査に要るコマンドだけを足した: `npm run *`・`npm test*`・`npx vitest *`・`npx playwright test *`・`npx prettier *`・`npx markdownlint-cli2 *`・`npx eslint *`・`npx tsc *`・`make test-report*`・`python -m pytest *`・`python tools/test_report/report.py *`・`git status*`・`git diff*`・`git log*`・`git show*`・`git grep *`・`git rm *`。opencode の executor の許可と範囲をそろえた。
  - `deny` に `curl *`・`wget *` を足した。`Bash(*)`・`Bash(node *)`・`Bash(rm *)` は許していない。ファイルの削除は、差分に残る `git rm` に限った。
  - 残る危険: Claude には Codex のようなサンドボックス（ネットワークなし）がなく、`npm run *` と `python -m pytest *` は executor が書き換えたテストや道具のコードも実行する。検査を流すには避けられず、executor はもともとテストを編集できるため受け入れた。`package.json` は保護された設定なので、`npm run` で流れるスクリプトは executor が変えられない。
  - 理由: 設定は SpecDojo が配る雛形で、版を上げると上書きされるおそれがあり、ほかの利用者にも同じ問題が起きるので、SpecDojo の側にも要望する。要望の文案は specdojo-orchestrator の scratchpad の `specdojo-issue-3-claude-executor-bash.md`（naoji が上流の specdojo の todo に写す）。
- 小さな worktree での確かめ（2026-11-22、haiku）: `cd <product> && npm run lint`・`python -m pytest`・`git rm`・`git status` が通り、`curl`・`rm`・`node -e` は拒まれた。`cd` のあとも project の worktree の個票を書け、project の `.specdojo/` の下とプロダクトの `package.json` の編集は拒まれ、プロダクトのテストのファイルは編集できた。
- 完了条件の「Claude の executor で項目を 1 件流して確かめる」は、PJR-DX50 の 3 回の run（2026-11-22、opus-executor）で確かめた。どの run のログにも承認待ち・拒否は 0 件で、executor が `make test-report`・`python -m pytest tools/test_report`・`npm run lint`・`npm run pretty:check` を自分で流し、project の worktree の個票の対応結果を自分で書いた。許可の一覧にない `flake8`・`ruff` だけが承認待ちになった（完了条件の外）。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-n0fe-frontend-helpdesk-benefit-loan-tests|PJR-N0FE]]
