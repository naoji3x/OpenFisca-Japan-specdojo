---
specdojo:
  id: prj-0001:xer-pjr-gmxa-20261205t111351z-7e37a77d
  type: exec-result
  task_id: PJR-GMXA
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-GMXA/pjr-gmxa-20261205T111351Z-7e37a77d/plan.md
  started_at: "2026-12-05T11:13:52.018Z"
  completed_at: "2026-12-05T11:26:45.483Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 契約テストで、32 の組み合わせの世帯の JSON と応答を `/spec` の `SituationInput`・`SituationOutput` に照らすテストを追加した。照合の道具はモックの検査と共通にした。
- `住宅入居費` を送る 11 の組み合わせは strict の `xfail` とし、`raises` を既知の例外に限定した。これにより、型の誤り（真偽値など）を検出しつつ、直ったときに `xfail` の解除漏れも検出できる。
- 壊した世帯の JSON を使うテスト、レポートの「契約」の節と `contract.csv`、README、レポートの道具のテスト、`docs/test_note.md` も更新した。
- 契約テストは 254 件のうち 242 件が passed、12 件が xfailed（名前の照合 1、仕様の照合 11）。モックの検査 10 件と 5 件、dashboard の契約 37 件、レポート関連 72 件も通った。
- `make check-style` は sandbox の制約で実行できず `requires_human` とした。`住宅入居費` 自体の修正は今回の対象外である。

## 2. 変更ファイル

- `openfisca-japan:Makefile`: 契約テストの結果を `contract.results.json` に出力して、レポートの道具へ渡せるようにレシピを調整した。
- `openfisca-japan:docs/test_note.md`: 契約テストが世帯の JSON と応答を仕様に照らすこと、および件数の変化を反映した。本物のバックエンドの E2E の件数は 12 月 2 日時点のままと明記した。
- `openfisca-japan:tests/contract/calculate_mocks.py`: モックの検査と共通で使う、世帯の JSON・応答を仕様に照らす部分を整えた。
- `openfisca-japan:tests/contract/conftest.py`: 仕様の照合の結果を集めて JSON として書き出す仕組みを追加した。
- `openfisca-japan:tests/contract/test_calculate.py`: 32 の組み合わせの世帯の JSON と応答を仕様に照らすテストを追加した。既知の違反（`KNOWN_SPEC`）は strict の `xfail` とし、壊した世帯の JSON のテストも加えた。
- `openfisca-japan:tools/test_report/README.md`: レポートの「契約」の節と `contract.csv` の説明を追記した。
- `openfisca-japan:tools/test_report/report.py`: 契約の結果を読み、「世帯の JSON・応答が仕様に合わない」の件数を出す節と `contract.csv` の出力を追加した。
- `openfisca-japan:tools/test_report/test_report.py`: 契約の節・`contract.csv`・未分類 0 件・`docs/frontend_test_note.md` の再生成が変わらないことを確かめるテストを追加・更新した。

## 3. 申し送り

- `住宅入居費` を直したら、`tests/contract/test_calculate.py` の `KNOWN_SPEC` と `tests/contract/test_variable_names.py` の `KNOWN` から外す必要がある。
- `docs/frontend_test_note.md` の「API の形」に契約テストの仕様照合を書くかは、完了条件の対象外のため人間の判断に委ねる。
- `make check-style` は executor が流していない。レシピが `git config --local core.quotepath false` を流すうえ、中の `flake8`・`ruff check` も sandbox で実行の許可が下りなかった。統合のあとに orchestrator が openfisca-japan で `make check-style` を流す。
- `make test-contract`・`make check-calculate-mocks`・`make check-contract-households` は `make` の実行の許可が下りなかったため、レシピの中のコマンドを直接流して通った。統合のあとに `make` の形でも流すとよい。
- `docs/test_note.md` の本物のバックエンドで流す E2E の件数（30）は数え直していない（`npx playwright test --list` の実行の許可が下りなかった）。文書ではその件数だけ 12 月 2 日の時点と書いた。必要なら `cd dashboard && E2E_REAL_BACKEND=1 npx playwright test --list` で数え直す。
- `住宅入居費` そのものは直していない（完了条件 7）。直したら `tests/contract/test_calculate.py` の `KNOWN_SPEC` と `tests/contract/test_variable_names.py` の `KNOWN` から消す。
- `docs/frontend_test_note.md` の「API の形」は、契約テストが世帯の JSON・応答を仕様に照らすことに触れていない。完了条件はこの文書を対象にしないため変えていない。足すかは人間が決める。
- 適用外の検証: `npm run validate:history-links`（project の `package.json` に `validate:history-links` のスクリプトがない）
- 適用外の検証: `specdojo catalog validate`（`.specdojo/specdojo.config.json` の prj-0001 は `catalog_path` を設定していない）
- 人の確認が必要: `make check-style`（レシピが git の設定を書き換え、`flake8`・`ruff check` も sandbox で実行の許可が下りない。統合のあとに orchestrator が流す）

## 4. 進め方

個票の完了条件に沿い、モックの仕様検査と共通の照合の道具を契約テストに適用した。送る JSON・応答の両方を `SituationInput`・`SituationOutput` に照らし、既知の 11 世帯の `住宅入居費` の型違反は strict の `xfail` で固定した。レポートの道具と文書も合わせて更新し、実行できる検査は直接コマンドで確かめた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-GMXA` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                                | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | ------------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-GMXA` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/contract-households-openapi-spec` | merged | not applicable | `ba8cd508e92cd5bfd75c512b734fd68af12a6d6a` | 2026-12-05T11:26:57.065Z |

<!-- markdownlint-enable MD013 -->
