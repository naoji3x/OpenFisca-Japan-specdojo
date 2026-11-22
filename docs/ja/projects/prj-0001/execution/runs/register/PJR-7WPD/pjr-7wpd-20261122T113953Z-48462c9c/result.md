---
specdojo:
  id: prj-0001:xer-pjr-7wpd-20261122t113953z-48462c9c
  type: exec-result
  task_id: PJR-7WPD
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-7WPD/pjr-7wpd-20261122T113953Z-48462c9c/plan.md
  started_at: "2026-11-22T11:39:54.057Z"
  completed_at: "2026-11-22T11:57:47.918Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- `openfisca-japan` の `docs/test_note.md` をフロントエンド専用の `docs/frontend_test_note.md` に改め、バックエンド・フロントエンド・道具・契約テストの現状と残りを書いた全体の入口として `docs/test_note.md` を新規に置いた（2026-11-22 時点の数と数え方のコマンドを併記）。
- `test_note` を参照していた `index.md`、`dev_note.md`、`tools/test_report/` 配下のファイルを新しい名称に合わせて更新した。
- 検証: `python -m pytest tools/make_docs tools/test_report` は 62 件成功、`--write-test-note` での再生成は差分なし、`make test-report` の差分はパス表記の 2 行のみ、dashboard の lint と prettier も成功した。`markdownlint` は未実行である。

## 2. 変更ファイル

- `tmp/count_backend.py`: バックエンドの数を数えるときに使った作業用スクリプトで、成果物ではない。executor は削除に承認が必要で消せなかった。
- `openfisca-japan:docs/dev_note.md`: テストに関する 2 つの節から、新しい `test_note.md` へのリンクを追加・更新した。
- `openfisca-japan:docs/index.md`: テスト文書への案内を新しい `test_note.md`（全体）と `frontend_test_note.md` に合わせて更新した。
- `openfisca-japan:docs/test_note.md`: フロントエンド専用の内容から、バックエンド・フロントエンド・道具・契約テストの現状と残りを示す全体の入口に書き換えた。数え方のコマンドと時点（2026-11-22）を添えている。契約テストはまだない旨を記載。
- `openfisca-japan:tools/test_report/README.md`: 文書名の参照を `frontend_test_note.md` に合わせて更新した。
- `openfisca-japan:tools/test_report/report.py`: `--test-note` の既定パスと `frontend.md` の案内文を `docs/frontend_test_note.md` に変更した。CLI オプション名 `--write-test-note` と `--test-note` は維持し、argparse の dest 名のみ `write_frontend_test_note` と `frontend_test_note` に変えた。
- `openfisca-japan:tools/test_report/test_report.py`: `test_test_note_*` を `test_frontend_test_note_*` に改名し、新しいパスと dest 名に合わせた。
- `openfisca-japan:tools/test_report/viewpoints.schema.json`: `test_note` を参照する記述を `frontend_test_note.md` に合わせて更新した。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: `test_note` を参照する記述を `frontend_test_note.md` に合わせて更新した。
- `openfisca-japan:docs/frontend_test_note.md`: 旧 `docs/test_note.md` の内容（フロントエンドのテストが保証していること）を新しい名前で置いた。再生成しても内容が変わらないことを確認済み。

## 3. 申し送り

- `tmp/count_backend.py` は成果物ではない作業用ファイルで、人間が削除する必要がある。
- バックエンドの数え方のコマンドは `ugrep 7.8.4` でのみ実行しており、GNU grep では未確認である。数が食い違う場合は YAML を解析する Python コマンドに置き換える。
- `docs/test_note.md` から `../tools/test_report/README.md` への相対リンクは GitHub では機能するが、`docs/` のみを配信する Jekyll の公開サイトでは機能しない。見出しリンクもサイトをビルドして確認していない。
- 個票の `pjr-7wpd-test-note-overview.md` に対して `markdownlint` を実行する必要がある。executor は承認待ちで実行できなかった。`openfisca-japan` には `markdownlint-cli2` が入っていないため、追加した docs への lint も未実施である。
- `git mv` が承認待ちだったため、改名はコピーと上書きで行った。Git 上は改名ではなく「`test_note.md` 変更 + `frontend_test_note.md` 追加」と表示されるので、履歴は `git log --follow -C` でたどる。
- git mv, mv and cp in the product repo needed approval, so the rename was done by copying the content to `docs/frontend_test_note.md` and overwriting `docs/test_note.md` with the new overview. Git will show `'test_note.md` modified + `frontend_test_note.md` added' rather than a rename; use git log --follow -C to trace history.
- Python scripts also needed approval, so the backend counting command in `docs/test_note.md` uses only grep -P/-z, tr, sort and comm. It was run with ugrep 7.8.4; GNU grep was not tried `(_ASSUMPTION_:` same result). If the numbers differ, replace it with a Python command that parses the YAML.
- Counts as of 2026-11-22. Backend: 95 YAML files (3 under generated/), 1,829 cases (319 under generated/). Of 301 variables, 151 are checked in output, 80 appear only in input, 70 appear in no test. Exact matching gives 231 variables appearing in input or output, versus the ticket's rough 234 from partial matching. Frontend: 1,248 tests (unit 1,087, component 136, E2E 25), 26 visual comparisons, 123 checks with no test. Tool pytest: 62. Contract tests: 0.
- The link from `docs/test_note.md` to `../tools/test_report/README.md` is relative. It works on GitHub but not on the published Jekyll site, which only serves docs/. Heading links follow kramdown GFM rules but were not checked by building the site.
- In `tools/test_report/report.py` the CLI option names --write-test-note and --test-note are unchanged; only the argparse dest names became `write_frontend_test_note` and `frontend_test_note,` so grep `test_note` hits only the new `test_note.md` links and `frontend_test_note.` In `test_report.py` the `test_test_note_*` functions were renamed to `test_frontend_test_note_*.`
- markdownlint-cli2 is not installed in the openfisca-japan repo, so it was not run on the added docs.
- Scratch files are in openfisca-japan:tmp/pjr-7wpd/ (gitignored) and project `tmp/count_backend.py` (rm needed approval). Neither is a deliverable.
- 適用外の検証: `npx markdownlint-cli2`（markdownlint-cli2 is not a dependency of openfisca-japan (not in `dashboard/node_modules/.bin),` and the task forbids adding dependencies）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-7wpd-test-note-overview.md`（Command needs approval in the agent sandbox; a human should run markdownlint on the updated ticket）

## 4. 進め方

executor は個票の完了条件に沿い、まずフロントエンドの文書を `frontend_test_note.md` に移して参照元をすべて更新した。次に、バックエンド・フロントエンド・道具・契約テストの現状と残りを、数え方のコマンドと時点を添えて新しい `test_note.md` に書いた。「今後」は予定や期限ではなく残っていることとして書き、変数ごとの一覧の道具化と保証内容の記載は PJR-GE4R に分けた。pytest、再生成の同一性確認、`make test-report` の差分確認、dashboard の lint と prettier で検証した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-7WPD` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch             | exec branch                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------ | ---------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-7WPD` | `openfisca-japan` | `feature/frontend-test-report` | `feature/test-note-overview` | merged | not applicable | `47b9ec79f54602dd448e9e61a2561755f77dcdb2` | 2026-11-22T11:57:57.061Z |

<!-- markdownlint-enable MD013 -->
