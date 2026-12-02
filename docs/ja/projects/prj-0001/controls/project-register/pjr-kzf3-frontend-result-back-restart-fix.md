---
specdojo:
  id: prj-0001:pjr-kzf3-frontend-result-back-restart-fix
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: in-progress
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-12-02T11:53:29Z"
  due_on: "2026-12-10"
  derived_from:
    - PJR-J6W1
    - PJR-W014
  commit_type: fix
  commit_scope: dashboard
---

# PJR-KZF3 結果のあとにブラウザーで戻ったときとモードを選び直したときに、答え直せるようにする

## 1. 概要

結果の画面からブラウザーで戻ると答え直せない不具合と、結果のあとにトップから同じモードを選ぶと前の結果に戻される不具合を、両方の調査の案 A で 1 つの変更として直す

## 2. 入力

- naoji の判断（2026-12-02）: PJR-J6W1（結果の画面からブラウザーで戻ると答え直せない）と PJR-W014（結果のあとにトップから同じモードを選ぶと前の結果に戻される）を、1 つの変更で、両方の対応結果の案 A で直す。直す時期は区切り 6.5 のすぐあとで、区切り 6.6 とは別の小さな PR にする。
- naoji の判断（2026-12-02）: 結果のあとにモードを選び直したとき、前の回の答えは消さずに残す（質問の途中でモードを選び直すときの今の動きと同じ）。
- 原因と行の位置は、PJR-J6W1 と PJR-W014 の対応結果の「原因」と「直し方の案」にある。状態の機械は App で 1 つだけ作られ、結果の状態は `back` だけを受け付ける。質問の画面の effect は、状態が結果なら、結果へ移ったときだけでなく開き直したときにも結果の画面へ移す。
- プロダクトのリポジトリの統合先は、`develop`（上流の #517 の merge `c08192c`）から 2026-12-02 に切ったこの項目用のブランチである。
- executor はサンドボックスで、プロダクトのリポジトリの npm・node・make・git や、ブラウザーを流せないことがある。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。

## 3. 完了条件

- **結果の画面への移り方（PJR-J6W1 の案 A）**: `dashboard/src/components/questions/question.tsx` で、状態が結果へ「移ったとき」だけ結果の画面へ移す。質問の画面を開いたときに状態が結果なら `back` を送り、最後の質問へ戻す。React の StrictMode で effect が 2 回動いても `back` が 2 回送られないことを確かめ、確かめ方を対応結果に書く。
- **結果のあとのやり直し（PJR-W014 の案 A）**: `dashboard/src/state/questionState.ts` の結果の状態に `reset` の遷移を足し、`reset` の状態を抜けるときに質問の履歴（`histories`）を空に戻す。答えは消さない。トップのモードのボタンの送り方（`reset`・見積もりモード・`next`）は変えない。
- **前の答えの混ざり**: 結果のあとに別のモードを選んで答え直したとき、前のモードで答えて新しいモードでは聞かれない値が、計算に送る世帯の JSON に混ざるかを、コードを読んで確かめる。直さず、混ざるかどうかとその根拠（関数と行）を対応結果に書く。
- **テスト**: `dashboard/src/appFlow.browser.test.tsx` の、この 2 つの不具合を残した 2 件の `it.fails` を `it` に戻す。テストの名前とタグは変えない。`dashboard/src/state/questionState.test.ts` に、結果のあとに `reset` を送ると見積もりモードの質問に戻り、履歴が空になり、答えが残ることを確かめるテストを足す。名前は、そのファイルのほかのテストと同じ形にする。状態の機械の道すじのテストが、変えずに通ることを確かめる。
- **文書**: フロントエンドのテストの文書（frontend_test_note）の「保証していないこと・既知の制約」の、結果の画面から戻って答え直せないという項目と、答え直しの `it.fails` の記載を、直したあとの今の動きに合わせる。手で書く区間だけを直し、生成の区間はテストのレポートの道具（`report.py --write-test-note`）で作り直す。予定や登録簿の ID は書かない。
- **検査**: `dashboard` で `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui`・`npm run build` が通り、`npm run build` のあとの `npm run test:e2e`（30 件）が通る。テストのレポートの README の手順で `make test-report` を流し、未分類のテストが 0 件であり、テストの文書に生成の差が残らない。サンドボックスで流せない検査は `requires_human` とし、統合のあとに orchestrator が流す。
- 上流の文書・コード・コメント・テストの名前に、登録簿の ID やリンクを書かない。登録簿との対応は commit メッセージの `Refs:` 行だけで取る。
- 保護された設定（CI の workflow・agent の skill・Claude Code の設定・npm のパッケージの定義など）は書き換えない。変える必要があれば、案を対応結果と報告の `handoff` に書く。
- CHANGELOG はプロダクトのリポジトリにないため、書かない。

## 4. 作業内容

| No  | 作業                                              | 担当 | 状態 | メモ |
| --- | ------------------------------------------------- | ---- | ---- | ---- |
| 1   | 結果の画面への移り方と、結果のあとの reset を直す | DEV  | open | -    |
| 2   | `it.fails` を戻し、状態の機械のテストを足す       | DEV  | open | -    |
| 3   | 前の答えの混ざりを調べて書く                      | DEV  | open | -    |
| 4   | 文書を直し、統合のあとに検査とレポートを流す      | DEV  | open | -    |

## 5. 対応結果

_TODO_: 完了時に、実施内容・成果物・残課題を記載する。未完了の場合は `-` とする。

## 6. 関連ドキュメント

- _TODO_: 根拠・影響先・追跡先を `[[doc-id]]` 形式で記載する。
