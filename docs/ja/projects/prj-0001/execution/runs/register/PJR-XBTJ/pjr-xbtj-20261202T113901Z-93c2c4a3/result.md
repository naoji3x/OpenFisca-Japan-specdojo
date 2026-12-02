---
specdojo:
  id: prj-0001:xer-pjr-xbtj-20261202t113901z-93c2c4a3
  type: exec-result
  task_id: PJR-XBTJ
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-XBTJ/pjr-xbtj-20261202T113901Z-93c2c4a3/plan.md
  started_at: "2026-12-02T11:39:02.100Z"
  completed_at: "2026-12-02T12:05:53.029Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- フロントエンドが作る世帯の JSON を、ブラウザーなしで OpenFisca の `/calculate` に通す契約テストの層を `openfisca-japan` に追加した。条件は 2 条件ずつの組み合わせ表（32 行。2 条件の組 305 通りをすべて含み、下限は 20）で選んだ。世帯の JSON は実際の状態機械と `convert.ts` から作り、差分を検査する。
- `create_app` で `/calculate` をサーバーなしに呼ぶ pytest と、171 個の変数名を OpenFisca と照合するテストを追加した。`make test-report` に契約の段階と `contract.csv`・`variable_names.csv` を足し、関連文書を書き直した。
- 照合で実際の不整合が 1 件見つかった。「家を借りたいですか？」の真偽の答えが `世帯一覧.世帯1.住宅入居費` として送られるため、OpenFisca は 住宅入居費 を計算しない。strict xfail として記録した。
- executor の直接実行は通った。契約 pytest は 204 passed と 1 xfailed、レポート pytest は 72 passed、契約 vitest は 37 passed、dashboard の test・test:ui・build・lint・pretty:check・test:e2e（30 件）も通った。make の各ターゲットとバックエンド YAML テスト、flake8・ruff はサンドボックスの承認が要るため `requires_human` のまま残る。

## 2. 変更ファイル

- `openfisca-japan:Makefile`: 契約テスト用に `test-contract`、`check-contract-households`、`contract-households` のターゲットを追加した。
- `openfisca-japan:docs/frontend_test_note.md`: フロントエンドの契約テストの層と、世帯 JSON の再生成手順を書き足した。
- `openfisca-japan:docs/test_note.md`: 結合を 4 つの段に分ける考え方と契約テストの位置づけを書いた。CI で流れない旨も記した。
- `openfisca-japan:tools/test_report/README.md`: レポートに加わった契約の段階と出力ファイルを説明した。
- `openfisca-japan:tools/test_report/report.py`: 契約テストの結果を読み、「契約」セクションと `contract.csv`・`variable_names.csv` を出力するようにした。
- `openfisca-japan:tools/test_report/test_report.py`: 契約の段階を扱う新しいレポートのテストを追加した。
- `openfisca-japan:dashboard/contract/cases.json`: 2 条件ずつの組み合わせ表で選んだ 32 件の条件の定義。
- `openfisca-japan:dashboard/contract/conditions.ts`: 条件の選択肢と、組み合わせ表を作る貪欲法のロジック。
- `openfisca-japan:dashboard/contract/contract.test.ts`: 状態機械と `convert.ts` から世帯 JSON を作り、保存済みファイルとの差分を検査する vitest。
- `openfisca-japan:dashboard/contract/households/c01.json`: 契約テスト用の世帯 JSON（ケース c01）。
- `openfisca-japan:dashboard/contract/households/c02.json`: 契約テスト用の世帯 JSON（ケース c02）。
- `openfisca-japan:dashboard/contract/households/c03.json`: 契約テスト用の世帯 JSON（ケース c03）。
- `openfisca-japan:dashboard/contract/households/c04.json`: 契約テスト用の世帯 JSON（ケース c04）。
- `openfisca-japan:dashboard/contract/households/c05.json`: 契約テスト用の世帯 JSON（ケース c05）。
- `openfisca-japan:dashboard/contract/households/c06.json`: 契約テスト用の世帯 JSON（ケース c06）。
- `openfisca-japan:dashboard/contract/households/c07.json`: 契約テスト用の世帯 JSON（ケース c07）。
- `openfisca-japan:dashboard/contract/households/c08.json`: 契約テスト用の世帯 JSON（ケース c08）。
- `openfisca-japan:dashboard/contract/households/c09.json`: 契約テスト用の世帯 JSON（ケース c09）。
- `openfisca-japan:dashboard/contract/households/c10.json`: 契約テスト用の世帯 JSON（ケース c10）。
- `openfisca-japan:dashboard/contract/households/c11.json`: 契約テスト用の世帯 JSON（ケース c11）。
- `openfisca-japan:dashboard/contract/households/c12.json`: 契約テスト用の世帯 JSON（ケース c12）。
- `openfisca-japan:dashboard/contract/households/c13.json`: 契約テスト用の世帯 JSON（ケース c13）。
- `openfisca-japan:dashboard/contract/households/c14.json`: 契約テスト用の世帯 JSON（ケース c14）。
- `openfisca-japan:dashboard/contract/households/c15.json`: 契約テスト用の世帯 JSON（ケース c15）。
- `openfisca-japan:dashboard/contract/households/c16.json`: 契約テスト用の世帯 JSON（ケース c16）。
- `openfisca-japan:dashboard/contract/households/c17.json`: 契約テスト用の世帯 JSON（ケース c17）。
- `openfisca-japan:dashboard/contract/households/c18.json`: 契約テスト用の世帯 JSON（ケース c18）。
- `openfisca-japan:dashboard/contract/households/c19.json`: 契約テスト用の世帯 JSON（ケース c19）。
- `openfisca-japan:dashboard/contract/households/c20.json`: 契約テスト用の世帯 JSON（ケース c20）。
- `openfisca-japan:dashboard/contract/households/c21.json`: 契約テスト用の世帯 JSON（ケース c21）。
- `openfisca-japan:dashboard/contract/households/c22.json`: 契約テスト用の世帯 JSON（ケース c22）。
- `openfisca-japan:dashboard/contract/households/c23.json`: 契約テスト用の世帯 JSON（ケース c23）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c24.json`: 契約テスト用の世帯 JSON（ケース c24）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c25.json`: 契約テスト用の世帯 JSON（ケース c25）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c26.json`: 契約テスト用の世帯 JSON（ケース c26）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c27.json`: 契約テスト用の世帯 JSON（ケース c27）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c28.json`: 契約テスト用の世帯 JSON（ケース c28）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c29.json`: 契約テスト用の世帯 JSON（ケース c29）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c30.json`: 契約テスト用の世帯 JSON（ケース c30）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c31.json`: 契約テスト用の世帯 JSON（ケース c31）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/households/c32.json`: 契約テスト用の世帯 JSON（ケース c32）。最後の 1〜2 組を埋める行。
- `openfisca-japan:dashboard/contract/tsconfig.json`: 契約テストの TypeScript 設定を追加した。
- `openfisca-japan:dashboard/contract/variable_names.json`: フロントエンドが送る 171 個の変数名の一覧。バックエンドとの照合に使う。
- `openfisca-japan:dashboard/vitest.contract.config.mts`: 契約テスト専用の vitest 設定を追加した。
- `openfisca-japan:tests/contract/conftest.py`: `--contract-results` オプションと `create_app` を使う共通フィクスチャを定義した。
- `openfisca-japan:tests/contract/contract_files.py`: 世帯 JSON と変数名ファイルを読み込む補助モジュール。
- `openfisca-japan:tests/contract/test_calculate.py`: 各世帯 JSON を `/calculate` に送り、受け付けて計算できることを確かめる pytest を追加した。
- `openfisca-japan:tests/contract/test_variable_names.py`: 送る変数名を OpenFisca の定義と照合する。既知の不整合 住宅入居費 は `KNOWN` に strict xfail として記録した。

## 3. 申し送り

- CI への契約テスト追加案は未適用で、naoji の承認が要る。ワークフローが保護されているためで、差分の全文は個票の対応結果にある。適用後は `docs/test_note.md` の「CI で流れない」の行を更新する。
- `make test`、`make check-syntax-errors`、`make check-style`、`make test-report` は未実行で、統合のあとに流す必要がある。flake8 と ruff も未実行で、新しい Python は手元での確認にとどまる。
- 組み合わせ表は 32 行で、下限の 20 に届いていない。減らすには `dashboard/contract/conditions.ts` の選択アルゴリズムを変え、`make contract-households` で再生成してコミットする。
- CI proposal, not applied because the workflows are protected; needs naoji's approval: in `.github/workflows/test_backend.yml` (jobs.test.steps), add `- name: Run contract tests` / `run: make test-contract` after the `Run backend tests` (make test) step; in `.github/workflows/test_frontend.yml` (jobs.test.steps), add `- name: Check contract inputs are up to date` / `run: make check-contract-households` after the `Unittest` (npm run test) step. The full diff is in the ticket's 対応結果. Once applied, update the 「CI で流れない」 line in `docs/test_note.md.`
- Mismatch found: convert.ts sends the boolean answer to 「家を借りたいですか？」 as the value of 世帯一覧.世帯1.住宅入居費, so OpenFisca's 住宅入居費 formula never runs and the loan screen (loan.tsx) reads the echoed value as an amount. It is recorded in `KNOWN` in `tests/contract/test_variable_names.py` as a strict xfail; after fixing it, remove the entry from `KNOWN`.
- Not run here because the sandbox requires approval for make, flake8, ruff, openfisca and direct python/node scripts; please run after integration: make test, make check-syntax-errors, make check-style, make test-report. I ran the same commands as make test-contract and make check-contract-households directly and they passed. flake8/ruff were not executed; the new Python was only hand-checked against the repo's flake8 plugins and ruff COM/TID rules. Note: make check-style also runs `git config --local core.quotepath false`.
- The pairwise table has 32 rows against a minimum of 20 (世帯の型 × 災害の状況). The greedy method does not reach the minimum; rows c23–c32 each cover the last 1–2 pairs. To shrink it, change the selection algorithm in dashboard/contract/conditions.ts, then run make contract-households and commit the regenerated files.
- After changing convert.ts, the question state machine, questionDefinition.ts or the result config in `app_config.json,` regenerate with make contract-households and commit; make check-contract-households fails on any difference. Mock regeneration from the real backend, OpenAPI checks and running the smoke against the real backend stay with PJR-GJS0.
- 適用外の検証: `npm run validate:history-links`（The project repository's package.json has no validate:history-links script.）
- 適用外の検証: `specdojo catalog validate`（Project prj-0001 does not set `catalog_path` in .specdojo/specdojo.config.json.）
- 適用外の検証: `npm test`（The project repository's test script is the npm init placeholder (echo Error: no test specified && exit 1).）
- 人の確認が必要: `make test`（The sandbox needs approval for make and openfisca. Backend code `(openfisca_japan/)` was not changed; run openfisca test after integration.）
- 人の確認が必要: `make check-syntax-errors`（The sandbox needs approval for make and python -m compileall. pytest imported every new and changed Python module without error.）
- 人の確認が必要: `make check-style`（The sandbox needs approval for make, flake8 and ruff, and the target runs git config --local. The new Python was only hand-checked against setup.cfg and ruff.toml; run after integration.）
- 人の確認が必要: `make test-report`（The sandbox needs approval for make and direct python scripts. The main() path with the contract data is covered by pytest in `tools/test_report.`）
- 人の確認が必要: `make test-contract`（The sandbox needs approval for make. The same pytest command was run directly and passed.）
- 人の確認が必要: `make check-contract-households`（The sandbox needs approval for make. The same CI=true vitest command was run directly in dashboard and passed.）

## 4. 進め方

個票の入力に沿って、ブラウザーを使わない契約テストの層を `openfisca-japan` に作った。世帯 JSON はフロントエンドの状態機械と `convert.ts` から生成して差分を検査する。バックエンドは `create_app` で `/calculate` を呼んで確かめる。バックエンドのコード（`openfisca_japan/`）は変えていない。モックの再生成や OpenAPI 検査、本物のバックエンドで流す smoke の切り替えは PJR-GJS0 に分けられている。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-XBTJ` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                               | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | ----------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-XBTJ` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/frontend-backend-contract-tests` | merged | not applicable | `a2308eeefe9da96c56b1ed1d023ecba1a1e2da7c` | 2026-12-02T12:06:05.280Z |

<!-- markdownlint-enable MD013 -->
