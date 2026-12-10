---
specdojo:
  id: prj-0001:xer-pjr-hf29-20261210t132547z-fffdf67e
  type: exec-result
  task_id: PJR-HF29
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-HF29/20261210T132547Z-fffdf67e/plan.md
  started_at: "2026-12-10T13:25:47.835Z"
  completed_at: "2026-12-10T13:32:56.091Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-HF29 の 3 回目の作業として、契約テストの世帯を作る `dashboard/contract/conditions.ts` を役割ごとに 4 ファイルへ分割しました。動きは変えていません。条件の表は `conditions.ts` に残し、世帯の JSON の作り方の入口は `householdFlow.ts`、代表の答えは `representatives.ts`、変数名の収集は `variableNames.ts` に置きました。各ファイルの冒頭に役割とつながりを書きました。
- `contract.test.ts` の import と失敗時の文面、`docs/dev_note.md` と `docs/test_note.md` の参照を新しい構成に合わせました。個票の作業内容と対応結果も更新しました。個票は runner 管理の変更なので `changed_files` には含めません。
- contract の vitest は 184 件が通り、再生成した出力はディスク上のファイルと一致しました。バックエンドの契約テストも通りました（378 passed、101 xfailed）。型検査、`npm run lint`、`npm run pretty:check`、レポート生成も通りました。`make check-style` と製品リポジトリでの `git status` は、サンドボックスで実行できず `requires_human` です。

## 2. 変更ファイル

- `openfisca-japan:dashboard/contract/conditions.ts`: 条件の表（`factors` と `answerFor` など）だけを残し、世帯の作り方・代表の答え・変数名の収集を他ファイルへ移しました。冒頭に役割とつながりを書きました。動きは変えていません。
- `openfisca-japan:dashboard/contract/contract.test.ts`: 分割後のファイルを読むよう import を直し、失敗時の文面も新しい構成に合わせました。
- `openfisca-japan:docs/dev_note.md`: 質問を足したときに何を足せばよいかの案内で、分割後のファイル名を参照するよう直しました。
- `openfisca-japan:docs/test_note.md`: 契約テストの説明で、分割後のファイル構成を参照するよう直しました。
- `openfisca-japan:dashboard/contract/householdFlow.ts`: 新規ファイルです。状態機械を通して質問の答えごとに世帯の JSON を作る入口で、冒頭に全体の流れを書きました。
- `openfisca-japan:dashboard/contract/representatives.ts`: 新規ファイルです。型ごとの代表の答え、`broadest`、`residences` を `conditions.ts` から移しました。
- `openfisca-japan:dashboard/contract/variableNames.ts`: 新規ファイルです。送る JSON に現れる変数名の収集を `conditions.ts` から移しました。

## 3. 申し送り

- `dashboard/contract/` は `npm run lint` の対象外（`eslint src`）で、CI でも `contract/tsconfig.json` の型検査を流していません。これは naoji の判断事項として executor が挙げています。
- 統合のあと、製品のリポジトリで `git status` を流し、生成物（`cases.json`・`households/`・`answers/`・`answers.json`・`variable_names.json`）に変更がないことを確かめる（`requires_human`、サンドボックスで git を起動できなかった）。変更は `dashboard/contract/` の `conditions.ts`・`contract.test.ts`・新規の `householdFlow.ts`・`representatives.ts`・`variableNames.ts` と、`docs/dev_note.md`・`docs/test_note.md` だけのはずである。
- `make check-style`（flake8・ruff）は承認待ちで起動できず `requires_human`。3 回目は Python のファイルを変えていないが、2 回目の FS003 の修正（`tools/test_report/test_report.py`）の確かめを含めて、統合のあとに orchestrator が流す。
- naoji の判断が要る: `dashboard/contract/` は分ける前から `npm run lint`（`eslint src`、`eslint.config.mjs` の `files` も `src/**`）の対象外で、CI の型の検査も `contract/tsconfig.json` を流していない。CI でも効かせるには `eslint.config.mjs`・`package.json` の `lint`・`test_frontend.yml` を変える必要があり、CI の設定を変えない条件（完了条件 12）に当たるため変えていない。
- `make test-contract` の時間は 3 回目に 8.23 秒（2 回目は 4.73 秒）。生成物と件数は同じなので、マシンの負荷の差とみている。
- 人の確認が必要: `make check-style`（flake8 needs approval in the sandbox; the orchestrator runs it after integration）
- 人の確認が必要: `git status (product repository)`（git could not be run in the sandbox; check after integration that generated outputs are unchanged）

## 4. 進め方

executor が報告した変更と検証結果だけを根拠に、ファイルごとの変更内容を整理しました。個票は runner 管理の変更なので扱っていません。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-HF29` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                              | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | ---------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-HF29` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/contract-households-per-answer` | merged | not applicable | `08579ffb563082fd17d518e46ad4b7ad3d67baed` | 2026-12-10T13:33:07.975Z |

<!-- markdownlint-enable MD013 -->
