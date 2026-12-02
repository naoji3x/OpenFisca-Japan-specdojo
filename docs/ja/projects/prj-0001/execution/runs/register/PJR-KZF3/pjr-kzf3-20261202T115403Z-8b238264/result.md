---
specdojo:
  id: prj-0001:xer-pjr-kzf3-20261202t115403z-8b238264
  type: exec-result
  task_id: PJR-KZF3
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-KZF3/pjr-kzf3-20261202T115403Z-8b238264/plan.md
  started_at: "2026-12-02T11:54:03.891Z"
  completed_at: "2026-12-02T12:01:52.048Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-J6W1 と PJR-W014 の両方の案 A を 1 つの変更として適用した。結果の画面からブラウザーで戻ったときと、結果のあとにモードを選び直したときに、答え直せるようにする変更である。
- 質問の画面の effect は、結果へ移ったときだけ `/result` へ移る。状態機械が結果の状態のまま画面を開き直したときは、`back` を 1 回送る。状態機械では結果の状態が `reset` を受け付ける。`reset` で履歴は空になるが、前の回の答えは残る。
- `it.fails` だったテスト 2 件を `it` に戻した。結果のあとの `reset` を確かめるテストを追加した。テスト分類の定義と、フロントエンドのテストノートも更新した。
- executor が実行できた検査は通った。具体的には `python tools/test_report/report.py --write-test-note`、`make test-report`、`python -m pytest tools/test_report`（64 件）、個票の prettier と markdownlint である。
- dashboard の `tsc`、`lint`、`pretty:check`、`test`、`test:ui`、`build`、`test:e2e` と手動の StrictMode 確認は、サンドボックスで npm・npx・ブラウザーを流せず `requires_human` である。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/appFlow.browser.test.tsx`: `it.fails` だった 2 件のテストを `it` に戻した。結果からのブラウザーの戻りと、モードの選び直しの修正を確かめる。
- `openfisca-japan:dashboard/src/components/questions/question.tsx`: 質問の画面の effect を変更した。`/result` へ移るのは結果へ移ったときだけにした。状態機械が結果の状態のまま画面が開いたときは、`back` を 1 回送る。
- `openfisca-japan:dashboard/src/state/questionState.test.ts`: 結果のあとに `reset` を送るテストを追加した。
- `openfisca-japan:dashboard/src/state/questionState.ts`: 結果の状態が `reset` を受け付けるようにした。`reset` で履歴は空にするが、前の回の答えは残す。
- `openfisca-japan:docs/frontend_test_note.md`: 手書きの節を編集し、生成の節を再生成した。再生成を再度流しても差分は出なかった。
- `openfisca-japan:tools/test_report/viewpoints.yaml`: 新しいテストの分類と観点の説明を更新した。新しいテストは `transition:back` に分類される。

## 3. 申し送り

- 案 A の既知の欠点として、ブラウザーの進むで `/result` に行くと、前の世帯の結果が表示される。
- After integration, run in openfisca-japan/dashboard: `npx tsc --noEmit`, `npm run lint`, `npm run pretty:check`, `npm run test`, `npm run test:ui`, `npm run build`, then `npm run test:e2e` (30 tests). The executor sandbox did not allow npm or npx in the product repository.
- Check by hand that StrictMode does not send `back` twice: `npm run dev`, finish かんたん見積もり to the result, press browser back. `子どもの人数` should appear; `配偶者はいますか？` means `back` was sent twice. The Browser Mode tests do not use StrictMode, so they cannot catch this.
- Answers from the previous mode leak in, not fixed: `toOpenFiscaHousehold` in dashboard/src/state/convert.ts reads every answer regardless of mode (only disaster-only fields are gated by `isDisasterMode`), so choosing another mode after a result still sends old answers such as `年齢`, `預貯金`, `仕事`, `家を借りたいですか？` and `困りごとはありますか？`. Whether to fix this needs naoji's decision (details in ticket 5.2).
- Known downside of option A: using browser forward to reach /result shows the previous household's result.
- Work item 4 in the ticket stays `open` until the orchestrator has run the npm/npx checks above.
- 適用外の検証: `specdojo catalog validate`（prj-0001 does not set `catalog_path` in .specdojo/specdojo.config.json）
- 適用外の検証: `npm run validate:history-links`（The project repository's package.json has no validate:history-links script）
- 人の確認が必要: `npx tsc --noEmit`（Run in openfisca-japan/dashboard after integration; npx in the product repository was not allowed in the sandbox）
- 人の確認が必要: `npm run lint`（Run in openfisca-japan/dashboard after integration; npm in the product repository was not allowed in the sandbox）
- 人の確認が必要: `npm run pretty:check`（Run in openfisca-japan/dashboard after integration; npm in the product repository was not allowed in the sandbox）
- 人の確認が必要: `npm run test`（Run in openfisca-japan/dashboard after integration; confirm the state machine path tests pass unchanged and the new reset test passes）
- 人の確認が必要: `npm run test:ui`（Needs a browser; confirm the two tests in appFlow.browser.test.tsx that were it.fails now pass as it）
- 人の確認が必要: `npm run build`（Run in openfisca-japan/dashboard after integration; npm in the product repository was not allowed in the sandbox）
- 人の確認が必要: `npm run test:e2e`（Run after npm run build; needs a browser; expect 30 tests）
- 人の確認が必要: `npm run dev (manual StrictMode check of back after browser back from the result)`（Needs a dev server and a browser; confirm that 子どもの人数 appears）

## 4. 進め方

個票の判断どおり、両方の対応結果の案 A を 1 つの変更として適用した。質問の画面の effect で結果への遷移と開き直しを分け、状態機械の結果の状態に `reset` を足した。前の回の答えは残す。検査は executor で流せたものを流し、npm と npx とブラウザーが要るものは `requires_human` として申し送った。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-KZF3` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                    | exec branch                                | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------------- | ------------------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-KZF3` | `openfisca-japan` | `feature/frontend-result-restart-fix` | `feature/frontend-result-back-restart-fix` | merged | not applicable | `19eb942f46209036ab29bfc87685a44ca0486d01` | 2026-12-02T12:02:11.085Z |

<!-- markdownlint-enable MD013 -->
