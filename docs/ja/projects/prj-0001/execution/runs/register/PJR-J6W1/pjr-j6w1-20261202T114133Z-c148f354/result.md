---
specdojo:
  id: prj-0001:xer-pjr-j6w1-20261202t114133z-c148f354
  type: exec-result
  task_id: PJR-J6W1
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-J6W1/pjr-j6w1-20261202T114133Z-c148f354/plan.md
  started_at: "2026-12-02T11:41:33.815Z"
  completed_at: "2026-12-02T11:45:43.882Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-J6W1 では、プロダクトのコードを変えずに原因を調べ、個票の第 3〜6 節に結果を記録した。
- 原因は、ブラウザーの戻るが URL だけを変え、状態の機械へ `back` イベントを送らないことである。そのため機械は `result` のままになる。`result` 状態は `back` だけを受け付ける（questionState.ts の 1433〜1441 行）。question.tsx のマウント時 effect（312〜337 行）が再び `/result` へ移るため、答えを変えられない。
- PJR-W014 とは一部が共通の原因である。question.tsx の effect は共通だが、W014 では `result` に `reset` の遷移がなく `reset` が捨てられる。この項目ではイベントが送られない点が異なる。
- 個票には 3 つの修正案を長所と短所つきで挙げた。推奨は案 A で、Recoil が関係しないため、区切り 6.5 の直後に PJR-W014 と同じ変更で直す案である。対応策の行は `_UNDECIDED_` のままで、naoji が決める。
- サンドボックスではプロダクトのコマンドを流せなかったため、プロダクト側の確かめはすべて `requires_human` である。整形と markdownlint は通った。

## 2. 変更ファイル

- なし

## 3. 申し送り

- `evidence.changes` は空である。個票は runner 管理の変更として扱われ、`changed_files` には含めない。
- Decision for naoji: which fix to use (options A-C in section 5.3 of the ticket) and when (recommended: option A right after checkpoint 6.5, in one change with PJR-W014). The 対応策 row stays `_UNDECIDED_`.
- After integration, the orchestrator should run `npm --prefix openfisca-japan/dashboard run test:browser -- src/appFlow.browser.test.tsx` and confirm that both `it.fails` tests are recorded as failing as intended, and that the PJR-J6W1 test stops while waiting for `shown('子どもの人数')` in `answerOneChild`.
- After integration, the orchestrator should run `npm --prefix openfisca-japan/dashboard run test:unit -- src/state/questionState.model.test.ts` as a baseline. Optionally bundle and run the scratch probe `tmp/pjr-j6w1/probe.ts`. Expected: after reaching `result` in simple mode, `reset` then mode then `next` stays in `result`, and `back` returns to `子どもの人数`.
- PJR-W014 should record the same shared-cause finding: the last step (the question.tsx effect at lines 312-337) is shared, but the missing piece differs (`reset` has no transition in `result`, versus no event at all).
- 適用外の検証: `npm run validate:history-links`（package.json has no validate:history-links script）
- 適用外の検証: `npm run validate:catalog`（package.json has no validate:catalog script and project prj-0001 does not set `catalog_path` in .specdojo/specdojo.config.json）
- 適用外の検証: `npm run validate:schema:file`（package.json has no validate:schema:file script and no YAML deliverable was changed）
- 人の確認が必要: `npm --prefix openfisca-japan/dashboard run test:unit -- src/state/questionState.model.test.ts`（The sandbox did not allow product repository commands; the orchestrator should run this after integration）
- 人の確認が必要: `npm --prefix openfisca-japan/dashboard run test:browser -- src/appFlow.browser.test.tsx`（Needs a real browser (Playwright); confirm that both it.fails tests are recorded as failing as intended）

## 4. 進め方

プロダクトのコードは直さず、状態の機械と画面の effect を読んで原因を特定した。結果を個票に記録し、PJR-W014 との共通点と相違点、修正案 A〜C を整理した。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-J6W1` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch | exec branch                         | state     | PR             | commit snapshot             | recorded at              |
| ------------------- | ----------------- | ------------------ | ----------------------------------- | --------- | -------------- | --------------------------- | ------------------------ |
| `prj-0001:PJR-J6W1` | `openfisca-japan` | `develop`          | `feature/frontend-back-from-result` | unchanged | not applicable | not applicable (no changes) | 2026-12-02T11:45:51.308Z |

<!-- markdownlint-enable MD013 -->
