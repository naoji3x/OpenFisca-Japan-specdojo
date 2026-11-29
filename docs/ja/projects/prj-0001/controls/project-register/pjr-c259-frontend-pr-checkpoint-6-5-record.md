---
specdojo:
  id: prj-0001:pjr-c259-frontend-pr-checkpoint-6-5-record
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: medium
  owner: PO
  registered_at: "2026-11-29T12:24:54Z"
  due_on: "2026-12-10"
  completed_at: "2026-11-29T12:30:06Z"
  conclusion: PJR-1EB8 に区切り 6.5 の節（9 項目・確かめの表・ハッシュの対応・PR は未提出）を足し、README の区切りの表と段落に 6.5（最後の commit 2a4b105、feature/frontend-flow-tests）を足した
  derived_from:
    - PJR-1EB8
  commit_type: docs
  commit_scope: register
---

# PJR-C259 上流への PR の区切り 6.5 の節と、README の区切りの行を書く

## 1. 概要

区切り 6.5（質問の流れと通しを固める）の PR の前に、PJR-1EB8 に区切り 6.5 の節（変わること・確かめの表・タイトルの書き直しとハッシュの対応）を足し、README の区切りの表と段落に 6.5 を足す

## 2. 入力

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

## 3. 完了条件

- [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]] の個票で、「区切り 6」の節（`### 区切り 6: …`）の後、「区切り 3 以降の計画」の節の前に、`### 区切り 6.5: 質問の流れと通しを固める（PR は未提出、`feature/frontend-flow-tests`の`2a4b105`）` の形の節がある。
- その節は区切り 6 の節と同じ書き方で、次を含む。どれも入力に書いた事実だけを使い、入力にないことは書かない。
  - 「変わること」の箇条書き（入力の 9 項目へのリンクと commit。PJR-486Z は commit がこのブランチに入らないことも書く。アプリのコードを変えたかどうかは、項目の結論から分かる範囲で書く）
  - 区切り 6 の節と同じ列（変わりうること・確かめ方・結果）の確かめの表（入力の確かめの結果）
  - タイトルの書き直しと、書き直す前と後のハッシュの対応の表
  - PR はまだ提出していないこと
- `README.md` の区切りの表に、区切り 6 の行の後に 6.5 の行がある。「PR に入る項目」は `PJR-93NG・C80M・XE4E・4K59・R2PW・TW7J・A06W・BHT7`、「最後の commit」は `2a4b105`、「PR 用のブランチ」は `feature/frontend-flow-tests` である。
- 節には、使い捨てのブランチ 2 本を PR の merge まで残すことも書く。
- `README.md` の区切り 6 の段落の後に、区切り 6.5 の段落がある。区切り 6 の段落と同じ書き方で、取り込んだ merge・積んだ項目と commit・タイトルの書き直し・PR が未提出であることを書く。
- 上の 3 か所のほかの節・行は変えない。プロダクトのリポジトリは変えない。
- 変えた Markdown が markdownlint と prettier を通る。地の文に `*` や `_` を含む語（glob など）はコードの書式にする。

## 4. 作業内容

| No  | 作業                                        | 担当          | 状態 | メモ                                                   |
| --- | ------------------------------------------- | ------------- | ---- | ------------------------------------------------------ |
| 1   | PJR-1EB8 に区切り 6.5 の節を足す            | opus-executor | done | 区切り 6 の節の後、「区切り 3 以降の計画」の前に足した |
| 2   | `README.md` の区切りの表と段落に 6.5 を足す | opus-executor | done | 表の区切り 6 の行の後と、区切り 6 の段落の後に足した   |

## 5. 対応結果

- [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]] に「区切り 6.5: 質問の流れと通しを固める」の節を足した。変わること（9 項目へのリンクと commit。PJR-486Z は commit がこのブランチに入らないこと）、区切り 6 と同じ列の確かめの表、タイトルの書き直しとハッシュの対応の表、PR が未提出であること、使い捨てのブランチ 2 本を PR の merge まで残すことを書いた。
- 「アプリのコードは変えない」と書いた。根拠は各項目の個票の結論（PJR-93NG は直さないと判断した。PJR-C80M・XE4E・4K59・R2PW・TW7J の個票は、アプリのコードを変えない・変えていないと書いている。PJR-A06W・BHT7 は skill・文書・テストの名前の変更）。
- `README.md` の区切りの表に 6.5 の行を、区切り 6 の段落の後に 6.5 の段落を足した。表の 1 列目は、区切り 2.5 の書き方に合わせて「8 件の close の後」とした。
- ほかの節・行とプロダクトのリポジトリは変えていない。
- 残課題: 区切り 6.5 の PR を出したら、表と節に PR の番号と提出日を足す。

## 6. 関連ドキュメント

- [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6.5 の節を足した先）
