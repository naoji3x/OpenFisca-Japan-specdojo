---
specdojo:
  id: prj-0001:pjr-bht7-frontend-test-skill-trial
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-29T11:04:26Z"
  due_on: "2026-12-10"
  completed_at: "2026-11-29T12:01:40Z"
  conclusion: skill を読んだ agent が 2 つの確認ケースを埋めるテストを足せ、検査も通った。迷った 4 点を skill に書き足し（b86bf42）、省略した名前のテストを質問名の全文に直した（2a4b105）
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

| No  | 作業                                         | 担当                  | 状態 | メモ                                                                                                                     |
| --- | -------------------------------------------- | --------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------ |
| 1   | skill を読み、2 つの確認ケースのテストを足す | opus-executor         | done | 年齢の jsdom のテスト 2 件、状態の機械の行き先のテスト 1 件を足した                                                      |
| 2   | skill の評価と直す案を対応結果に書く         | opus-executor         | done | 対応結果の「skill の評価」「直す案」                                                                                     |
| 3   | 統合のあとに検査を流し、結果を書く           | specdojo-orchestrator | done | 統合のあとに orchestrator が流し、すべて通った（対応結果の「検査（specdojo-orchestrator、統合のあと）」）                |
| 4   | 使い捨てのブランチを捨てる                   | specdojo-orchestrator | done | 区切り 6.5 の PR（#517）が 2026-12-02 に merge されたあとに消した（naoji の判断）。BHT7 の確認に使った worktree も外した |

## 5. 対応結果

### 足したテスト（`try/frontend-test-skill`）

| 確認ケース                                            | ファイル（`dashboard` から）                                   | テスト                                                                                                                                                          | 種類と観点                                                                     |
| ----------------------------------------------------- | -------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| `template:ageQuestionTemplate` × `input:invalid`      | `src/components/questions/template/questionTemplates.test.tsx` | `年齢に数字以外を含む %s を入れたとき、数字だけを残して %i にする`（`1a2`→12、`-5`→5、`３歳`→3）、`年齢に数字のない値を入れたとき、未回答のままにする`（`abc`） | 単体（jsdom）。宣言に `{ tags: ['input:invalid'] }`                            |
| `question:住宅被害の状況（…）` × `transition:forward` | `src/state/questionState.test.ts`                              | `あなた(災害モード): 住宅被害の状況（当てはまるもののうち最も上のものを選んでください）: 中規模半壊 → 次の質問が「住宅再建方法」`                               | 状態の機械の行き先のテスト。タグなし（`classification_rules` の `次の質問が`） |

- アプリのコード・`viewpoints.yaml`・`testReportTags.ts`・skill のファイルは変えていない。既にある観点・条件と、既にあるファイルの `bindings` に収まるため、skill の 2 の 5 と 3 の作業は要らなかった。
- 住宅被害の状況の質問には、既に `あなた(災害モード): 住宅被害の状況: 次の質問が「住宅再建方法」` があるが、名前の質問が省略形のため確認ケースに結び付かず「テストなし」になっていた。名前を直す代わりに、別の選択肢（中規模半壊）でも同じ行き先になることを確かめるテストを足した（遷移に分岐がないため、選択肢を変えても重複にはならない、という判断）。

### skill に書いていないため、ほかから補ったこと

1. 状態の機械のテストが質問に結び付く条件: `tools/test_report/report.py` の `bindings_for` を読んで確かめた。テスト名を `": "` で区切った 2 番目の部分が、`question:` の後ろの質問名の全文と一致しなければならない。skill の 3 と README は「質問名は `bindings` に書かなくても結ぶ」とだけ書いていて、全文で書くことを書いていない。
2. `input:invalid` の意味: skill にも README にもなく、`viewpoints.yaml` の `input` の `description`（「値の変換、未回答と入力制約」）しかない。これを使うテストもまだない。`ageQuestionTemplate.tsx` の `handleAgeChange` を読み、「数字以外の文字（英字・記号・マイナス・単位）を入れたとき」と解釈した（_ASSUMPTION_: 利用者の意図と違う場合は、条件の説明を足して直す）。
3. 既にあるファイルでも、`questionTemplates.test.tsx` は `bindings` の `name` の正規表現（`^(?!.*子の年齢)(?!.*学年)(?!.*7歳).*年齢`）でテンプレートに結び付く。テスト名に「年齢」を入れないと「未分類」になる。`viewpoints.yaml` の `bindings` を読んで確かめた。
4. 書き方: 既存の `questionTemplates.test.tsx` の `renderWithValidity`・`expectValidity` と、`questionState.test.ts` の `skipDisasterUntil` に合わせた。

### skill の評価

| 節                          | 判定               | 理由                                                                                                                                                                                                                                 |
| --------------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1. テストの種類を選ぶ       | 足りた             | 「入力欄の正規化と境界」は jsdom、「質問ごとの次の質問」は `questionState.test.ts` と、表からすぐ決まった                                                                                                                            |
| 2. 観点のタグを選んで付ける | 一部足りなかった   | 書き方と `classification_rules` の扱いは足りた。条件の意味（`input:invalid` の範囲）と、名前の正規表現で結ぶファイルではテスト名の語が要ることが分からなかった                                                                       |
| 3. `viewpoints.yaml` のキー | 一部足りなかった   | 新しいファイルでは要らなかったが、「状態の機械のテストの質問名は書かなくても結ぶ」が、名前に質問名の全文が要ることを書いていない。既存テストが結び付いていなかったのは、まさにこの点だった                                           |
| 5. 書いたあとに流すこと     | 足りた（注意あり） | 流す順は分かった。`questionState.test.ts` を変えると通過の記録が古くなり、`transitions.csv` が「判定不能」になる。記録を取り直すには unit をすべて流すことが skill に書いていない（README の「状態機械の分岐と通過の記録」にはある） |

- 迷ったところ: `input:invalid` が何を指すか。`input:boundary`（範囲外の 201 を 200 にする）との境目も書いていないため、マイナスを `invalid` にするか `boundary` にするかで迷った。
- 間違えやすいところ: 状態の機械のテストの名前で、長い質問名を省略すること（既存の 1 件が実例）。エラーにならず「テストなし」のままになる。

### 直す案（保護された設定のため、反映は利用者の承認のもとで別に行う）

1. skill の 3 の表の下の段落「状態の機械のテストの質問名と E2E の project の端末は、`bindings` に書かなくても結びます。」を、次に置き換える: 「`src/state/questionState.test.ts` のテストは、名前を `": "` で区切った 2 番目の部分が質問名の全文（例: `住宅被害の状況（当てはまるもののうち最も上のものを選んでください）`）と一致するときだけ、`bindings` に書かなくても `question:<質問名>` に結びます。省略するとエラーにならず「テストなし」に出ます。E2E の project の端末も、書かなくても結びます。」
2. skill の 2 の手順 1 のあとに次を足す: 「条件の意味は `viewpoints.yaml` の観点の `description` にしかありません。迷ったら、既にその条件のタグを持つテスト（`grep -rn "'input:invalid'" src`）にそろえ、ないときは利用者に確かめます。」あわせて、`viewpoints.yaml` の `viewpoints` に条件ごとの説明を足すか（スキーマの変更が要る）を別に決める。
3. skill の 2 の手順 2 に次を足す: 「既にあるファイルでも、`bindings` が `name` の正規表現で対象を絞っているとき（`questionTemplates.test.tsx` の「年齢」「金額」など）は、テスト名にその語を入れます。」
4. skill の 5 の手順 1 に次を足す: 「状態の機械のテスト（`traceTestFiles` のファイル）を変えたときは、ファイルを絞らず `npm run test:unit` をすべて流してから `make test-report` を流します。絞ると `transitions.csv` が「判定不能」になります。」

### 検査（executor）

- 流せた: 変えた 2 つのファイルに `npx prettier --check`（プロジェクトのリポジトリの prettier）。通った。
- 流せなかった: `dashboard` の `npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`、`make test-report`。executor の sandbox がプロダクトのリポジトリでの npm・make を止めた。作業内容の 3 で、統合のあとに specdojo-orchestrator が流して、ここに結果を書く。見込み: `cases.csv` で 2 つの確認ケースが「テストあり」、未分類 0 件。

### 検査（specdojo-orchestrator、統合のあと）

`try/frontend-test-skill` の `d7c0aa2` を使い捨ての worktree に出して流した（2026-11-29）。

- `dashboard` の `npm run test`（792 件）・`npm run test:ui`（141 件が通り、`it.fails` 2 件が期待どおりに失敗）・`npm run lint`・`npm run pretty:check` が通った。
- `python tools/test_report/report.py`（`make test-report` と同じ）で、テスト 965 件、未分類 0 件。`template:ageQuestionTemplate` × `input:invalid` は「テストあり」（4 件）、`question:住宅被害の状況（当てはまるもののうち最も上のものを選んでください）` × `transition:forward` は「テストあり」（1 件）になった。

### 反映（2026-11-29、naoji の判断）

- 直す案のうち 1〜3 と、4 を `tools/test_report/README.md` の手順（`trace.config.mjs` で unit を絞らずに流す）に合わせて直したものを、`feature/frontend-flow-tests` の `.agents/skills/frontend-test/SKILL.md` に反映した（`b86bf42`）。
- 既にある行き先のテスト `あなた(災害モード): 住宅被害の状況: 次の質問が「住宅再建方法」` の名前を、質問名の全文にした（`2a4b105`）。この確認ケースは、このブランチで足したテストがなくても「テストあり」になる。
- 反映のあとの `feature/frontend-flow-tests` で、`npm run test`（787 件）・`lint`・`pretty:check`、`trace.config.mjs` での unit と `make test-report`（未分類 0 件、遷移 273 / 330、判定不能 0、住宅被害の状況の `transition:forward` はテストあり）、`--write-test-note`（差なし）、`python -m pytest tools/test_report tools/make_docs`（70 件）が通った。
- 使い捨てのブランチ `try/frontend-test-skill` は、naoji の判断で区切り 6.5 の PR が merge されるまで残す。

## 6. 関連ドキュメント

- 根拠: [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W フロントエンドのテストを作る skill を足し、テストの文書からリンクする]]（確かめた skill を作った項目）
- 影響先: プロダクトのリポジトリの `.agents/skills/frontend-test/SKILL.md`（直す案の反映先）
