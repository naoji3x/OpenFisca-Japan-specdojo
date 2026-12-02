---
specdojo:
  id: prj-0001:pjr-gjs0-frontend-mock-regen-spec-real-smoke
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-12-02T11:37:07Z"
  due_on: "2026-12-10"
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

| No  | 作業                                                                                 | 担当 | 状態 | メモ |
| --- | ------------------------------------------------------------------------------------ | ---- | ---- | ---- |
| 1   | モックを本物から作り直す道具を作り、差を確かめる                                     | DEV  | open | -    |
| 2   | モックを OpenAPI の仕様で確かめる検査を作る（`jsonschema` を足す案は対応結果に書く） | DEV  | open | -    |
| 3   | smoke を本物のバックエンドで流す切り替えを作る                                       | DEV  | open | -    |
| 4   | レポートと、テストの全体の文書に足す                                                 | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
