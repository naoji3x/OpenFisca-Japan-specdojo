---
specdojo:
  id: prj-0001:pjr-8ses-test-report-readme-trace-files-517
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: easy
  owner: DEV
  registered_at: "2026-12-01T14:44:53Z"
  due_on: "2026-12-10"
  completed_at: "2026-12-02T11:13:53Z"
  conclusion: README の 389 行目の遷移の記録の対象の文から一覧を消し、正本を traceTestFiles と言い切った（99b889b）。#517 は 2026-12-02 に c08192c で merge された
  derived_from:
    - PJR-1EB8
  commit_type: docs
  commit_scope: test-report
---

# PJR-8SES PR #517 のレビューを受けて、テストのレポートの README の遷移の記録の対象の書き方を直す

## 1. 概要

tools/test_report/README.md で、遷移の記録の対象の正本を trace_files.mjs の traceTestFiles と言い切り、README に書き写した今のファイルの一覧を消す

## 2. 入力

- 区切り 6.5 の PR #517 に、Syuparn さんからコメント 11 件をいただいた（2026-11-30、どれも COMMENTED）。10 件はコードの読み解きのメモで、直す依頼ではない。
- 直す依頼は 1 件: `openfisca-japan:tools/test_report/README.md` の 389 行目の「正本は `trace_files.mjs` の `traceTestFiles`（今は `src/state/progress.test.ts`・`src/state/questionState.model.test.ts`・`src/state/questionState.test.ts`）」について、括弧の中の一覧があると正本がどちらか読み違えやすく、ファイルを足したときに README と実装がずれる。「正本は `trace_files.mjs` の `traceTestFiles` で指定されているファイル一覧」と書くとよい、という提案（<https://github.com/project-inclusive/OpenFisca-Japan/pull/517>）。
- naoji の判断（2026-12-01）: 指摘のとおり直す。
- 同じように一覧を書き写している文書は、ほかにない（`.agents/skills/frontend-test/SKILL.md` の 2 か所は `traceTestFiles` を指すだけ。2026-12-01 に specdojo-orchestrator が `grep` で確かめた）。
- executor の sandbox では、プロダクトのリポジトリで python・npm を流せないことがある。流せなかった検査は流せなかったと書く。統合のあとに specdojo-orchestrator が流す。

## 3. 完了条件

- `openfisca-japan:tools/test_report/README.md` の「記録の対象は、…」の文から、今のファイルの一覧（括弧の中）がなくなり、正本は `trace_files.mjs` の `traceTestFiles` で指定されているファイル一覧であることと、README には一覧を書き写さないことが書かれている。文のほかの内容（`createActor(questionStateMachine` で状態機械に event を送る unit のテストのファイルであること、ほかのファイルの記録は書き出さないこと、対象を足したら `traceTestFiles` に書くこと、pytest が食い違いを確かめること）は残っている。
- README のほかの行と、ほかのファイルは変えない。上流の文書に登録簿の ID やリンクを書かない。
- 統合のあとの `feature/frontend-flow-tests` で、`python -m pytest tools/test_report tools/make_docs` と `make test-report`（未分類 0 件）が通る（specdojo-orchestrator が流して、結果を個票の対応結果に書く）。
- PR への返信の案（quote reply で、何をどう直したかと commit）を、個票の対応結果に書いている。

## 4. 作業内容

| No  | 作業                                      | 担当                  | 状態 | メモ                                                                                            |
| --- | ----------------------------------------- | --------------------- | ---- | ----------------------------------------------------------------------------------------------- |
| 1   | README の文から一覧を消し、正本を言い切る | opus-executor         | done | `openfisca-japan:tools/test_report/README.md` の 389 行目だけを直した                           |
| 2   | 統合のあとに検査を流し、結果を書く        | specdojo-orchestrator | done | pytest 70 件、`make test-report` 未分類 0 件                                                    |
| 3   | push と PR への返信                       | naoji                 | done | naoji が `99b889b` を push し、389 行目のコメントに返信した。#517 は 2026-12-02 に merge された |

## 5. 対応結果

- `openfisca-japan:tools/test_report/README.md` の「記録の対象は、…」の文で、括弧の中のファイルの一覧を消し、「正本は `trace_files.mjs` の `traceTestFiles` で指定されているファイル一覧である。」とした（`feature/frontend-flow-tests` の `99b889b`）。exec の commit `cf25db5` では「…ファイル一覧で、README には一覧を書き写さない。」としていたが、naoji の判断（2026-12-01）で、README が自分について断る後半は不要として消した。push の前だったため、specdojo-orchestrator が README を直し、naoji が `git commit --amend` で `cf25db5` に入れた（`99b889b`）。文のほかの内容（`createActor(questionStateMachine` で状態機械に event を送る unit のテストのファイルであること、ほかのファイルの記録は書き出さないこと、対象を足したら `traceTestFiles` に書くこと、pytest が食い違いを確かめること）は残した。README のほかの行とほかのファイルは変えていない。
- 検査（specdojo-orchestrator、2026-12-01）: `cf25db5` と、amend のあとの `99b889b` の両方で、`python -m pytest tools/test_report tools/make_docs` は 70 件が通り、`make test-report` は未分類 0 件だった。
- PR への返信の案（389 行目のコメントに GitHub の quote reply で返す。引用はレビュアーの原文が自動で入る）:

  ご指摘ありがとうございます。括弧の中のファイルの一覧を消し、「正本は `trace_files.mjs` の `traceTestFiles` で指定されているファイル一覧である」と書き直しました。99b889b

## 6. 関連ドキュメント

- 根拠: PR #517 のレビュー（<https://github.com/project-inclusive/OpenFisca-Japan/pull/517>）
- 派生元: PJR-1EB8
