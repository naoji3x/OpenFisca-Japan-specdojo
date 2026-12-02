---
specdojo:
  id: prj-0001:xer-pjr-w014-20261202t114555z-b1c510f5
  type: exec-result
  task_id: PJR-W014
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-W014/pjr-w014-20261202T114555Z-b1c510f5/plan.md
  started_at: "2026-12-02T11:45:56.496Z"
  completed_at: "2026-12-02T11:50:12.512Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- PJR-W014 の原因を調べた。結果のあとにトップから同じモードを選ぶと前の結果に戻される原因は、`result` の状態が `reset` を受け付けないことにある。トップで選んだモードの event が捨てられ、質問の画面の effect が前の答えで `/result` へ移す。
- PJR-J6W1 とは最後の段（effect）だけが共通である。案 A〜C と推奨（案 A を PJR-J6W1 と 1 つの変更で、区切り 6.5 のあとすぐに入れる）を個票に記載した。
- naoji の判断（原因調査までで、コードは直さない）に従い、プロダクトのコードとテストは変えていない。
- ブラウザーを使う確かめと、プロダクトの worktree が `c08192c` かどうかの確認は `requires_human` である。

## 2. 変更ファイル

- なし

## 3. 申し送り

- `evidence.changes` は空である。個票 `docs/ja/projects/prj-0001/controls/project-register/pjr-w014-frontend-restart-after-result.md` の更新は、runner が管理する attempt の変更として扱われ、`changed_files` には含めない。
- `npx prettier --check` と `npx markdownlint` は個票に対して通った。`npm run validate:history-links` は package.json に script がないため `not_applicable` である。
- 直す時期と案は naoji が決める。推奨は、区切り 6.5 のあとにすぐ、この項目の案 A（`result` に `reset` を足し、`reset` の `exit` で `histories` を空にする）を PJR-J6W1 の案 A（effect を `result` に移ったときだけにする）と 1 つの変更で入れること。前の回の答えも消すかは別に決める必要がある。
- 別の問題として、`reset` の状態（`openfisca-japan:dashboard/src/state/questionState.ts` 1576–1591 行）は `histories` と答えを消さない。そのため今も、質問の途中でモードを選び直したあとの `前へ` が前の回の質問へ戻り得る。コードを読んだだけで、動かして確かめてはいない。
- `requires_human:` executor のサンドボックスで `git -C` が許可されなかった。プロダクトの worktree が `develop` の `c08192c` かどうかは確かめていない。
- `requires_human:` 統合のあとに orchestrator が `npm --prefix &lt;openfisca-japan&gt;/dashboard run test:browser -- src/appFlow.browser.test.tsx` を流す。2 つの `it.fails` が期待どおり通ること、この項目の `it.fails` が `shown('寝泊まりしている地域')` 待ちで止まることを確かめる。
- 適用外の検証: `npm run validate:history-links`（プロジェクトの package.json に `validate:history-links` の script がない）
- 人の確認が必要: `npm --prefix &lt;openfisca-japan&gt;/dashboard run test:browser -- src/appFlow.browser.test.tsx`（サンドボックスでブラウザーを起動できない。統合のあとに orchestrator が流し、2 つの `it.fails` が期待どおり通ることを確かめる）
- 人の確認が必要: `git -C &lt;openfisca-japan&gt; log --oneline -1`（サンドボックスで許可されなかった。プロダクトの worktree が `c08192c` かどうかを人が確かめる）

## 4. 進め方

プロダクトのコードは変えず、原因の調査結果を個票の影響範囲・対応方針・対応結果・関連ドキュメントに反映した。直す時期と案の選択は naoji の判断に残し、ブラウザーで流す確認は統合後に orchestrator が行う前提とした。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-W014` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch | exec branch                             | state     | PR             | commit snapshot             | recorded at              |
| ------------------- | ----------------- | ------------------ | --------------------------------------- | --------- | -------------- | --------------------------- | ------------------------ |
| `prj-0001:PJR-W014` | `openfisca-japan` | `develop`          | `feature/frontend-restart-after-result` | unchanged | not applicable | not applicable (no changes) | 2026-12-02T11:50:18.288Z |

<!-- markdownlint-enable MD013 -->
