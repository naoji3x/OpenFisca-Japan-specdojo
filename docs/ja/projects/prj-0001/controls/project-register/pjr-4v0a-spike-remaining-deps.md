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

| No  | 作業                                                  | 担当 | 状態 | メモ |
| --- | ----------------------------------------------------- | ---- | ---- | ---- |
| 1   | ESLint 10 と `@eslint-react` に替える                 | DEV  | open | -    |
| 2   | TypeScript 7 に上げ、テストのレポートの道具を確かめる | DEV  | open | -    |
| 3   | 残りの依存を最新にし、検査を流す                      | DEV  | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6kv3-frontend-eslint10-eslint-react|PJR-6KV3]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
