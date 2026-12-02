---
specdojo:
  id: prj-0001:pjr-gjs0-frontend-mock-regen-spec-real-smoke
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
  registered_at: "2026-12-02T11:37:07Z"
  due_on: "2026-12-10"
  completed_at: "2026-12-02T14:16:48Z"
  conclusion: モックを本物から作り直す道具・モックの仕様での検査・smoke を本物のバックエンドで流す切り替えを作った（feature/frontend-backend-contract の f6e616b）。モックと本物の差 3 組は既知として記録した
  derived_from:
    - PJR-XBTJ
  depends_on:
    - PJR-XBTJ
  commit_type: test
---

# PJR-GJS0 モックを本物のバックエンドから作り直す道具と、仕様での検査と、smoke を本物で流す切り替えを作る

## 1. 概要

計算の API のモックを OpenFisca から作り直す道具、モックを OpenAPI の仕様で確かめる検査、E2E の smoke を本物のバックエンドで流す切り替えを作る（PJR-XBTJ から分けた）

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
- naoji の判断（2026-11-22）: モックが正しいかを、OpenAPI の仕様でも確かめる観点を入れる。
- OpenFisca の Web API は `/spec` で OpenAPI の仕様を返す（specdojo-orchestrator が 2026-11-22 に `../OpenFisca-Japan/.venv` の openfisca-core 41.5.7 で確かめた。`openfisca_web_api/app.py` の `/spec`、`openfisca_web_api/loader/spec.py` の `build_openAPI_specification`）。`/calculate` の `requestBody` は `#/components/schemas/SituationInput`、応答は `SituationOutput` を参照し、どちらも制度の定義（`tax_benefit_system`）から作られる。entity ごと（世帯・人など）のスキーマも `components/schemas` に入る。`create_app` を使えば、サーバーを立てずに `/spec` を取れる。
- 今の Python の環境に `jsonschema` は入っていない。naoji の判断（2026-11-22、案 A）: この項目で `jsonschema` を `setup.py` の `extras_require["dev"]` に足し、PR の本文で目立つように説明する（上流に先に相談はしない）。specdojo-orchestrator の調べ（2026-11-22）: 4.26.0、MIT、Python 3.10 以上。依存は `attrs`（今の環境に 26.1.0 がある）・`jsonschema-specifications`・`referencing`・`rpds-py`（主な OS の wheel がある）。`install_requires` には入れないので、本番の API サーバーには入らない。`requirements.txt` は Makefile・CI・Dockerfile のどれからも使われていない。`make install` は `--use-deprecated=legacy-resolver` で入れるため、足したあとに、きれいな環境で `make install`・`make test` を流し、ほかの依存の版が入れ替わっていないかを確かめる。
- 区切りの組み替え（2026-11-22、PJR-1EB8）で区切り 6.6 になった項目 PJR-XBTJ から、naoji の判断（2026-12-02）で、モックを本物から作り直す道具・OpenAPI の仕様での検査・smoke を本物のバックエンドで流す切り替えを分けた。条件の表・世帯の JSON・契約テスト・変数の名前の照合・レポートの「契約」の段階は PJR-XBTJ で作り、この項目はそのあとに流す。PJR-XBTJ が足した make の target・文書・レポートの形を引き継ぎ、壊さない。

## 3. 完了条件

- **モックを本物から作り直す**: `src/mocks/calculate/*.request.json` を `create_app` の `/calculate` に送って `*.response.json` を作り直す道具を作る。今のモックとの差があれば知らせる（差がある場合は、作り直すかどうかを「5. 対応結果」に書き、作り直したら story・Browser Mode・E2E が通ることを確かめる）。
- **モックを OpenAPI の仕様で確かめる**: `create_app` の `/spec` から仕様を取り、`src/mocks/calculate/*.request.json` が `SituationInput` に、`*.response.json` が `SituationOutput` に合うことを確かめる。合わないもの（知らない変数・entity・型の誤りなど）は、場所つきで失敗にする。E2E と見た目の比較が使う固定の応答（`page.route` で返す JSON）と、MSW の handler が返す JSON も対象にする。検査には `jsonschema` を使う（`setup.py` の `dev` に足す。`setup.py` の変更の案は対応結果に書き、反映は naoji の承認のもとで行う）。足したあとに、きれいな環境で `make install`・`make test` が通り、ほかの依存の版が入れ替わっていないことを確かめる。仕様で確かめられない点（期間の書き方、値の範囲など）は対応結果に書く。本物から作り直す確かめとは別に、仕様だけで流せる速い検査にする。
- **smoke を本物で流す切り替え**: 環境変数（名前は executor が決める）を指定したときだけ、E2E が `/calculate` を横取りせず本物のバックエンドへ送るようにする。そのときは金額を確かめず、結果の画面が出て、制度が 1 つ以上表示されることを確かめる。指定しないときの動きと件数（30 件）は変えない。流し方を `dashboard/e2e/` か `tools/test_report/README.md` に書く。
- **テストの全体の文書**: `docs/test_note.md`（全体の入口）の契約テストの節に、モックを本物から作り直す道具・モックの仕様での検査・smoke を本物で流す切り替えを足す。何があるか・数（数え方と時点つき）・流し方と CI・残っていることを書き、予定や登録簿の ID は書かない。`docs/frontend_test_note.md` の「保証していないこと」の記載も合わせて直す。
- **レポート**: `make test-report` のレポートの「契約」の段階に、モックと本物の差と、仕様での検査の結果を足す。
- pytest のテストと契約テストが通る。`make test`・`make check-syntax-errors`・`make check-style` が通る。`dashboard` で `npm run test`・`test:ui`・`build`・`lint`・`pretty:check` と、`npm run test:e2e`（モックを使う通常の 30 件）が通る。本物のバックエンドでの smoke は `requires_human` としてよく、統合のあとに orchestrator が流す。
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。登録簿との対応は commit メッセージの `Refs:` 行だけで取る。
- 保護された設定（`.github/workflows/**` など）は書き換えない。CI で流す案があれば、変更案（差分）を「5. 対応結果」と報告の `handoff` に書く。反映は naoji の承認のもとで行う。

## 4. 作業内容

| No  | 作業                                                                                 | 担当 | 状態 | メモ                                                                                                                                       |
| --- | ------------------------------------------------------------------------------------ | ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | モックを本物から作り直す道具を作り、差を確かめる                                     | DEV  | done | `make calculate-mocks`・`make check-calculate-mocks`。差は 3 組にあり、作り直さずに既知の差として記録した（対応結果 1）                    |
| 2   | モックを OpenAPI の仕様で確かめる検査を作る（`jsonschema` を足す案は対応結果に書く） | DEV  | done | `make check-calculate-mocks-spec`。8 ファイルとも合う。`jsonschema` は `setup.py` の `dev` に既にあり、変えていない（対応結果 2）          |
| 3   | smoke を本物のバックエンドで流す切り替えを作る                                       | DEV  | done | `E2E_REAL_BACKEND=1`。モックの 30 件は通った。本物での実行は統合のあとに orchestrator が流す（対応結果 3）                                 |
| 4   | レポートと、テストの全体の文書に足す                                                 | DEV  | done | 「契約」の節と `calculate_mocks.csv`、`docs/test_note.md`・`docs/frontend_test_note.md`・`docs/dev_note.md`・`tools/test_report/README.md` |

## 5. 対応結果

変えたのは `openfisca-japan` の作業ツリーのファイルだけである。バックエンドのコード（`openfisca_japan/`）、`setup.py`、`.github/workflows/**` は変えていない。数はどれも 2026-12-02 の時点のもので、契約テストは executor の worktree で `python -m pytest tests/contract` を流して数えた（import されるのは `../OpenFisca-Japan` の `openfisca_japan`）。

1. **モックを本物から作り直す道具**（`tests/contract/calculate_mocks.py`・`tests/contract/test_calculate_mocks_real.py`）: `*.request.json` を `create_app` の `/calculate` に送り、結果と `*.response.json` の差を `世帯一覧 > 世帯1 > 変数 > 期間: モックは …、本物は …` の形で出す。`make check-calculate-mocks` は比べるだけ、`make calculate-mocks`（`--update-calculate-mocks`）は書き直す。書き出す形は prettier と同じにした（今の 8 ファイルを読み書きしても同じバイト列になることを確かめた）。差は次の 3 組にある。`none` は本物と同じである。
   - `benefit-only`: `児童扶養手当_最小` 10000 → 本物 11010、`児童扶養手当_最大` 45000 → 46680。
   - `both`: `児童扶養手当_最小` 10000 → 46690、`児童扶養手当_最大` 45000 → 46690、`生活支援費` 150000 → 200000、`緊急小口資金` 200000 → 100000。
   - `loan-only`: `緊急小口資金` 200000 → 100000。
   - **作り直すかの判断: 作り直さない。** モックは `calculateFixtures.ts` と `docs/dev_note.md` で「表示のための手作りのデータ」としており、作り直すと E2E（`expectLoanResult` の `~15 万円/月`・`~20 万円`、`児童扶養手当 1~4.5 万円/月`）、story・Browser Mode の金額、見た目の比較の期待値（Docker の中でしか撮り直せない）が変わる。そのため 3 組を `KNOWN` に理由つきの `xfail`（strict）で記録し、`make test-contract` は通るようにした。差がなくなると失敗して知らせる。
2. **モックの仕様での検査**（`tests/contract/test_calculate_mocks_spec.py`）: `/spec` の `SituationInput`・`SituationOutput` を `jsonschema` 4.26.0 の `Draft7Validator` で使い、`$ref` は仕様の `components` で解く。MSW の handler（`handlers.ts`）も、E2E と見た目の比較の `page.route` も、`src/mocks/calculate/*.response.json` を import して返すため、この 8 ファイルを確かめれば全部の固定の応答を確かめたことになる（ほかに固定の JSON を返すところはないことを `grep` で確かめた。HTTP 500 の本文 `Calculation failed` は JSON ではない）。壊したモックで、知らない変数・entity、型と選択肢の誤り、返すものの null を場所つきで見つけることもテストにした。
   - **`jsonschema` と `setup.py`**: `jsonschema >= 4.0.0, < 5.0.0` は、`viewpoints.yaml` の形を確かめるために、もう `setup.py` の `extras_require["dev"]` に入っており、仮想環境にも 4.26.0（`referencing` 0.37.0・`attrs` 26.1.0）が入っている。そのため `setup.py` は変えておらず、依存の版が入れ替わるかを、きれいな環境の `make install` で確かめる必要もない。PR の本文では、仕様の検査が `dev` の `jsonschema` を使うことを書く。
   - **仕様で確かめられない点**: `/spec` の entity のスキーマは変数ごとに値の型と選択肢だけを書くため、期間の書き方（`ETERNITY`・日付・月）が変数の定義の期間と合うか、値の範囲、役割（`親一覧` など）に書いた世帯員がいるかは確かめられない。仕様は計算を頼む null の値も許さないため、送るもの（`*.request.json`）を確かめるときだけ、変数の値に null を足して照らす（返すものは null を許さない）。
3. **smoke を本物で流す切り替え**（`dashboard/e2e/helpers.ts` と 3 つの spec）: `E2E_REAL_BACKEND=1` のときだけ `page.route` を付けず、組み立てたアプリの送り先（`VITE_BRANCH` を指定しないビルドでは `http://localhost:50000`）へ送る。このときは金額の確かめを飛ばし、`/result` に移り、`見積もり結果` と金額のボタン（`万円` を含むボタン）が 1 つ以上出ることを確かめる。送った世帯の JSON の確かめと地震被災者支援のモードの表示の確かめは残す。指定しないときは今までどおりで、`npx playwright test --list` は 30 件のまま変わらない。`create_app` は `Origin` に応じて `Access-Control-Allow-Origin` を返すことを確かめた。流し方は `tools/test_report/README.md` の「E2E の smoke を本物のバックエンドで流す」に書いた。
4. **レポートと文書**: `make test-report` の「契約」の節に、モックの仕様・モックと本物の 2 行の表、結論の文、場所と値つきの「モックと仕様・本物の差」の一覧を足し、集計の「契約」の行と段階の件数にモックを含めた。新しい CSV は `calculate_mocks.csv` である（列: モック・確かめ・結果・理由・詳細）。`tests/contract/conftest.py` は、モックのファイル名と組の名前ごとの結果と `詳細` を `contract.results.json` に書き、pytest の終わりに差を場所つきで出す。`docs/test_note.md` の契約テストの節（何があるか・数と数え方・流し方と CI・残っていること）、フロントエンドの節、`docs/frontend_test_note.md` の「保証していないこと」、`docs/dev_note.md` の「計算 API の固定データと再記録」（curl の手順を make の target に置き換えた）を直した。上流の文書とコードに登録簿の ID は書いていない。
5. **CI の案（反映していない。naoji の承認が要る）**: 仕様の検査と本物との比べは `make test-contract` の中にあり、今の `.github/workflows/test_backend.yml` の `test` ジョブで流れる（`make build` が `[dev]` を入れるため `jsonschema` もある）ので、変更は要らない。本物のバックエンドでの smoke を CI で流すなら、`.github/workflows/test_frontend.yml` に次のジョブを足す案がある。
   - 差分の案: `jobs:` に `real-backend-smoke:`（`runs-on: ubuntu-latest`）を足し、手順を `actions/checkout@v4` → `actions/setup-python@v5`（`python-version: "3.11"`）→ `make install` → `make serve-local &`（バックグラウンド）→ `actions/setup-node@v3`（`node-version: 26.4.0`）→ `npm ci`（`working-directory: ./dashboard`）→ `npx playwright install --with-deps chromium` → `npm run build` → `curl --retry 30 --retry-connrefused --retry-delay 2 -fsS http://localhost:50000/spec > /dev/null` → `E2E_REAL_BACKEND=1 npx playwright test --project chromium` の順にする。所要時間を抑えるため project は `chromium` だけにする案である。

残っていること:

- 本物のバックエンドでの smoke（`E2E_REAL_BACKEND=1 npm run test:e2e`）は、サンドボックスでバックエンドを起動できない（`make`・`openfisca serve` は承認が要る）ため流していない。統合のあとに orchestrator が流す。
- `make test`・`make check-syntax-errors`・`make check-style` は、サンドボックスで `make`・`openfisca`・`flake8`・`ruff` を流すのに承認が要るため、正式には流せていない。代わりに、変えた Python のファイルを `python -m pytest` の中から flake8 の API と `compileall` に通して、エラーがないことを確かめた。バックエンドのコードは変えていない。
- モックを作り直すかは、naoji が表示の期待値と合わせて決める。作り直すときは `make calculate-mocks` のあと、`KNOWN` から消し、E2E・story・Browser Mode と見た目の比較の期待値を直す。

### 検査（specdojo-orchestrator、統合のあと、2026-12-02）

プロダクトのリポジトリの `feature/frontend-backend-contract` の `f6e616b` で流した。

| 検査                                                                                       | 結果                                                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `make check-syntax-errors`・`make check-style`・`make check-docs`                          | 通った                                                                                                                                                                                                                                |
| `make test`                                                                                | 1,829 件が通った                                                                                                                                                                                                                      |
| `make test-contract`                                                                       | 216 件が通り、4 件が `xfail`（`住宅入居費` の食い違い 1 と、モックと本物の差 3）                                                                                                                                                      |
| `make check-contract-households`                                                           | 37 件が通り、差がなかった                                                                                                                                                                                                             |
| `make check-calculate-mocks`                                                               | 2 件が通り、3 件が `xfail`                                                                                                                                                                                                            |
| `python -m pytest tools/test_report tools/make_docs`                                       | 72 件が通った                                                                                                                                                                                                                         |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run build` | 通った                                                                                                                                                                                                                                |
| `dashboard` の `npm run test`・`npm run test:ui`・`npm run test:e2e`                       | 787 件、141 件と `it.fails` 2 件、30 件（モックを使う通常の流し方）。どれも期待どおり                                                                                                                                                 |
| 本物のバックエンドでの smoke                                                               | `make serve-local` で 50000 番にバックエンドを起動し、`E2E_REAL_BACKEND=1 npx playwright test` で 30 件が通った。バックエンドを止めて同じ流し方でかんたん見積もりを流すと、結果の画面へ移れずに失敗し、本物へ送っていることを確かめた |
| README の手順で結果と網羅率を取り `make test-report`                                       | 960 件がすべて通り、未分類 0 件、遷移 273 / 330（判定不能 0）。契約は組み合わせ 32 / 32 が成功、名前の食い違い 1（既知 1）、モックが仕様に合わない 0 / 8、モックと本物の差 3（既知 3）/ 4                                             |

## 6. 関連ドキュメント

- [[prj-0001:pjr-xbtj-frontend-backend-contract-tests|PJR-XBTJ フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る]]（分けた元。条件の表・世帯の JSON・契約テスト・レポートの「契約」の節を作った）
- 影響先（`openfisca-japan`）: `tests/contract/`・`tools/test_report/`・`dashboard/e2e/`・`docs/test_note.md`・`docs/frontend_test_note.md`・`docs/dev_note.md`・`Makefile`
