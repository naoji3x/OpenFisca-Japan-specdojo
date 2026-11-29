---
specdojo:
  id: prj-0001:pjr-tw7j-frontend-question-state-test-dedup
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: low
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T03:39:33Z"
  due_on: null
  completed_at: "2026-11-23T08:45:45Z"
  conclusion: questionState.test.ts から、道すじのテストと重なる 313 件（値が設定されている 157・next->back 156）を消し、行き先の 229 件とそのほかの 4 件を残した。確認ケースのテストありは 304 から 308、遷移の通過は 273 / 330 のまま。道すじのテストの失敗の表示に壊れた状態が出ることを確かめた（feature/frontend-flow-tests の 3574dcf）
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
| 2   | 道すじのテストの失敗の表示を確かめる      | DEV  | done | 2 つの性質とも、壊れた状態が出た |
| 3   | 重なる 313 件を消し、レポートの数を比べる | DEV  | done | 数は下がらない（下の表）         |
| 4   | 分類の定義と開発ドキュメントを直す        | DEV  | done | skill の手順は handoff の案      |

## 5. 対応結果

- 上流の了解：2026-11-23、Slack のスレッドで、naoji の相談に「xstateの重複テストは消していただいて構いません」と返信があった。返信の全文は「2. 入力」にある。PR のコメントではなく Slack での了解である。
- 消した件数：`openfisca-japan:dashboard/src/state/questionState.test.ts` から 313 件（「値が設定されている」157 件、「next->backで元の質問に戻る」154 件、「next->backで元の世帯員に戻る」2 件）を消した。残したのは 233 件（行き先のテスト 229 件、そのほか 4 件）で、unit 全体は 1,100 件から 787 件になった。8 つの `skip…Until` の補助の関数はどれも残るテストで使われており、消した関数はない（ESLint の未使用の検出も 0 件）。
  - 「next->back」の 156 件のうち 2 件（配偶者はいますか？・子どもの人数）は名前の末尾が「元の世帯員に戻る」で、同じ性質を道すじのテストが確かめるため一緒に消した。
  - 残したそのほかの 4 件は「かんたん見積もりの質問遷移」「かんたん見積もり: 子どもがいない場合すぐに終了」「最初の質問に戻り別の見積もりモードを設定できる」「あなた: 親の人数: この質問で終了」である。
- レポートの数（unit を `trace.config.mjs` で流して、`make test-report` で比べた）：

  | 項目                             | 消す前    | 消した後  |
  | -------------------------------- | --------- | --------- |
  | 確認ケースのうちテストのあるもの | 304 / 454 | 308 / 454 |
  | 状態機械の遷移の通過             | 273 / 330 | 273 / 330 |
  | 未分類のテスト                   | 0         | 0         |

  数の補足：

  - そのまま消すと、質問ごとの確認ケース（質問 × 状態:変換、質問 × 遷移:戻る）が下がる。これらのテストは名前から質問に結び付いていて、道すじのテストは実装のファイルにしか結び付いていなかったためである。そこで `viewpoints.yaml` の `bindings` に、道すじのテストの 2 つの性質（モードごと）を、そのモードで行ける質問に結び付ける規則を足した。質問の一覧は道すじのテストの `reachable` と同じにした。見積もりモードの質問は道すじのテストが確かめないため、結び付けていない（消す前もテストなし）。
  - 増えた 4 つは、被災前の年収と住宅被害の状況（当てはまるもののうち最も上のものを選んでください）の、状態:変換と遷移:戻るである。住宅被害の状況の古いテストは、名前の質問が短く、対象に結び付いていなかった。

- 失敗の表示：状態の機械をわざと壊して `questionState.model.test.ts` を流し、確かめたあと壊した変更は戻した（`questionState.ts` は元と同じ内容）。どちらも、失敗のメッセージの先頭に壊れた状態（質問・モード・世帯員・その質問への答え）が出て、そのあとに context の差分が続く。テストの書き方は直していない。
  - 答えた値の保存（預貯金の答えを保存しないように壊した）：`["預貯金","くわしく見積もり","あなた",0,{"type":"AmountOfMoney","unit":"万円"},[],null,null]: expected { '見積もりモード': { …(4) }, …(56) } to deeply equal …`。差分には `預貯金.あなた[0]` が `undefined` で、期待した値が `{ selection: 0, type: "AmountOfMoney", unit: "万円" }` と出る。
  - `next` → `back`（配偶者の年収の履歴に、世帯員をあなたとして記録するように壊した）：`["年収","くわしく見積もり","配偶者",0,{"type":"AmountOfMoney","selection":0,"unit":"万円"},null,null,null]: expected …`。差分には `currentMember.relationship` が期待の「配偶者」ではなく「あなた」と出る。
- 分類の定義：`openfisca-japan:tools/test_report/viewpoints.yaml` の `classification_rules` から「値が設定されている」と「next->backで元の(質問|世帯員)に戻る」の型を消した。`questionState.test.ts` の `test_descriptions` は行き先を確かめる形に、`features` の「質問（3 つのモード）」は答えの保存を道すじのテストが確かめる形に直した。`--write-test-note` で `docs/frontend_test_note.md` を作り直した。`tools/test_report/test_report.py` の分類の例は、残る名前と、消した型の名前がもう分類されないことに直した。
- 開発ドキュメント：`openfisca-japan:docs/dev_note.md` には質問を足すときのテストの手順がなかったため、「一問一答の状態追加」に足した。`questionState.test.ts` には行き先のテストだけを書き、答えの保存と戻る動きは道すじのテストが確かめる、という内容である。新しい質問は、道すじのテストの `reachable` と `viewpoints.yaml` の `bindings` にも足すように書いた。`questionState.test.ts` の先頭にも、受け持ちの分担を書いた。
- skill：PJR-A06W はまだ open で、フロントエンドのテストを作る skill はない。質問を足す skill（`openfisca-japan:.agents/skills/add-question/SKILL.md`）のテストの手順も古いままだが、保護された場所で書き換えられないため、直す案を handoff に書いた。
- 検査：`dashboard` で `npm run test`（787 件）・`npm run lint`・`npm run pretty:check`・`npm run build` が通った。`python -m pytest tools/test_report tools/make_docs` は 70 件が通った。アプリのコードは変えていない。上流のファイルに登録簿の ID やリンクは書いていない。

- テストごとの確かめ（[[prj-0001:pjr-486z-question-state-dedup-mutation-check|PJR-486Z]]、2026-11-29）：消した 313 件の 1 件ずつに、それが見つけるはずの壊し方を作り、使い捨てのブランチ `try/question-state-dedup-check` で 1,398 件を当てて流した。311 件は本物の壊し方を作れ、その 624 行すべてを道すじのテスト（`questionState.model.test.ts`）が見つけた。保証の空きは 0 件。消したテストが名前より広く確かめていた点（next->back のテストが戻ったあとの答えも比べていた 156 件と、世帯員も比べていた 1 件）も、道すじのテストが見つけた。本物にできなかった 2 件（あなたの「業務によって病気やけがをしましたか？」「病気やけがによって連続3日以上休業していますか？」の「値が設定されている」）は、初めの値と同じ値を送って比べていたため、消したテストがもともと保存を確かめられていなかった。同じ壊し方は道すじのテストが見つける。結果の CSV とスクリプトは `openfisca-japan:tmp/dedup-check/`（git の管理外）にも写した。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]（道すじのテストと、今の 546 件との遷移の比較）
- 先行: [[prj-0001:pjr-r2pw-frontend-test-report-model-transitions|PJR-R2PW]]（道すじのテストの遷移をレポートに入れる）
- 相談の場: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5 の PR）
- 関連: [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W]]（フロントエンドのテストを作る skill）
