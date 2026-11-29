---
specdojo:
  id: prj-0001:pjr-486z-question-state-dedup-mutation-check
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: high
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-29T11:14:56Z"
  due_on: "2026-12-10"
  block_reason: "executor reported incomplete: Stage 1 scripts written but never run: mutations.mjs (9 mutation kinds, applied at load time by a Vite plugin), vitest.config.mts, prepare.mjs, run.mjs and README.md in o…"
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

| No  | 作業                                                       | 担当                  | 状態 | メモ                                                         |
| --- | ---------------------------------------------------------- | --------------------- | ---- | ------------------------------------------------------------ |
| 1   | 消したテストを戻し、1 件ずつの壊し方と流すスクリプトを作る | opus-executor         | open | -                                                            |
| 2   | 統合のあとにスクリプトを流す                               | specdojo-orchestrator | open | -                                                            |
| 3   | 結果を分析して対応結果に書く                               | opus-executor         | open | `--resume --resume-from executor --resume-note` で結果を渡す |
| 4   | 使い捨てのブランチを捨てる                                 | specdojo-orchestrator | open | 利用者が結果を見たあと                                       |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
