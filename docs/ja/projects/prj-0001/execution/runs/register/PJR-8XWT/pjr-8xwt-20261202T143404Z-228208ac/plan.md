---
specdojo:
  id: prj-0001:xep-pjr-8xwt-20261202t143404z-228208ac
  type: exec-plan
  rulebook: none
  task_id: PJR-8XWT
  name: "計算の API のモックを本物のバックエンドから作り直し、テストの金額の期待値を合わせる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-8XWT 計算の API のモックを本物のバックエンドから作り直し、テストの金額の期待値を合わせる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-8XWT「計算の API のモックを本物のバックエンドから作り直し、テストの金額の期待値を合わせる」に対応する。

本物と金額が違うモック 3 組を契約テストの道具で本物から作り直し、story・Browser Mode・E2E の金額の期待値と文書を合わせる。見た目の比較のスナップショットは統合のあとに撮り直す

## 2. 対象項目

- `id`: PJR-8XWT
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-8xwt-frontend-calculate-mocks-from-real.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-8XWT/pjr-8xwt-20261202T143404Z-228208ac/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の判断（2026-12-02）: 計算の API のモックのうち本物と金額が違う 3 組（`benefit-only`・`both`・`loan-only`）を、区切り 6.6 の PR の中で本物から作り直す。モックと本物の比べは、バックエンドの CI の契約テストで続けて流す。
- specdojo-orchestrator が 2026-12-02 に使い捨ての作業ツリー（`f6e616b`）で作り直して確かめた結果: 変わる値は 7 つ（`benefit-only` の児童扶養手当の最小 10000 → 11010・最大 45000 → 46680、`both` の児童扶養手当の最小 10000・最大 45000 → どちらも 46690、生活支援費 150000 → 200000、緊急小口資金 200000 → 100000、`loan-only` の緊急小口資金 200000 → 100000）。unit は 787 件とも通り、`test:ui` は 11 件（結果の story 3・画面の操作で流れを確かめるテスト 5・画面幅のテスト 3）、E2E は 15 件が落ちた。落ちたのは、どれも金額を含むボタンの名前の期待値である。
- `both` の児童扶養手当は最小と最大が同じになるため、結果の story と E2E では幅のある金額（`1~4.5 万円/月` の形）の表示が出なくなる。幅のある表示は、結果の詳細の story が自前のデータで確かめ続ける。
- 見た目の比較のスナップショット（結果の 3 画面、PC とスマートフォン）は Docker の中でしか撮り直せない。executor は撮り直さず、統合のあとに specdojo-orchestrator が撮り直し、差分を確かめて別の commit にする。
- executor はサンドボックスで、プロダクトのリポジトリの npm・npx・make・ブラウザーを流せないことがある。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。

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

## 再開の指示（2026-12-02T14:53:55.914Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- 前の実行は opus-executor が利用の上限に達し、途中から gemma-executor に切り替わった。作業ツリーにある変更は、どの agent が書いたか分からないため、すべて読み直して完了条件に照らして確かめ、誤りは直すこと。モックの *.response.json は道具（make calculate-mocks か、同じ pytest に --update-calculate-mocks）で作り直し、手で値を書かないこと。道具を流せない場合は、モックを c08192c の元の値に戻したうえで requires_human とし、作り直しを orchestrator に任せること。入力に書いた 7 つの値と比べて、モックの値が合っているかを対応結果に書くこと。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
