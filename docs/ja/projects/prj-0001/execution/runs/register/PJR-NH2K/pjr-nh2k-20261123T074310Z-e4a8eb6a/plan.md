---
specdojo:
  id: prj-0001:xep-pjr-nh2k-20261123t074310z-e4a8eb6a
  type: exec-plan
  rulebook: none
  task_id: PJR-NH2K
  name: "spike：React 19 と React Router 7 に上げて、今のテストと見た目の比較が通るかを確かめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-NH2K spike：React 19 と React Router 7 に上げて、今のテストと見た目の比較が通るかを確かめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-NH2K「spike：React 19 と React Router 7 に上げて、今のテストと見た目の比較が通るかを確かめる」に対応する。

spike/frontend-upgrade-all で React・React DOM を 19、React Router を 7 に上げ、今のテストと見た目の比較が期待値を変えずに通るかと、詰まるところを確かめる

## 2. 対象項目

- `id`: PJR-NH2K
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-nh2k-spike-react19-router7.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-NH2K/pjr-nh2k-20261123T074310Z-e4a8eb6a/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30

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

## 再開の指示（2026-11-23T07:49:15.592Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- オーケストレーターが worktree の dashboard で npm install react@19 react-dom@19 @types/react@19 @types/react-dom@19 react-router-dom@7 を流した（package.json と package-lock.json は更新済み。再び編集しない）。入った版は react・react-dom 19.3.1、@types/react・@types/react-dom 19.3.0、react-router-dom 7.18.6 で、peer の誤りは出なかった。この状態で npm run test（1,100 件）と npm run test:ui（141 件が通り、it.fails 2 件が期待どおりに失敗）はそのまま通った。npx tsc --noEmit -p . の誤りは次の 6 つだけなので、これを直すこと：(1) src/App.tsx(30,9) RouterProvider に fallbackElement と future がない（7 では fallbackElement はなくなり、読み込み中の表示はルートの HydrateFallback か消してよい。動きの違いを書く）。(2)(3) src/components/layout/uiCompatibility.browser.test.tsx(71,13)・(214,11) MemoryRouter に future がない。(4)(5) src/mocks/resultTestUtils.tsx(28,7)・(54,7) 同じ。(6) src/components/result/helpDesk.tsx(540,38) JSX の名前空間がない（React.JSX.Element にする）。react-router-dom の import は 7 でも使えるので、react-router への置き換えはしない。直したあとの検査（tsc・build・test・test:ui・lint・pretty・storybook・E2E・見た目の比較・make test-report）はオーケストレーターが流すので、流せなくても止まらず、直した内容を 5. 対応結果に書いて完了にすること。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
