---
specdojo:
  id: prj-0001:xer-pjr-4k59-20261123t022005z-150b2987
  type: exec-result
  task_id: PJR-4K59
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-4K59/pjr-4k59-20261123T022005Z-150b2987/plan.md
  started_at: "2026-11-23T02:20:06.184Z"
  completed_at: "2026-11-23T02:41:47.925Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- xstate/graph（`getAdjacencyMap` / `getShortestPaths`）で状態の機械の定義から道すじを作るモデルベースのテストを 13 件追加した。3 モードそれぞれで、すべての質問に行けること、行き止まりがなくどの道すじも結果に着くこと、next のあと back で質問・家族・答えが戻ること、答えが入力どおり保存されることを確かめる。
- dashboard の単体テストは 1,087 件から 1,100 件になった。実行時間は 10.58 秒から 10.66 秒（test:unit は 10.34 秒）で、ほぼ変わらない。
- 宣言された 330 の遷移の比較: 両方が通す 267、既存テストだけ 2、新テストだけ 4、どちらも通さない 57。
- 既存の 546 件とアプリのコードは変更していない。依存も足していない。
- dashboard の `npm run test`・`lint`・`pretty:check`・`build`、`make test-report`、`python -m pytest tools/test_report` は成功した。個票の `markdownlint` はサンドボックスの承認が要り `requires_human` のため、ホストで流す必要がある。

## 2. 変更ファイル

- `openfisca-japan:docs/frontend_test_note.md`: `python tools/test_report/report.py --write-test-note` で再生成し、新テストファイルの説明を反映した。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: 新しいテストファイルを登録した。`questionState.ts` へのリンク、テストの説明、question 機能を追記し、新テストに観点が当たるようにした（state 3 件・transition 10 件に分類される）。
- `openfisca-japan:dashboard/src/state/questionState.model.test.ts`: 新規。`xstate/graph` の `getAdjacencyMap` と `getShortestPaths` で道すじを作る 13 件のモデルベーステスト。3 モードごとに、到達性、行き止まりなし、next→back で状態が戻ること、答えの値が保存されることを確かめる。

## 3. 申し送り

- 個票の `markdownlint` はサンドボックスで実行できなかった（Prettier は通過）。統合後にホストで流してほしい。
- 新テストは reset を送らない。既存の 546 件が通す reset は年齢の質問からの 1 件だけで、54 件はどちらも通さない。モード切替のプロパティを足すかは、reset 後に答えと履歴を残すかの判断が先である。
- レポートの遷移トレース（`transitions.trace.json`）は `questionState.test.ts` だけを記録している。新テストの遷移を出すには `testReportTrace.mjs` と `report.py` の記録対象・版ハッシュの変更が要る（今回は未変更）。5.4 節の比較は `tmp/` の一時設定で同じ `@xstate.microstep` の記録により取った。
- 上流の置き換え案（個票 5.5 節）: 546 件のうち「次の質問は X」の確認は、生成した道すじから選んだ状態を起点に、質問ごとの期待遷移表を `test.each` で流す形にできる。「next→back で戻る」「値が入る」の種類は新テストで置き換える候補になる。546 件は残している。
- The 5 unclassified tests in make test-report are all in src/appFlow.browser.test.tsx (not touched by this task): tests whose names are template literals and it.fails tests. They have tags but are not classified, so the report's source parsing needs checking in a separate item. None of the 13 added tests is unclassified.
- Only one reset transition (from the age question) is passed by the existing 546 tests, and the new tests do not send reset. 54 reset transitions are passed by neither. Whether to add a mode-switch property depends first on deciding whether answers and history should be kept after reset.
- The report's transition trace (transitions.trace.json) still records only questionState.test.ts. Showing the new tests' transitions in the report would need changes to the recording target and version hash in testReportTrace.mjs and report.py (not changed here). The comparison in section 5.4 was taken with a scratch config under tmp/ using the same @xstate.microstep recording.
- Upstream replacement proposal (ticket section 5.5): turn the 'next question is X' checks among the 546 into per-question expected-transition tables run with test.each, starting from states chosen out of the generated paths. The 'next-&gt;back returns' and 'value is set' types are candidates for replacement by the new property tests. The 546 tests are kept as they are.
- npx markdownlint on the ticket could not run because the sandbox requires approval for it. Run it on the host (Prettier passed).
- No protected configuration was changed.
- 適用外の検証: `make -o encode-jananese-filename check-style (openfisca-japan)`（The completion condition requires check-style only when Python is changed; only TypeScript, YAML and Markdown were changed）
- 適用外の検証: `npm run validate:history-links`（The project repository package.json has no validate:history-links script）
- 適用外の検証: `specdojo catalog validate`（Project prj-0001 in .specdojo/specdojo.config.json does not set `catalog_path`）
- 適用外の検証: `npm test`（The project package.json test script is the placeholder 'echo "Error: no test specified" && exit 1', which counts as absent）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-4k59-frontend-question-machine-model-tests.md`（The sandbox requires approval to run markdownlint (also via npx markdownlint-cli and `node_modules/.bin),` so it could not run. Run it on the host）

## 4. 進め方

個票の入力に沿い、546 件は回帰として残したまま、`xstate/graph` で定義から道すじを作る新規テストを別ファイルに足した。`viewpoints.yaml` に登録して観点が当たるようにし、テストノートを再生成した。実行時間と遷移の通過状況を比べ、置き換え案は個票と `handoff` に記録した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-4K59` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch            | exec branch                                     | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------- | ----------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-4K59` | `openfisca-japan` | `feature/frontend-flow-tests` | `feature/frontend-question-machine-model-tests` | merged | not applicable | `e68b27ae46344418dceca8e82595e91cd83c53d2` | 2026-11-23T02:42:02.103Z |

<!-- markdownlint-enable MD013 -->
