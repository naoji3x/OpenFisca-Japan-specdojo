---
specdojo:
  id: prj-0001:xep-pjr-486z-20261129t111512z-4966cf76
  type: exec-plan
  rulebook: none
  task_id: PJR-486Z
  name: "消した XState のテストの保証が、残したテストで保たれているかを、テストごとに壊して確かめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-486Z 消した XState のテストの保証が、残したテストで保たれているかを、テストごとに壊して確かめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-486Z「消した XState のテストの保証が、残したテストで保たれているかを、テストごとに壊して確かめる」に対応する。

PJR-TW7J で消した 313 件の 1 件ずつに、それが見つけるはずの壊し方を作り、消したテストが失敗し、道すじのテストか残したテストも失敗するかを使い捨てのブランチで確かめ、保証の空きを一覧にする

## 2. 対象項目

- `id`: PJR-486Z
- `type`: todo
- `priority`: high
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-486z-question-state-dedup-mutation-check.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-486Z/pjr-486z-20261129T111512Z-4966cf76/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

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

## 3. 進め方

1. 個票（存在する場合）を読み、目的・完了条件・制約を把握する。登録簿の一覧は大きいため読まない。
2. 個票に完了条件がある場合はそれを作業の基準にする。無い場合はタイトルと説明から完了条件の仮説を立て、記録する。pipeline では個票の対応結果と executor の報告の `handoff` に書き、result を直接書ける実行形式では result に明記する。
3. 関連する成果物・設計書・実装を確認し、対象ファイルを特定して変更する。
4. 個票が存在する場合は、個票の作業内容・対応結果セクションを実施内容で更新する。作業内容の表は、各行の状態とメモを実績に合わせる。終えた行は状態を `done` にし、`_TODO_` を残さない。executor が実行できない行（grade の起動など）は状態を `open` のまま残し、その理由をメモに書く。理由のない `done` 以外の行や `_TODO_` の残る行があると、post-review と `register close` は完了にしない。
5. 個票の完了条件が result への記載を求める場合、pipeline の executor は個票の対応結果と報告の `handoff` の両方に書く。reporter と runner が result の申し送りへ反映する。executor は result を直接編集しない。
6. 判断に迷う箇所は _TODO_ / _ASSUMPTION_ で残し、根拠と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。

### grade result から展開された finding

- なし

plan に展開された finding は、message と同じ viewpoint ID の判定根拠に照らして解消する。未解消、根拠不足、または判断不能の場合は、理由と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。grade result サイドカーは再評価時に更新されるため、本タスクでは直接編集しない。

## 4. 完了手順

1. 「進め方」に従って対応を完了する。
2. 共通規約に従って、必要な整形・静的検査を実行する。
3. result に実施内容・変更ファイル・申し送りを記入する。pipeline では executor は実施内容・変更ファイル・検証結果を報告し、申し送りを `handoff` に記載する。reporter と runner が result を記入する。これはタスク完了に必須であり、_TODO_ を残したまま終了しない（詳細は共通規約を参照）。
4. 登録簿（`pjr-index.md`）の行と個票のステータス項目は変更しない。状態遷移（review / close など）は runner と人間が行う。

## 5. 異常終了の条件

- 前提不足・対象ファイル不明・静的検査未解消の場合は異常終了する（終了コード 1）。
- 標準エラー出力に理由を出力する（例: `blocked: <reason>; need=<next action>; ref=<path>`）。
- agent 自身は登録簿の状態を変更せず、終了コードと標準エラー出力で runner に結果を返す。

## 再開の指示（2026-11-29T11:48:37.725Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- 1 段目の続き（specdojo-orchestrator が 2026-11-29 に流した結果）。(1) 最初の試しで壊し方が 1 つも当たらなかった。原因は vitest 5 の fsModuleCache（既定で有効、node_modules/.vitest-cache）が、基準で変換した questionState.ts を使い回したこと。orchestrator が scripts/dedup-check/vitest.config.mts の test に fsModuleCache: false と理由のコメントを足した。この変更は残し、README の流し方にも理由を書く。(2) そのあと README の手順どおり prepare.mjs → prettier → run.mjs を流し、1,398 件すべてが applied=true で終わった。git diff --exit-code -- src は流す前も後も空。結果は scripts/dedup-check/results/（results.csv・summary.json・results.jsonl・baseline.json）にあり、summary は core:caught 624、core:not-genuine 4、broad:caught 157、broad:not-genuine 623、gap 0。基準は 3.9 秒、313 件すべて通った。(3) core:not-genuine の 4 行は「あなた: 業務によって病気やけがをしましたか？: 値が設定されている」と「あなた: 病気やけがによって連続3日以上休業していますか？: 値が設定されている」に対する save-drop と save-wrong-member（くわしく見積もり）。消したテストを読んで、なぜ答えを保存しない壊し方で失敗しないのか（テストがその値を確かめていないのか、壊し方の条件が当たっていないのか）を調べ、壊し方が悪ければ直す案を、テストが弱ければそのことを書く。npm・node は流せないので、コードと結果の CSV を読んで判断する。(4) 2 段目として、完了条件のとおり個票の対応結果に件数・空きの一覧（0 件）・本物にならなかった 4 行の理由・消したテストが名前より広く確かめていた点（broad:caught 157 の内訳）と結果の CSV の場所を書き、作業内容の 1 と 3 を done、2 を done（orchestrator が流した）にする。results/ も commit に含める。アプリのコード（dashboard/src）は変えない。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
