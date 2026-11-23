---
specdojo:
  id: prj-0001:xer-pjr-93ng-20261123t013919z-119004ca
  type: exec-result
  task_id: PJR-93NG
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-93NG/pjr-93ng-20261123T013919Z-119004ca/plan.md
  started_at: "2026-11-23T01:40:25.268Z"
  completed_at: "2026-11-23T01:44:16.996Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-93NG の調査の結果、修正は不要と判断した。アプリ内では `frontendHouseholdAtom` は、バックエンドの `result` が届く前にだけ設定される。設定元は `question.tsx` の回答と、`result.tsx` の共有 URL マウント時の effect である。そのため、フロントエンドの結果だけが後から変わって制度の一覧が古いまま残る場面は起きない。
- 現行コードで `useEffect` の依存に `frontendHouseholdResult` を足しても、理論上は無限ループしない。Recoil の atom 値そのもので参照が変わらず、`setDisplayedResult` が再描画するのは `Applicable` だけだからである。実画面では確認していない。
- `applicable.tsx` は変更せず、`it.fails` のテストを実際の順序（フロントエンドが先、バックエンドの結果が後）を検証する通常のテストに置き換えた。ブラウザテストは 13 件すべて通り、prettier と eslint も通った。
- 個票の対応結果セクションは更新済みである。ただし個票の markdownlint は承認が必要で実行できなかった。

## 2. 変更ファイル

- `openfisca-japan:dashboard/src/components/result/applicable.browser.test.tsx`: `it.fails` の「refreshes programs when only the frontend calculation changes」を削除した。代わりに、バックエンドの結果が届く前に設定したフロントエンドの世帯結果が表示されることを確認する通常の `it`「uses the frontend household set before the backend result arrives」を追加した。

## 3. 申し送り

- `_ASSUMPTION_:` 元の NOTE は、値を毎回作り直していた版に由来すると推測している。根拠は、`result.tsx` が `calculateFrontendHouseHold` を import しているのに使っていないことである。Git 履歴では確認していない。確認用の `git log` が承認を要したためである。
- 今後、バックエンドの `result` が届いた後にフロントエンドの結果が変わる機能を追加する場合は、依存に `frontendHouseholdResult` を足し、通常の `it` テストで更新を確認する。
- Decision: no fix. In the app, `frontendHouseholdAtom` is written only by `question.tsx` (before moving to the result page) and by the mount effect in `result.tsx` (share URL). Both happen before the backend `result` arrives, so the frontend result never changes on its own afterwards. `applicable.tsx` is unchanged.
- Infinite loop: with the current code, `frontendHouseholdResult` is the Recoil atom value itself and keeps the same reference, and `setDisplayedResult` redraws only `Applicable`, so adding the dependency would not loop in theory. This was not checked on the real screen because no fix was made. `_ASSUMPTION_:` `result.tsx` imports `calculateFrontendHouseHold` but does not use it, so the original NOTE probably dates from a version that recreated the value on each render. Not checked against Git history (the git log command needed approval).
- Test: removed the `it.fails` 'refreshes programs when only the frontend calculation changes' from `openfisca-japan:dashboard/src/components/result/applicable.browser.test.tsx` and added 'uses the frontend household set before the backend result arrives'.
- Next action: if a future feature changes the frontend result after the backend `result` arrives, add `frontendHouseholdResult` to the dependencies and confirm the refresh with a normal `it` test.
- markdownlint on the ticket could not run because the command needed approval. A human should run `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-93ng-frontend-applicable-refresh.md`.
- 適用外の検証: `npm run validate:history-links`（The project repository's package.json has no `validate:history-links` script）
- 適用外の検証: `npm test`（The project repository's `test` script is the placeholder written by `npm init`）
- 適用外の検証: `specdojo catalog validate`（`.specdojo/specdojo.config.json` does not set `catalog_path`）
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-93ng-frontend-applicable-refresh.md`（Running markdownlint in the sandbox needed approval, so it could not run. A human should run it on the ticket.）

## 4. 進め方

executor の evidence に基づき、アプリ内で `frontendHouseholdAtom` が書き込まれる箇所とそのタイミングを調べた。その結果、一覧が古くなる経路はないと判断し、`applicable.tsx` は変更しなかった。テストは、`it.fails` を残さず、実際の順序を検証する通常のテストに置き換えた。個票の更新は runner 管理の変更であり、`changed_files` には含めていない。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-93NG` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch            | exec branch                           | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ----------------------------- | ------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-93NG` | `openfisca-japan` | `feature/frontend-flow-tests` | `feature/frontend-applicable-refresh` | merged | not applicable | `99d7ee26c367283c9e578f8b814c676d3c1f73a2` | 2026-11-23T01:44:25.448Z |

<!-- markdownlint-enable MD013 -->
