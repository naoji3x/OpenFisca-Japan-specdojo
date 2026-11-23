---
specdojo:
  id: prj-0001:pjr-a06w-frontend-test-skill
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T04:53:15Z"
  due_on: null
  derived_from:
    - PJR-0WJH
  commit_type: docs
---

# PJR-A06W フロントエンドのテストを作る skill を足し、テストの文書からリンクする

## 1. 概要

タグの選び方、新しいファイルの bindings と test_descriptions、テストの文書の作り直し、未分類が 0 件かの確認までの手順を skill にし、区切り 6.5 のテストの種類を含めて frontend_test_note.md と dev_note.md からリンクする

## 2. 入力

- 2026-11-23 の PR #514 のレビュー（Syuparn）：生成の文書には適切なタグが要るので、フロントエンドのテストを作る skill を作り、文書からリンクしてはどうか
- 2026-11-23 の naoji の判断：XState のテストの整理（PJR-TW7J）もあるため、#514 ではなく区切り 6.5 の PR に入れる

- 2026-11-23 の naoji の判断：XState の重なるテストの整理（PJR-TW7J）のあとに、整理したあとの手順で skill を作る。TW7J は完了した（`feature/frontend-flow-tests` の `3574dcf`）。
- TW7J の申し送り：既にある `add-question` の skill（`.agents/skills/add-question/SKILL.md`）の 5 の手順（テストファイルを更新する）が、消したテストを書く前提のままである。道すじのテストの `reachable` と、`tools/test_report/viewpoints.yaml` の `bindings` の質問の一覧をそろえる手順も、どこにも手順として書かれていない（漏れても誤りにならず、レポートに「テストなし」と出るだけ）。
- `.agents/skills/` と `.claude/` は保護された設定で、executor は書けない。既にある skill は `.agents/skills/<名前>/SKILL.md` に置き、`.claude/commands/<名前>.md` から symlink を張っている（例: `openfisca-test`。先頭に `name` と `description` を持つ）。

## 3. 完了条件

- 作業は `openfisca-japan` の `feature/frontend-flow-tests` に積む。アプリのコード（`dashboard/src` のテスト以外）とテストの本体は変えない。
- フロントエンドのテストを作る skill の全文を、`.agents/skills/frontend-test/SKILL.md` に置く形で作る。保護された設定のため、executor はファイルを作らず、全文を「5. 対応結果」と報告の `handoff` に書く（オーケストレーターが、利用者の承認のもとで置き、`.claude/commands/frontend-test.md` から symlink を張る）。先頭は既にある `openfisca-test` の skill と同じく `name` と `description` を持つ。
- skill には、次を順に書く。細かい規則は `docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」と `tools/test_report/README.md` へリンクし、同じ説明を二度書かない。
  1. 確かめたいことごとに、どの種類のテストを書くか（単体の node・jsdom、Browser Mode のコンポーネント、story、E2E、見た目の比較、状態の機械の行き先のテストと道すじのテスト、画面の操作だけで流れを確かめるテスト）。それぞれのファイルの場所と流し方。
  2. 観点のタグの選び方と付け方（`viewpoints.yaml` の観点と条件、`観点:条件` の形、`dashboard/testReportTags.ts` は生成物であること、観点や条件を足したときの `--write-tags`）。
  3. 新しいテストのファイルを足すときに `viewpoints.yaml` で書くこと（`bindings`・`test_descriptions`・`features`・`classification_rules`）と、書かないとどうなるか。
  4. 質問を足すときのテスト：`questionState.test.ts` には行き先のテストだけを書き、答えの保存と戻る動きは道すじのテストに任せる。新しい質問を、道すじのテストのそのモードの `reachable` と、`viewpoints.yaml` の `bindings` の両方に足す。
  5. 書いたあとに流すこと：テストの本体、`python tools/test_report/report.py --write-test-note`、`make test-report`（未分類のテストと説明のないファイルが 0 件）、道具を変えたときの `python -m pytest tools/test_report tools/make_docs`。
- skill に書くファイルの場所・コマンド・キーの名前は、`feature/frontend-flow-tests` の今のファイルを読んで、実在することを確かめる。確かめられないものは書かない。
- `docs/frontend_test_note.md` の人が書く部分（生成の区間の外）と、`docs/dev_note.md` の「テストを足すときに、テストのレポートの定義で直すこと」の節から、skill（`.agents/skills/frontend-test/SKILL.md`）へリンクする。生成の区間は手で直さない。
- 既にある `add-question` の skill の 5 の手順を、上の 4 に合わせて直す案を、「5. 対応結果」と報告の `handoff` に書く（保護された設定のため、executor は書き換えない）。`docs/add_frontend_question.md` のチェックリストに、テストの項目（行き先のテスト、`reachable`、`bindings`、`make test-report`）を足す。
- 次の検査が通る：`python -m pytest tools/test_report tools/make_docs`、`python tools/test_report/report.py --write-test-note` のあとに `docs/frontend_test_note.md` の差がない、`make test-report`（未分類 0）、`dashboard` で `npm run lint`・`npm run pretty:check`。executor の環境で流せない検査は、流せなかったことを「5. 対応結果」に書く。
- 上流の文書・コード・コメントと skill に、登録簿の ID やリンクを書かない。`*`・`_` を含む語はコードの書式にする。

## 4. 作業内容

| No  | 作業                                                                   | 担当 | 状態 | メモ |
| --- | ---------------------------------------------------------------------- | ---- | ---- | ---- |
| 1   | skill の全文を書く                                                     | DEV  | open | -    |
| 2   | 文書から skill へリンクし、質問を足す手順のチェックリストを直す        | DEV  | open | -    |
| 3   | `add-question` の skill の直しの案を書く                               | DEV  | open | -    |
| 4   | skill を置き、symlink を張る（オーケストレーター、利用者の承認のもと） | DEV  | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-0wjh-frontend-test-report-review-514|PJR-0WJH]]（#514 のレビューの提案）
- 先行: [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]（重なるテストの整理）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5 の PR）
