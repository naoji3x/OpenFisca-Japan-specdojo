---
specdojo:
  id: prj-0001:xer-pjr-nh2k-20261123t074310z-e4a8eb6a
  type: exec-result
  task_id: PJR-NH2K
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-NH2K/pjr-nh2k-20261123T074310Z-e4a8eb6a/plan.md
  started_at: "2026-11-23T07:43:11.090Z"
  completed_at: "2026-11-23T07:52:30.718Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- React 19 / React Router 7 への更新後に残っていた `tsc` の誤り 6 件を、`dashboard` 側のソース修正で解消した。
- `fallbackElement` の削除は表示を変えない。ルートに `loader` が無く、`GenericError` は 6 でも表示されていなかったため。読み込み中の表示が要る場合はルートの `HydrateFallback` に置く。
- `react-router-dom` は 7 でも使えるため `react-router` への置き換えはしていない。
- 直した後の検査（`tsc`・build・test・`test:ui`・lint・storybook・E2E・見た目の比較・`make test-report`）は executor 環境で実行できず `requires_human` となった。オーケストレーターが流す。
- 個票の作業内容を `done` にし、「5. 対応結果」に版・修正内容・動きの違い・詰まった点・PR の単位案・相談事項を記録した。

## 2. 変更ファイル

- `tmp/peers.js`: 1 回目の調査用の使い捨てファイル（未追跡）。使っておらず、`tmp/` はコミットから外れる。
- `openfisca-japan:dashboard/package-lock.json`: 同じ `npm install` による依存の lock 更新。executor は再編集していない。
- `openfisca-japan:dashboard/package.json`: オーケストレーターが実行した `npm install` による更新。react・react-dom 19.3.1、@types/react・@types/react-dom 19.3.0、react-router-dom 7.18.6 に上がった。executor は再編集していない。
- `openfisca-japan:dashboard/src/App.tsx`: `RouterProvider` から `fallbackElement` と `future` を削除し、不要になった `GenericError` の import も削除した（`tsc` 誤り 1）。
- `openfisca-japan:dashboard/src/components/layout/uiCompatibility.browser.test.tsx`: `MemoryRouter` の `future` 指定を 2 か所削除した（`tsc` 誤り 2・3）。
- `openfisca-japan:dashboard/src/components/result/helpDesk.tsx`: JSX の名前空間エラーを、戻り値の型を `React.JSX.Element` にして解消した（`tsc` 誤り 6）。
- `openfisca-japan:dashboard/src/mocks/resultTestUtils.tsx`: `MemoryRouter` の `future` 指定を 2 か所削除した（`tsc` 誤り 4・5）。

## 3. 申し送り

- PR の単位の案：1) React 19 と型、2) React Router 7（`future` と `fallbackElement` を消す）、3) 見た目の比較や Storybook で Chakra UI 2 に差が出た場合だけ Chakra UI 3 を先にする。
- `react-router` への改名をするかは、PR の単位 2 で決める。
- 直したあとの検査（`npx tsc --noEmit -p .`・`npm run build`・`npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`、ルートの `make test-report`、`bash e2e/visual/docker.sh compare`）はオーケストレーターが流す。executor の環境では `npm`・`npx`・`git -C` が承認待ちで止まるため流していない。
- `fallbackElement` の削除：ルートに `loader` が無いので、`GenericError` は 6 でも表示されておらず、表示は変わらない。読み込み中の表示が要るなら、ルートの `HydrateFallback` に置く。上流に相談する点として個票に書いた。
- `react-router-dom` は 7 でも使えるので、`react-router` には改名していない。改名するかは PR の単位 2（React Router 7）で決める。
- PR の単位の案：1) React 19 と型、2) React Router 7（`future` と `fallbackElement` を消す）、3) 見た目の比較や Storybook で Chakra UI 2 に差が出た場合だけ、Chakra UI 3 を先にする。
- `tmp/peers.js` は 1 回目の使い捨てのファイルで、使っていない。`tmp/` はコミットから外れる。
- 適用外の検証: `npm run validate:schema:file`（プロジェクトの package.json にこの script が無い）
- 適用外の検証: `npm run validate:history-links`（プロジェクトの package.json にこの script が無い）
- 適用外の検証: `npm run validate:catalog`（プロジェクトの package.json にこの script が無い）
- 人の確認が必要: `npx tsc --noEmit -p .`（`openfisca-japan:dashboard` で。executor の環境では `npm`・`npx` を dashboard で打つと承認待ちで止まるため、再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `npm run build`（`openfisca-japan:dashboard` で。再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `npm run test`（`openfisca-japan:dashboard` で。直す前は 1,100 件が通った（オーケストレーター）。直したあとはオーケストレーターが流す）
- 人の確認が必要: `npm run test:ui`（`openfisca-japan:dashboard` で。直す前は 141 件が通り、`it.fails` の 2 件が期待どおりに失敗した。直したあとはオーケストレーターが流す）
- 人の確認が必要: `npm run lint`（`openfisca-japan:dashboard` で。再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `npm run build-storybook`（`openfisca-japan:dashboard` で。再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `npm run test:e2e`（`openfisca-japan:dashboard` で、`build` のあとに。再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `make test-report`（`openfisca-japan` のルートで。再開の指示に従ってオーケストレーターが流す）
- 人の確認が必要: `bash e2e/visual/docker.sh compare`（見た目の比較。Docker が要るので、オーケストレーターが流す）

## 4. 進め方

再開の指示にある `tsc` の誤り 6 件だけを最小の修正で直した。React Router 7 で不要になった `future` と `fallbackElement` を削除し、JSX の型は `React.JSX.Element` にした。検査はオーケストレーターが流す前提で、executor は実行していない。結果と詰まった点は個票の「5. 対応結果」に書いた。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-NH2K` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch           | exec branch                     | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ---------------------------- | ------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-NH2K` | `openfisca-japan` | `spike/frontend-upgrade-all` | `feature/spike-react19-router7` | merged | not applicable | `f7042c4bc31e1440cfe830472b576b3e512ffbaa` | 2026-11-23T07:52:41.027Z |

<!-- markdownlint-enable MD013 -->
