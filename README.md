# OpenFisca-Japan-specdojo

[OpenFisca-Japan](https://github.com/project-inclusive/OpenFisca-Japan) の作業を、[SpecDojo](https://www.npmjs.com/package/specdojo) で管理するためのプロジェクトリポジトリです。登録簿（todo・decision など）と実行の記録を置き、実装は `../OpenFisca-Japan`（プロダクトリポジトリ）で行います。

## 構成

```text
openfisca-japan-workspace/
├── OpenFisca-Japan-specdojo/             # このリポジトリ（登録簿・設定・実行の記録）
├── OpenFisca-Japan/                      # プロダクトリポジトリ（origin は naoji3x のフォーク）
└── OpenFisca-Japan-specdojo-worktrees/   # exec run --worktree が作る作業用の worktree
```

| 場所                                                   | 内容                                                                                                                     |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `.specdojo/specdojo.config.json`                       | project `prj-0001` と、プロダクトリポジトリ `openfisca-japan` の設定                                                     |
| `docs/ja/projects/prj-0001/controls/project-register/` | 登録簿の個票。一覧は `generated/pjr-index.md`（生成物）                                                                  |
| `.devcontainer/`                                       | 開発用のコンテナ。OpenFisca-Japan の `docker compose` の起動は [.devcontainer/README.md](.devcontainer/README.md) を参照 |

## ブランチの運用

### このリポジトリ

| ブランチ                   | 用途                                                                                                             |
| -------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `main`                     | 安定した共有状態                                                                                                 |
| `project/prj-0001/develop` | prj-0001 の統合先。登録簿の記帳はここへ直接 commit する。`exec run` もここで流す                                 |
| `feature/prj-0001/<topic>` | 人や orchestrator が書く変更（設定・文書など）。終わったら `project/prj-0001/develop` へ `--no-ff` で merge する |
| `exec/prj-0001-<task-id>`  | exec が作る作業ブランチ。成功すると `project/prj-0001/develop` へ merge される                                   |

### OpenFisca-Japan（プロダクトリポジトリ）

`.specdojo/specdojo.config.json` の `repos` で、次のように設定しています。

| キー                      | 値                              | 意味                                                                                                                                            |
| ------------------------- | ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| `integration_branch`      | `feature/frontend-test-upgrade` | exec の統合先。作業ブランチはこのブランチの先端から作る                                                                                         |
| `integration_strategy`    | `ff`                            | 成功したら統合先を作業ブランチの先端へ早送りする。merge commit は作らない                                                                       |
| `branch_template`         | `feature/{topic}`               | 作業ブランチの名前。topic は個票のファイル名から取る（例: `pjr-49v3-frontend-question-regression.md` → `feature/frontend-question-regression`） |
| `commit_subject_template` | `{type}({scope}): {title}`      | commit の 1 行目。scope がなければ `feat: <タイトル>` の形になる                                                                                |
| `setup`                   | `install: true`、`build: false` | worktree ごとに `dashboard` の `npm ci` を流す                                                                                                  |

#### なぜ統合のためのブランチに早送りで積むのか

フロントエンドのテストの構築と依存の更新は、PJR-49V3 → BZGG → 1RJE → PP9D → DFWV → 2CSW → 0HYV → BSXA の順に、前の項目の変更の上に次の項目を積む必要があります。

- 統合先を `develop` にすると、次の項目は前の項目の変更がない `develop` から始まってしまう。
- 上流（`project-inclusive/OpenFisca-Japan`）の PR の merge を 1 件ずつ待つと、8 回の待ちが入る。
- フォークからの PR は上流にあるブランチしか base にできないので、PR を重ねることもできない。

そこで、`develop` から作った `feature/frontend-test-upgrade` に、各項目を早送りで一直線に積みます。上流へは、区切りのよいところでこのブランチから PR を出します。

#### 項目を流す手順

1. このリポジトリで `project/prj-0001/develop` にいることを確かめる。
2. `../OpenFisca-Japan` に `feature/frontend-test-upgrade` があり、項目と同じ名前の `feature/<topic>` がないことを確かめる。同じ名前があると、開始する前に止まる。
3. `npx specdojo exec run --project prj-0001 --register <PJR-ID> --worktree` を流す。
4. 成功すると、項目は `review` になり、`feature/frontend-test-upgrade` が早送りされる。完了条件を確かめて close すると、前後関係で待っている次の項目を流せる。close は上流の merge を待たない。

#### 守ること

- 項目を流している間は、`feature/frontend-test-upgrade` を checkout せず、手で commit もしない。`ff` は統合先が作業ブランチの祖先でないと止まる。
- `feature/frontend-test-upgrade` を rebase・強制 push しない（PR を squash で merge された場合の扱いは下記）。
- `dashboard/package.json` と `.github/workflows/**` は、agent が書き換えられない保護された設定である。書き換えが要る項目は `waiting` で止まるので、`npx specdojo exec handoff apply --register <PJR-ID>` を `--yes` なしで流し、差分と適用先を確かめてから当てる。

#### 上流への PR

区切りは次を目安にします。

| 区切り                                                                                                                          | PR に入る項目                                                  | 最後の commit | PR 用のブランチ                          |
| ------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------- | ------------- | ---------------------------------------- |
| 1. テストの基盤がそろったとき（PJR-1RJE の close の後）                                                                         | PJR-49V3・BZGG・1RJE                                           | `d3475d0`     | `feature/frontend-test-foundation`       |
| 2. ビルドの道具を上げ、Storybook を入れたとき（PJR-DFWV の close の後）                                                         | PJR-PP9D・DFWV                                                 | `218046f`     | `feature/frontend-vite8-storybook`       |
| 2.5. 区切り 3 の前に画面のテストを足したとき（6 件の close の後）                                                               | PJR-8307・NPC4・N0FE・R4TH・0P60・7KAY                         | `bdce692`     | `feature/frontend-ui-tests`              |
| 3. 依存の更新が終わったとき（PJR-BSXA の close の後）                                                                           | PJR-2CSW・0HYV・BSXA                                           | `31a88bc`     | `feature/frontend-react-chakra-upgrade`  |
| 4. a11y と人数の入力の不具合を直したとき（PJR-14RN の close の後）                                                              | PJR-4SM2・14RN・4NKN・S87T・FPAS・HHGF                         | `db5d5bb`     | `feature/frontend-a11y-person-num`       |
| 5. E2E を 3 つのブラウザーで流し、網羅率を測れるようにしたとき（PJR-1WNM・MS7F の close の後）                                  | PJR-1WNM・MS7F・YWDR                                           | `1736140`     | `feature/frontend-e2e-browsers-coverage` |
| 6. テストのレポートを自動で作れるようにしたとき（PJR-67TM・DT1Q・F70A・BPCC・DX50・SSBD・12HT・SYK3・7WPD・ZBG0 の close の後） | PJR-67TM・DT1Q・F70A・BPCC・DX50・SSBD・12HT・SYK3・7WPD・ZBG0 | `3caf23f`     | `feature/frontend-test-report`           |
| 6.5. 質問の流れと通しを固めたとき（9 件の close の後）                                                                          | PJR-93NG・C80M・XE4E・4K59・R2PW・TW7J・A06W・BHT7・8SES       | `99b889b`     | `feature/frontend-flow-tests`            |
| 6.5 の直し. 区切り 6.5 で見つかった不具合 2 件を直したとき（PJR-KZF3 の close の後）                                            | PJR-J6W1・W014・KZF3                                           | `19eb942`     | `feature/frontend-result-restart-fix`    |
| 6.6. バックエンドとの結合を確かめたとき（5 件の close の後）                                                                    | PJR-XBTJ・GJS0・8XWT・GMXA・HF29                               | `05b179f`     | `feature/frontend-backend-contract`      |

区切り 1 は PR #507 で merge 済み（2026-11-10、merge commit）。`d3475d0` は、その PR のレビューの間に積んだ直しである（`vite.config.ts` が Vitest を型だけ読み込み、Node.js 18 でも build できるようにした）。区切り 2 で設定を `vite.config.mts`（Vite 8、Node.js 20.19 以上が必要）に作り直すため、`feature/frontend-test-upgrade` には取り込まない。区切り 2 のブランチに `develop` を merge するときは、`vite.config.ts` の衝突を区切り 2 の側で解く。

区切り 2 は PR #509（2026-11-13 に提出）。PR を出す前に、`3f5eaaa` のあとに次を積んだ: `develop`（#505〜#507）の merge（`8f7884e`。`vite.config.mts` の衝突は区切り 2 の側を採った）、Netlify の設定の削除（`d5a1368`）、`build.target` を Vite 2.9 と同じにする直し（`938caa0`、PJR-FBVP）、更新の前の画面の期待値と比べるテスト・期待値・CI の `visual` の job・撮るスクリプト（`ef2f63c`・`3148deb`・`28c821e`・`218046f`、PJR-YVA9・7Q60）。区切り 3〜6 と統合のためのブランチには、区切り 2 が merge されたあとに `develop` を merge して取り込む。

区切り 2.5 は、区切り 3（React・Chakra UI などの更新）の前に、画面を描いて確かめるテストを足す区切りである（2026-11-14 に追加）。`develop`（区切り 2 の #509 の merge、`dbfa6ae`）から作り、項目は `--integration-branch openfisca-japan=feature/frontend-ui-tests` で流す。区切り 2.5 が merge されたら、区切り 3〜6 と統合のためのブランチに `develop` を merge し、足したテストが期待値を変えずに通ることを確かめる。

区切り 3 は、PR の前に `develop`（#510 まで）を merge し（`0c07398`）、区切り 2.5 のテストの lint の直し（`b339ec6`）と、Chakra UI 2.10 でトーストの `region` が消えたことに合わせた画面の構造の期待値の撮り直し（`31a88bc`）を積んだ。

区切り 4 は、PR の前に `develop`（#511 まで）を merge し（`2e635b8`。`questionTemplates.stories.tsx` の衝突は区切り 4 の側を採った）、人数の入力の直しで「失敗しなくなった」区切り 2.5 の `it.fails` 3 件を `it` に戻す commit（`4972ca4`）を積んだ。そのあと（2026-11-17、naoji の判断）、区切り 2.5 で見つかった不具合のうち PJR-4NKN（`18f58e4`）と PJR-S87T（`a4bf8c1`）を `--integration-branch openfisca-japan=feature/frontend-a11y-person-num` で流して直し、トップへ戻るリンクの名前に合わせて画面の構造の期待値を撮り直した（`eddd919`）。PR を出す前に（2026-11-20、naoji の判断）、PJR-FPAS も同じ指定で流して直した（`9b26fb6`）。PR は #512（2026-11-21 に提出・merge）。レビューで利島村の社会福祉協議会の Web サイトが示されたので、PJR-HHGF として設定した（`db5d5bb`）。

区切り 5 は、#512 の merge の前の準備として、区切り 4 の先端（`9b26fb6`）を merge した（`1975f54`、2026-11-21、naoji の判断）。PJR-HHGF の直しも merge した（`bfd0aa4`）。#512 の merge のあと、`develop` を merge し直して（`55dae4f`）確かめた。PR は #513（2026-11-21 に提出・merge）。レビューで、網羅率の説明を `docs/dev_note.md` に移した（PJR-YWDR、`1736140`）。区切り 2.5 の 6 件の網羅率は、このブランチで測ってそれぞれの個票に書いた。

区切り 6 は、#513 の merge のあと `develop` を merge し（`5adae63`）、区切り 2.5 のテストの分類（PJR-BPCC、`bcd50c0`）、テストで何を保証しているかのまとめ（PJR-DX50）、テストの一覧の CSV（PJR-SSBD、`04880fe`）、レポートのサマリー化と詳細の CSV（PJR-12HT、`7fc870b`）、定義の YAML のスキーマ（PJR-SYK3、`996db4a`）、テストの文書の改名と全体の入口（PJR-7WPD、`13f419f`）、テストを足すときに定義で直すことの手順（PJR-ZBG0、`62df2ad`）を積んだ（2026-11-22、naoji の判断で範囲を広げた）。runner が commit のタイトルに付けた `\_` は、push の前に naoji が直した。PR は #514（2026-11-23 に提出）。上流の CI の `make check-style` で見つかった flake8 の指摘 4 件を、`3caf23f` で直した。レビューを受けて、形の検査を `jsonschema` に任せ、devcontainer に YAML の拡張を足した（PJR-0WJH、`f504d17`。CI は通った）。テストを作る skill は区切り 6.5 に回した（PJR-A06W）。#514 は 2026-11-23 に merge された（`4b790d1`）。

区切り 6.5 は、区切り 6 のブランチを取り込み（`6951875`、`f504d17` を merge）、上流の `develop`（#514 の merge `4b790d1`）を取り込んだ（`33c827e`）。制度の一覧が更新されないことがあるかの調査（PJR-93NG、`99d7ee2`）、地震被災者支援のモードの E2E（PJR-C80M、`061dcc7`）、画面の操作だけで流れを確かめるテスト（PJR-XE4E、`9cee1fe`・`6570bf3`）、状態の機械の道すじのテスト（PJR-4K59、`e68b27a`）、レポートの遷移の数への道すじのテストの分（PJR-R2PW、`b49b17a`）、重なる 313 件の削除（PJR-TW7J、`5e1f6a2`）、テストを作る skill と手順の直し（PJR-A06W、`d4f9cf2`・`d571452`・`8571dd2`）、skill の確かめと書き足し（PJR-BHT7、`b86bf42`・`2a4b105`）を積んだ。消した 313 件を壊し方で確かめた結果（PJR-486Z）は、使い捨てのブランチにあり、PR の本文に書く。push の前に、`e3ea901` のタイトルを naoji が直したので、それより後の commit のハッシュが変わった（対応は PJR-1EB8）。PR は #517（2026-11-29 に提出）。レビューを受けて README の 1 文を直し（PJR-8SES、`99b889b`）、2026-12-02 に merge された（merge の commit `c08192c`）。

区切り 6.5 の直しは、区切り 6.5 で `it.fails` で残した不具合 2 件（結果の画面からブラウザーで戻ると答え直せない、結果のあとに同じモードを選ぶと前の結果が出る）の原因を調べ（PJR-J6W1・W014）、1 つの変更で直した（PJR-KZF3、`19eb942`）。区切り 6.6 とは別の PR にするため、上流の `develop`（#517 の merge `c08192c`）から作った。PR は #518（2026-12-05 に提出・merge、merge の commit `5966fdc`）。

区切り 6.6 は、契約テストと CI（PJR-XBTJ、`a2308ee`・`77bcb8e`）、モックの道具（PJR-GJS0、`f6e616b`）、モックの作り直し（PJR-8XWT、`2fc6f31`）と見た目の期待値の撮り直し（`b6c8d00`）を積み、#518 の merge を取り込んだ（`92c69f0`）あと、世帯の JSON と応答の仕様の照合と文書の表（PJR-GMXA、`64322c0`。3 回の実行を naoji が 1 つにまとめた）を積んだ。PR は #519（2026-12-05 に提出）。#519 のレビューを受けて、状態機械を通して答えを 1 つずつ差し替えた世帯の JSON の自動生成と、条件の表と質問の流れの照合を足し（PJR-HF29、`654eb1f`）、`conditions.ts` を役割ごとのファイルに分けた（同じく `05b179f`）。2026-12-12 に merge された（merge の commit `1952f3b`）。merge のときに受けた、手で決める `factors` を目立たせる提案は、テストの追加と依存の更新のあとに対応する（PJR-RP0R）。

1. 区切りの項目を close したら、区切りの最後の commit を指す **PR 用のブランチ**を作り、push する。`feature/frontend-test-upgrade` からは PR を出さない（理由は下記）。

   ```bash
   cd ../OpenFisca-Japan
   git log --oneline develop..feature/frontend-test-upgrade   # 区切りの最後の commit を確かめる
   git branch feature/frontend-test-foundation <区切りの最後の commit>
   git push -u origin feature/frontend-test-foundation
   ```

2. フォークから上流の `develop` へ PR を作る。commit メッセージの `Refs: prj-0001:<PJR-ID>` は消さない。PR の本文は、上流の `.github/PULL_REQUEST_TEMPLATE.md`（「Pull request前の確認」「概要」「動作確認」）に従って書き、`../OpenFisca-Japan/tmp/pr-<ブランチ名>.md` に置いて `--body-file` で渡す（`tmp/` は上流の `.gitignore` で無視される）。上流の文書と同じく、本文に登録簿の ID やリンクは書かない。

   ```bash
   gh pr create --repo project-inclusive/OpenFisca-Japan --base develop \
     --head naoji3x:feature/frontend-test-foundation \
     --body-file tmp/pr-feature-frontend-test-foundation.md
   ```

   出した PR の本文を直すときは、`gh pr edit` を使う。

   ```bash
   gh pr edit <番号> --repo project-inclusive/OpenFisca-Japan --body-file tmp/pr-<ブランチ名>.md
   ```

   `gh` 2.46.0（Debian のパッケージ）では、`gh pr edit` が廃止された Projects (classic) の情報を問い合わせて `GraphQL: Projects (classic) is being deprecated ...` で失敗した。今のコンテナは、`.devcontainer/Dockerfile` で GitHub CLI の公式の apt リポジトリから新しい `gh` を入れている（PJR-KRN8・PJR-8V4P）。古い `gh` で同じエラーが出たときは、REST API で書き換える（`gh api -X PATCH repos/project-inclusive/OpenFisca-Japan/pulls/<番号> -F body=@tmp/pr-<ブランチ名>.md`）。

3. 上流で merge されたら、手元の `develop` を `origin/develop`（フォークを上流と同期した後）に合わせる。
   - merge commit で取り込まれた場合は、そのまま `feature/frontend-test-upgrade` に次の項目を積んでよい。
   - squash で取り込まれた場合は、項目を流していないときに、PR の後に積んだ commit だけを新しい `develop` の上へ移す（`git rebase --onto develop <PR に入れた最後の commit> feature/frontend-test-upgrade`）。PR の後に何も積んでいなければ、`git branch -f feature/frontend-test-upgrade develop` で作り直す。

##### PR 用のブランチについて

PR 用のブランチの名前は、中身が分かるものにする（上の表の「PR 用のブランチ」の列）。区切りの PR を出したら、表の「最後の commit」と「PR 用のブランチ」を埋める。

- **PR を `feature/frontend-test-upgrade` から出さない理由**: 統合のためのブランチには、区切りの後も次の項目が積まれる。このブランチから PR を出すと、push のたびに次の区切りの commit まで PR に入ってしまう。区切りの commit を指す別のブランチなら、PR の範囲が固定される。
- **統合のためのブランチの名前を変えない理由**: `.specdojo/specdojo.config.json` の `integration_branch` が `feature/frontend-test-upgrade` を指し、流している run も成功するとこのブランチを早送りする。
- **前の区切りの PR が merge される前に、次の区切りの PR を出さない**: 次の区切りの PR に、前の区切りの commit も含まれてしまう。前の PR が merge されたら、手順 3 で手元の `develop` を合わせてから出す。
- **レビューで直しが要る場合**: PR 用のブランチに直しの commit を積んで push する。その commit は、項目を流していないときに `feature/frontend-test-upgrade` にも `git cherry-pick` で取り込む。

#### フロントエンド以外の項目

統合先は、run ごとに `--integration-branch` で上書きします。たとえば PJR-1W29（制度ドキュメントの単位の表示）は、先行の PJR-KS3C の作業ブランチの上に積みます。

```bash
npx specdojo exec run --project prj-0001 --register PJR-1W29 --worktree \
  --integration-branch openfisca-japan=feature/parameter-unit-metadata
```

上書きする統合先も、`../OpenFisca-Japan` にあるローカルのブランチである必要があります。リモートからは取ってきません。
