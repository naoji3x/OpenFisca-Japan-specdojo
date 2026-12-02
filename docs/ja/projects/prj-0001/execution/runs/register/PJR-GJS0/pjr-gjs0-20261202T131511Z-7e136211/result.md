---
specdojo:
  id: prj-0001:xer-pjr-gjs0-20261202t131511z-7e136211
  type: exec-result
  task_id: PJR-GJS0
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-GJS0/pjr-gjs0-20261202T131511Z-7e136211/plan.md
  started_at: "2026-12-02T13:15:12.643Z"
  completed_at: "2026-12-02T13:35:54.828Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- モックを本物の OpenFisca から作り直す道具（`make calculate-mocks`・`make check-calculate-mocks`）、`/spec` の OpenAPI でモックを確かめる速い検査（`make check-calculate-mocks-spec`、8 ファイルとも適合）、E2E の smoke を本物のバックエンドで流す切り替え（`E2E_REAL_BACKEND=1`）を作った。
- 本物との差は `benefit-only`・`both`・`loan-only` にあった。モックは作り直さず、理由つきの既知の差として strict の `xfail` で記録した。作り直すかは naoji の判断を待つ。
- テスト報告に「契約」の節と `calculate_mocks.csv` を足し、テストの文書を更新した。
- 検証結果: 契約テストは 216 passed・4 xfailed、道具の pytest は 72 passed。dashboard の test・test:ui・build・lint・pretty:check と、モックを使う E2E 30 件も通った。
- `make test-contract`・`make test`・`make check-syntax-errors`・`make check-style` と、本物のバックエンドでの smoke は、サンドボックスで実行できず `requires_human` になった。

## 2. 変更ファイル

- `openfisca-japan:Makefile`: モックの作り直し（`calculate-mocks`）、本物との照合（`check-calculate-mocks`）、仕様での検査（`check-calculate-mocks-spec`）の target を追加した。
- `openfisca-japan:dashboard/e2e/DetailedCalculation.spec.ts`: `E2E_REAL_BACKEND=1` のとき `/calculate` のモックを使わず本物のバックエンドを呼ぶようにした。
- `openfisca-japan:dashboard/e2e/DisasterCalculation.spec.ts`: `E2E_REAL_BACKEND=1` のとき本物のバックエンドを呼ぶ切り替えに対応した。
- `openfisca-japan:dashboard/e2e/SimpleCalculation.spec.ts`: `E2E_REAL_BACKEND=1` のとき本物のバックエンドを呼ぶ切り替えに対応した。
- `openfisca-japan:dashboard/e2e/helpers.ts`: モックの差し込みを本物のバックエンドの切り替えで外せるようにする共通処理を足した。
- `openfisca-japan:docs/dev_note.md`: モックの作り直し、仕様での検査、本物での smoke の手順を追記した。
- `openfisca-japan:docs/frontend_test_note.md`: E2E を本物のバックエンドで流す切り替えとモックの位置づけを追記した。
- `openfisca-japan:docs/test_note.md`: 契約テストに、モックの仕様での検査と本物との比べを加えたことを追記した。
- `openfisca-japan:tests/contract/conftest.py`: 新しいモック検査の契約テストが使う共通の設定を追加・調整した。
- `openfisca-japan:tools/test_report/README.md`: レポートの「契約」の節と `calculate_mocks.csv` の説明を更新した。
- `openfisca-japan:tools/test_report/report.py`: レポートにモック検査の結果（`calculate_mocks.csv`）を出す処理を足した。
- `openfisca-japan:tools/test_report/test_report.py`: レポートの変更に合わせて、道具のテストを追加・更新した。
- `openfisca-japan:tests/contract/calculate_mocks.py`: `create_app` を使い、本物の `/calculate` からモックを作る・比べる共通のコードを新規に作った。
- `openfisca-japan:tests/contract/test_calculate_mocks_real.py`: モックと本物の応答を比べるテストを新規に作った。既知の差は `KNOWN` に strict の `xfail` で記録した。
- `openfisca-japan:tests/contract/test_calculate_mocks_spec.py`: `/spec` の OpenAPI でモックの request・response を `jsonschema` で確かめるテストを新規に作った。

## 3. 申し送り

- `benefit-only`・`both`・`loan-only` のモックを作り直す場合は、`make calculate-mocks` を流したあとで `KNOWN` から該当を消す。E2E の期待値、story・Browser Mode の金額、見た目の比較の期待値も直す。
- `jsonschema` は既に `setup.py` の `extras_require["dev"]` にあるため、`setup.py` は変えていない。PR の本文には、仕様の検査が `dev` の `jsonschema` を使うことを目立つように書く。
- `make test`・`make check-syntax-errors`・`make check-style`・`make test-contract` は統合のあとに orchestrator が流す。
- CI で本物の smoke を流す案は `.github/workflows/test_frontend.yml` への `real-backend-smoke` ジョブの追加で、反映しておらず naoji の承認が要る。
- 個票は `feature/frontend-backend-contract` に積むとしているが、`integration_branch` は `feature/frontend-test-upgrade` である。統合先を runner か naoji が確かめる。
- モックを作り直すかは naoji の判断を待つ。今は `benefit-only`・`both`・`loan-only` の金額が本物と違い（例: `loan-only` の `緊急小口資金` はモック 200000、本物 100000）、`tests/contract/test_calculate_mocks_real.py` の `KNOWN` に strict の `xfail` で記録した。作り直すなら `make calculate-mocks` のあとで `KNOWN` から消し、E2E（`expectLoanResult` の `~15 万円/月`・`~20 万円` と `児童扶養手当 1~4.5 万円/月`）、story・Browser Mode の金額、見た目の比較の期待値（`e2e/visual/docker.sh`）を直す。
- `jsonschema &gt;= 4.0.0, &lt; 5.0.0` は `viewpoints.yaml` の検査のために、もう `setup.py` の `extras_require["dev"]` にある。仮想環境にも 4.26.0 がある。そのため `setup.py` は変えておらず、きれいな環境での `make install` の確かめも要らない。PR の本文には、モックの仕様の検査が `dev` の `jsonschema` を使うことを目立つように書く。
- 統合のあとに orchestrator が流すもの: `make test`、`make check-syntax-errors`、`make check-style`、`make test-contract`。サンドボックスでは `make`・`openfisca`・`flake8`・`ruff` に承認が要った。代わりに `make test-contract` と同じ pytest のコマンドを流し、変えた Python のファイルを pytest の中から flake8 の API と compileall に通して確かめた。バックエンドのコード（`openfisca_japan/`）は変えていない。
- 統合のあとに本物のバックエンドで smoke を流す: 1 つめの端末で `make serve-local`（または `make serve-dev`・`docker compose up -d openfisca`）を起動する。2 つめの端末で `cd dashboard && npm run build && E2E_REAL_BACKEND=1 npm run test:e2e` を流す。30 件が通ることを確かめる。
- CI の案（反映していない。naoji の承認が要る）: 仕様の検査と本物との比べは `make test-contract` の中にあり、今の `.github/workflows/test_backend.yml` で流れるので変更は要らない。本物での smoke を CI でも流すなら、`.github/workflows/test_frontend.yml` に `real-backend-smoke` ジョブを足す。手順は次の順にする: `actions/checkout@v4` → `actions/setup-python@v5`（3.11）→ `make install` → `make serve-local &` → `actions/setup-node@v3`（26.4.0）→ `npm ci`（`working-directory: ./dashboard`）→ `npx playwright install --with-deps chromium` → `npm run build` → `curl --retry 30 --retry-connrefused --retry-delay 2 -fsS http://localhost:50000/spec` → `E2E_REAL_BACKEND=1 npx playwright test --project chromium`。
- 仕様で確かめられない点: 期間の書き方（`ETERNITY`・日付・月）が変数の定義と合うか、値の範囲、役割（`親一覧` など）に書いた世帯員がいるか。仕様は null の値を許さないため、送るもの（`*.request.json`）を確かめるときだけ、変数の値に null を足して照らす。
- 個票は `feature/frontend-backend-contract` に積むと書いているが、`.specdojo/specdojo.config.json` の `integration_branch` は `feature/frontend-test-upgrade` である。どちらに統合するかを runner か naoji が確かめる。
- 適用外の検証: `npm run validate:history-links`（プロジェクトリポジトリの package.json に `validate:history-links` の script がない）
- 適用外の検証: `specdojo catalog validate`（`.specdojo/specdojo.config.json` の prj-0001 に `catalog_path` が設定されていない）
- 適用外の検証: `npm run validate:schema:file`（package.json に `validate:schema:file` がなく、変えた `*.yaml`・`*.yml` もない）
- 人の確認が必要: `make test-contract`（サンドボックスで `make` に承認が要る。同じ pytest のコマンドは通った。統合のあとに orchestrator が流す）
- 人の確認が必要: `make test`（サンドボックスで `make`・`openfisca test` に承認が要る。バックエンドのコードは変えていない。統合のあとに orchestrator が流す）
- 人の確認が必要: `make check-syntax-errors`（サンドボックスで `make` に承認が要る。変えた Python と `tests/` は pytest の中の compileall で通った）
- 人の確認が必要: `make check-style`（サンドボックスで `make`・`flake8`・`ruff` に承認が要る。変えた Python のファイルは pytest の中の flake8 の API でエラー 0。`ruff` の TID・COM の規則は目で確かめた）
- 人の確認が必要: `E2E_REAL_BACKEND=1 npm run test:e2e`（サンドボックスでバックエンド（`make serve-local`）を起動できない。統合のあとに orchestrator が、50000 番にバックエンドを起動してから流す）

## 4. 進め方

個票と plan に沿い、`create_app` でサーバーを起動せずに `/calculate` と `/spec` を使う方式でモックの作り直し・OpenAPI での検査・本物との比べを `tests/contract/` に実装した。E2E は環境変数で本物のバックエンドへ切り替える。バックエンドのコード（`openfisca_japan/`）は変えていない。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-GJS0` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                                   | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | --------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-GJS0` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/frontend-mock-regen-spec-real-smoke` | merged | not applicable | `f6e616b101a607bf5be60e177bd27b01b661e1b4` | 2026-12-02T13:36:05.136Z |

<!-- markdownlint-enable MD013 -->
