---
specdojo:
  id: prj-0001:xer-pjr-hf29-20261208t134738z-2e89fab8
  type: exec-result
  task_id: PJR-HF29
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-HF29/20261208T134738Z-2e89fab8/plan.md
  started_at: "2026-12-08T13:47:38.649Z"
  completed_at: "2026-12-08T14:03:50.564Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 契約テストの世帯の JSON を、質問の状態機械を通して質問の答えを 1 つずつ差し替えて自動で作るようにした。差し替えは 112 件で、55 の質問をすべて差し替え、着かない質問は 0 件。32 の組み合わせ（c01〜c32）、`cases.json`、`variable_names.json` は変わらない。
- `/calculate` と `/spec` の契約テストを、答えの差し替えの世帯にも流すようにした。`make test-report` の契約の節と `contract_answers.csv`、道具のテストと README、`docs/test_note.md`、`docs/dev_note.md` の「質問を足したとき」も合わせた。
- 検証は、executor が各 target の中身のコマンドを直接流して通った。内訳は vitest 152 passed、契約 pytest 378 passed・101 xfailed、mocks 系 10 passed と 5 passed、道具のテスト 72 passed、tsc・eslint・prettier も通った。`make` 経由の `make check-style`、`make test-contract`、`make check-contract-households` はサンドボックスで流せず、`requires_human` として残る。

## 2. 変更ファイル

- `openfisca-japan:Makefile`: コメントだけを変更した。
- `openfisca-japan:dashboard/contract/conditions.ts`: 状態機械を通して質問ごとに答えを 1 つずつ差し替えた世帯を作る処理を足した。はい/いいえと複数選択の代表の答えの先頭は「いいえ」「選ばない」に並べ替えた。変数の名前の照合の起点は従来どおり `broadest` のままにした。
- `openfisca-japan:dashboard/contract/contract.test.ts`: 答えの差し替えの世帯を作って `dashboard/contract/answers/` と `answers.json` に書き出し、着かない質問がないことを確かめるテストを足した。
- `openfisca-japan:docs/dev_note.md`: 「質問を足したとき」に、答えの差し替えの世帯が自動で作られ、契約側は手で直さずに確かめられることを書いた。
- `openfisca-japan:docs/test_note.md`: 契約テストに答えの差し替えの世帯が加わったことを反映した。
- `openfisca-japan:tests/contract/conftest.py`: 答えの差し替えの世帯を読み込む fixture と、契約の結果の記録を足した。
- `openfisca-japan:tests/contract/test_calculate.py`: 答えを差し替えた世帯を `/calculate` と仕様の照合に送るテストを足した。
- `openfisca-japan:tools/test_report/README.md`: 契約の節の新しい項目と `contract_answers.csv` を説明に反映した。
- `openfisca-japan:tools/test_report/report.py`: 契約の節に、答えの差し替え・成功・仕様に合わない（うち既知）・着かない質問の件数を出すようにした。また `contract_answers.csv` を出すようにした。
- `openfisca-japan:tools/test_report/test_report.py`: 報告の変更に合わせてテストを足し、直した。
- `openfisca-japan:dashboard/contract/answers.json`: 答えを差し替えた 112 世帯の一覧（新規、44,735 バイト）。ID は作る順の連番。
- `openfisca-japan:dashboard/contract/answers/`: 112 件（追加 112 件）

## 3. 申し送り

- `dashboard/contract/answers/a001.json` から `a112.json` までは、答えを 1 つ差し替えた世帯の JSON を 1 世帯 1 ファイルで置いた新規ファイルで、合計 759,710 バイト。個別の説明は省略する。
- 統合のあとに製品のリポジトリで `make check-style`（flake8・ruff）、`make test-contract`、`make check-calculate-mocks`、`make check-contract-households`、`make test-report` を `make` 経由で流す。executor のサンドボックスでは `make`・`flake8`・`ruff` の起動が承認待ちになり流せなかった（中身の pytest・vitest・report.py は直接流してすべて通った）。
- 製品のリポジトリの変更ファイル（git の状態）は、サンドボックスで git を起動できず確かめていない。変更したもの: `openfisca-japan:dashboard/contract/conditions.ts`、`openfisca-japan:dashboard/contract/contract.test.ts`、`openfisca-japan:dashboard/contract/answers.json`（新規）、`openfisca-japan:dashboard/contract/answers/a001.json`〜`a112.json`（新規）、`openfisca-japan:tests/contract/test_calculate.py`、`openfisca-japan:tests/contract/conftest.py`、`openfisca-japan:tools/test_report/report.py`、`openfisca-japan:tools/test_report/test_report.py`、`openfisca-japan:tools/test_report/README.md`、`openfisca-japan:docs/test_note.md`、`openfisca-japan:docs/dev_note.md`、`openfisca-japan:Makefile`（コメントだけ）。
- 製品のリポジトリの `tmp/hf29_summary.py` は調べのための一時ファイルで、削除の承認が下りず残っている。`.gitignore` の `/tmp` に入るためコミットはされない。
- executor が決めたこと（個票の対応結果に理由とともに記載済み）: 差し替える世帯員は、質問ごとに起点の流れで最初に聞かれた世帯員だけ（あなた 105・1 人目の子ども 6・配偶者 1）。置き場は 1 世帯 1 ファイル（`dashboard/contract/answers/aNNN.json`、112 ファイル 759,710 バイト）と一覧 `answers.json`（44,735 バイト）で、ID は作る順の連番。
- はい/いいえと複数選択の代表の答えの先頭を「いいえ」「選ばない」に並べ替えた。変数の名前の照合の起点は従来どおり「はい」「すべて選ぶ」のまま（`broadest`）とした。照合の起点も先頭にすると `variable_names.json` から 5 つの名前が抜けたため。
- `make test-contract` の時間（pytest の報告）: 変える前 3.40 秒（242 passed・12 xfailed）、変えたあと 4.18〜5.00 秒（378 passed・101 xfailed）。
- 適用外の検証: `npm run validate:history-links`（プロジェクトの package.json に validate:history-links のスクリプトがない）
- 人の確認が必要: `make check-style`（サンドボックスで make・flake8・ruff の起動が承認待ちになり流せない。統合のあとに orchestrator が流す）
- 人の確認が必要: `make test-contract`（make の起動が承認待ちで流せない。中身の pytest は直接流して通った。統合のあとに make 経由で流す）
- 人の確認が必要: `make check-contract-households`（make の起動が承認待ちで流せない。中身の vitest は直接流して通った。統合のあとに make 経由で流す）

## 4. 進め方

状態機械の質問ごとに、起点の流れで最初に聞かれた世帯員だけの答えを代表の型ごとに差し替えた世帯を自動で作った。差し替えた世帯は `/calculate` と `/spec` の契約テストに送る。正しさの判定はバックエンド側が受け持つ。factors の 32 の組み合わせは手で設計したものなので、そのまま残した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-HF29` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                              | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | ---------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-HF29` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/contract-households-per-answer` | merged | not applicable | `3b440f19528b5816367ed46300ea4b3d216d2bcf` | 2026-12-08T14:04:03.471Z |

<!-- markdownlint-enable MD013 -->
