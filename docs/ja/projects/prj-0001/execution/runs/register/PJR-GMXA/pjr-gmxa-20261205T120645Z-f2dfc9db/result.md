---
specdojo:
  id: prj-0001:xer-pjr-gmxa-20261205t120645z-f2dfc9db
  type: exec-result
  task_id: PJR-GMXA
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-GMXA/pjr-gmxa-20261205T120645Z-f2dfc9db/plan.md
  started_at: "2026-12-05T12:06:46.013Z"
  completed_at: "2026-12-05T12:09:48.989Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- `openfisca-japan:docs/test_note.md` の契約テスト節を、契約を両側から確かめる記述に更新した。個票の作業内容表と対応結果も更新した。個票は runner 管理の変更として `changed_files` には含めない。
- プロダクトリポジトリの検査（`make check-docs`、`python tools/test_report/report.py --write-test-note`、`npx prettier --check docs/test_note.md`）はサンドボックスで実行できず `requires_human` になっている。個票の prettier と markdownlint は通過した。

## 2. 変更ファイル

- `openfisca-japan:docs/test_note.md`: 契約テスト節を、契約を送る側と応答の両側から確かめる記述に改めた。表に「側」列と「① の出力を契約に固定」行を加えた。契約の定義、ステートレスと null の前提を追記し、未決事項 6 としてデプロイ済み版とのずれを追加した（`dev_note.md#デプロイ方法` へリンク）。`tests/contract/test_calculate.py` だけを指していた表現は「`/calculate` に送るテスト」に直した。節の見出しは `tools/test_report/README.md` からのアンカーがあるため変えていない。

## 3. 申し送り

- 統合後に orchestrator が openfisca-japan の worktree で次を流す。`make check-docs`、`python tools/test_report/report.py --write-test-note`（`docs/frontend_test_note.md` に差分が出ないことを確認）、ダッシュボードの prettier による `npx prettier --check docs/test_note.md`。
- executor の報告では、表の 6 列は目視で確認したのみで、prettier での確認は未了。
- `docs/test_note.md` で契約テストの節の外にある `make test-contract`（バックエンド節）と `make check-contract-households`（フロントエンド節）の言及は、契約の片側を指すためそのまま残した。他の部分を変えない条件があるため。
- Run in the openfisca-japan worktree after integration: `make check-docs`; then `python tools/test_report/report.py --write-test-note` and confirm `docs/frontend_test_note.md` shows no diff; then `npx prettier --check docs/test_note.md` with the dashboard's prettier. The sandbox refused all make, python and git commands in the product repo.
- Within the contract-test section of `docs/test_note.md`, wording that meant only `tests/contract/test_calculate.py` was changed to 「`/calculate` に送るテスト」. The section heading was kept because `tools/test_report/README.md` links to its anchor. Mentions of 契約テスト outside the section (the backend section's `make test-contract` and the frontend section's `make check-contract-households`) each refer to one side of the contract. They were left as-is because condition 11 says not to change other parts of the document.
- 適用外の検証: `npm run validate:history-links`（The project repo's package.json has no validate:history-links script）
- 適用外の検証: `specdojo catalog validate`（Project prj-0001 does not set `catalog_path` in .specdojo/specdojo.config.json）
- 適用外の検証: `npm test`（The project repo's test script is the npm init placeholder (echo Error: no test specified && exit 1)）
- 人の確認が必要: `make check-docs`（Sandbox refused make in the openfisca-japan worktree. Orchestrator to run after integration.）
- 人の確認が必要: `python tools/test_report/report.py --write-test-note`（Sandbox refused python in the openfisca-japan worktree. Confirm `docs/frontend_test_note.md` shows no diff. That file was not edited and the `docs/test_note.md` heading is unchanged.）
- 人の確認が必要: `npx prettier --check docs/test_note.md`（Commands in the openfisca-japan worktree are not permitted in the sandbox. The table's 6 columns were checked by reading.）

## 4. 進め方

個票の完了条件 11 に沿い、`docs/test_note.md` の契約テスト節だけを変更した。プロダクトリポジトリのコマンドはサンドボックスで拒否されたため `requires_human` として記録した。個票には prettier と markdownlint を実行して通過を確認した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-GMXA` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                                | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | ------------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-GMXA` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/contract-households-openapi-spec` | merged | not applicable | `9e606611cfb37559ffac25ed8b334847af9df4e8` | 2026-12-05T12:09:58.144Z |

<!-- markdownlint-enable MD013 -->
