---
specdojo:
  id: prj-0001:pjr-r2pw-frontend-test-report-model-transitions
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: issue
  item_status: in-progress
  priority: low
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:15:06Z"
  due_on: "2026-11-30"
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

-

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]（道すじのテストと、遷移の比較）
- 後続: [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]（消す前と後で、この項目のあとのレポートの数を比べる）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5）
