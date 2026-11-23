---
specdojo:
  id: prj-0001:pjr-0wjh-frontend-test-report-review-514
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T04:52:59Z"
  due_on: null
  block_reason: "executor reported incomplete: Replaced the hand-written viewpoints.yaml shape check with jsonschema Draft7Validator, added jsonschema to the dev extras, updated the tool tests (1 deleted, 2 updated, 2…"
  derived_from:
    - PJR-1EB8
  commit_type: refactor
---

# PJR-0WJH #514 のレビューを受けて、形の検査を jsonschema に任せ、YAML の拡張を足す

## 1. 概要

PR #514 のレビューの回答に沿い、viewpoints.yaml の形の検査を jsonschema に置き換え、devcontainer に redhat.vscode-yaml を足し、道具の pytest を CI に入れない運用と PR の本文を直す

## 2. 入力

- 2026-11-23 の PR #514 のレビュー（Syuparn）：道具の pytest は CI に入れなくてよい。形の検査は jsonschema に任せる。bindings の推定は見送り。redhat.vscode-yaml を devcontainer に足す
- 2026-11-23 の naoji の判断：テストを作る skill は、質問の流れのテストと XState のテストの整理に合わせて区切り 6.5 の PR に入れる

## 3. 完了条件

- 作業は `openfisca-japan` の `feature/frontend-test-report`（PR #514）に積む。アプリのコード（`dashboard/src`）は変えない。
- `openfisca-japan:setup.py` の `extras_require` の `dev` に、`jsonschema >= 4.0.0, < 5.0.0` を足す。ほかの依存は足さない。`dashboard/package.json` は変えない。
- `openfisca-japan:tools/test_report/report.py` の `viewpoints.yaml` の形の検査を、`jsonschema` の `Draft7Validator` で `viewpoints.schema.json` を当てる形に置き換える。自前の検査（`SCHEMA_RULES`・`SCHEMA_NOTES`・`SCHEMA_TYPES`・`load_schema` の検査の部分・`type_name`・`shape_errors`・`resolve`）は消す。`viewpoints.schema.json` は、検査に使う語の範囲を変えずにそのまま使う。
- 形の誤りは、今までどおり内容の検査とテストの一覧より先に止まり、誤りごとにキーの場所（例: `(root).features.x.files`）と問題が 1 行ずつ出る。`jsonschema` が入っていない環境では、`make install` を流すように案内する文を出して止まる。
- `openfisca-japan:tools/test_report/test_report.py` の、自前の検査そのものを確かめるテスト（`test_checker_applies_every_schema_keyword`）は消す。キーの場所の表示（`test_shape_errors_name_the_key_path`）と、形の検査が先に止まること（`test_cli_checks_shape_before_reading_tests`）のテストは、新しい表示に合わせて残す。消したテストと直したテストの件数を書く。
- `openfisca-japan:.devcontainer/devcontainer.json` の `customizations.vscode.extensions` に `redhat.vscode-yaml` を足し、`viewpoints.yaml` の補完と誤りの表示のためであることをコメントで書く。
- 道具の pytest を CI に入れないことを、決めた運用として書く。`openfisca-japan:docs/test_note.md` の「道具」の節の「残っていること：CI で流れない」を、道具とそのテストを変えたときに手で流す運用に書き直す。`openfisca-japan:docs/dev_note.md` と `openfisca-japan:tools/test_report/README.md` の、形の検査と道具のテストの流し方の説明を、`jsonschema` と手で流す運用に合わせる。`docs/test_note.md` の道具のテストの件数が変われば直す。
- `bindings` の推定は行わない（コードを変えない）。テストを作る skill はこの項目では作らない。
- 次の検査が通る。executor の環境で流せないものは、流せなかったことを「5. 対応結果」に書く。
  - `python -m pytest tools/test_report tools/make_docs`
  - `python tools/test_report/report.py --write-test-note` のあとに `docs/frontend_test_note.md` の差がない
  - `make test-report`（未分類が 0 件）
  - リポジトリのルートで `make check-style`・`make check-docs`
  - `dashboard` で `npm run lint`・`npm run pretty:check`
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。
- 保護された設定は書き換えない。変更が要る場合は、案を「5. 対応結果」と報告の `handoff` に書く。

## 4. 作業内容

| No  | 作業                                                       | 担当 | 状態 | メモ |
| --- | ---------------------------------------------------------- | ---- | ---- | ---- |
| 1   | 開発の依存に jsonschema を足し、形の検査を置き換える       | DEV  | open | -    |
| 2   | 道具のテストを新しい検査に合わせる                         | DEV  | open | -    |
| 3   | devcontainer に YAML の拡張を足す                          | DEV  | open | -    |
| 4   | 道具の pytest を手で流す運用と、検査の説明を文書に書く     | DEV  | open | -    |
| 5   | PR の本文と Slack の予定を直し、レビューへの返信を用意する | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（PR #514）
- 後続: [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W]]（レビューで提案された、テストを作る skill。区切り 6.5 で行う）
