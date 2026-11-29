---
specdojo:
  id: prj-0001:pjr-bht7-frontend-test-skill-trial
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-29T11:04:26Z"
  due_on: "2026-12-10"
  derived_from:
    - PJR-A06W
  commit_type: test
  commit_scope: skills
---

# PJR-BHT7 フロントエンドのテストを作る skill を使って、テストを 2 件足せるかを確かめる

## 1. 概要

区切り 6.5 の PR の前に、frontend-test の skill を読んだ agent が、テストのない確認ケース 2 つ（年齢の入力欄の正しくない値・住宅被害の状況の質問から次へ進む）を埋めるテストを足せるかを使い捨てのブランチで確かめ、skill の足りない点を記録する

## 2. 入力

- 区切り 6.5 の PR に入る skill（`.agents/skills/frontend-test/SKILL.md`。`.claude/commands/frontend-test.md` は symlink）は、書いてあるパス・script・make の target があること、symlink、markdownlint・prettier だけを確かめていて、skill を使ってテストを書けるかを確かめていない。利用者の判断で、PR の前に一度だけ確かめる（2026-11-29）。
- 確かめるのは、プロダクトのリポジトリの使い捨てのブランチ `try/frontend-test-skill`（`feature/frontend-flow-tests` の `8571dd2` から作った）の上である。このブランチは上流へも `feature/frontend-flow-tests` へも入れず、確かめたあとに捨てる。
- 試す作業は、`make test-report` の `cases.csv` で「テストなし（不足の候補）」になっている確認ケースから 2 つ選んだ（`8571dd2` の時点）:
  1. `template:ageQuestionTemplate` × `input:invalid`（年齢の入力欄に正しくない値を入れたとき）
  2. `question:住宅被害の状況（当てはまるもののうち最も上のものを選んでください）` × `transition:forward`（地震被災者支援のモードの「住宅被害の状況」の質問で、答えたあと次へ進むこと）
- skill の「質問を足すときのテスト」（`reachable`・`bindings`）の節は、新しい質問がないため、この項目では確かめない。
- skill のファイル（`.agents/skills/`・`.claude/`）は保護された設定である。直す点が見つかっても executor は直さず、案を個票の対応結果に書き、報告の `handoff` にも書く。反映は利用者の承認のもとで、別に行う。
- executor の sandbox では、プロダクトのリポジトリで npm・node・make を流せないことがある。流せなかった検査は、流せなかったと書く。統合のあとに specdojo-orchestrator が流して確かめる。

## 3. 完了条件

- executor が、作業を始める前に `.agents/skills/frontend-test/SKILL.md` を読み、その手順だけを頼りに、入力の 2 つの確認ケースを埋めるテストを `try/frontend-test-skill` の上に足している。skill に書いていないことを、ほかの文書やコードから補った場合は、何をどこから補ったかを個票の対応結果に書いている。
- 足したテストに、skill のとおりの観点のタグが付いている。skill が `viewpoints.yaml` や `testReportTags.ts` の直しを求める場合は、それも直している。
- 統合のあとの `try/frontend-test-skill` で、次が通る（specdojo-orchestrator が流して、結果を個票の対応結果に書く）:
  - `dashboard` の `npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`
  - `make test-report` で、未分類のテストが 0 件、入力の 2 つの確認ケースの `cases.csv` の状態が「テストあり」になる
- 個票の対応結果に、skill の評価を書いている:
  - skill の各節（テストの種類を選ぶ・観点のタグ・`viewpoints.yaml` のキー・書いたあとに流すこと）が、この 2 つの作業で足りたか、足りなかったか
  - 迷ったところ、間違えやすいところ、skill に書き足すとよいこと（直す案は、skill の中の場所と文で示す）
- アプリのコードは変えない。`feature/frontend-flow-tests`・上流・skill のファイルは変えない。

## 4. 作業内容

| No  | 作業                                         | 担当                  | 状態 | メモ             |
| --- | -------------------------------------------- | --------------------- | ---- | ---------------- |
| 1   | skill を読み、2 つの確認ケースのテストを足す | opus-executor         | open | -                |
| 2   | skill の評価と直す案を対応結果に書く         | opus-executor         | open | -                |
| 3   | 統合のあとに検査を流し、結果を書く           | specdojo-orchestrator | open | -                |
| 4   | 使い捨てのブランチを捨てる                   | specdojo-orchestrator | open | 評価を書いたあと |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
