---
specdojo:
  id: prj-0001:pjr-486z-question-state-dedup-mutation-check
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-29T11:14:56Z"
  due_on: "2026-12-10"
  completed_at: "2026-11-29T12:01:45Z"
  conclusion: 消した 313 件に壊し方 1,398 件を当て、本物の 624 行すべてを道すじのテストが見つけた（空き 0 件）。2 件は消したテストがもともと保存を確かめられていなかった
  derived_from:
    - PJR-TW7J
  commit_type: test
  commit_scope: dashboard
---

# PJR-486Z 消した XState のテストの保証が、残したテストで保たれているかを、テストごとに壊して確かめる

## 1. 概要

PJR-TW7J で消した 313 件の 1 件ずつに、それが見つけるはずの壊し方を作り、消したテストが失敗し、道すじのテストか残したテストも失敗するかを使い捨てのブランチで確かめ、保証の空きを一覧にする

## 2. 入力

- [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]] で、`dashboard/src/state/questionState.test.ts` から 313 件（「値が設定されている」157 件、「next->backで元の質問に戻る」154 件、「next->backで元の世帯員に戻る」2 件）を消した（`5e1f6a2`。消す前の内容は親の `33c827e` にある）。消してよい根拠は、テストのレポートの数（`viewpoints.yaml` の `bindings` で自分たちが結び付けたもの）と、状態の機械をわざと 2 か所壊したときに道すじのテスト（`questionState.model.test.ts`）が失敗したことだけで、消したテスト 1 件ずつの保証は確かめていない。
- 利用者の判断（2026-11-29）: 変異テストの道具（Stryker）で機械的に壊す案ではなく、消したテスト 1 件ずつに、それが見つけるはずの壊し方を作って確かめる案で行う。
- 1 件ずつの判定は次の 2 つの組で行う:
  1. 壊し方が本物であること: その壊し方を当てると、対応する消したテスト（`33c827e` から戻したもの）が失敗する。失敗しない壊し方は、その消したテストの保証を表していないので作り直す。
  2. 残したテストが見つけること: 同じ壊し方で、`questionState.model.test.ts` か、残した `questionState.test.ts` の 233 件のどれかが失敗する。
     1 が失敗し 2 が失敗しない壊し方が、保証の空きである。
- 消したテストが名前の性質より広く確かめていないか（たとえば `toEqual` で context の全体を比べていないか）も読み、広い分は壊し方を足して試す。
- 場所は、プロダクトのリポジトリの使い捨てのブランチ `try/question-state-dedup-check`（`feature/frontend-flow-tests` の `8571dd2` から作った）。上流へも `feature/frontend-flow-tests` へも入れず、確かめたあとに捨てる。アプリのコード（`questionState.ts` など）は、壊し方を当てて流すたびに必ず元に戻し、壊した内容を commit しない。
- executor の sandbox は、プロダクトのリポジトリで npm・node・git を流せないことが多い。そのため、作業を 2 段に分ける。1 段目で executor が壊し方とそれを流すスクリプトを作り、specdojo-orchestrator が統合のあとにスクリプトを流す。2 段目は、orchestrator がその結果を `--resume --resume-from executor --resume-note` で渡し、executor が分析して書く。
- 空きが見つかっても、この項目ではテストを戻したり足したりしない。どうするかは結果を見て利用者が決める。

## 3. 完了条件

- 1 段目（executor）: `try/question-state-dedup-check` に、次がある。
  - `dashboard/scripts/dedup-check/` の下に、消した 313 件を `33c827e` から戻したテストのファイル（`questionState.deleted.test.ts` など、残したテストと別のファイル）
  - 消したテスト 1 件ずつに対応する壊し方の一覧（テストの名前・質問・世帯員・壊し方の中身を 1 行ずつ。CSV か JSON）。似た壊し方は共有してよいが、どのテストに対応するかは 1 件ずつ分かる
  - 壊し方を 1 つずつ当て、消したテストのファイル・`questionState.model.test.ts`・残した `questionState.test.ts` を流し、元に戻して次へ進むスクリプト（Node.js か bash）。結果を、壊し方ごとに 1 行の CSV（壊し方・対応する消したテスト・消したテストが失敗したか・道すじのテストが失敗したか・残したテストが失敗したか）に書く。途中で止まっても、`git diff --exit-code -- src` で元に戻ったことを確かめられる
  - スクリプトの流し方と、かかる時間の見込みを書いた `README.md`
- 2 段目（orchestrator が流した結果を受けて、executor）: 個票の対応結果に、次を書いている。
  - 313 件のうち、壊し方が本物だった件数・本物にできなかった件数（理由つき）
  - 本物の壊し方のうち、残したテストが見つけた件数と、見つけなかった件数
  - 見つけなかったものの一覧（消したテストの名前・壊し方・なぜ道すじのテストが見つけないか）
  - 消したテストが名前の性質より広く確かめていた点と、その分の結果
  - 結果の CSV の場所
- アプリのコードは、統合のあとのブランチで `8571dd2` と同じである（`git diff 8571dd2 -- dashboard/src` が、戻したテストのファイルを除いて空）。
- `feature/frontend-flow-tests`・上流・skill・`viewpoints.yaml` は変えない。

## 4. 作業内容

| No  | 作業                                                       | 担当                  | 状態 | メモ                                                                                                                                                          |
| --- | ---------------------------------------------------------- | --------------------- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 消したテストを戻し、1 件ずつの壊し方と流すスクリプトを作る | opus-executor         | done | スクリプトは executor が作り、戻したテストのファイルと壊し方の一覧は orchestrator が `prepare.mjs` で作った                                                   |
| 2   | 統合のあとにスクリプトを流す                               | specdojo-orchestrator | done | orchestrator が 2026-11-29 に `prepare.mjs`・`run.mjs` を流した（1,398 件すべて `applied=true`）                                                              |
| 3   | 結果を分析して対応結果に書く                               | opus-executor         | done | 5 節に書いた                                                                                                                                                  |
| 4   | 使い捨てのブランチを捨てる                                 | specdojo-orchestrator | done | 区切り 6.5 の PR（#517）が 2026-12-02 に merge されたあとに消した（naoji の判断）。スクリプトと結果はプロダクトのリポジトリの `tmp/dedup-check/` に写してある |

## 5. 対応結果

### 5.1 結果（2 段目、2026-11-29）

orchestrator が README の手順（`prepare.mjs` → prettier → `run.mjs`）で流した。壊し方 1,398 件（消したテストとの組で 1,408 行）すべてが `applied=true`。`git diff --exit-code -- src` は流す前も後も空。基準（壊さないとき）は 3.9 秒で、消したテスト 313 件・道すじのテスト・残したテストがすべて通った。

- 結果の CSV: `openfisca-japan:dashboard/scripts/dedup-check/results/results.csv`（集計は同じ場所の `summary.json`、基準は `baseline.json`、1 件ずつの生の結果は `results.jsonl`）
- 集計（`scope:verdict` ごとの行の数）: `core:caught` 624、`core:not-genuine` 4、`broad:caught` 157、`broad:not-genuine` 623、`gap` 0。

**本物かどうか（313 件）**: 311 件は、core の壊し方がすべて本物だった（「値が設定されている」155 件、「元の質問に戻る」154 件、「元の世帯員に戻る」2 件）。本物にできなかったのは次の 2 件（4 行）。

| 消したテスト                                                                | 壊し方                                           | 理由                                                                                                                                                                                                                                                                                                                                                               |
| --------------------------------------------------------------------------- | ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| あなた: 業務によって病気やけがをしましたか？: 値が設定されている            | `save-drop`・`save-wrong-member`（m0179・m0180） | テストが弱い。`questionState.ts` の初めの context で、この質問の あなた[0] は既に `{ type: 'MultipleSelection', selection: [] }` で、テストは同じ値を送って `toEqual` で比べる。保存しなくても値が変わらないため、どの「保存しない」壊し方でも失敗しない。壊し方の条件は当たっている（`applied=true`、同じ壊し方で道すじのテストは失敗した）ので、壊し方は直さない |
| あなた: 病気やけがによって連続3日以上休業していますか？: 値が設定されている | `save-drop`・`save-wrong-member`（m0188・m0189） | 同上（初めの値も送る値も `selection: []`）                                                                                                                                                                                                                                                                                                                         |

同じ質問でも 配偶者・子ども・親 は初めの配列が空のため、保存しないと `undefined` になって失敗し、本物だった。2 件は、消したテスト自体が名前の性質（値が保存される）を確かめられていなかったことになる。

**残したテストが見つけたか**: 本物の core 624 行すべてを、道すじのテスト（`questionState.model.test.ts`）が見つけた（`model_failed=true`）。そのうち「値が設定されている」の 37 件 × 2 種類（74 行）は、残した `questionState.test.ts` も失敗した。ほかの 550 行は道すじのテストだけが見つけた。本物でなかった 4 行も、道すじのテストは失敗した。

**保証の空き**: 0 件（`verdict` が `gap` の行はない）。

**消したテストが名前より広く確かめていた点**（`broad:caught` 157 行）:

- `back-clear-answer` 156 行（「元の質問に戻る」154 件・「元の世帯員に戻る」2 件のすべて）: 消した next->back のテストは、戻った質問の名前だけでなく、戻ったあとの答えも `toEqual` で比べていた。
- `back-wrong-member` 1 行（m0775、配偶者: 以下のいずれかに当てはまりますか？: next->backで元の質問に戻る）: このテストだけが `currentMember` も比べていた。ほかの「元の質問に戻る」153 件は世帯員を比べず、見つけなかった。
- 見つけなかった broad（`broad:not-genuine` 623 行）: `save-also-next-slot`・`save-touch-histories` 各 157 行、`back-keep-history` 156 行、`back-wrong-member` 153 行。消したテストは context の全体や履歴を比べておらず、名前より広い保証はこの 2 点（答え・1 件の世帯員）だけだった。
- broad の 780 行すべてで、道すじのテストが失敗した。消したテストが広く確かめていた分も、確かめていなかった分も、道すじのテストが見つけている。

この項目ではテストを戻したり足したりしていない。初めの値と同じ値を送る 2 件のような弱いテストを残したテストの側で直すかは、利用者が決める。

### 5.2 1 段目（executor、2026-11-29）

- 作ったもの（`openfisca-japan:dashboard/scripts/dedup-check/`）:
  - `mutations.mjs`: 壊し方 9 種類（下の表）、当てる場所、テストの性質ごとの割り当て、壊し方を当てる Vite のプラグイン。
  - `vitest.config.mts`: 消したテスト・`questionState.model.test.ts`・残した `questionState.test.ts` の 3 つだけを流す設定。
  - `prepare.mjs`: `git show 33c827e:…/questionState.test.ts` と今のファイルを TypeScript の構文木で読み、名前の差で消したテストを決める。件数が 157・154・2 と合わなければ止まる。消したテストを `questionState.deleted.test.ts` に戻し（補助の関数は `33c827e` のまま、相対の import は付け替える）、名前から質問・続柄・モードを読む。壊し方の一覧を `mutations.csv`・`mutations.json`（消したテストと壊し方の組ごとに 1 行）に、`expect` の文と広さの手がかりを `deleted-tests.json` に書く。
  - `run.mjs`: 壊さずに 1 回流し（基準）、壊し方を 1 つずつ当てて 3 つのファイルを流す。結果は `results/results.csv`（壊し方と消したテストの組ごとに 1 行。`verdict` は `caught`・`gap`・`not-genuine` など）と `summary.json` に書く。並べて流せ、止まっても続きから流せる。流す前・後・止まったときに `git diff --exit-code -- src` を流す。
  - `README.md`: 流し方と、かかる時間の見込み（壊し方は約 1,400 件。1 回 10〜30 秒なら 4 並びで 1〜3 時間）。
- 壊し方の当て方: 個票の想定ではファイルを書き換えて戻すが、vitest が `questionState.ts` を読み込むときにプラグインで当てる形にした。ファイルは書き換えないため、止まっても元に戻す手順が要らず、並べて流せる。当てる場所の文字列が決まった数だけ見つからないときは当てずに止め、当たったかは 1 回ごとに印のファイルで確かめる（当たらなければ `not-applied`）。当てる場所 8 か所の数は `grep -cF` で今のコードと合うことを確かめた。
- 壊し方（どれも、消したテストの質問・続柄・モードがそろったときだけ働く）:

  | 種類                   | 中身                                            | 値が設定されている | 元の質問に戻る | 元の世帯員に戻る |
  | ---------------------- | ----------------------------------------------- | ------------------ | -------------- | ---------------- |
  | `save-drop`            | 答えた値を保存しない                            | core               | -              | -                |
  | `save-wrong-member`    | 同じ続柄の次の番号の世帯員の欄に保存する        | core               | -              | -                |
  | `save-also-next-slot`  | 今の世帯員に保存し、次の番号の欄にも書く        | broad              | -              | -                |
  | `save-touch-histories` | 答えたときに履歴にこの質問を余分に足す          | broad              | -              | -                |
  | `back-disabled`        | 戻り先がこの質問のとき back を受け付けない      | -                  | core           | core             |
  | `back-skip-history`    | next でこの質問を履歴に積まない                 | -                  | core           | core             |
  | `back-wrong-member`    | next で履歴に積む世帯員を取り違える             | -                  | broad          | core             |
  | `back-keep-history`    | back で戻るとき履歴からこの質問を消さない       | -                  | broad          | broad            |
  | `back-clear-answer`    | back で戻るとき今の世帯員のこの質問の答えを消す | -                  | broad          | broad            |

  core は名前の性質を壊すもので、消したテストが失敗しなければ本物でない。broad は、消したテストが名前より広く（context の全体・履歴・世帯員まで）確かめているかを見るもので、消したテストが失敗した分が広く確かめていた分になる。

- 流したときの直し: 最初の試しでは壊し方が 1 つも当たらなかった。vitest 5 の `fsModuleCache`（既定で有効）が、基準で変換した `questionState.ts` を使い回したためで、orchestrator が `vitest.config.mts` に `fsModuleCache: false` を足した。README の流し方にも理由を書いた。

### 結果の扱い（2026-11-29、naoji の判断）

- 結果を [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]] の対応結果に足し、区切り 6.5 の PR の本文にも書く。スクリプトと結果はこのブランチにだけ置き、PR には入れない。
- 結果の CSV とスクリプトを `openfisca-japan:tmp/dedup-check/`（git の管理外）に写した。
- 使い捨てのブランチ `try/question-state-dedup-check` は、区切り 6.5 の PR が merge されるまで残す。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]（313 件を消した）
- 関連: [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]（道すじのテスト）
