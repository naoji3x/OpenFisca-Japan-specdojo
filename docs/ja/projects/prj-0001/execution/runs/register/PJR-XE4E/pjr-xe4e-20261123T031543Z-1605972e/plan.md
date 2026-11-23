---
specdojo:
  id: prj-0001:xep-pjr-xe4e-20261123t031543z-1605972e
  type: exec-plan
  rulebook: none
  task_id: PJR-XE4E
  name: "Recoil に依存しない、画面の操作だけで流れを確かめるテストを足す"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-XE4E Recoil に依存しない、画面の操作だけで流れを確かめるテストを足す

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-XE4E「Recoil に依存しない、画面の操作だけで流れを確かめるテストを足す」に対応する。

今のテストの多くは準備で RecoilRoot に状態を直接入れており、状態管理の置き換えでテストも書き換えることになる。準備で状態に触れず、画面の操作だけで、答える・結果・戻って答え直す・共有 URL で開き直す流れを確かめるテストを足す。

## 2. 対象項目

- `id`: PJR-XE4E
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-xe4e-frontend-state-flow-blackbox-tests.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-XE4E/pjr-xe4e-20261123T031543Z-1605972e/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の判断（2026-11-15）: 状態管理を Recoil から React 標準の `useSyncExternalStore` による小さな入れ物に置き換える（[[prj-0001:pjr-b1zq-frontend-recoil-to-jotai|PJR-B1ZQ]]）前に、状態に触れずに画面の操作だけで流れを確かめるテストを足す。B1ZQ はこの項目を先に終わっているべき項目にした。
- 今のテストの多くは、準備で `RecoilRoot` に状態を直接入れている（区切り 1 の `questionTemplateTestUtils.tsx`・`resultTestUtils.tsx`、区切り 2.5 の `calculate.test.tsx`・`shareResultTestUtils.tsx` など）。状態管理を置き換えると、これらのテストの準備も書き換えることになり、置き換えの前後の比較には使えない。
- 区切り 6 のあとに、上流への PR の区切りとして行う。統合先は、流す前に決める。
- executor はネットワークに出られず、サンドボックスではブラウザーや Docker を起動できないことがある。`test:ui` と見た目の比較は `requires_human` としてよく、統合のあとに orchestrator が 3 回流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。
- 描画のあとに現れる要素は `find…` か `expect.poll` で待って探す。子の要素と文字が混ざる要素は、役割と名前で探す。Chakra UI の内部の class 名や DOM の細かい構造には頼らない。アプリの不具合を見つけたら、正しい期待値で書いて Vitest の `it.fails` にし、「5. 対応結果」に書く（区切り 2.5 の決まり）。

## 3. 進め方

1. 個票（存在する場合）を読み、目的・完了条件・制約を把握する。登録簿の一覧は大きいため読まない。
2. 個票に完了条件がある場合はそれを作業の基準にする。無い場合はタイトルと説明から完了条件の仮説を立て、記録する。pipeline では個票の対応結果と executor の報告の `handoff` に書き、result を直接書ける実行形式では result に明記する。
3. 関連する成果物・設計書・実装を確認し、対象ファイルを特定して変更する。
4. 個票が存在する場合は、個票の作業内容・対応結果セクションを実施内容で更新する。作業内容の表は、各行の状態とメモを実績に合わせる。終えた行は状態を `done` にし、`_TODO_` を残さない。executor が実行できない行（grade の起動など）は状態を `open` のまま残し、その理由をメモに書く。理由のない `done` 以外の行や `_TODO_` の残る行があると、post-review と `register close` は完了にしない。
5. 個票の完了条件が result への記載を求める場合、pipeline の executor は個票の対応結果と報告の `handoff` の両方に書く。reporter と runner が result の申し送りへ反映する。executor は result を直接編集しない。
6. 判断に迷う箇所は _TODO_ / _ASSUMPTION_ で残し、根拠と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。

### grade result から展開された finding

- なし

plan に展開された finding は、message と同じ viewpoint ID の判定根拠に照らして解消する。未解消、根拠不足、または判断不能の場合は、理由と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。grade result サイドカーは再評価時に更新されるため、本タスクでは直接編集しない。

## 4. 完了手順

1. 「進め方」に従って対応を完了する。
2. 共通規約に従って、必要な整形・静的検査を実行する。
3. result に実施内容・変更ファイル・申し送りを記入する。pipeline では executor は実施内容・変更ファイル・検証結果を報告し、申し送りを `handoff` に記載する。reporter と runner が result を記入する。これはタスク完了に必須であり、_TODO_ を残したまま終了しない（詳細は共通規約を参照）。
4. 登録簿（`pjr-index.md`）の行と個票のステータス項目は変更しない。状態遷移（review / close など）は runner と人間が行う。

## 5. 異常終了の条件

- 前提不足・対象ファイル不明・静的検査未解消の場合は異常終了する（終了コード 1）。
- 標準エラー出力に理由を出力する（例: `blocked: <reason>; need=<next action>; ref=<path>`）。
- agent 自身は登録簿の状態を変更せず、終了コードと標準エラー出力で runner に結果を返す。

## 再開の指示（2026-11-23T03:28:47.774Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- orchestrator が worktree の openfisca-japan のルートで make check-style を流し、flake8 と ruff check が通った。個票の作業内容の 3 を done にし、検査の節に結果を書いた。残っている作業はないので、変更をそのまま確かめて完了と報告する。tmp/ のファイルは commit しない。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
