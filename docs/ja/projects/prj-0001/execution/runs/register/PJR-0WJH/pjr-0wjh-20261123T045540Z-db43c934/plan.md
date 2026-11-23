---
specdojo:
  id: prj-0001:xep-pjr-0wjh-20261123t045540z-db43c934
  type: exec-plan
  rulebook: none
  task_id: PJR-0WJH
  name: "#514 のレビューを受けて、形の検査を jsonschema に任せ、YAML の拡張を足す"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-0WJH #514 のレビューを受けて、形の検査を jsonschema に任せ、YAML の拡張を足す

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-0WJH「#514 のレビューを受けて、形の検査を jsonschema に任せ、YAML の拡張を足す」に対応する。

PR #514 のレビューの回答に沿い、viewpoints.yaml の形の検査を jsonschema に置き換え、devcontainer に redhat.vscode-yaml を足し、道具の pytest を CI に入れない運用と PR の本文を直す

## 2. 対象項目

- `id`: PJR-0WJH
- `type`: todo
- `priority`: high
- `owner`: DEV
- `due`: -
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-0wjh-frontend-test-report-review-514.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-0WJH/pjr-0wjh-20261123T045540Z-db43c934/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 2026-11-23 の PR #514 のレビュー（Syuparn）：道具の pytest は CI に入れなくてよい。形の検査は jsonschema に任せる。bindings の推定は見送り。redhat.vscode-yaml を devcontainer に足す
- 2026-11-23 の naoji の判断：テストを作る skill は、質問の流れのテストと XState のテストの整理に合わせて区切り 6.5 の PR に入れる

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

## 再開の指示（2026-11-23T05:07:04.261Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- オーケストレーターが worktree で次を済ませた。(1) openfisca-japan の .devcontainer/devcontainer.json に、案どおり redhat.vscode-yaml とコメント 2 行を足した（利用者が 2026-11-23 に承認済み。再び編集しない）。(2) リポジトリのルートで make check-style と make check-docs が通った。(3) python tools/test_report/report.py --write-test-note のあと git diff --exit-code -- docs/frontend_test_note.md の差はなかった。(4) python -m pytest tools/test_report tools/make_docs は 63 件が通った。(5) 個票の markdownlint は 0 件。(6) 作業のブランチは feature/frontend-test-report から切った worktree で、統合先は feature/frontend-test-report。コードと文書は変えず、個票だけを直して完了にすること：作業内容の 3 を done にし、5 は「PR の本文・Slack・返信はオーケストレーターと利用者が行う（この項目の executor の範囲外）」として done にする。対応結果の検査の結果と残課題を、上の事実に合わせて書き直す。レビューへの返信の案の『区切り 6.5 の PR』は、上流の読み手に通じるように『質問の流れのテストを足す次の PR』に直す。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
