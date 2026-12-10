---
specdojo:
  id: prj-0001:xep-pjr-hf29-20261210t112414z-381bfe7a
  type: exec-plan
  rulebook: none
  task_id: PJR-HF29
  name: "契約テストの世帯を、状態機械を通して質問の答えごとに自動で作る"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-HF29 契約テストの世帯を、状態機械を通して質問の答えごとに自動で作る

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-HF29「契約テストの世帯を、状態機械を通して質問の答えごとに自動で作る」に対応する。

上流の PR #519 のレビュー（Syuparn、2026-12-08）で、質問を足したときに契約テストの条件の表（`dashboard/contract/conditions.ts` の `factors`・`answerFor`）の直し漏れが起きると指摘された。条件の表の 32 の組み合わせとは別に、質問の状態機械を通して質問の答えを 1 つずつ差し替えた世帯の JSON を自動で作り、`/calculate` と仕様の照合に送る。質問を足しても、契約の側（送りうる JSON をバックエンドが受け付けるか）は手で直さずに確かめられるようにする。#519 のブランチに足す。

## 2. 対象項目

- `id`: PJR-HF29
- `type`: todo
- `priority`: high
- `owner`: DEV
- `due`: 2026-12-17
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-hf29-contract-households-per-answer.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-HF29/20261210T112414Z-381bfe7a/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- Syuparn のレビュー（#519、2026-12-08、dashboard/contract/conditions.ts）: 質問を追加するときにこのファイルの改修漏れが起きるので、xstate の定義から factors や answersFor を自動生成できるとよい。難しければ、改修漏れをコンパイルエラーやテスト失敗で検知でき、`dev_note.md` を見れば何を足せばよいか分かる形でもよい。
- naoji の判断（2026-12-08）: 状態機械を通して答えを差し替えた世帯を自動で作る案（B）にする。#519 のブランチ（feature/frontend-backend-contract）に足す。担当は DEV、期限は 2026-12-17。
- naoji の確認（2026-12-08）: 実装から作るとテストにならないのでは、という問いに対し、自動で作るのは入力（送る世帯の JSON）で、正しさの判定はバックエンドの側（/calculate・/spec・変数の定義）が受け持つ。状態機械そのものの誤りは見つからず、フロントエンドの単体テストと状態機械のテストが受け持つ、という整理で進める。
- orchestrator の調べ（2026-12-08、#519 の head 64322c0）: 質問は 55 あり、answerFor で答えを明示しているのは 27。はい/いいえの 24 と複数選択の 4 は、決めていなければ「いいえ」「選ばない」を黙って使う。型ごとの代表の答えは約 160 通り。32 の世帯を /calculate に送るテストは約 5 秒、households は 32 ファイルで 284KB。
- factors（条件と水準）は制度の境目を狙った人の設計なので、自動にしない。32 の組み合わせは残す。
- executor はサンドボックスでプロダクトのリポジトリのコマンドを流せないことがある。流せない確かめは `requires_human` としてよく、統合のあとに orchestrator が流す。npm ci は流さない。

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

`共通規約 sha256:d7b01469847e8b54978fd8ba73ee122203ef15450f7fe280b03da50d4f2f698f` `docs/ja/projects/prj-0001/execution/conventions/d7b01469847e8b54978fd8ba73ee122203ef15450f7fe280b03da50d4f2f698f.txt`
