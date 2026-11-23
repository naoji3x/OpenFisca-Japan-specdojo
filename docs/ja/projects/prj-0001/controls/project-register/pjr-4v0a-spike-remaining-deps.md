---
specdojo:
  id: prj-0001:pjr-4v0a-spike-remaining-deps
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: medium
  difficulty: medium
  owner: DEV
  registered_at: "2026-11-23T07:20:03Z"
  due_on: "2026-11-30"
  block_reason: "executor reported incomplete: Stopped before any upgrade. The sandbox blocks `npm` and `node` in `openfisca-japan` (including `npm outdated` and `npm install`), `npm view`, WebSearch and WebFetch, and…"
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

| No  | 作業                                                  | 担当 | 状態 | メモ                                                                                     |
| --- | ----------------------------------------------------- | ---- | ---- | ---------------------------------------------------------------------------------------- |
| 1   | ESLint 10 と `@eslint-react` に替える                 | DEV  | open | 2026-11-23 の executor では依存を入れられず止めた（5. を参照）。`npm install` が先に要る |
| 2   | TypeScript 7 に上げ、テストのレポートの道具を確かめる | DEV  | open | 道具のコードは読んで、詰まりそうな点を 5. に書いた。動くかどうかは、入れたあとに確かめる |
| 3   | 残りの依存を最新にし、検査を流す                      | DEV  | open | `npm outdated` と検査は、どれも流せていない                                              |

## 5. 対応結果

### 2026-11-23 executor：依存を入れられず止めた

完了条件の「依存を入れられない場合は、入れたい版と打つコマンドを書いて止まる」に従って止めた。`openfisca-japan` は何も変えていない。

- 止めた理由：executor の sandbox が `openfisca-japan` での `npm` と `node` の実行、`npm view`、WebSearch と WebFetch、product repo への `git` を許していない。`npm outdated` と `npm install` を打てず、npm の最新の版も見られなかった。worktree が `spike/frontend-upgrade-all` にいるかも確かめられなかった。
- 今の版（`dashboard/package-lock.json` から）：eslint 9.39.5、`@eslint/js` 9.39.5、eslint-plugin-react 7.37.5、typescript 6.0.3（`~6.0.3`）、typescript-eslint 8.72.1、eslint-config-prettier 10.1.8、prettier 3.0.3（固定）、`@types/node` 22.20.5、globals 17.13.0、vite 8.3.5、vitest と `@vitest/*` 5.0.5、storybook と `@storybook/*` 10.6.5、`@playwright/test` と playwright 1.64.1、jsdom 30.1.3、msw 2.15.0、msw-storybook-addon 3.0.3、react と react-dom 19.3.1、react-router-dom 7.18.6、`@chakra-ui/react` 3.38.0、xstate 5.33.3、`@xstate/react` 6.1.0。
- 入れたい版：ESLint と `@eslint/js` は 10 系の最新（PJR-6KV3 の 2026-10-31 の試行は 10.14）。`@eslint-react/eslint-plugin` は最新（同じ試行は 5.28.8）。TypeScript は 7 系の最新。ほかは `npm outdated` の Latest に合わせる。
- 打つコマンド（`dashboard` で）：
  1. `git switch -c spike/frontend-upgrade-all`（`feature/frontend-test-upgrade` から作る）
  2. `npm outdated` を打って、出た一覧を残す
  3. `npm uninstall eslint-plugin-react`
  4. `npm install -D eslint@^10 @eslint/js@^10 @eslint-react/eslint-plugin@latest typescript@^7 typescript-eslint@latest eslint-config-prettier@latest`
  5. 2 の一覧のうち、まだ上げていないものを `npm install <name>@latest` で上げる（dependencies は `-D` なし）。prettier は 3.0.3 で固定しているので、上げると `pretty:check` の差が出やすい。上げるかは、そこで決める
  6. 完了条件にある検査を順に流す。`npm ci`、`build`、`test`、`test:ui`、`lint`、`pretty:check`、`build-storybook`、`test:e2e`、ルートの `make test-report`、`bash e2e/visual/docker.sh compare`
- TypeScript 7 で詰まりそうな点（コードを読んだだけで、まだ確かめていない。_ASSUMPTION_）：
  - `tools/test_report/source_index.mjs` は `dashboard/node_modules/typescript/lib/typescript.js` を直に import して、`createSourceFile`・`forEachChild`・`is*` を使う。TypeScript 7 は Go への移植版で、今の JS の API と `lib/typescript.js` が 7 の package にあるかは確かめていない。無ければ `make test-report` が import で落ちる。
  - typescript-eslint は型情報を TypeScript の JS の API から取る。peer の `typescript` の範囲に 7 が入っていなければ、`lint` が落ちるか、peer が食い違う。
  - 次に試すこと：入れたら `node -e "import('./node_modules/typescript/lib/typescript.js')"` で道具が読む API があるかを見て、`npx tsc --version` と `npm ls typescript` で peer を見る。足りなければ次のどちらかにする。案 1：TypeScript 6 系を道具と lint のために別の名前（例：`typescript6@npm:typescript@~6.0.3`）で残し、`source_index.mjs` の import 先をそこに替える。案 2：TypeScript は 6 に残し、7 は typescript-eslint と JS の API が 7 に対応してからにする。
- 上流に相談したほうがよいこと：`source_index.mjs` が TypeScript を `dashboard/node_modules` から直に読む作りを、TypeScript 7 に合わせて変えてよいか。
- PR にするときの単位（案。spike の結果を見て決め直す）：ESLint 10 と `@eslint-react`（PJR-6KV3）、TypeScript 7 とテストのレポートの道具、そのほかの依存の更新、の 3 つに分ける。
- 変えたファイル：なし（この個票だけ）。上げた依存・指摘の数と種類・通すために変えたファイルは、依存を入れたあとに書く。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6kv3-frontend-eslint10-eslint-react|PJR-6KV3]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
