---
specdojo:
  id: prj-0001:pjr-xbtj-frontend-backend-contract-tests
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-03T03:24:39Z"
  due_on: "2026-12-10"
  completed_at: "2026-12-02T13:12:17Z"
  conclusion: 条件の表（32 行）・世帯の JSON・契約テスト（make test-contract）・変数の名前の照合・レポートの契約の段階を作った（feature/frontend-backend-contract の a2308ee）。住宅入居費の食い違いを 1 件見つけた
  depends_on:
    - PJR-67TM
  commit_type: test
---

# PJR-XBTJ フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る

## 1. 概要

フロントエンドが作る世帯の JSON を OpenFisca が計算できることを、条件の組み合わせごとにブラウザーなしで確かめる。モックの応答を本物から作り直す道具、変数の名前の照合、E2E を本物のバックエンドで流す切り替えを作る。

## 2. 入力

- naoji の判断（2026-11-03）: シナリオテストは作らない。フロントエンドとバックエンドの結合は、契約テストと、今の smoke の E2E を本物のバックエンドでも流せるようにすることで確かめる。条件の組み合わせは、ブラウザーを使わない契約テストの層で確かめる。
- 結合を 4 つの段に分けて考える。① 答え → 世帯の JSON（フロントエンドの単体テスト）、② 世帯の JSON → バックエンドが受け付けて計算する（この項目の契約テスト）、③ 計算 → 金額が正しい（バックエンドの YAML のテスト）、④ 応答 → 結果の画面（story と Browser Mode）。
- 今の E2E（4 ファイル・5 つの project・30 件（2026-12-02、`c08192c` で数えた））は、`page.route('**/calculate', …)` で `src/mocks/calculate/*.response.json` を返し、本物のバックエンドを呼ばない。CI もバックエンドを起動しない。
- `src/mocks/calculate/` に、`benefit-only`・`both`・`loan-only`・`none` の `*.request.json` と `*.response.json` の組がある。
- `src/hooks/calculate.ts` は、`VITE_BRANCH` が `production`・`branch` 以外のとき `http://localhost:50000` に送る。手元のバックエンドは `make serve-dev`（または `docker compose`）で 50000 番で起動する。
- OpenFisca-Core の `openfisca_web_api.app.create_app` で、サーバーを起動せずに Python の中から `/calculate` を呼べる。
- テストのレポート（`tools/test_report/` の `make test-report`）に契約テストの段階を足す。`feature/frontend-backend-contract`（上流の `develop` の #517 の merge `c08192c` から 2026-12-02 に切った）に積む。
- 仮想環境 `../OpenFisca-Japan/.venv` の editable install は `../OpenFisca-Japan` の作業ツリーを指す。exec の worktree で Python を流しても、worktree のバックエンドのコードではなく `../OpenFisca-Japan` のコードが import される。この項目ではバックエンドのコード（`openfisca_japan/`）を変えない。
- executor はネットワークに出られず、サンドボックスではブラウザーや preview・開発サーバーを起動できないことがある（`listen EPERM`）。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない（Python は標準ライブラリと、仮想環境にある PyYAML 6.0・pytest・OpenFisca-Core だけを使う）。
- 区切りの組み替え（2026-11-22、PJR-1EB8）で、この項目は区切り 6.6（区切り 6.5 の merge の後、区切り 7 の前）になった。naoji の判断（2026-12-02）で、モックを本物から作り直す道具・OpenAPI の仕様での検査・smoke を本物のバックエンドで流す切り替えを、別の todo（PJR-GJS0）に分けた。PJR-GJS0 はこの項目のあとに流す。

## 3. 完了条件

- **契約の入力**: 条件（世帯の型・人数・年齢・収入の帯・居住地・災害の状況・モードなど）の組み合わせの表を、プロダクトリポジトリに置く（形式と置き場所は executor が決める）。2 つの条件の組み合わせがどれも一度は出るように絞り（ペアワイズ）、絞り方と件数の理由を「5. 対応結果」に書く。
- **世帯の JSON を作る**: 表の各行から、フロントエンドの実際の変換のコード（`src/state/convert.ts` など）を通して、`/calculate` に送る世帯の JSON を作り、ファイルに残す（手で書かない）。作り直して差がないかを確かめる手段（`make check-docs` のような差分の確認）を用意する。
- **契約テスト**: 残した世帯の JSON をそれぞれ `create_app` の `/calculate` に送り、エラーにならず、フロントエンドが結果の画面で読む変数がすべて応答にあることを、pytest で確かめる。`make` の target（例: `make test-contract`）で流せるようにする。金額の正しさは確かめない（バックエンドの YAML のテストが担う）。
- **変数の名前の照合**: フロントエンドのコードが使う変数の名前（世帯の JSON の入力と、結果で読む変数）が、OpenFisca の制度の定義にあるかを機械的に確かめる。ないものがあれば失敗にする。
- **テストの全体の文書**: `docs/test_note.md`（全体の入口）の契約テストの節を、足した契約テストと照合に合わせて直す。何があるか・数（数え方と時点つき）・流し方と CI・残っていることを書き、予定や登録簿の ID は書かない。`docs/frontend_test_note.md` の「保証していないこと」の契約テストの記載も合わせて直す。
- **レポート**: `make test-report` のレポートに「契約」の段階を足し、条件の表の組み合わせのうちどれを通したかと、照合で見つかった変数の名前の食い違いを出す。今のレポートの、Markdown のサマリーと CSV の詳細の分け方に合わせる。
- pytest のテストと契約テストが通る。`make test`・`make check-syntax-errors`・`make check-style` が通る。`dashboard` で `npm run test`・`test:ui`・`build`・`lint`・`pretty:check` と、`npm run test:e2e`（モックを使う通常の 30 件）が通る。サンドボックスで流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。登録簿との対応は commit メッセージの `Refs:` 行だけで取る。
- 保護された設定（`.github/workflows/**` など）は書き換えない。CI で流す案があれば、変更案（差分）を「5. 対応結果」と報告の `handoff` に書く。反映は naoji の承認のもとで行う。

## 4. 作業内容

| No  | 作業                                       | 担当 | 状態 | メモ                                                                             |
| --- | ------------------------------------------ | ---- | ---- | -------------------------------------------------------------------------------- |
| 1   | 条件の表と、世帯の JSON を作る仕組みを作る | DEV  | done | `dashboard/contract/`（Vitest のファイルスナップショット）。32 の組み合わせ      |
| 2   | 契約テストと変数の名前の照合を作る         | DEV  | done | `tests/contract/`。204 件が通り、既知の食い違い 1 件を `xfail` で記録            |
| 3   | レポートに契約の段階を足す                 | DEV  | done | 「契約」の節と `contract.csv`・`variable_names.csv`                              |
| 4   | テストの全体の文書を直す                   | DEV  | done | `docs/test_note.md`・`docs/frontend_test_note.md`・`tools/test_report/README.md` |

## 5. 対応結果

プロダクトリポジトリ（`openfisca-japan`）に次を足した。上流の文書・コード・コメントに登録簿の ID は書いていない。バックエンドのコード（`openfisca_japan/`）と保護された設定（`.github/workflows/**`）は変えていない。

### 作ったもの

| 完了条件           | 置き場所                                                                                                                            | 内容                                                                                                                                                                                                                                                                                      |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 契約の入力         | `dashboard/contract/conditions.ts`・`dashboard/contract/cases.json`                                                                 | 8 つの条件（モード・世帯の型・人数・年齢・収入の帯・居住地・災害の状況・病気・障害）の水準と、起こりえない組み合わせの理由を定義し、ペアワイズで選んだ 32 行の表を JSON に書く                                                                                                            |
| 世帯の JSON を作る | `dashboard/contract/households/c01.json`〜`c32.json`・`dashboard/vitest.contract.config.mts`・`dashboard/contract/contract.test.ts` | 表の各行の回答を質問の状態機械に送り、結果の状態で `toOpenFiscaHousehold` を通して作る。Vitest の `toMatchFileSnapshot` で書き、`make contract-households`（`--update`）で作り直し、`make check-contract-households`（`CI=true`）で差を確かめる。表にない行のファイルの残りも失敗にする   |
| 契約テスト         | `tests/contract/test_calculate.py`・`tests/contract/conftest.py`・`make test-contract`                                              | `create_app` の `/calculate` に各世帯の JSON を送り、200 が返ること、同じ世帯員が返ること、値を null にして計算を頼んだ変数（結果の画面はこの中から読む）がすべて値つきで返ることを確かめる。金額は確かめない                                                                             |
| 変数の名前の照合   | `tests/contract/test_variable_names.py`・`dashboard/contract/variable_names.json`                                                   | `convert.ts` が書く名前（回答の代表をひとつずつ変えた変換から集める）と、結果の画面が `app_config.json` で読む名前の 171 件を、制度の定義の有無・entity・計算を頼んでいるか（該当制度はフロントエンドで計算する制度でもよい）で照合し、食い違えば失敗にする                               |
| レポート           | `tools/test_report/report.py`・`tools/test_report/test_report.py`・`tools/test_report/README.md`                                    | 集計の段階の表と項目の表に契約の行、「契約」の節（通した組み合わせの数と、食い違った名前の一覧）、注記 11、`contract.csv`（組み合わせ 1 つを 1 行）と `variable_names.csv`（名前 1 つを 1 行）を足した。結果は `make test-contract` が書く `tmp/test-report/contract.results.json` を読む |
| テストの全体の文書 | `docs/test_note.md`・`docs/frontend_test_note.md`                                                                                   | 契約テストの節を、何があるか・数（2026-12-02 の時点と数え方）・流し方と CI・残っていることに書き直し、「保証していないこと」の 2 と「API の形」の根拠を合わせた                                                                                                                           |

### 絞り方と件数の理由

- 水準の全組み合わせ（19,440）のうち、質問の流れで起こりうるものだけを候補にした。除いた組み合わせは 5 つの理由で `cases.json` の `起こりえない組み合わせ` に書いた（かんたん見積もりは年齢と親の人数を聞かない、災害の状況は地震被災者支援だけで聞く、病気・障害はくわしく見積もりだけで聞く、単身と夫婦は人数が「なし」）。
- 候補に一度でも出る 2 つの条件の水準の組は 305 ある。まだ出ていない組をもっとも多く含む候補を定義の順で先のものから選ぶことを、すべての組が出るまで繰り返した（同じ定義からはいつも同じ表になる）。
- 行の数は 32 である。2 つの条件の組で水準の組がもっとも多い世帯の型 × 災害の状況（20）より少なくはできない。貪欲法のため 20 には届かず、後ろの行（`c23`〜`c32`）は残った 1〜2 組を拾うために足した。全組み合わせより 3 桁少なく、契約テストは 5 秒ほどで流れる。

### 見つかった食い違い

- 貸付制度の `住宅入居費`: `convert.ts` は「家を借りたいですか？」の答え（true・false）をこの名前の値として送るため、OpenFisca の式で計算されず、送った値がそのまま返る。結果の画面（`loan.tsx`）はこの値を金額として読む。`test_variable_names.py` の `KNOWN` に理由つきで `xfail`（strict）として記録した。直ると失敗して知らせる。

### 検査

- 流した: `python -m pytest tests/contract --maxfail=0 --no-showlocals --contract-results tmp/test-report/contract.results.json`（204 件が通り、1 件が `xfail`）、`python -m pytest tools/make_docs tools/test_report`（72 件が通る）、契約の Vitest の作成と比較（37 件。値を書き換えると失敗し、`--update` で戻ることも確かめた）、`npx tsc -p contract/tsconfig.json`、dashboard の `npm run test`・`npm run test:ui`・`npm run build`・`npm run lint`・`npm run pretty:check`・`npm run test:e2e`（モックの 30 件）。
- サンドボックスで流せなかった（`make`・`flake8`・`ruff`・`openfisca`・Python のスクリプトの直接の実行は承認が要る）: `make test`・`make check-syntax-errors`・`make check-style`・`make test-report`・`make test-contract`・`make check-contract-households`。`make test-contract`・`make check-contract-households` は、同じコマンドを直接流して通った。

### 申し送り

- CI で流す案（保護された設定のため反映していない。naoji の承認のもとで反映する）:

```diff
--- a/.github/workflows/test_backend.yml
+++ b/.github/workflows/test_backend.yml
@@ jobs: test: steps:
       - name: Run backend tests
         run: make test
+      # フロントエンドが作った世帯の JSON を /calculate に送り、変数の名前を制度の定義と照合する
+      - name: Run contract tests
+        run: make test-contract
--- a/.github/workflows/test_frontend.yml
+++ b/.github/workflows/test_frontend.yml
@@ jobs: test: steps:
       - name: Unittest
         run: npm run test
         working-directory: ./dashboard
+      # 契約テストの入力（条件の表・世帯の JSON・変数の名前の一覧）がコードと同じかを確かめる
+      - name: Check contract inputs are up to date
+        run: make check-contract-households
```

- 文書の「CI で流れない」は、上の案を反映したら直す。
- naoji の承認（2026-12-02）のもとで、specdojo-orchestrator が上の案を反映し、テストの文書の CI の記載（「流し方と CI」と「CI で流れない」の項目）を直した（`feature/frontend-backend-contract` の `77bcb8e`）。workflow の YAML の読み込み、`python -m pytest tools/test_report tools/make_docs`（72 件）、`make check-docs`、`report.py --write-test-note` で生成の差がないことを確かめた。CI での実際の動きは、push のあとに確かめる。
- モックを本物から作り直す道具・OpenAPI の仕様での検査・smoke を本物のバックエンドで流す切り替えは、PJR-GJS0 で扱う。

### 検査（specdojo-orchestrator、統合のあと、2026-12-02）

プロダクトのリポジトリの `feature/frontend-backend-contract` の `a2308ee` で流した。

| 検査                                                                                                                            | 結果                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `make check-syntax-errors`・`make check-style`                                                                                  | 通った                                                                                                                                    |
| `make test-contract`                                                                                                            | 204 件が通り、1 件が `xfail`（`住宅入居費` の既知の食い違い）                                                                             |
| `make check-contract-households`                                                                                                | 差がなく通った                                                                                                                            |
| `make test`・`make check-docs`                                                                                                  | 1,829 件が通った。文書の検査も通った                                                                                                      |
| `python -m pytest tools/test_report tools/make_docs`                                                                            | 72 件が通った                                                                                                                             |
| `dashboard` の `npx tsc --noEmit`・`npx tsc -p contract/tsconfig.json`・`npm run lint`・`npm run pretty:check`・`npm run build` | 通った                                                                                                                                    |
| `dashboard` の `npm run test`・`npm run test:ui`・`npm run test:e2e`                                                            | 787 件、141 件と `it.fails` 2 件、30 件。どれも期待どおり                                                                                 |
| README の手順で結果と網羅率を取り `make test-report`                                                                            | 960 件がすべて通り、未分類 0 件、遷移 273 / 330（判定不能 0）。契約は組み合わせ 32 / 32 が成功、変数の名前 171 のうち食い違い 1（既知 1） |
| 上流に出す差分の登録簿の ID                                                                                                     | `c08192c` からの差分に含まれない                                                                                                          |

`住宅入居費` の食い違いは、`convert.ts` が「家を借りたいですか？」の選択（true・false）をそのまま `住宅入居費` の値として送っていることを、コードで確かめた。

## 6. 関連ドキュメント

- 関連: [[prj-0001:pjr-67tm-frontend-test-report|PJR-67TM]]（先に行う。レポートの道具を作る）
- 関連: [[prj-0001:pjr-7wpd-test-note-overview|PJR-7WPD]]（先に行う。全体の入口の `test_note.md` を置く）
