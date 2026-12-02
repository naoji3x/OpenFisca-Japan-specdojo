---
specdojo:
  id: prj-0001:xer-pjr-8xwt-20261202t143404z-228208ac
  type: exec-result
  task_id: PJR-8XWT
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-8XWT/pjr-8xwt-20261202T143404Z-228208ac/plan.md
  started_at: "2026-12-02T14:34:05.334Z"
  completed_at: "2026-12-02T15:02:53.274Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- 計算 API のモック 3 組（`benefit-only`・`both`・`loan-only`）を、契約テストの道具（`--update-calculate-mocks` 付きの pytest。`make calculate-mocks` と同じ）で本物のバックエンドから作り直した。手では値を書いていない。
- 作り直したモックの値は、個票に書かれた 7 つの値と一致した。`KNOWN` は空である。
- story、Browser Mode、E2E の金額の期待値と、dev・test・frontend test の各ノートを、新しい金額に合わせた。
- 検証はすべて通った。内訳は、契約テスト 219 件が通り 1 件が既知の xfail、`check-calculate-mocks` 15 件、unit 787 件、`test:ui` 141 件（期待された失敗が 2 件）、E2E 30 件、型検査、lint、整形、build である。
- 未了は、見た目の比較のスナップショットの撮り直しである。Docker でしか撮れないため `requires_human` とし、統合後に orchestrator が撮り直す。
- プロダクトのリポジトリの git が承認待ちで流せず、`c08192c` との差分は確認していない。値と期待値は、ファイルを読むことと、テストを流すことで確かめた。

## 2. 変更ファイル

- `openfisca-japan:dashboard/e2e/DetailedCalculation.spec.ts`: E2E の金額を含むボタン名の期待値を、作り直したモックの金額に合わせた。
- `openfisca-japan:dashboard/e2e/helpers.ts`: E2E の補助関数の金額の期待値を、新しいモックの値に合わせた。
- `openfisca-japan:dashboard/src/appFlow.browser.test.tsx`: 画面の操作で流れを確かめる Browser Mode テストの金額の期待値を、新しい金額に合わせた。
- `openfisca-japan:dashboard/src/components/layout/uiCompatibility.browser.test.tsx`: 画面幅のテストの金額を含むボタン名の期待値を、新しい金額に合わせた。
- `openfisca-japan:dashboard/src/components/result/result.stories.tsx`: 結果の story の金額の期待値を、新しい金額に合わせた。`both` の児童扶養手当は最小と最大が同じになった。
- `openfisca-japan:dashboard/src/mocks/calculate/benefit-only.response.json`: 本物のバックエンドから作り直した。児童扶養手当の最小は 11010、最大は 46680 になった。
- `openfisca-japan:dashboard/src/mocks/calculate/both.response.json`: 本物のバックエンドから作り直した。児童扶養手当は最小・最大とも 46690、生活支援費は 200000、緊急小口資金は 100000 になった。
- `openfisca-japan:dashboard/src/mocks/calculate/loan-only.response.json`: 本物のバックエンドから作り直した。緊急小口資金は 100000 になった。
- `openfisca-japan:dashboard/src/mocks/calculateFixtures.ts`: モックの差し替えに合わせて、フィクスチャの定義を更新した。
- `openfisca-japan:docs/dev_note.md`: モックを本物から作り直す手順と現状を、文書に反映した。
- `openfisca-japan:docs/frontend_test_note.md`: 生成された節が古かったため、`report.py --write-test-note` で作り直した。
- `openfisca-japan:docs/test_note.md`: モックと本物の比べの現状（差分 0 件）を文書に反映した。
- `openfisca-japan:tests/contract/test_calculate_mocks_real.py`: 契約テストの本物との比べを更新した。差分を許す `KNOWN` は空にした。

## 3. 申し送り

- `make` はサンドボックスで流せないため、`make` の中身と同じ pytest と python のコマンドを直接流した。統合後に `make` 自体で流すこと。
- Visual-comparison snapshots not retaken: the 3 result screens (`result-benefit-only`, `result-both`, `result-loan-only`) on desktop and mobile in `dashboard/e2e/visual/snapshots/` need retaking. The ARIA snapshots still show old amounts such as `児童扶養手当 1~4.5 万円/月`. After integration, the orchestrator should retake them in Docker (`e2e/visual/docker.sh`), check the diff, and commit them separately.
- `make` cannot run in the sandbox, so the bodies of `make test-contract`, `make check-calculate-mocks`, `make calculate-mocks` and `make test-report` were run directly with the same pytest and python commands. After integration, run them through `make` itself.
- The product repository's git commands needed approval in the sandbox, so the diff against `c08192c` could not be checked. The values and expectations were checked by reading the files and by running the tests.
- 人の確認が必要: `e2e/visual/docker.sh (visual comparison snapshot update)`（Docker only; the orchestrator retakes the result 3 screens x desktop/mobile after integration and commits them separately）

## 4. 進め方

前の実行で agent が混在していたため、作業ツリーの変更をすべて読み直して完了条件と照らした。モックはツールで作り直し、手では値を書かなかった。作り直した値を個票の 7 つの値と照合し、期待値を持つテストと文書を合わせたうえで、unit、UI、E2E、契約テストを流して確かめた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-8XWT` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch                  | exec branch                                  | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------------- | -------------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-8XWT` | `openfisca-japan` | `feature/frontend-backend-contract` | `feature/frontend-calculate-mocks-from-real` | merged | not applicable | `2fc6f31a026c10fe7006c1f8d25a4abb6927853e` | 2026-12-02T15:03:00.572Z |

<!-- markdownlint-enable MD013 -->
