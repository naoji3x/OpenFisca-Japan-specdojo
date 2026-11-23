---
specdojo:
  id: prj-0001:xep-pjr-a06w-20261123t110052z-ad97880c
  type: exec-plan
  rulebook: none
  task_id: PJR-A06W
  name: "フロントエンドのテストを作る skill を足し、テストの文書からリンクする"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-A06W フロントエンドのテストを作る skill を足し、テストの文書からリンクする

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-A06W「フロントエンドのテストを作る skill を足し、テストの文書からリンクする」に対応する。

タグの選び方、新しいファイルの bindings と `test\_descriptions`、テストの文書の作り直し、未分類が 0 件かの確認までの手順を skill にし、区切り 6.5 のテストの種類を含めて `frontend\_test\_note.md` と `dev\_note.md` からリンクする

## 2. 対象項目

- `id`: PJR-A06W
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: -
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-a06w-frontend-test-skill.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-A06W/pjr-a06w-20261123T110052Z-ad97880c/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 2026-11-23 の PR #514 のレビュー（Syuparn）：生成の文書には適切なタグが要るので、フロントエンドのテストを作る skill を作り、文書からリンクしてはどうか
- 2026-11-23 の naoji の判断：XState のテストの整理（PJR-TW7J）もあるため、#514 ではなく区切り 6.5 の PR に入れる
- 2026-11-23 の naoji の判断：XState の重なるテストの整理（PJR-TW7J）のあとに、整理したあとの手順で skill を作る。TW7J は完了した（`feature/frontend-flow-tests` の `3574dcf`）。
- TW7J の申し送り：既にある `add-question` の skill（`.agents/skills/add-question/SKILL.md`）の 5 の手順（テストファイルを更新する）が、消したテストを書く前提のままである。道すじのテストの `reachable` と、`tools/test_report/viewpoints.yaml` の `bindings` の質問の一覧をそろえる手順も、どこにも手順として書かれていない（漏れても誤りにならず、レポートに「テストなし」と出るだけ）。
- `.agents/skills/` と `.claude/` は保護された設定で、executor は書けない。既にある skill は `.agents/skills/<名前>/SKILL.md` に置き、`.claude/commands/<名前>.md` から symlink を張っている（例: `openfisca-test`。先頭に `name` と `description` を持つ）。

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

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
