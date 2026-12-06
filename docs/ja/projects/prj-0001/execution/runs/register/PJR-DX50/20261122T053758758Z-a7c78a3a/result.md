---
specdojo:
  id: prj-0001:xer-pjr-dx50-20261122t053758z-8658b5cf
  type: exec-result
  task_id: PJR-DX50
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-DX50/20261122T053758758Z-a7c78a3a/plan.md
  started_at: "2026-11-22T05:37:59.010Z"
  completed_at: "2026-11-22T05:47:11.345Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 2 回目の指摘（「機能」がテストの機能か本番の機能か不明で、何が保証されていないかが分からない）に対応し、`docs/test_note.md` を本番（アプリ）の 7 機能（トップと同意、質問（3 つの見積もりモード）、入力欄、計算の依頼、結果（給付・貸付・窓口）、共有、エラーの画面）を軸に再構成した。
- 各機能の冒頭に「保証していること」「保証していないこと」の結論を `viewpoints.yaml` から生成して置いた。互換・a11y・見た目・通しの操作は別軸の `qualities` とし、機能 × 観点の表で示した。
- 「保証していないこと」の節は、テストが通っても本番で起こりうるリスク 6 件を、根拠のテストファイルや設定とともに先頭に置く形にした。
- 検証: `python tools/test_report/report.py --write-test-note`、`make test-report`（1248 件、対象 153、未分類 0）、`python -m pytest tools/test_report`（34 件）、dashboard の lint と `pretty:check`、個票の Prettier が通った。`flake8`・`ruff`・`markdownlint` は承認待ちで未実行。

## 2. 変更ファイル

- `openfisca-japan:docs/dev_note.md`: フロントエンドのテストの節に、`test_note.md` への案内を反映した。
- `openfisca-japan:docs/index.md`: 開発ドキュメントの案内に、`test_note.md` の説明を反映した。
- `openfisca-japan:docs/test_note.md`: 本番の 7 機能を軸に再構成した。機能ごとの「保証していること／保証していないこと」、機能 × 観点の表、機能ごとのファイル表を生成区間に差し込み、「保証していないこと」の節を本番リスク 6 件から始める形に書き直した。
- `openfisca-japan:tools/test_report/README.md`: 機能と観点の 2 軸構成、および `features`・`qualities` の書き方を反映した。
- `openfisca-japan:tools/test_report/report.py`: `--write-test-note` の生成処理を、新しい `features`・`qualities` の構造に合わせて変更した。機能ごとの結論、機能 × 観点の表、観点列を持つファイル表を出力する。
- `openfisca-japan:tools/test_report/test_report.py`: 新しい構造に合わせて pytest を更新した（34 件）。生成区間が文書と一致するかの確認を含む。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: `features`（`guarantees`・`risks` を持つ 7 機能）と `qualities`（`compatibility`・`a11y`・`visual`・`journey`）を定義した。機能ごとの説明の正本は引き続きこのファイルに置く。

## 3. 申し送り

- `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` と `python -m ruff check tools/test_report` は executor が承認待ちで実行できていない。`requires_human` のため、openfisca-japan の worktree で実行する必要がある。
- `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md` も未実行である。Prettier の確認は通っている。
- Not run (waiting for approval): in openfisca-japan, `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py` and `python -m ruff check tools/test_report`. specdojo-orchestrator should run them in the worktree.
- Not run (waiting for approval): in the project repo, `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md`. Prettier check passed.
- Feature split: kept the 7 proposed features (トップと同意, 質問（3 つの見積もりモード）, 入力欄, 計算の依頼, 結果（給付・貸付・窓口）, 共有, エラーの画面) without adding, splitting or merging. 計算の依頼 includes choosing candidate programmes from the user's concerns; it is separate from 結果 because the no-contract-test risk sits there. The privacy policy screen is excluded in `exclusions`, so it is folded into トップと同意. Reasons are also in the ticket's results section.
- Quality aspects: split into `qualities` (`compatibility`・`a11y`・`visual`・`journey`), shown as one feature × aspect table (cells name the layer or 「なし」) plus an 観点 column in each feature's file table. Columns were chosen over one table per aspect so gaps show per feature (e.g. 共有 has no 互換・見た目・通しの操作; 計算の依頼 has no a11y).
- Conclusions: the source is `features[].guarantees`・`risks`, which are generated into the doc. Per-file descriptions are pulled from `test_descriptions`, so nothing is written twice. Future plans are not written in `test_note.md` (that would mean putting register IDs in upstream docs).
- docs/ is not covered by prettier. If someone formats `docs/test_note.md,` the generated region will differ and pytest will fail; restore it with `python tools/test_report/report.py --write-test-note`.
- 適用外の検証: `specdojo catalog validate`（.specdojo/specdojo.config.json does not set `catalog_path` for prj-0001）
- 適用外の検証: `npm test`（The project package.json test script is the npm init placeholder (echo "Error: no test specified" && exit 1)）
- 適用外の検証: `npm run validate:schema:file`（The project repository has no validate:schema:file script and no changed `*.yaml/*.yml` file; the only YAML change is in openfisca-japan, which has no such script）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-dx50-frontend-test-note.md`（Waiting for approval in the agent sandbox, so it could not run; needs a run on the host or in the worktree）
- 人の確認が必要: `python -m flake8 tools/test_report/report.py tools/test_report/test_report.py`（Product-repo command waiting for approval in the agent sandbox; specdojo-orchestrator needs to run it in the worktree）
- 人の確認が必要: `python -m ruff check tools/test_report`（Product-repo command waiting for approval in the agent sandbox; specdojo-orchestrator needs to run it in the worktree）

## 4. 進め方

executor は 1 回目の構成を見直し、アプリの機能とテストの観点が混在していた問題を 2 軸に分けて解消した。機能ごとの結論と表は `viewpoints.yaml` を正本として `report.py` で生成し、`test_note.md` の目印の区間へ差し込む。人が書く節（層と役割、保証していないこと、レポートの読み方）は手書きのまま残した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-DX50` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch             | exec branch                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------ | ---------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-DX50` | `openfisca-japan` | `feature/frontend-test-report` | `feature/frontend-test-note` | merged | not applicable | `39eefcb8cb4ce908c324c81fe389ed4868e5c7ac` | 2026-11-22T05:47:19.241Z |

<!-- markdownlint-enable MD013 -->
