---
specdojo:
  id: prj-0001:pjr-v1p3-spike-chakra-ui-v3
  type: project
  status: draft
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: waiting
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-23T07:19:58Z"
  due_on: "2026-11-30"
  block_reason: "executor reported incomplete: Chakra UI 3 への更新は依存を入れる段階で止めた。executor のサンドボックスでは npm・openfisca-japan での git・node -e が承認待ちで止まり、依存を入れられず spike/frontend-upgrade-all にも切り替えられなかった。openfisca-japan のコードは変えていな…"
  derived_from:
    - PJR-ERDK
  depends_on:
    - PJR-NH2K
  commit_type: chore
---

# PJR-V1P3 spike：Chakra UI 3 に上げて、通すために要ることと見た目の差を確かめる

## 1. 概要

spike/frontend-upgrade-all で Chakra UI 3 に上げ、テストが通るかと、見た目の比較で差の出る画面と主な差を確かめる。見た目の比較は合否にしない

## 2. 入力

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30

## 3. 完了条件

- 前提は S2。`@chakra-ui/react` を 3 に上げ、使わなくなる依存（`framer-motion` など）があれば外す。部品の書き方の変わるところを、動きを保つ形で直す。
- 見た目の比較は合否にしない。期待値は撮り直さず、`compare` で差の出た画面の数と、主な差（色・余白・文字の大きさ・部品の形など）を画面ごとに書く。
- 画面の部品の動き（開閉・選択・フォーカス）のテストが通るかを見る。通らないテストは、Chakra UI 3 の動きの違いか、直し漏れかを分けて書く。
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

| No  | 作業                                     | 担当 | 状態 | メモ |
| --- | ---------------------------------------- | ---- | ---- | ---- |
| 1   | Chakra UI 3 に上げ、使っている部品を直す | DEV  | open | -    |
| 2   | テストを流し、通らないものを分ける       | DEV  | open | -    |
| 3   | 見た目の差を画面ごとにまとめる           | DEV  | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-erdk-frontend-chakra-ui-v3|PJR-ERDK]]
- 関連: [[prj-0001:pjr-t3w9-frontend-chakra-v3-readiness-tests|PJR-T3W9]]（Chakra UI 3 に備えたテスト。spike には入れない）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
