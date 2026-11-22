---
specdojo:
  id: prj-0001:pjr-bpcc-frontend-test-report-classify
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-22T04:04:55Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T04:29:57Z"
  conclusion: 区切り 2.5 の 233 件を viewpoints.yaml の規則で分類し、説明と道具の README を直した。未分類 0 件、pytest 30 件が通る（OpenFisca-Japan bcd50c0、feature/frontend-test-report）
  derived_from:
    - PJR-67TM
  commit_type: test
---

# PJR-BPCC 区切り 2.5 で足したテストをレポートの観点で分類し、レポートの道具の説明を今の状態に合わせる

## 1. 概要

区切り 6 の `feature/frontend-test-report` に `develop` を取り込んだあと、`make test-report` で未分類のテストが 233 件（区切り 2.5 の 10 ファイル）ある。分類と説明を足し、道具の README の切れたリンクと古い件数を直す

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- 区切り 5 の PR #513 が merge された（2026-11-21）あと、specdojo-orchestrator が区切り 6 の `openfisca-japan:feature/frontend-test-report` に `develop`（`942ba23`）を merge した（`5adae63`、2026-11-22）。`dashboard/playwright.config.ts` の衝突は、`testIgnore` とレポート用の `metadata` の両方を残して解いた。いつもの確認（`test` 1,087 件、`test:ui` 135 件と `it.fails` 1 件、E2E 25 件、lint、build など）は通った。
- `make test-report`（2026-11-22、specdojo-orchestrator）で、1,248 件・対象 153 のうち、未分類が 233 件あった。どれも区切り 2.5 で足したテストで、「確かめていること」「確かめていないこと」の説明もない。区切り 2.5 では、タグを付けずに足すと決めていた（PJR-1EB8 の区切り 6 の計画）。
  - `src/components/questions/template/questionTemplates.device.test.tsx`（121 件）、`src/components/calculate/calculate.test.tsx`（27 件）、`src/components/result/resultShare.browser.test.tsx`（16 件）、`src/App.browser.test.tsx`（15 件）、`src/components/result/resultDetails.browser.test.tsx`（14 件）、`src/components/result/applicable.browser.test.tsx`（13 件）、`src/components/result/resultDetails.stories.tsx`（9 件）、`src/components/result/resultShare.stories.tsx`（6 件）、`src/components/questions/template/questionTemplates.input.browser.test.tsx`（6 件）、`src/components/questions/question.browser.test.tsx`（6 件）。パスは `openfisca-japan:dashboard/` からの相対。
- `python -m pytest tools/test_report` は 11 件が通り、`test_current_target_inventory_and_definition_consistency`（すべてのテストが分類されていること）の 1 件が失敗した。
- E2E の 5 つの project は、レポートで project ごとに 5 件ずつ数えられ、説明も 5 設定になっている。`e2e/visual/screens.spec.ts` は、区切り 5 で通常の E2E の設定から外れた（`testIgnore: '**/visual/**'`）ため、件数 0・説明なしで表に出ている。
- `openfisca-japan:tools/test_report/README.md` は、区切り 5 のレビューで消した `dashboard/COVERAGE.md` へリンクしている（説明は `docs/dev_note.md` の「テストの網羅率」に移った）。「単体では 919 件」「939 件に展開する」という件数の例も、今の数と合わない。
- 分類のしかたは `openfisca-japan:tools/test_report/README.md` の「タグと分類の正本」「冒頭の構成と分類規則」にある。タグはテストの宣言に直接書き、ファイル名と名前の規則は `viewpoints.yaml` の `classification_rules`、説明は `test_descriptions` に書く。
- 担当は DEV、期限は 2026-11-30、難しさは hard（naoji が決めた）。executor は opus-executor。統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。
- PJR-YWDR では、opus-executor がプロダクトの worktree で `rm`・`npm run` などのコマンドを承認待ちで実行できなかった。実行できなかったコマンドは、対応結果に書けば specdojo-orchestrator が worktree で流す。

## 3. 完了条件

- 未分類の 233 件を、テストの宣言のタグか `openfisca-japan:tools/test_report/viewpoints.yaml` の `classification_rules` で分類する。どちらを使うかは、README の規約と既存の書き方に合わせ、ファイルごとに理由を対応結果に書く。テストの名前・手順・期待値は変えない。
- 観点や条件が足りずに分類できないテストがあれば、`viewpoints.yaml` に足す。足した場合は `python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を作り直し、`npx prettier --write testReportTags.ts` をかける。足したものと理由を対応結果に書く。
- 10 ファイルの「確かめていること」「確かめていないこと」を `test_descriptions` に書く。テストの中身を読んで書き、テストにないことを書かない。
- `e2e/visual/screens.spec.ts` を、レポートで正しく扱う。外すか説明を足すかは executor が決め、理由を対応結果に書く。
- `openfisca-japan:tools/test_report/README.md` の `dashboard/COVERAGE.md` へのリンクを、`docs/dev_note.md` の「テストの網羅率」への説明に直す。件数の例（919 件・939 件）を、今の一覧で数え直した値にするか、件数を書かない書き方にする。
- `make test-report` で「未分類のテスト」が 0 件になり、`python -m pytest tools/test_report` がすべて通る。`dashboard` で `npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui` が通り、`test` と `test:ui` の件数（1,087 件、135 件と `it.fails` 1 件）は変わらない。
- 実行できなかったコマンドがあれば、コマンドと理由を対応結果に書く。
- 変えるのは `openfisca-japan:tools/test_report/`・`dashboard/testReportTags.ts`・未分類のテストのファイル（タグを足す場合だけ）。アプリのコードは変えない。上流のコードと文書に登録簿の ID を書かない。

## 4. 作業内容

| No  | 作業                               | 担当 | 状態 | メモ                  |
| --- | ---------------------------------- | ---- | ---- | --------------------- |
| 1   | 未分類の 233 件を分類する          | DEV  | done | executor              |
| 2   | 10 ファイルの説明を足す            | DEV  | done | executor              |
| 3   | 見た目の比較の spec の扱いを決める | DEV  | done | executor              |
| 4   | 道具の README を直す               | DEV  | done | executor              |
| 5   | レポートと検査を流す               | DEV  | done | specdojo-orchestrator |

## 5. 対応結果

- 変えたのは `openfisca-japan:tools/test_report/viewpoints.yaml`（337 行の追加）と `openfisca-japan:tools/test_report/README.md`（8 行）だけ。テストのファイル、`dashboard/testReportTags.ts`、アプリのコードは変えていない。観点・条件は足していないので、`--write-tags` は流していない（executor の報告、2026-11-22）。
- 分類: 10 ファイルの 233 件を、テストの宣言のタグではなく `classification_rules` と `bindings` で分類した。理由は、既存の 4 ファイル（質問状態・世帯変換・進捗・共有 URL）と同じ書き方で、テストの名前・手順・期待値を変えずに済むため。テンプレート文字列や文字列の結合で作る名前、`it.fails` の宣言は、構文でタグを読めないこともある。レポートはタグだけでは分類済みとせず、そのタグを期待する対象に結び付いたときに数えるので、ファイルごとに `bindings` も足した。英語の名前の部品は、名前の語（`age`・`money`・`child age`・`count` など）でテンプレートを絞った。`file_cells` に `calculate.ts` の `state:conversion` と、`applicable.tsx` の `display` の条件を足した。壊れた共有リンクのテストは、表示する `FormResponseError` の画面に結び付けた。
- 説明: 10 ファイルと `e2e/visual/screens.spec.ts` の「確かめていること」「確かめていないこと」を `test_descriptions` に書いた。
- 見た目の比較の spec: 表から外さず、説明を足して残した。`playwright.visual.config.ts` でだけ流れるので、通常の設定の一覧では 0 件が正しい。外すと、そのテストが見えなくなり、`report.py` とその pytest も変える必要がある（executor の判断）。
- README: `dashboard/COVERAGE.md` へのリンクを、`docs/dev_note.md` の「テストの網羅率」への説明に直した。件数の例（919 件・939 件）は、数え直せなかったため、件数を書かない書き方にした。分類規則の節に、タグを付けずに足したテストの分類のしかたと、見た目の比較の spec の扱いを書き足した。
- executor は、プロダクトの worktree での `make`・`python`・`node`・`npm` が承認待ちで流せず、project の worktree の個票の書き込みも拒まれた（PJR-0P7B の問題）。作業内容の表とこの対応結果は、executor の報告と、下の確かめをもとに specdojo-orchestrator が書いた。
- specdojo-orchestrator が、naoji の承認のもと exec の worktree で検査を流した（2026-11-22）。`python tools/test_report/report.py` で 1,248 件・対象 153、「未分類のテスト」は 0 件、「説明なし」は 0 件、「理由のない空きのます」は 171 件から 123 件になった。`python -m pytest tools/test_report` は 30 件すべて通った。`dashboard` で `npm run lint`・`npm run pretty:check` が通り、`npm run test` は 1,087 件がすべて通り、`npm run test:ui` は 135 件が通って `it.fails` 1 件（PJR-93NG）が期待どおりに失敗した。
- story の 2 ファイルは story に `name` がなく、export の名前から作る名前の空白の有無の両方に一致する規則にした（executor の報告）。上のレポートで未分類が 0 件なので、今の名前には一致している。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（テストのレポート）
- 関連: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）、[[prj-0001:pjr-ywdr-frontend-coverage-doc-move|PJR-YWDR]]（網羅率の説明の移動）
