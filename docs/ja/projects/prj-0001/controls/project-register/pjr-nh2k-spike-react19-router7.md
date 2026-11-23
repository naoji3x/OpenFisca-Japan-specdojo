---
specdojo:
  id: prj-0001:pjr-nh2k-spike-react19-router7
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
  registered_at: "2026-11-23T07:19:53Z"
  due_on: "2026-11-30"
  block_reason: "executor reported incomplete: executor の環境では npm・git -C・node `<script>` が承認待ちで止まったため、依存を入れられず検査も流せなかった。完了条件に従い、入れたい版・打つコマンド・コードを読んでわかった詰まりそうなところ（future フラグ 6 か所、helpDesk.tsx の JSX.Element）・PR の単位の案を個票の「…"
  derived_from:
    - PJR-6B0Q
  depends_on:
    - PJR-EDTS
  commit_type: chore
---

# PJR-NH2K spike：React 19 と React Router 7 に上げて、今のテストと見た目の比較が通るかを確かめる

## 1. 概要

spike/frontend-upgrade-all で React・React DOM を 19、React Router を 7 に上げ、今のテストと見た目の比較が期待値を変えずに通るかと、詰まるところを確かめる

## 2. 入力

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30

## 3. 完了条件

- 前提は S1（Recoil を外したあと）。`react`・`react-dom` と型（`@types/react`・`@types/react-dom`）を 19 に、`react-router-dom` 6 を React Router 7 に上げる（パッケージの名前が変わるなら、それに合わせる）。
- Chakra UI 2・`@xstate/react`・Storybook・テストの道具など、ほかの依存が React 19 で動くかを見る。peer の食い違いが出たら、どの依存かと、`--legacy-peer-deps` などで避けたかを書く。Chakra UI 2 が React 19 で動かない場合は、Chakra UI 3 を先にする必要があるかを書く。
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

| No  | 作業                                   | 担当 | 状態 | メモ |
| --- | -------------------------------------- | ---- | ---- | ---- |
| 1   | React 19 と型に上げる                  | DEV  | open | -    |
| 2   | React Router 7 に上げる                | DEV  | open | -    |
| 3   | 検査を流し、結果と詰まったところを書く | DEV  | open | -    |

## 5. 対応結果

-

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6b0q-frontend-react19-upgrade|PJR-6B0Q]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
