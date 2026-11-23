---
specdojo:
  id: prj-0001:xep-pjr-v1p3-20261123t084754z-c717e03e
  type: exec-plan
  rulebook: none
  task_id: PJR-V1P3
  name: "spike：Chakra UI 3 に上げて、通すために要ることと見た目の差を確かめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-V1P3 spike：Chakra UI 3 に上げて、通すために要ることと見た目の差を確かめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-V1P3「spike：Chakra UI 3 に上げて、通すために要ることと見た目の差を確かめる」に対応する。

spike/frontend-upgrade-all で Chakra UI 3 に上げ、テストが通るかと、見た目の比較で差の出る画面と主な差を確かめる。見た目の比較は合否にしない

## 2. 対象項目

- `id`: PJR-V1P3
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-v1p3-spike-chakra-ui-v3.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-V1P3/pjr-v1p3-20261123T084754Z-c717e03e/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30
- 2 回目の実行（2026-11-23、specdojo-orchestrator）：`spike/frontend-upgrade-all` は、1 回目の Chakra UI 3 への置き換え（`9b9f738`）と依存（`@chakra-ui/react` 3.38.0）を含む。2 回目はスマホ幅だけを直す。落ちているのは、`test:ui` の `uiCompatibility.browser.test.tsx` の「UI at 390 CSS pixels」の 1 件（中身の幅が 520.5px で、390px の幅からはみ出す）と、E2E の `mobile-chromium` の 3 件（「次へ」のボタンの上に別の `div` が重なってクリックを受け取り、時間切れになる）である。原因（幅の固定、`Container`・`Stack`・`Flex` の既定の違い、選択や入力の部品の幅、`Dialog` や `Portal` の重なりなど）を `dashboard/node_modules` の `@chakra-ui/react` v3 の型定義とレシピを読んで探し、直す。npm や vitest を流せなくても止まらず、原因の見立て・直したファイル・自信のないところを「5. 対応結果」の「2 回目」の節に書いて完了にする（1 回目の記録は消さない）。直せなければ、見立てを書いて完了にしてよい。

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

## 再開の指示（2026-11-23T09:06:51.273Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- オーケストレーターが worktree で 2 回目の変更（narrowWidth.tsx の display=block、questionFrame.tsx の flexShrink=1）を確かめた（2026-11-23）。dashboard で npm ci・npx tsc --noEmit・npm run build・npm run test（1,100 件）・npm run test:ui（141 件が通り、it.fails 2 件が期待どおりに失敗。390px の幅のテストも通った）・npm run lint・npm run pretty:check（dashboard の prettier 3.0.3 で通る。ルートの prettier 3.8 での指摘は検査の対象外）・npm run build-storybook・npm run test:e2e（30 件。mobile-chromium の 3 件も通った）が通り、リポジトリのルートの make test-report も未分類 0 で通った。見た目の比較は 26 画面すべてで差が出た（合否にしない）。コードは変えず、個票の「2 回目」の節の検査の結果を上の事実に合わせて書き直し、作業内容を done にして完了にすること。見た目の差の画面ごとのまとめは、オーケストレーターがあとで足す。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
