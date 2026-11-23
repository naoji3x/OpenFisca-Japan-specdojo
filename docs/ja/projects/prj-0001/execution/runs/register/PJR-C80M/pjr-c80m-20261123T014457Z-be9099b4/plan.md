---
specdojo:
  id: prj-0001:xep-pjr-c80m-20261123t014457z-be9099b4
  type: exec-plan
  rulebook: none
  task_id: PJR-C80M
  name: "地震被災者支援のモードを、同意から結果まで E2E で通す"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-C80M 地震被災者支援のモードを、同意から結果まで E2E で通す

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-C80M「地震被災者支援のモードを、同意から結果まで E2E で通す」に対応する。

今の E2E はかんたん見積もりとくわしく見積もりしか通さない。地震被災者支援のモードの通しを、5 つの project で確かめる 1 本を足す

## 2. 対象項目

- `id`: PJR-C80M
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-c80m-frontend-e2e-disaster-mode.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-C80M/pjr-c80m-20261123T014457Z-be9099b4/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- `openfisca-japan:docs/test_note.md`（PJR-DX50）の「テストがすべて通っても、本番では次のことが起こりうる」の 3 に、「地震被災者支援のモードで、同意から結果までの通しの操作が壊れる。E2E はかんたん見積もりとくわしく見積もりしか通さない」とある。`dashboard/e2e/` にあるのは `Homepage.spec.ts`・`SimpleCalculation.spec.ts`・`DetailedCalculation.spec.ts` だけ。
- 3 つのモードの画面を直接開いて始めることは `src/App.browser.test.tsx` が、最後の質問のあとに結果へ移ることは `src/components/questions/question.browser.test.tsx` が確かめている（Browser Mode）。通しの操作は確かめていない。
- naoji の判断（2026-11-22）: 区切り 6.5（質問の流れと通しを固める）に入れる。難しさは medium（specdojo-orchestrator の推奨を naoji が採った）。担当は DEV、期限は 2026-11-30（naoji が決めた）。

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

## 再開の指示（2026-11-23T01:58:00.773Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- 未分類の 1 件は前からあったテストではなく、先に統合した PJR-93NG が it.fails「refreshes programs when only the frontend calculation changes」を消して足した「uses the frontend household set before the backend result arrives」である。オーケストレーターの判断で、この項目の中で次の後始末も行う。(1) openfisca-japan:tools/test_report/viewpoints.yaml の classification_rules で、applicable.browser.test.tsx の name の「refreshes programs when only the frontend calculation changes」を新しいテストの名前に置き換える（タグは元と同じ display:present・display:absent）。(2) 同じファイルの test_descriptions の applicable.browser.test.tsx の説明から「フロントの結果だけが変わったときの入れ替えは既知の失敗（it.fails）として残す」をやめ、フロントエンドの結果がバックエンドの結果より先に入る順序で、最新のフロントエンドの制度だけが出ることを確かめる、と書く。features の guarantees・risks にある同じ既知の不具合の記述も消す。(3) docs/frontend_test_note.md の手で書いた部分の「フロントエンドの計算結果だけが変わったときに、表示する制度が入れ替わらない」の項目と「既知の不具合」の項目を消し、番号を詰める。docs/test_note.md の「既知の不具合 1 件」を消し、test:ui の件数（it.fails がなくなった）を数え直す。(4) --write-test-note で作り直し、make test-report で未分類 0 件、python -m pytest tools/test_report が全件通ることを確かめる。(5) 個票の対応結果に「PJR-93NG の後始末」の小見出しを立てて、(1)〜(3) を分けて書く。上流の文書・コードに登録簿の ID を書かない。tmp/source_index.json は commit しない。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
