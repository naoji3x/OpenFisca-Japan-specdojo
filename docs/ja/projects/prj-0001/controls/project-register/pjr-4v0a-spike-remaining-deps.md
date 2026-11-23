---
specdojo:
  id: prj-0001:pjr-4v0a-spike-remaining-deps
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T07:20:03Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T09:35:38Z"
  conclusion: TypeScript 7 は JavaScript の API がなく lint とテストのレポートの道具が止まるため 6 に残した。ESLint 10 と @eslint-react、msw 3、pako 3、jsdom 31 などは上がり、型・build・単体・E2E・make test-report は通った。残ったのは lint の誤り 2 件（前からのフックの使い方）と、pako 3 で共有 URL のキーが変わる test:ui の 3 件（spike/frontend-upgrade-all の 122158c）
  derived_from:
    - PJR-6KV3
  depends_on:
    - PJR-V1P3
  commit_type: chore
---

# PJR-4V0A spike：残りの依存を最新にして、今のテストと見た目の比較が通るかを確かめる

## 1. 概要

spike/frontend-upgrade-all で ESLint 10 と @eslint-react、TypeScript 7 など残りの依存を最新にし、今のテストと見た目の比較が通るかと、詰まるところを確かめる

## 2. 入力

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30

## 3. 完了条件

- 前提は S3。ESLint を 10 に上げ、React の lint を `@eslint-react` に替える（PJR-6KV3 のとおり）。TypeScript を 7 に上げる。そのほか `npm outdated` に出る依存を、メジャーを含めて最新にし、上げた一覧を書く。
- TypeScript 7 で、テストのレポートの道具（`tools/test_report/source_index.mjs` は TypeScript の API でテストを読む）が動くかを確かめる。動かない場合は、何が足りないかと、道具を直すか TypeScript を 6 に残すかの案を書く。
- lint の規則が変わって新しく出る指摘は、数と種類を書く。直すのは、通すのに要るものだけにする。
- 作業は `openfisca-japan` の `spike/frontend-upgrade-all` に積む。PR にはしない使い捨てのブランチで、作り込みより、最後まで通せるかと詰まるところを知ることを優先する。
- `dashboard/package.json` と `dashboard/package-lock.json` は、`npm install` で書き換えてよい。依存を入れられない（ネットワークや権限）場合は、入れたい版と打つコマンドを「5. 対応結果」と報告の `handoff` に書いて止まる。
- テストの期待値は変えない。依存の API が変わってテストのコードやテストの補助（`RecoilRoot` の包みなど）を直す場合は、どのファイルをなぜ直したかを書く。アプリの動きは変えない。
- 次を流し、結果を「5. 対応結果」に書く。流せない検査は、流せなかったことを書く。
  - `dashboard` で `npm ci`・`npm run build`・`npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`（`build` のあと）
  - リポジトリのルートで `make test-report`（未分類 0 件。テストのレポートの道具は `dashboard/node_modules` の TypeScript を使うため、壊れないかも見る）
  - 見た目の比較（`bash e2e/visual/docker.sh compare`）は、executor の環境で流せなければ、オーケストレーターが流す
- 通せないところがあれば、そこで止めてよい。止まった理由（動かない依存・peer の食い違い・見た目の大きな差など）、試したこと、次に試すことを書く。
- 「5. 対応結果」に、次をまとめる：上げた依存の前と後の版、通すために変えたファイルと行の数の見当、詰まったこと、PR にするときに分けたほうがよい単位、上流に相談したほうがよいこと。
- 上流の文書・コード・コメントに、登録簿の ID やリンクを書かない。保護された設定は書き換えず、変更が要る場合は案を「5. 対応結果」と報告の `handoff` に書く。

## 4. 作業内容

| No  | 作業                                                  | 担当 | 状態 | メモ                                                                                                         |
| --- | ----------------------------------------------------- | ---- | ---- | ------------------------------------------------------------------------------------------------------------ |
| 1   | ESLint 10 と `@eslint-react` に替える                 | DEV  | done | `eslint.config.mjs` を替えた。lint の結果と新しい指摘の数は、オーケストレーターが流して確かめる（5. を参照） |
| 2   | TypeScript 7 に上げ、テストのレポートの道具を確かめる | DEV  | done | 7.0.2 で lint と `make test-report` が止まるため、6.0.3 に戻した（5. を参照）                                |
| 3   | 残りの依存を最新にし、検査を流す                      | DEV  | done | 依存はオーケストレーターが上げた。誤りを直し、検査はオーケストレーターが流す（5. を参照）                    |

## 5. 対応結果

### 経緯

- 2026-11-23 の 1 回目の executor は、sandbox が `openfisca-japan` での `npm`・`node`・`git` を許さず、依存を入れられずに止めた。
- その後、オーケストレーターが `spike/frontend-upgrade-all`（10c0427 から）の `dashboard` で依存を上げ（`package.json` と `package-lock.json`）、Playwright のブラウザーを入れ、prettier 3.10 で書き方が変わった 14 ファイルを `npm run pretty` で整形した（`pretty:check` は通る）。
- 再開した executor（2026-11-23）が、出た誤りを直した。この executor でも `openfisca-japan` で `npm`・`node`・`git` を流せないため、検査はオーケストレーターが流す。

### 上げた依存（前 → 後）

| 依存                                                | 前       | 後                            |
| --------------------------------------------------- | -------- | ----------------------------- |
| eslint                                              | 9.39.5   | 10.15.0                       |
| `@eslint/js`                                        | 9.39.5   | 10.0.1                        |
| eslint-plugin-react → `@eslint-react/eslint-plugin` | 7.37.5   | 外した → 5.30.6               |
| typescript                                          | 6.0.3    | 6.0.3（7.0.2 を試して戻した） |
| typescript-eslint                                   | 8.72.1   | 8.73.0                        |
| prettier                                            | 3.0.3    | 3.10.1                        |
| `@types/node`                                       | 22.20.5  | 26.6.6                        |
| jsdom                                               | 30.1.3   | 31.0.1                        |
| msw                                                 | 2.15.0   | 3.0.7                         |
| vite                                                | 8.3.5    | 8.3.8                         |
| vitest と `@vitest/*`                               | 5.0.5    | 5.1.1                         |
| storybook と `@storybook/*`                         | 10.6.5   | 10.6.8                        |
| `@playwright/test` と playwright                    | 1.64.1   | 1.65.1                        |
| xstate                                              | 5.33.3   | 5.33.4                        |
| `@testing-library/jest-dom`                         | 控えなし | 8.0.0（メジャー）             |
| pako                                                | 控えなし | 3.0.3（メジャー）             |

ほかのマイナーの更新は `npm update` による。全体の一覧は `dashboard/package-lock.json` の差分で見る。jest-dom と pako の前の版は 1 回目の控えに無く、この executor は `git` で前の lock を見られなかった。

### TypeScript 7 とテストのレポートの道具

- 7.0.2 では `tsc`・`build`・`npm run test`（1,100 件）・`build-storybook` は通った。
- 7 のパッケージには JavaScript の API（`lib/typescript.js`）がなく、`tsc` の起動だけを持つ。そのため `npm run lint`（typescript-eslint 8.73.0 の peer は `typescript <6.1.0`）と `make test-report`（`tools/test_report/source_index.mjs` が `lib/typescript.js` を読む）が、読み込みで止まった。
- TypeScript は 6.0.3 に戻した。7 にする案は 2 つある。案 1 は 6 系を別の名前（例：`typescript6@npm:typescript@~6.0.3`）で残し、`source_index.mjs` と lint はそれを読む。案 2 は、typescript-eslint が 7 に対応し、7 の JS の API が出るまで 6 に残す。案 2 を勧める。案 1 では lint の型の検査が 6 のままになり、TypeScript を 2 つ持つ手間も残るため。

### 通すために変えたファイル（`openfisca-japan`）

| ファイル                                            | 行の数の見当 | 理由                                                                                                                                                                                            |
| --------------------------------------------------- | ------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dashboard/src/testSetup.ts`                        | 1            | msw 3 で `server.listen` の `onUnhandledRequest` が `onUnhandledFrame` に替わった（`msw/lib/_chunks/shared-options.d.ts`）。`'error'` の指定は同じ                                              |
| `dashboard/.storybook/preview.ts`                   | 5            | 同じ理由で `worker.start` の `onUnhandledRequest(request, print)` を `onUnhandledFrame({ frame, defaults })` に替えた。HTTP の frame の `request` を見て、`/calculate` だけを誤りにする         |
| `dashboard/src/components/result/shareLink.ts`      | 1            | pako 3 には default export がなく、named export だけがある（`dist/pako.d.ts`・`dist/pako.mjs`）。`import pako from 'pako'` を `import * as pako from 'pako'` にした                             |
| `dashboard/src/components/result/shareLink.test.ts` | 1            | 同じ理由で import だけを替えた。期待値は変えていない                                                                                                                                            |
| `dashboard/eslint.config.mjs`                       | 10           | `eslint-plugin-react` の `configs.flat.recommended` を `@eslint-react/eslint-plugin` の `recommended-typescript`（PJR-6KV3 の試行と同じ）に替え、`settings.react` と `react/*` の上書きを外した |
| `dashboard/e2e/visual/docker.sh`                    | 3            | Playwright のイメージと版の確かめを `v1.65.1-noble`・`1.65.1` にそろえた（`capture` で書く `source.json` の値も）                                                                               |

- `eslint.config.mjs`：`@eslint-react` は automatic JSX runtime を前提にしている。`react-in-jsx-scope` と `jsx-uses-react` に当たる規則がないので、切る指定は要らない。typescript-eslint の型を使う推奨・`prettier`・対象を `src` に絞ること・`@typescript-eslint/*` の上書きは、そのまま保った。
- `dashboard/e2e/visual/snapshots/source.json` は 1.64.1 のままにした。基準の画像を撮った環境の記録なので、撮り直すまでは変えない。

### 検査（オーケストレーターが流す）

`dashboard` での `npm ci`・`npm run build`・`npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`、ルートでの `make test-report`、`bash e2e/visual/docker.sh compare`。上の修正のあと、この executor ではどれも流せていない。

### 自信のないところ（_ASSUMPTION_）

- lint の新しい指摘：数と種類は、lint を流すまで分からない。PJR-6KV3 の試行（10.14・5.28.8）では、`exhaustive-deps` 25、`set-state-in-effect` 22、`no-array-index-key` 17、`rules-of-hooks` 2（エラー）、ほか 3 件が出た。エラーの `rules-of-hooks` 2 件があると lint が通らないので、場所が分かったら直す。警告は spike では直さない。
- `preview.ts`：`frame.data` の型は `unknown` なので、`{ request: Request }` と見なした。HTTP 以外の frame（WebSocket）には何もしない。msw 2 で WebSocket の未処理がどう扱われていたかは確かめていない。`/calculate` の未処理が誤りになるかは、`build-storybook` では分からないので、Storybook のテストで見る。
- `shareLink.test.ts` の 11 件は、import を直したので通る見込み。`test` で確かめる。
- Playwright 1.65.1 で描画が変わると、`compare` で差が出る。そのときは差を見て、撮り直す（`capture`）かを決める。

### 保護された設定の案（書き換えていない）

`.github/workflows/test_frontend.yml` も Playwright の版を固定している。46 行目の `image: mcr.microsoft.com/playwright:v1.64.1-noble` を `v1.65.1-noble` に、59 行目の版の確かめ `'1.64.1'` を `'1.65.1'` に替える。替えないと、CI の版の確かめが落ちる。

### PR にするときの単位（案）

1. ESLint 10 と `@eslint-react`（PJR-6KV3。`rules-of-hooks` の修正を含む）
2. msw 3（`testSetup.ts`・`preview.ts`）
3. pako 3（`shareLink.ts` と、そのテスト）
4. prettier 3.10 と、整形した 14 ファイル（差分が大きいので、ほかと混ぜない）
5. Playwright 1.65.1（`docker.sh` と CI の workflow。見た目の基準を撮り直すなら、ここに入れる）
6. そのほかのマイナーの更新・jsdom・jest-dom・`@types/node`

TypeScript 7 は、上の案のどちらにするかが決まるまで PR にしない。

### 上流に相談したほうがよいこと

- TypeScript 7：6 に残すか、`source_index.mjs` と lint のために 6 系を別の名前で持つか。
- Playwright の版を上げるとき、CI の workflow と `docker.sh` の固定をそろえて替えてよいか（workflow は保護された設定）。

### 統合後の検査の結果（オーケストレーター、2026-11-23）

`spike/frontend-upgrade-all` の `122158c` で、`npm ci`・`npx tsc --noEmit`・`npm run build`・`npm run test`（1,100 件）・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`（30 件）・`make test-report`（1,273 件、未分類 0）が通った。落ちたものは次のとおり。

- `npm run lint`：誤り 2 件、警告 69 件。誤りは `@eslint-react/rules-of-hooks` で、`src/components/calculate/calculate.ts` の `calculateFrontendHouseHold`（フックでも部品でもない関数）が `useAtomValue` を呼んでいる（8・9 行目）。前からある書き方を、新しい規則が見つけたもの。直すには、値を引数で受け取る形など、関数の作りを変える。警告は `no-array-index-key`・`set-state-in-effect`・`exhaustive-deps`・`use-state` などで、PR にするときに直すか規則を調整するかを決める。
- `npm run test:ui`：`resultShare.browser.test.tsx` の 3 件（簡易・詳細・災害のモードで、共有 URL をコピーし QR に同じ URL を渡す）。共有 URL のキーの文字列が期待値と違う。pako 3 で圧縮の結果のバイト列が変わったためと見ている。前に作った共有 URL を pako 3 で読めるか（読み込み側の互換）を、PR にする前に確かめる。共有 URL は利用者に渡っているため、上げるときは上流に相談する。
- 見た目の比較：26 画面すべてで差（S3 の Chakra UI 3 の差と同じ種類）。Playwright 1.65.1 のイメージで流れた。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6kv3-frontend-eslint10-eslint-react|PJR-6KV3]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
