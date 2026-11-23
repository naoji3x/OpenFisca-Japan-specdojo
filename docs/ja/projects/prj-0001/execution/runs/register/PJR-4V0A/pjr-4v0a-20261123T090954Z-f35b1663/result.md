---
specdojo:
  id: prj-0001:xer-pjr-4v0a-20261123t090954z-f35b1663
  type: exec-result
  task_id: PJR-4V0A
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-4V0A/pjr-4v0a-20261123T090954Z-f35b1663/plan.md
  started_at: "2026-11-23T09:09:54.815Z"
  completed_at: "2026-11-23T09:23:42.379Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- openfisca-japan の dashboard で、オーケストレーターが上げた依存に合わせて、msw 3・pako 3・ESLint 10 / `@eslint-react/eslint-plugin` 5・Playwright 1.65.1 に関する誤りを直した。
- TypeScript 7.0.2 は tsc・build・test・build-storybook が通ったが、JavaScript の API（`lib/typescript.js`）がなく、typescript-eslint（peer が typescript &lt;6.1.0）と `tools/test_report/source_index.mjs` が止まるため、6.0.3 に戻した。
- 個票の 5. 対応結果に、上げた版の一覧、TypeScript 7 の結果、変更ファイル、未解決の点、CI の案、PR の分け方、上流への確認事項を記録し、作業内容の行はすべて `done` にした。
- executor の sandbox が openfisca-japan の npm・node・git・make を許さなかったため、build・test・lint・`make test-report`・見た目の比較は未実行。オーケストレーターが流す。

## 2. 変更ファイル

- `openfisca-japan:dashboard/.storybook/preview.ts`: msw 3 の指定の変更に合わせた。`frame.data`（`unknown`）を `{ request: Request }` として扱い、HTTP でないフレームは無視する（`_ASSUMPTION_`、Storybook のテストで確認が必要）。
- `openfisca-japan:dashboard/e2e/visual/docker.sh`: Playwright のイメージと版の確かめを 1.64.1 から 1.65.1 にそろえた。
- `openfisca-japan:dashboard/eslint.config.mjs`: 外した eslint-plugin-react に代えて、`@eslint-react/eslint-plugin` の flat config（recommended-typescript）に置き換えた。
- `openfisca-japan:dashboard/package-lock.json`: 依存の更新に伴うロックファイルの更新。
- `openfisca-japan:dashboard/package.json`: オーケストレーターによる依存の更新（マイナーとメジャー。TypeScript は 6.0.3 に戻した）。
- `openfisca-japan:dashboard/src/App.browser.test.tsx`: prettier 3.10 による整形（`npm run pretty`）。
- `openfisca-japan:dashboard/src/components/calculate/calculate.test.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/errors/FormResponseError.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/questions/question.browser.test.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/questions/template/questionFrame.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/result/result.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/result/resultShare.browser.test.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/result/shareLink.test.ts`: pako 3 の読み込みの変更に合わせてテスト側の読み込みを直した。
- `openfisca-japan:dashboard/src/components/result/shareLink.ts`: pako 3 の読み込みの変更で deflate が `undefined` になっていたため、読み込みを pako 3 の exports に合う書き方に直した。
- `openfisca-japan:dashboard/src/components/result/sharePresets.ts`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/components/top/topPage.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/hooks/calculate.ts`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/index.css`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/mocks/resultDetailsTestUtils.tsx`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/state.ts`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/state/questionDefinition.ts`: prettier 3.10 による整形。
- `openfisca-japan:dashboard/src/testSetup.ts`: msw 3 で `server.listen` の `onUnhandledRequest` の指定の型が通らなかった点を、msw の型定義に合わせて直した。

## 3. 申し送り

- `.github/workflows/test_frontend.yml` は保護された設定のため、書き換えていない。案は executor の `handoff` のとおり。
- 検査は未実行で、結果は個票の 5. 対応結果に追記が必要。`npm run lint` の新しい指摘の数と種類は不明。
- Product checks have not run after these fixes. The executor sandbox does not allow npm, node or git in openfisca-japan. In `dashboard`, run `npm ci`, `npm run build`, `npm run test`, `npm run test:ui`, `npm run lint`, `npm run pretty:check`, `npm run build-storybook` and `npm run test:e2e`. At the repo root, run `make test-report` and `bash e2e/visual/docker.sh compare`. Add the results to section 5 of the ticket.
- `npm run lint`: the new `@eslint-react` findings (count and type) are unknown. PJR-6KV3's try found `rules-of-hooks` 2 errors (plus `exhaustive-deps` 25, `set-state-in-effect` 22, `no-array-index-key` 17, 3 others). Fix the 2 errors once lint shows where they are; warnings are not fixed in the spike. Record the counts in the ticket.
- Protected configuration proposal (not edited): in `.github/workflows/test_frontend.yml`, change line 46 `image: mcr.microsoft.com/playwright:v1.64.1-noble` to `v1.65.1-noble` and the version check `'1.64.1'` on line 59 to `'1.65.1'`, to match `dashboard/e2e/visual/docker.sh`. Without it, the CI version check fails.
- `_ASSUMPTION_:` `.storybook/preview.ts` treats `frame.data` (typed `unknown`) as `{ request: Request }` and ignores non-HTTP frames. Confirm with Storybook tests that an unhandled `/calculate` still errors and other assets do not warn. Prettier 3.10 may format the edited product files (`preview.ts`, `eslint.config.mjs`) differently; if `pretty:check` fails, run `npm run pretty`.
- `dashboard/e2e/visual/snapshots/source.json` stays at 1.64.1 (baseline capture environment). If `compare` shows differences caused by Playwright 1.65.1, decide whether to recapture with `bash e2e/visual/docker.sh capture`.
- The previous versions of `@testing-library/jest-dom` and pako are not recorded (the executor could not read the old lock file with git). Fill them in from the `dashboard/package-lock.json` diff if needed.
- TypeScript 7: reverted to 6.0.3 because TypeScript 7.0.2 has no JS API (`lib/typescript.js`), which breaks typescript-eslint (peer `typescript &lt;6.1.0`) and `tools/test_report/source_index.mjs`. Recommendation: stay on 6 until typescript-eslint and the TypeScript JS API support 7, rather than keeping a `typescript6` alias. Upstream decision needed.
- 適用外の検証: `npm run validate:history-links`（package.json in the project repo has no validate:history-links script）
- 適用外の検証: `npm run validate:schema:file`（package.json has no such script and the executor changed no yaml file）
- 適用外の検証: `specdojo catalog validate`（Only a register ticket changed in the project repo; no catalog deliverable）
- 人の確認が必要: `npm --prefix openfisca-japan:dashboard run lint`（The executor sandbox blocks npm and node in openfisca-japan; the orchestrator runs lint and the other dashboard checks (build, test, test:ui, pretty:check, build-storybook, test:e2e)）
- 人の確認が必要: `make test-report (openfisca-japan root)`（The executor sandbox blocks node and make in openfisca-japan; the orchestrator runs it）
- 人の確認が必要: `bash e2e/visual/docker.sh compare (openfisca-japan:dashboard)`（Needs Docker on the host; the orchestrator runs it）

## 4. 進め方

オーケストレーターが dashboard の依存を上げた後に出た誤りを、executor が (1) msw 3 の型、(2) pako 3 の読み込み、(3) ESLint の flat config、(4) Playwright の版の固定の順に直した。直した内容と TypeScript 7 の結果は個票の 5. 対応結果に記録した。保護された CI の設定は編集せず、案を `handoff` に書いた。検査は sandbox の制約で流せず、オーケストレーターに任せた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-4V0A` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch           | exec branch                    | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------- | ------------------------------ | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-4V0A` | `openfisca-japan` | `spike/frontend-upgrade-all` | `feature/spike-remaining-deps` | merged | not applicable | `122158ce4290f6b7b068632dccc7ea6d5fc89308` | 2026-11-23T09:23:56.320Z |

<!-- markdownlint-enable MD013 -->
