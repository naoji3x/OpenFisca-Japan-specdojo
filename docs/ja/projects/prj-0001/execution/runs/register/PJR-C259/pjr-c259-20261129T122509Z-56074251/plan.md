---
specdojo:
  id: prj-0001:xep-pjr-c259-20261129t122509z-56074251
  type: exec-plan
  rulebook: none
  task_id: PJR-C259
  name: "上流への PR の区切り 6.5 の節と、README の区切りの行を書く"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: PO
---

# Edit Plan: PJR-C259 上流への PR の区切り 6.5 の節と、README の区切りの行を書く

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-C259「上流への PR の区切り 6.5 の節と、README の区切りの行を書く」に対応する。

区切り 6.5（質問の流れと通しを固める）の PR の前に、PJR-1EB8 に区切り 6.5 の節（変わること・確かめの表・タイトルの書き直しとハッシュの対応）を足し、README の区切りの表と段落に 6.5 を足す

## 2. 対象項目

- `id`: PJR-C259
- `type`: todo
- `priority`: high
- `owner`: PO
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-c259-frontend-pr-checkpoint-6-5-record.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-C259/pjr-c259-20261129T122509Z-56074251/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 区切り 6.5 の PR は、プロダクトのリポジトリの `feature/frontend-flow-tests`（先端 `2a4b105`）から上流の `develop` へ出す。PR はまだ提出していない（2026-11-29）。
- 区切り 6.5 に入る項目と commit（どれも close 済み）:
  - [[prj-0001:pjr-93ng-frontend-applicable-refresh|PJR-93NG]]: `99d7ee2`（制度の一覧が更新されないことがあるかの調査。直さないと判断した）
  - [[prj-0001:pjr-c80m-frontend-e2e-disaster-mode|PJR-C80M]]: `061dcc7`（地震被災者支援のモードを、同意から結果まで E2E で通す）
  - [[prj-0001:pjr-xe4e-frontend-state-flow-blackbox-tests|PJR-XE4E]]: `9cee1fe`・`6570bf3`（画面の操作だけで流れを確かめるテストと、テストのレポートの道具で `it.fails` と変数を含む名前のテストのタグを読む直し）
  - [[prj-0001:pjr-4k59-frontend-question-machine-model-tests|PJR-4K59]]: `e68b27a`（状態の機械を、定義から作った道すじで検証する）
  - [[prj-0001:pjr-r2pw-frontend-test-report-model-transitions|PJR-R2PW]]: `b49b17a`（テストのレポートの遷移の数に、道すじのテストの分を入れる）
  - [[prj-0001:pjr-tw7j-frontend-question-state-test-dedup|PJR-TW7J]]: `5e1f6a2`（状態の機械のテストで、道すじのテストと重なる 313 件を消す。Slack で上流の了解を得た）
  - [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W]]: `d4f9cf2`・`d571452`・`8571dd2`（テストを作る skill、質問を足す skill の手順の直し、`docs/add_frontend_question.md` の直し）
  - [[prj-0001:pjr-bht7-frontend-test-skill-trial|PJR-BHT7]]: `b86bf42`・`2a4b105`（skill を読んだ agent に使い捨てのブランチでテストを足させて確かめ、迷った 4 点を skill に書き足した。省略した名前の行き先のテストを、質問名の全文にした）
  - [[prj-0001:pjr-486z-question-state-dedup-mutation-check|PJR-486Z]]: commit はこのブランチに入らない（使い捨てのブランチ `try/question-state-dedup-check` の `ab8af0a`）。PJR-TW7J で消した 313 件に壊し方 1,398 件を当て、本物の 624 行すべてを道すじのテストが見つけた（空き 0 件）。2 件は、消したテストがもともと保存を確かめられていなかった。結果は PR の本文に書く
- merge: 区切り 6 のブランチの取り込み `6951875`（`f504d17` を merge）と、上流の `develop`（#514 の merge `4b790d1`）の取り込み `33c827e`。
- push の前に、exec のやり直しで 1 つ前の commit と同じタイトルになっていた `e3ea901` のタイトルを、中身に合わせて naoji が `git filter-branch --msg-filter` で直した（2026-11-29。ファイルの中身と merge の形は変わらない）。このため、それより後の commit のハッシュが変わった。対応は、`e3ea901` → `6570bf3`、`7f21aa4` → `6951875`、`c4d516a` → `b49b17a`、`4b66ef9` → `33c827e`、`3574dcf` → `5e1f6a2`、`798994c` → `d4f9cf2`、`9db7207` → `d571452`、`c4e660c` → `8571dd2`。`99d7ee2`・`061dcc7`・`9cee1fe`・`e68b27a` は変わらない。個票・イベント・実行の記録には当時のハッシュが残る。
- 確かめの結果（2026-11-29、`2a4b105`、specdojo-orchestrator が手元で流した。`8571dd2` でも同じ結果だった）:
  - 型・lint・build: `tsc --noEmit`・`lint`・`pretty:check`・`build`・`build-storybook` が通った。
  - 画面の動き: unit 787 件が通った。`test:ui` は 3 回とも 141 件が通り、`it.fails` 2 件（[[prj-0001:pjr-j6w1-frontend-back-from-result|PJR-J6W1]]・[[prj-0001:pjr-w014-frontend-restart-after-result|PJR-W014]] の既知の不具合）が期待どおりに失敗した。
  - 本物のブラウザーでの通し: E2E を 2 回流し、2 回とも 30 件（6 件 × 5 つの project）が通った。
  - 対応するブラウザーの範囲: 出力の JS を ES2019 として解析し、読めた。
  - 見た目: `docker.sh compare` で一致した。
  - 本番の build の環境: Docker の Node.js 26（26.13.1）で `npm ci` と build が通った。
  - レポートの道具: README の手順（unit は trace の設定）で結果と網羅率を取り、`make test-report` を流した。960 件（単体 787・コンポーネント 143・E2E 30）がすべて通り、未分類 0 件。テストのない確認ケースは 115 か所（`8571dd2` では 116。住宅被害の状況の行き先のテストの名前を直して 1 つ埋まった）、遷移は 273 / 330 を通過（判定不能 0）。網羅率は単体が文 62.59%・分岐 63.57%・関数 47.33%・行 62.44%、コンポーネントが文 74.33%・分岐 59.53%・関数 85.99%・行 73.96%。
  - 道具のテスト: `python -m pytest tools/test_report tools/make_docs` で 70 件が通った。
  - 保証のまとめ: `python tools/test_report/report.py --write-test-note` で作り直し、`docs/` に差が出なかった。
  - Python の書き方とバックエンド: `make check-style`・`make test`（1,829 件）・`make check-docs` が通った。
- PR の本文の下書きは、プロダクトのリポジトリの `tmp/pr-feature-frontend-flow-tests.md`（git の管理外）にある。
- 使い捨てのブランチ `try/frontend-test-skill`・`try/question-state-dedup-check` は、区切り 6.5 の PR が merge されるまで残す（naoji の判断）。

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

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
