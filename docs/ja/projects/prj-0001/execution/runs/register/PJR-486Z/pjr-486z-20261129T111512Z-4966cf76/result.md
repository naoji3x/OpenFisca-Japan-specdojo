---
specdojo:
  id: prj-0001:xer-pjr-486z-20261129t111512z-4966cf76
  type: exec-result
  task_id: PJR-486Z
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-486Z/pjr-486z-20261129T111512Z-4966cf76/plan.md
  started_at: "2026-11-29T11:15:12.945Z"
  completed_at: "2026-11-29T11:51:40.220Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 消した 313 件の XState テストごとに壊し方を作り、使い捨てブランチ上で流した結果を分析して個票に記録した。313 件のうち 311 件は本物の core の壊し方を作れた。本物にならなかった 4 行は 2 件のテストに対する `save-drop` と `save-wrong-member` で、このテストは初期値 `{ MultipleSelection, selection: [] }` をそのまま送るので、保存しなくても結果が変わらない。テストが弱いことが原因で、壊し方は直していない。
- 本物の core 624 行は、道すじのテスト `questionState.model.test.ts` がすべて失敗で捕まえた。残した `questionState.test.ts` も 74 行で失敗した。保証の空きは 0 件。
- 名前の性質より広い確認は、`broad:caught` 157 件（`back-clear-answer` 156 件、`back-wrong-member` 1 件）だった。`back-wrong-member` の 1 件は m0775（配偶者: 以下のいずれかに当てはまりますか？）で、`currentMember` を比べていた。context 全体や履歴を比べるテストは無く、`broad:not-genuine` は 623 件だった。
- アプリのコード `dashboard/src` は変えていない。テストの復元や追加もしていない。

## 2. 変更ファイル

- `openfisca-japan:dashboard/scripts/dedup-check/README.md`: 流し方の手順を書いた。`fsModuleCache: false` が必要な理由（vitest の変換キャッシュが基準の `questionState.ts` を使い回し、壊し方が当たらなくなる）と、測った所要時間を足した。
- `openfisca-japan:dashboard/scripts/dedup-check/deleted-tests.json`: PJR-TW7J で消した 313 件の一覧。親の `33c827e` から取り出した。
- `openfisca-japan:dashboard/scripts/dedup-check/mutations.csv`: 消したテストごとの壊し方（core と broad）を一覧にした CSV。
- `openfisca-japan:dashboard/scripts/dedup-check/mutations.json`: 壊し方を機械で読める形にした定義。
- `openfisca-japan:dashboard/scripts/dedup-check/mutations.mjs`: 消したテストごとに壊し方を作るスクリプト。
- `openfisca-japan:dashboard/scripts/dedup-check/prepare.mjs`: 消したテストを戻し、壊し方を流す準備をするスクリプト。
- `openfisca-japan:dashboard/scripts/dedup-check/questionState.deleted.test.ts`: `33c827e` から戻した 313 件のテスト。これが失敗するかで、壊し方が本物かを判定する。
- `openfisca-japan:dashboard/scripts/dedup-check/results/baseline.json`: 壊さない基準の結果。3.9 秒で、313 件すべてが通った。
- `openfisca-japan:dashboard/scripts/dedup-check/results/results.csv`: 1,398 件の壊し方ごとの結果の CSV。すべて `applied=true` で終わった。
- `openfisca-japan:dashboard/scripts/dedup-check/results/results.jsonl`: 壊し方ごとの結果を 1 行 1 件の JSON で残した生の記録。
- `openfisca-japan:dashboard/scripts/dedup-check/results/summary.json`: 集計結果。core:caught 624、core:not-genuine 4、broad:caught 157、broad:not-genuine 623、gap 0。
- `openfisca-japan:dashboard/scripts/dedup-check/run.mjs`: 壊し方を 1 件ずつ当てて vitest を流し、毎回アプリのコードを元に戻すスクリプト。
- `openfisca-japan:dashboard/scripts/dedup-check/vitest.config.mts`: orchestrator が `fsModuleCache: false` と理由のコメントを足した。変換キャッシュによる壊し方の取りこぼしを防ぐ。

## 3. 申し送り

- 本物にならなかった 4 行（m0179、m0180、m0188、m0189）は、消したテストが弱いことが原因である。残した側のテストを強めるかどうかは利用者が決める。この項目ではテストを戻していない。
- 個票の作業内容の行 4（使い捨てブランチを捨てる）は `open` のままである。利用者が結果を確認したあとに orchestrator が行う。
- `npm --prefix openfisca-japan:dashboard run pretty:check`（prettier 3.0.3）は sandbox で流せず `requires_human` になった。README.md は orchestrator の整形のあとに変わったので、commit の前にプロダクトの `dashboard` で流す。README.md はプロジェクトのリポジトリの prettier 3.8.4 では通っている。
- `scripts/dedup-check/results/` は `try/question-state-dedup-check` に commit する。
- Results: 0 gaps. Of the 313 deleted tests, 311 had genuine core mutations. The model test `questionState.model.test.ts` failed on all 624 genuine core rows; the kept `questionState.test.ts` also failed on 74 of them. Results CSV: `openfisca-japan:dashboard/scripts/dedup-check/results/results.csv` (also `summary.json`, `baseline.json`, `results.jsonl`).
- Not genuine (4 rows, m0179, m0180, m0188, m0189): あなた: 業務によって病気やけがをしましたか？ / 病気やけがによって連続3日以上休業していますか？: 値が設定されている, under `save-drop` and `save-wrong-member`. The initial context in `questionState.ts` already holds あなた[0] = `{ type: 'MultipleSelection', selection: [] }`, and the test sends the same value and compares with `toEqual`, so not saving looks the same as saving. The test is weak; the mutations were applied (`applied=true`) and the model test failed on them, so they were not changed. Whether to strengthen these tests on the kept side is for the user to decide; no tests were restored or added in this task.
- Broad: the deleted next-&gt;back tests also compared the answer after going back (`back-clear-answer` caught 156 of 156). Only m0775 (配偶者: 以下のいずれかに当てはまりますか？) compared `currentMember`. None compared the whole context or the history (`broad:not-genuine` 623). The model test failed on all 780 broad rows.
- The product repo's `npm run pretty:check` (prettier 3.0.3) could not be run from the executor sandbox. Run it in `openfisca-japan:dashboard` before commit, because README.md changed after the orchestrator's prettier pass (it passes with the project repo's prettier 3.8.4). Commit `scripts/dedup-check/results/` to `try/question-state-dedup-check`.
- Ticket row 4 (delete the throwaway branch) is still open for the orchestrator, after the user has reviewed the results.
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run pretty:check`（The sandbox blocks npm in the product repo. Run it in openfisca-japan/dashboard (prettier 3.0.3) before commit.）

## 4. 進め方

1 段目で作った壊し方とスクリプトを orchestrator が流した結果（results.csv と summary.json）を読んだ。本物にならなかった 4 行は、コードと CSV を読んで原因を判断した。壊し方の問題ではなく、消したテストが初期値と同じ値を送って `toEqual` で比べていることが原因だった。その結果を、件数・空き 0 件・本物にならなかった理由・broad の内訳・CSV の場所として個票の対応結果に記録した。アプリのコードは変えていない。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-486Z` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch               | exec branch                                   | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | -------------------------------- | --------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-486Z` | `openfisca-japan` | `try/question-state-dedup-check` | `feature/question-state-dedup-mutation-check` | merged | not applicable | `ab8af0af4cf0a17fe6d23c90fe936fbc8907c491` | 2026-11-29T11:51:48.907Z |

<!-- markdownlint-enable MD013 -->
