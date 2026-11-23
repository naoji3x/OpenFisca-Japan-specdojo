---
specdojo:
  id: prj-0001:pjr-r2pw-frontend-test-report-model-transitions
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: done
  priority: low
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:15:06Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T07:22:20Z"
  conclusion: 状態の機械を動かす unit のテストファイル 3 つの遷移の記録をファイルごとに書き出し、照合に入れてレポートで合わせた。遷移の通過は 269 から 273 / 330 になり、増えた 4 つは道すじのテストだけが通すもので PJR-4K59 の比較と一致した（feature/frontend-flow-tests の c4d516a）
  derived_from:
    - PJR-4K59
  commit_type: fix
---

# PJR-R2PW テストのレポートの遷移の数に、状態の機械の道すじのテストの分が入らない

## 1. 課題内容

道すじのテスト（questionState.model.test.ts）は新しく 4 つの遷移を通すと個票に書いたが、make test-report の通過は 269 / 330 のまま変わらない。trace の設定で記録されない理由を調べ、レポートに入るようにするか、入らない理由を文書に書く

## 2. 入力

- PJR-4K59 の道すじのテスト（`dashboard/src/state/questionState.model.test.ts`）は、xstate/graph の比較で「今の 546 件が通らない 4 つの遷移を通す」と個票に書いた。PJR-XE4E のあとの `make test-report` では、遷移の通過は 330 のうち 269 のままだった（2026-11-23）。
- specdojo-orchestrator の下調べ（2026-11-23、`feature/frontend-flow-tests` の `7f21aa4`）：`dashboard/testReportTrace.mjs` は `xstate` の `createActor` を差し替えて、どのテストファイルでも `@xstate.microstep` を記録する。道すじのテストも `createActor(questionStateMachine, { snapshot })` で遷移を送るため、記録はされている。しかし `afterAll` は、テストファイルが `state/questionState.test.ts` のときだけ `tmp/test-report/transitions.trace.json` を書き、ほかのファイルの記録は捨てる。テストファイルごとに別の worker で流れるため、記録の `Map` はファイルの間で共有されない。
- 記録を採用するかの照合（`fingerprint`）は、`questionState.ts`・`questionDefinition.ts`・`questionState.test.ts` の 3 つだけから作っている（`testReportTrace.mjs` と `tools/test_report/machine_graph.cjs`）。道すじのテストを変えても照合は変わらない。
- PJR-TW7J（重なる 313 件を消す）は、この項目のあとに、消す前と後のレポートの数を比べる。上流の了解は 2026-11-23 に得た。

## 3. 影響範囲

| 観点         | 影響                                                                                                            |
| ------------ | --------------------------------------------------------------------------------------------------------------- |
| スコープ     | `dashboard/testReportTrace.mjs`・`tools/test_report/`（`report.py`・`machine_graph.cjs`・README・テスト）       |
| スケジュール | PJR-TW7J の先行。区切り 6.5 の PR に入れる                                                                      |
| コスト       | 小さい〜中くらい                                                                                                |
| 品質         | 直さないと、道すじのテストだけが通す遷移が「未通過」に数えられ、TW7J で消したあとにレポートの数が下がって見える |
| 関係者       | テストのレポートを読む開発者                                                                                    |

## 4. 対応方針

| 項目     | 内容                                                                                                                                                                                                                                                                                                                                                           |
| -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 原因     | 記録の書き出しが `questionState.test.ts` だけに限られ、道すじのテストの記録が捨てられている。照合にも道すじのテストのファイルが入っていない                                                                                                                                                                                                                    |
| 対応策   | 状態の機械を動かすテストファイル（少なくとも `questionState.test.ts` と `questionState.model.test.ts`）の記録を、ファイルごとに書き出して、レポートで合わせる。どのファイルを記録の対象にするかと、書き出しの形（ファイルごとに分けるか、1 つにまとめるか）は executor が決め、理由を「5. 対応結果」に書く。照合には、記録の対象のテストファイルをすべて入れる |
| 依存事項 | PJR-4K59（道すじのテスト）。積む先は `openfisca-japan` の `feature/frontend-flow-tests`                                                                                                                                                                                                                                                                        |
| 完了条件 | 下の (1)〜(7) をすべて満たす                                                                                                                                                                                                                                                                                                                                   |

完了条件の (1)〜(7)：

1. `tools/test_report/README.md` の手順で unit の結果を取り直したあと、`make test-report` の遷移の通過が、道すじのテストの分だけ増える。直す前と後の「通過・未通過・判定不能」の数と、増えた遷移を「5. 対応結果」に書く。4K59 の比較の「新しいだけ 4」と合わない場合は、どの遷移が合わないかと理由を書く。
2. `transitions.csv` の「通過したテスト」に、道すじのテストの名前が、どのファイルのテストか分かる形で出る。2 つのファイルに同じ名前のテストがあっても区別できる。
3. 記録の対象のテストファイルのどれかを変えると、古い記録は採用されず「判定不能」になる（照合に記録の対象のファイルが入っている）。`testReportTrace.mjs` と `machine_graph.cjs` の照合の対象をそろえる。
4. 記録の対象のファイルの一部だけを流したとき（例：`questionState.model.test.ts` だけを流す）の扱いを決める。足りない記録を黙って採用せず、「判定不能」にするか、足りないことをレポートに出す。決めた扱いを `tools/test_report/README.md` に書く。
5. `tools/test_report/README.md` の「状態機械の分岐と通過の記録」の節を、記録の対象のファイルと書き出しの形に合わせて直す。
6. `tools/test_report/test_report.py` に、(2)〜(4) を確かめるテストを足す。`python -m pytest tools/test_report tools/make_docs` が通る。`make test-report` で未分類が 0 件のまま。`python tools/test_report/report.py --write-test-note` のあとに `docs/frontend_test_note.md` の差がない（差が出る場合は作り直して commit し、何が変わったかを書く）。`docs/test_note.md` の道具のテストの件数が変われば直す。
7. `dashboard` で `npm run test`（ふつうの設定の件数が変わらない）・`npm run lint`・`npm run pretty:check` が通る。リポジトリのルートで `make check-style` が通る。アプリのコード（`dashboard/src` のテスト以外）とテストの本体は変えない。上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。保護された設定は書き換えず、変更が要る場合は案を「5. 対応結果」と報告の `handoff` に書く。executor の環境で流せない検査は、流せなかったことを「5. 対応結果」に書く。

## 5. 対応結果

変更したファイル（`openfisca-japan`）:

- `tools/test_report/trace_files.mjs`（新規。記録の対象のファイル `traceTestFiles`、記録の置き場所、照合の `traceFingerprint`）
- `dashboard/testReportTrace.mjs`（記録の対象のファイルごとに、記録を書き出す）
- `tools/test_report/trace.config.mjs`（流すたびに古い記録を消す）
- `tools/test_report/machine_graph.cjs`（照合は `traceFingerprint` を使う。`trace_files` を出力する）
- `tools/test_report/report.py`（ファイルごとの記録を合わせる。記録が足りないファイルを結論の文に出す。注記 6）
- `tools/test_report/test_report.py`（テストを 4 件足し、2 件を直した。58 → 62 件）
- `tools/test_report/README.md`（「状態機械の分岐と通過の記録」の節と、`transitions.csv` の列の説明）
- `docs/test_note.md`（道具のテストの件数。64 → 68 件）

アプリのコード、テストの本体、ふつうの設定（`dashboard/vite.config.mts`）は変えていない。上流のファイルに、登録簿の ID とリンクは書いていない。

### 5.1 決めたこと

- 記録の対象は、`createActor(questionStateMachine` で状態機械に event を送る unit のテストのファイル 3 つ：`src/state/progress.test.ts`・`src/state/questionState.model.test.ts`・`src/state/questionState.test.ts`。下調べの 2 つに加えて、`progress.test.ts` も入れた。このファイルも状態機械を動かしていて、記録を捨てる理由がないため。`question.browser.test.tsx` は Browser Mode で流れ、`trace.config.mjs` が記録の設定を足すのは unit の project だけなので、対象にしない。ほかのファイルが状態機械を動かし始めたら、pytest が「`traceTestFiles` とずれている」と失敗する。
- 書き出しの形はファイルごとに分けた：`tmp/test-report/transitions.trace/<パスの / を __ に替えた名前>.json`（`file`・`fingerprint`・`tests`）。テストのファイルごとに別の worker で流れるため、1 つのファイルにまとめると、書き込みがぶつかるのを避ける仕組みが要る。レポートは、このディレクトリの JSON をすべて読んで合わせる。前の `transitions.trace.json` は読まない。
- 照合（`fingerprint`）は、モデル・質問定義・記録の対象のテストのファイル 3 つから `trace_files.mjs` の 1 つの関数で作る。記録の側（`testReportTrace.mjs`）も、読む側（`machine_graph.cjs`）も、この関数を使う。
- 一部だけを流したとき：`trace.config.mjs` は、流すたびに `transitions.trace/` を消してから記録する。そのため、一部のファイルだけを流すと、ほかのファイルの記録がなくなる。レポートは、記録の対象のファイルのうち 1 つでも記録がない、または版が違えば、すべての遷移を「判定不能」にする。記録がないときは、どのファイルの記録がないかを結論の文に書く。`-t` でファイルの中のテストを絞って流したときは見分けられない。このことを README に書いた。
- `testReportTrace.mjs` のパスは `import.meta.url` からは作らない。jsdom で流れる 4 つのファイル（`calculate.test.tsx` など）では、`import.meta.url` が `file:` の URL にならず、読み込みに失敗したため。呼ぶ側が `dashboard` のディレクトリを渡す。

### 5.2 遷移の数の比べ（完了条件 1）

README の手順の unit の行（`npm run test -- --config ../tools/test_report/trace.config.mjs --reporter=json --outputFile=../tmp/test-report/unit.results.json`）で流し直してから、`make test-report` を実行した（2026-11-23、executor の環境）。

| 時点     | 分母 | 通過 | 未通過 | 判定不能 |
| -------- | ---: | ---: | -----: | -------: |
| 直す前   |  330 |  269 |     61 |        0 |
| 直した後 |  330 |  273 |     57 |        0 |

増えた 4 つの遷移は、どれも `src/state/questionState.model.test.ts` のテストだけが通している。

- `血液凝固因子異常症のうち、当てはまるものはどれですか？ / next / 0`（→ 介護施設に入所していますか？、ガードあり）
- `被災前の年収 / back / 0`（→ `history`）
- `住宅が被害を受けていますか？ / back / 0`（→ `history`）
- `history / always / 3`（→ 被災前の年収、ガードあり）

PJR-4K59 の比較（5.4）の「新しいテストだけ 4」と、4 つとも同じである。未通過の 57 も、4K59 の「どちらも通らない 57」と数が合う。`progress.test.ts` の記録は入ったが、ほかの 2 つのファイルが通さない遷移は通していない。

### 5.3 完了条件の確かめ

| 条件 | 結果                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| (2)  | `transitions.csv` の `通過したテスト` は `src/state/questionState.model.test.ts > くわしく見積もり > …` の形になった。pytest `test_transitions_name_the_test_file_and_keep_same_names_apart` で、2 つのファイルに同じ名前のテストがあっても分かれることを確かめる                                                                                                                                                                            |
| (3)  | pytest `test_changing_any_recorded_test_file_changes_the_fingerprint`（どのファイルを変えても照合が変わる）、`test_recorded_files_are_every_unit_test_that_drives_the_machine`（`machine_graph.cjs` の `fingerprint` と `trace_files` が `trace_files.mjs` と同じ。2 つのファイルとも、自前でハッシュを作らない）、`test_transition_evidence_requires_matching_fingerprint`（1 つのファイルの記録の版が違うだけで、すべて判定不能）          |
| (4)  | `npx vitest run --config ../tools/test_report/trace.config.mjs src/state/questionState.model.test.ts` のあとのレポートは「通過 0 / 330（未通過 0・判定不能 330）」で、結論の文は「記録の対象のテストのうち `src/state/progress.test.ts`・`src/state/questionState.test.ts` の通過の記録がないため、どれを通ったかは分からない。」になった。pytest は `test_partial_trace_is_undecidable_and_names_the_missing_files`。扱いは README に書いた |
| (5)  | README の「状態機械の分岐と通過の記録」の節を、記録の対象・書き出しの形・照合・判定不能になる場合に合わせて書き直した                                                                                                                                                                                                                                                                                                                        |
| (6)  | `python -m pytest tools/test_report tools/make_docs` は 68 件すべて通った。`make test-report` の未分類は 0 件のまま。`python tools/test_report/report.py --write-test-note` のあとも、`docs/frontend_test_note.md` は commit 済みのものと同じ（pytest `test_frontend_test_note_region_matches_definitions` が通る。executor の環境では product の repo で `git diff` を流せなかった）。`docs/test_note.md` の件数を直した                    |
| (7)  | `dashboard` で `npm run test`（9 ファイル・1100 件、直す前と同じ）・`npm run lint`・`npm run pretty:check` が通った。`trace_files.mjs`・`trace.config.mjs`・`machine_graph.cjs` も prettier で確かめた。`make check-style`（中の `git ls-files`・`flake8`・`ruff check`）は、executor の環境で実行の許可が出ず、流せなかった。人が流す。保護された設定の変更は要らなかった                                                                   |

### 5.4 申し送り

- `make check-style` を人が流す（`flake8` と `ruff check`）。product の repo で `git diff -- docs/frontend_test_note.md` に差がないことも確かめる。
- PJR-TW7J で比べるとき、消す前の数は、この項目のあとの「通過 273 / 330（未通過 57・判定不能 0）」を使う。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]（道すじのテストと、遷移の比較）
- 後続: [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]（消す前と後で、この項目のあとのレポートの数を比べる）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）
