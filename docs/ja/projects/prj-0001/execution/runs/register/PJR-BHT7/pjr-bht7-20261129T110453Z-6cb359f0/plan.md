---
specdojo:
  id: prj-0001:xep-pjr-bht7-20261129t110453z-6cb359f0
  type: exec-plan
  rulebook: none
  task_id: PJR-BHT7
  name: "フロントエンドのテストを作る skill を使って、テストを 2 件足せるかを確かめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-BHT7 フロントエンドのテストを作る skill を使って、テストを 2 件足せるかを確かめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-BHT7「フロントエンドのテストを作る skill を使って、テストを 2 件足せるかを確かめる」に対応する。

区切り 6.5 の PR の前に、frontend-test の skill を読んだ agent が、テストのない確認ケース 2 つ（年齢の入力欄の正しくない値・住宅被害の状況の質問から次へ進む）を埋めるテストを足せるかを使い捨てのブランチで確かめ、skill の足りない点を記録する

## 2. 対象項目

- `id`: PJR-BHT7
- `type`: todo
- `priority`: high
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-bht7-frontend-test-skill-trial.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-BHT7/pjr-bht7-20261129T110453Z-6cb359f0/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 区切り 6.5 の PR に入る skill（`.agents/skills/frontend-test/SKILL.md`。`.claude/commands/frontend-test.md` は symlink）は、書いてあるパス・script・make の target があること、symlink、markdownlint・prettier だけを確かめていて、skill を使ってテストを書けるかを確かめていない。利用者の判断で、PR の前に一度だけ確かめる（2026-11-29）。
- 確かめるのは、プロダクトのリポジトリの使い捨てのブランチ `try/frontend-test-skill`（`feature/frontend-flow-tests` の `8571dd2` から作った）の上である。このブランチは上流へも `feature/frontend-flow-tests` へも入れず、確かめたあとに捨てる。
- 試す作業は、`make test-report` の `cases.csv` で「テストなし（不足の候補）」になっている確認ケースから 2 つ選んだ（`8571dd2` の時点）:
  1. `template:ageQuestionTemplate` × `input:invalid`（年齢の入力欄に正しくない値を入れたとき）
  2. `question:住宅被害の状況（当てはまるもののうち最も上のものを選んでください）` × `transition:forward`（地震被災者支援のモードの「住宅被害の状況」の質問で、答えたあと次へ進むこと）
- skill の「質問を足すときのテスト」（`reachable`・`bindings`）の節は、新しい質問がないため、この項目では確かめない。
- skill のファイル（`.agents/skills/`・`.claude/`）は保護された設定である。直す点が見つかっても executor は直さず、案を個票の対応結果に書き、報告の `handoff` にも書く。反映は利用者の承認のもとで、別に行う。
- executor の sandbox では、プロダクトのリポジトリで npm・node・make を流せないことがある。流せなかった検査は、流せなかったと書く。統合のあとに specdojo-orchestrator が流して確かめる。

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
