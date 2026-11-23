---
specdojo:
  id: prj-0001:pjr-tw7j-frontend-question-state-test-dedup
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: low
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:39:33Z"
  due_on: null
  block_reason: "integrate failed: project: git commit failed: markdownlint: docs/ja/projects/prj-0001/controls/project-register/pjr-tw7j-frontend-question-state-test-dedup.md:70 error MD058/blanks-around-tables Table…"
  derived_from:
    - PJR-4K59
  depends_on:
    - PJR-R2PW
  commit_type: test
---

# PJR-TW7J 状態の機械のテストで、道すじのテストと重なる 313 件を消す

## 1. 概要

questionState.test.ts の 546 件のうち、道すじのテスト（questionState.model.test.ts）が全部の状態で確かめる「値が設定されている」157 件と「next->back で元の質問に戻る」156 件を消し、行き先の 229 件とその他の 4 件は残す。上流の了解を得てから行う

## 2. 入力

- naoji の判断（2026-11-23、案 A）: 区切り 6.5 の PR で上流に相談し、了解が出てから流す。期限は相談の結果しだいで未定とする。
- 2026-11-03 の取り決めで、今の 546 件は回帰のテストとして残し、置き換えるかは上流の判断とした。PJR-4K59 の比較（330 の遷移のうち、両方 267・今のだけ 2・新しいだけ 4）が相談の材料である。
- 道すじのテストが通した遷移は、今のレポートに数えられていない（PJR-R2PW）。先に直さないと、消したあとにレポートの数が下がって見える。
- 2026-11-23 に naoji が Slack で上流に相談し、了解を得た（相談の文案は `openfisca-japan:tmp/slack-xstate-test-dedup.md`）。返信は「xstateの重複テストは消していただいて構いません。（見積もりモード自体動線がややこしいので共通化したいという構想もあり、重複している部分はいずれ実装自体も共通化するかもしれません）」。
- 上の返信から、見積もりモードの動線の実装は、いずれ上流で共通化されるかもしれない。残す行き先のテスト（229 件）は、その書き換えの回帰のテストになる。

## 3. 完了条件

- 着手の前に、上流（`project-inclusive/OpenFisca-Japan`）の了解が得られている。了解の場所（PR とコメント）を「5. 対応結果」に書く。了解が得られなければ着手せず、`reject` か `defer` にする。
- `openfisca-japan:dashboard/src/state/questionState.test.ts` から、名前が「値が設定されている」のテスト（157 件）と「next->backで元の質問に戻る」のテスト（156 件）だけを消す。名前が「次の質問が」や「結果へ」を含む行き先のテスト（229 件）と、そのほかの 4 件（「かんたん見積もりの質問遷移」「最初の質問に戻り別の見積もりモードを設定できる」など）は残す。消した件数と残した件数を書く。消すと使われなくなる補助の関数があれば一緒に消す。
- 消す前と後で、`make test-report` の確認ケースのうちテストのあるものの数と、状態機械の遷移の通過の数が下がらない（PJR-R2PW で、道すじのテストの遷移がレポートに入ったあとに比べる）。下がる場合は消さずに、どのケースが下がるかを書く。
- `openfisca-japan:dashboard/src/state/questionState.model.test.ts` の 2 つの性質（答えた値の保存、`next` → `back` で元に戻る）について、わざと状態の機械を壊したときの失敗の表示に、壊れた状態（質問・世帯員・答え）が出ることを確かめ、表示を「5. 対応結果」に書く。出なければ、出るようにテストの書き方を直す。確かめたら壊した変更は戻す。
- 消したテストの分類に使っていた `openfisca-japan:tools/test_report/viewpoints.yaml` の規則と説明を直し、`python tools/test_report/report.py --write-test-note` で作り直す。`make test-report` で未分類が 0 件のまま、`python -m pytest tools/test_report tools/make_docs` が通る。
- `openfisca-japan:docs/dev_note.md` の、質問を足すときのテストの手順を、行き先のテストだけを書けばよく、答えの保存と戻る動きは道すじのテストが確かめる形に直す。
- フロントエンドのテストを作る skill（PJR-A06W）が既にあれば、その質問を足すときのテストの手順も、同じく行き先のテストだけを書く形に直す。
- `dashboard` で `npm run test`・`npm run lint`・`npm run pretty:check`・`npm run build` が通る。アプリのコードは変えない。
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。保護された設定は書き換えず、変更が要る場合は案を「5. 対応結果」と報告の `handoff` に書く。

## 4. 作業内容

| No  | 作業                                      | 担当 | 状態 | メモ                             |
| --- | ----------------------------------------- | ---- | ---- | -------------------------------- |
| 1   | 上流の了解を確かめる                      | DEV  | done | 2026-11-23 に Slack で了解を得た |
| 2   | 道すじのテストの失敗の表示を確かめる      | DEV  | open | -                                |
| 3   | 重なる 313 件を消し、レポートの数を比べる | DEV  | open | -                                |
| 4   | 分類の定義と開発ドキュメントを直す        | DEV  | open | -                                |

## 5. 対応結果

- 上流の了解：2026-11-23、Slack のスレッドで、naoji の相談に「xstateの重複テストは消していただいて構いません」と返信があった。返信の全文は「2. 入力」にある。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]（道すじのテストと、今の 546 件との遷移の比較）
- 先行: [[prj-0001:pjr-r2pw-frontend-test-report-model-transitions|PJR-R2PW]]（道すじのテストの遷移をレポートに入れる）
- 相談の場: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5 の PR）
- 関連: [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W]]（フロントエンドのテストを作る skill）
