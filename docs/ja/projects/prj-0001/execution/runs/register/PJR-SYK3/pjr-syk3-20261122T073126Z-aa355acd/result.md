---
specdojo:
  id: prj-0001:xer-pjr-syk3-20261122t073126z-aa355acd
  type: exec-result
  task_id: PJR-SYK3
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-SYK3/pjr-syk3-20261122T073126Z-aa355acd/plan.md
  started_at: "2026-11-22T07:31:27.199Z"
  completed_at: "2026-11-22T07:44:25.652Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-SYK3 では、`viewpoints.yaml` に対する JSON Schema（draft-07）、YAML の modeline とキーごとのコメント、README の構成説明、依存を足さない形の検査（`check_shape`）を追加した。
- 検査は `report.py` が `viewpoints.schema.json` を直接読んで規則を適用するため、規則の置き場は 1 箇所になる。知らないキーや必須項目の漏れは、キーのパス付きの `ValueError` で止まる。
- pytest に 15 件を追加し、`python -m pytest tools/test_report` は 53 件が成功した。`make test-report` も成功した（1248 テスト、153 対象）。
- `flake8` と個票への markdownlint は、サンドボックスの承認が必要で実行できず、`requires_human` のまま残っている。

## 2. 変更ファイル

- `tmp/shape.py`: 未追跡の新規ファイルとして evidence に現れている。executor の報告にこのファイルの説明はなく、用途は evidence から判断できない。
- `openfisca-japan:tools/test_report/README.md`: 「`viewpoints.yaml` の構成」の節を足し、13 個のキーごとの説明を記載した。
- `openfisca-japan:tools/test_report/report.py`: 依存を足さない形の検査として `load_schema` / `shape_errors` / `check_shape` を追加した。スキーマを読んで知らないキーや必須項目の漏れを検出し、キーのパス付きの `ValueError` を出す。検査が扱わないスキーマのキーワードがあると `load_schema` が失敗する。
- `openfisca-japan:tools/test_report/test_report.py`: 形の検査に関する pytest を 15 件追加した。スキーマのキーワードが検査ですべて扱われていることの突き合わせも含む。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: 先頭に `yaml-language-server` の modeline を足し、各キーの頭に説明のコメントを足した。コメントのみの変更で、値は変えていない。
- `openfisca-japan:tools/test_report/viewpoints.schema.json`: 新規。`viewpoints.yaml` の 13 個のトップレベルキーを対象にした draft-07 の JSON Schema。必須項目・型・知らないキーの拒否を定義する。`bindings[].tags` は YAML で使われていないためスキーマに含めていない。

## 3. 申し送り

- `_ASSUMPTION_:` `tmp/shape.py` は evidence の変更一覧にあるが、executor の報告に説明がない。一時的な作業ファイルであれば、PR に含めてよいか確認が必要。
- `flake8` / `ruff check` と個票への markdownlint は未実行のため、PR の前に実行すること。
- Rule placement: the checker in `report.py` (`load_schema` / `shape_errors` / `check_shape`) reads `viewpoints.schema.json` directly, so the rules exist in one place. A schema keyword the checker does not apply makes `load_schema` raise an error, and pytest separately confirms the schema's keywords are all handled.
- `_ASSUMPTION_:` `bindings[].tags` is validated by `check_definitions` but not used by `bindings_for` and absent from the YAML, so the schema leaves it out and it is now rejected as an unknown key. Add it to the schema if it is meant to be used.
- VS Code completion needs the `redhat.vscode-yaml` extension, which is not in `.devcontainer/devcontainer.json`. Decide in the milestone 6 PR whether to add it (not changed here).
- Whether to add `jsonschema` stays a milestone 6 PR review topic. If added, either replace the checker or add a pytest cross-check that both give the same result.
- `flake8` / `ruff check` on `tools/test_report/*.py` and markdownlint on the ticket could not run because the sandbox required approval. Run them before the PR.
- A before/after diff of `make test-report` output was not taken because `git` and modified script copies in the product repo required approval. The output is unchanged by construction: the YAML changes are comments only, `check_shape` does not mutate `config`, and no rendering code changed.
- `viewpoints.yaml` already did not match Prettier formatting (outside the `dashboard` `pretty:check` scope); its formatting was left as is.
- 適用外の検証: `npm run validate:history-links`（package.json of the project repository has no validate:history-links script）
- 適用外の検証: `specdojo catalog validate`（The project config does not set `catalog_path`）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-syk3-frontend-test-report-schema.md`（The sandbox required approval to run markdownlint; a human should run it on the ticket）
- 人の確認が必要: `flake8 tools/test_report/report.py tools/test_report/test_report.py`（The sandbox required approval to run flake8 in openfisca-japan; a human should run it before the PR）

## 4. 進め方

executor の evidence だけを根拠に、変更ファイルごとの内容と検証結果を整理した。スキーマを規則の唯一の置き場とし、`report.py` の検査がそれを直接読む構成になっている。検証は、pytest・`make test-report`・dashboard の lint と Prettier が成功し、markdownlint と flake8 が人手の実行待ちである。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-SYK3` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch             | exec branch                           | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------ | ------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-SYK3` | `openfisca-japan` | `feature/frontend-test-report` | `feature/frontend-test-report-schema` | merged | not applicable | `10589dfd7aa0aa8c73a70b47c7a699fb29cff733` | 2026-11-22T07:44:42.851Z |

<!-- markdownlint-enable MD013 -->
