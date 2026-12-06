---
specdojo:
  id: prj-0001:xer-pjr-dx50-20261122t050623z-7ea22449
  type: exec-result
  task_id: PJR-DX50
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-DX50/20261122T050623200Z-59520001/plan.md
  started_at: "2026-11-22T05:06:23.458Z"
  completed_at: "2026-11-22T05:13:16.654Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- フロントエンドのテストが機能ごとに何を保証しているかをまとめた `docs/test_note.md` を新規作成した。構成は、1. テストの層と役割、2. 機能ごとに保証していること（生成）、3. 保証していないこと・既知の制約、4. レポートの読み方、5. 流し方（`dev_note.md` への案内）。
- 機能ごとの表は `viewpoints.yaml` の `features`・`test_descriptions`・`responsibilities` から `python tools/test_report/report.py --write-test-note` で生成し、目印のコメント間だけを書き換える方式にした。説明の正本は `viewpoints.yaml` のままで、二重には書いていない。
- 再生成して差分が出ないことを確認する drift テストを含む 3 件の pytest を追加した。
- 検証結果: `make test-report` は 1248 件・対象 153・未分類 0 件で通った。`python -m pytest tools/test_report` は 33 件が通り、dashboard の `npm run lint` と `npm run pretty:check` も通った。
- `flake8`・`ruff`・`markdownlint` は sandbox の承認待ちで実行できず、`requires_human` のまま残っている。

## 2. 変更ファイル

- `openfisca-japan:docs/dev_note.md`: 「フロントエンド」の節から `test_note.md` へのリンクを追加した。
- `openfisca-japan:docs/index.md`: 開発ドキュメントの案内に `test_note.md` を追加した。「保証していないこと・既知の制約」の節へのアンカーも含む。
- `openfisca-japan:tools/test_report/README.md`: `--write-test-note` コマンドと、`docs/test_note.md` の生成区間の扱いを追記した。
- `openfisca-japan:tools/test_report/report.py`: `features`・`test_descriptions`・`responsibilities` から機能ごとの表を作り、`docs/test_note.md` の目印コメントの間だけを書き換える `--write-test-note` を追加した。
- `openfisca-japan:tools/test_report/test_report.py`: `test_note` 用の pytest を 3 件追加した。再生成して差分がないことを確かめる drift テストを含む。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: 機能ごとの分類（`features`）を追加し、`test_note` の表の元データにした。
- `openfisca-japan:docs/test_note.md`: 新規作成。テストの層と役割、保証していないこと・既知の制約、レポートの読み方、流し方を人が書いた文章で記載した。機能ごとの表は目印コメントの間に生成して差し込む。

## 3. 申し送り

- `docs/` は prettier の対象外なので、生成した表の列は揃っていない。`docs/` に整形ツールをかけると drift テストが失敗する。その場合は `python tools/test_report/report.py --write-test-note` で戻す。
- `docs/index.md` のアンカー `#保証していないこと既知の制約` は、Jekyll/GFM の見出し ID 規則が `・` を落とす前提である。公開後のドキュメントサイトで一度確認が必要。
- Not run because each command was blocked by an approval prompt; specdojo-orchestrator should run them in the worktree: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` and `python -m ruff check tools/test_report` (openfisca-japan), and `npx markdownlint-cli docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md` (project; the lefthook pre-commit also runs it).
- Feature split (also recorded in the ticket): 9 groups by user action (質問の流れと回答の保存, 入力欄, 計算の送信, 結果と窓口, 共有, 画面の移動・同意とエラーの画面) and outside-screen conditions (画面幅と端末（互換）, 通しの操作, 見た目). `questionTemplates.device.test.tsx` is placed under both 入力欄 and 互換; placing one file under several features is allowed.
- `docs/` is not formatted by prettier (only `dashboard` is), so the generated tables are not column-aligned. If a formatter is ever run over `docs/`, the drift pytest fails; restore with `python tools/test_report/report.py --write-test-note`.
- The anchor `#保証していないこと既知の制約` in docs/index.md assumes the Jekyll/GFM heading-ID rule drops `・`; check it once on the published docs site.
- 適用外の検証: `specdojo catalog validate`（The only project-repo change is the ticket under docs/ja/projects/prj-0001/controls; no `catalog_path-relevant` catalog entries were changed by this task.）
- 人の確認が必要: `npx markdownlint-cli docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md`（Blocked by an approval prompt in the agent sandbox; run in the worktree (lefthook pre-commit also runs markdownlint).）
- 人の確認が必要: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py`（openfisca-japan check-style; blocked by an approval prompt in the agent sandbox; run in the worktree.）
- 人の確認が必要: `python -m ruff check tools/test_report`（openfisca-japan check-style; blocked by an approval prompt in the agent sandbox; run in the worktree.）

## 4. 進め方

個票の入力と案 C に沿って、方針・層と役割・保証していないこと・レポートの読み方は人が書いた。機能ごとの表は `viewpoints.yaml` から生成し、目印コメントの区間に差し込む方式で、説明の正本を二重に持たないようにした。生成結果がずれないことは、再生成して比べる pytest で守る。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-DX50` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch             | exec branch                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------ | ---------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-DX50` | `openfisca-japan` | `feature/frontend-test-report` | `feature/frontend-test-note` | merged | not applicable | `2c99181cd249a90c1895aefe2cc7fa910ee0a84f` | 2026-11-22T05:13:24.737Z |

<!-- markdownlint-enable MD013 -->
