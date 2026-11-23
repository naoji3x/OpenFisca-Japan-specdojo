---
specdojo:
  id: prj-0001:xep-pjr-4v0a-20261123t090954z-f35b1663
  type: exec-plan
  rulebook: none
  task_id: PJR-4V0A
  name: "spike：残りの依存を最新にして、今のテストと見た目の比較が通るかを確かめる"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-4V0A spike：残りの依存を最新にして、今のテストと見た目の比較が通るかを確かめる

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-4V0A「spike：残りの依存を最新にして、今のテストと見た目の比較が通るかを確かめる」に対応する。

spike/frontend-upgrade-all で ESLint 10 と @eslint-react、TypeScript 7 など残りの依存を最新にし、今のテストと見た目の比較が通るかと、詰まるところを確かめる

## 2. 対象項目

- `id`: PJR-4V0A
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-11-30
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-4v0a-spike-remaining-deps.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-4V0A/pjr-4v0a-20261123T090954Z-f35b1663/result.md`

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

## 再開の指示（2026-11-23T09:18:44.555Z）

利用者が再開の前に足した指示である。これまでの申し送りとあわせて、この指示に従って作業を続ける。

- オーケストレーターが openfisca-japan の worktree（spike/frontend-upgrade-all の 10c0427 から）の dashboard で依存を上げた（package.json と package-lock.json は更新済み。再び編集しない）。(A) TypeScript 7.0.2 を試した結果：tsc・build・npm run test（1,100 件）・build-storybook は通ったが、TypeScript 7 のパッケージには JavaScript の API（lib/typescript.js）がなく tsc の起動だけを持つため、npm run lint（typescript-eslint 8.73.0 は peer が typescript <6.1.0）と make test-report（tools/test_report/source_index.mjs）が読み込みで止まった。そのため TypeScript は 6.0.3 に戻した。これを 5. 対応結果に記録すること。(B) 上げた版：npm update でマイナー（vite 8.3.8・vitest 5.1.1・storybook 10.6.8・@playwright/test と playwright 1.65.1・typescript-eslint 8.73.0・xstate 5.33.4 など）、メジャーは eslint 10.15.0・@eslint/js 10.0.1・@eslint-react/eslint-plugin 5.30.6（eslint-plugin-react は外した）・@testing-library/jest-dom 8.0.0・@types/node 26.6.6・jsdom 31.0.1・msw 3.0.7・pako 3.0.3・prettier 3.10.1。Playwright のブラウザーは入れた。prettier 3.10 で 14 ファイルの書き方が変わったので npm run pretty で整形した（pretty:check は通る）。(C) 直すこと（誤りの全文は openfisca-japan の tmp/spike-s4-tsc.log・tmp/spike-s4-lint.log・tmp/spike-s4-test.log）：(1) src/testSetup.ts(5,33) msw 3 で server.listen の onUnhandledRequest の指定の型が通らない。node_modules/msw の型定義を読んで合わせる。(2) src/components/result/shareLink.ts で pako 3 の読み込みが変わり deflate が undefined になり、shareLink.test.ts の 11 件が落ちる。node_modules/pako の package.json の exports と型を読み、named import などに直す。(3) eslint.config.mjs が eslint-plugin-react を読んで止まる。@eslint-react/eslint-plugin の flat config（node_modules の README と型）に置き換え、今の規則の意図（react-in-jsx-scope を切るなど）を保つ。新しく出る lint の指摘は、数と種類を書き、通すのに要るものだけを直す（規則を切るなら理由を書く）。(4) dashboard/e2e/visual/docker.sh の Playwright のイメージ（mcr.microsoft.com/playwright:v1.64.1-noble）と版の確かめ（1.64.1）を 1.65.1 にそろえる。CI の workflow にも同じ版の固定があれば、保護された設定なので書き換えず、案を handoff に書く。検査はオーケストレーターが流すので、流せなくても止まらず、直したファイル・自信のないところを 5. 対応結果に書いて完了にすること。*・_ を含む語はコードの書式にすること。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
