---
specdojo:
  id: prj-0001:pjr-0wjh-frontend-test-report-review-514
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: high
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T04:52:59Z"
  due_on: null
  completed_at: "2026-11-23T05:09:42Z"
  conclusion: "#514 のレビューの回答に沿い、形の検査を jsonschema の Draft7Validator に置き換え、devcontainer に redhat.vscode-yaml を足し、道具の pytest を手で流す運用を文書に書いた（feature/frontend-test-report の f504d17）"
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

| No  | 作業                                                       | 担当 | 状態 | メモ                                                                                                                                  |
| --- | ---------------------------------------------------------- | ---- | ---- | ------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 開発の依存に jsonschema を足し、形の検査を置き換える       | DEV  | done | `setup.py` に `jsonschema` を足し、`report.py` の検査を `Draft7Validator` に置き換えた                                                |
| 2   | 道具のテストを新しい検査に合わせる                         | DEV  | done | 消したテスト 1、直したテスト 2、足したテスト 2。`test_report.py` は 57 件                                                             |
| 3   | devcontainer に YAML の拡張を足す                          | DEV  | done | 保護されたファイルのため、利用者の承認を得てオーケストレーターが案どおり `redhat.vscode-yaml` とコメント 2 行を足した                 |
| 4   | 道具の pytest を手で流す運用と、検査の説明を文書に書く     | DEV  | done | `docs/test_note.md`・`docs/dev_note.md`・`tools/test_report/README.md` を直した                                                       |
| 5   | PR の本文と Slack の予定を直し、レビューへの返信を用意する | DEV  | done | PR の本文・Slack・返信はオーケストレーターと利用者が行う（この項目の executor の範囲外）。本文の直しと返信の案は「5. 対応結果」にある |

## 5. 対応結果

### 実施内容（`openfisca-japan`）

- `setup.py`：`extras_require` の `dev` に `jsonschema >= 4.0.0, < 5.0.0` を足した。ほかの依存と `dashboard/package.json` は変えていない。
- `tools/test_report/report.py`：自前の検査（`SCHEMA_RULES`・`SCHEMA_NOTES`・`SCHEMA_TYPES`・`load_schema` の検査の部分・`type_name`・`shape_errors`・`resolve`）を消し、`check_shape` を `jsonschema` の `Draft7Validator` で `viewpoints.schema.json` を当てる形にした。`load_schema` はスキーマを読むだけにした。`viewpoints.schema.json` は変えていない。
  - 誤りごとに `キーの道すじ: jsonschema の文` を 1 行ずつ、並べ替えて出す（例: `(root).stages[1]: Additional properties are not allowed ('comand' was unexpected)`）。
  - `oneOf`（`features` の `files` の要素）は、値と同じ型の形での誤りを出す（例: `(root).features[0].files[4]: 'qualities' is a required property`）。どの形の型にも合わないときは `is not valid under any of the given schemas` を出す。
  - `propertyNames` の誤りは、キーの名前を道すじに足す（例: `(root).viewpoints.Input: 'Input' does not match '^[a-z0-9]+$'`）。
  - `jsonschema` が入っていないときは、`make install` を流すよう案内する文で止まる（`SystemExit`）。
  - 形の検査は今までどおり `main` の YAML を読んだ直後にあり、内容の検査とテストの一覧より先に止まる。
- `tools/test_report/test_report.py`：
  - 消したテスト 1 件：`test_checker_applies_every_schema_keyword`。
  - 直したテスト 2 件：`test_shape_errors_name_the_key_path`（期待する文を `jsonschema` の文に変え、誤りが 1 行であることも確かめる）、`test_cli_checks_shape_before_reading_tests`（期待する文を `'targets' is a required property` に変えた）。
  - 足したテスト 2 件：`test_shape_errors_list_every_problem`（誤りが 2 つなら 2 行出る）、`test_shape_check_asks_for_make_install_without_jsonschema`（`jsonschema` がないと `make install` の案内で止まる）。
  - 件数：`test_report.py` は 56 件から 57 件、道具の pytest の合計は 62 件から 63 件。
- `docs/test_note.md`：「道具」の節の件数を 63 件（`test_report.py` 57 件）に直し、「流し方と CI」を、道具とそのテストを変えたときに変えた人が手で流して PR の本文に結果を書き、CI には入れないと決めた運用に書き直した。「残っていること」の「CI で流れない」を消した。
- `docs/dev_note.md`：テストのレポートの定義の節に、CI が道具の pytest も流さないこと、`jsonschema` による形の検査（`make install` で入る）を書き、確かめのコマンドを手で流して pytest の結果を PR の本文に書く運用にした。
- `tools/test_report/README.md`：前提を `make install` の開発の依存（PyYAML・`jsonschema`）に直し、道具の pytest を手で流す運用を書いた。「`viewpoints.yaml` の構成」の生成のときとスキーマを直すときの説明を、`Draft7Validator` と draft-07 のキーワードに合わせた。
- `bindings` の推定とテストを作る skill は、完了条件どおり行っていない。

### 検査の結果

- `python -m pytest tools/test_report tools/make_docs`：63 件が通った。
- `python tools/test_report/report.py --write-test-note` のあとの `git diff --exit-code -- docs/frontend_test_note.md`：差はなかった（オーケストレーターが確かめた）。
- `make test-report`：1,248 件・対象 153・一覧の取得の失敗 0。未分類のテストは 0 件。
- `dashboard` で `npm run lint`・`npm run pretty:check`：通った（`dashboard` は変えていない）。
- `make check-style`・`make check-docs`：リポジトリのルートで通った（executor の環境では流せず、オーケストレーターが流した）。
- 個票の markdownlint：0 件。
- 作業のブランチ：`feature/frontend-test-report`（PR #514）から切った worktree で、統合先は `feature/frontend-test-report`（オーケストレーターが確かめた）。

### devcontainer の変更（保護された設定）

`.devcontainer/devcontainer.json` は保護されたファイルのため executor の編集は拒まれた。利用者が 2026-11-23 に承認し、オーケストレーターが `customizations.vscode.extensions` の `"esbenp.prettier-vscode",` の次に、次を足した。

```jsonc
        // tools/test_report/viewpoints.yaml の補完と誤りの表示。先頭の
        // `# yaml-language-server: $schema=./viewpoints.schema.json` でスキーマを当てる。
        "redhat.vscode-yaml",
```

### PR #514 の本文の直しの案

- 「道具のテスト」の説明を、「道具の pytest（`python -m pytest tools/make_docs tools/test_report`、63 件）は CI に入れず、道具とそのテストを変えたときに手で流す。この PR では手で流して通った」に直す。
- 「`viewpoints.yaml` の形の検査」の説明を、「`jsonschema`（開発の依存に追加）の `Draft7Validator` で `viewpoints.schema.json` を当て、誤りをキーの道すじつきで 1 行ずつ出す。自前の検査は消した」に直す。
- 「devcontainer に `redhat.vscode-yaml` を足し、`viewpoints.yaml` の補完と誤りの表示を出す」を足す。
- 「`bindings` の推定は見送る」「テストを作る skill は、質問の流れのテストを足す次の PR で、XState のテストの整理に合わせて入れる」を、この PR で扱わないこととして書く。

### レビューへの返信の案（Syuparn さんへ）

> ご確認ありがとうございます。いただいた点に沿って直しました。
>
> - 道具の pytest は CI に入れず、道具とそのテストを変えたときに手で流す運用とし、`docs/test_note.md`・`docs/dev_note.md`・`tools/test_report/README.md` に書きました。
> - 形の検査は `jsonschema` の `Draft7Validator` に任せ、自前の検査とそのテストを消しました。`jsonschema` は `setup.py` の `dev` の依存に足しています（`make install` で入ります）。
> - `redhat.vscode-yaml` を devcontainer の拡張に足しました。
> - `bindings` の推定は見送ります。
> - テストを作る skill は、質問の流れのテストと XState のテストの整理と合わせて、質問の流れのテストを足す次の PR で入れます。

Slack の予定は、テストを作る skill を区切り 6.5 の PR に回したことに合わせて直す。

### 残課題

- この項目の executor の範囲に残課題はない。
- PR #514 の本文の直し、レビューへの返信、Slack の予定の直しは、上の案をもとにオーケストレーターと利用者が行う。

### push と CI

- 2026-11-23 に利用者が `feature/frontend-test-report` の `f504d17` を push し、PR #514 の CI が通った。
- `feature/frontend-flow-tests` には `7f21aa4` で取り込んだ。6.5 で足した道具のテストが 1 件あるため、`docs/test_note.md` の道具のテストの件数を 64 件（`test_report.py` 58 件）に直した。merge のあとの状態で、pytest 64 件・`make test-report`（未分類 0）・`--write-test-note` の差なし・`make check-style`・`make check-docs` が通った。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（PR #514）
- 後続: [[prj-0001:pjr-a06w-frontend-test-skill|PJR-A06W]]（レビューで提案された、テストを作る skill。区切り 6.5 で行う）
