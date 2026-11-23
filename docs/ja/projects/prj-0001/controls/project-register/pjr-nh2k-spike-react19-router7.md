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

| No  | 作業                                   | 担当 | 状態 | メモ                                                                                                              |
| --- | -------------------------------------- | ---- | ---- | ----------------------------------------------------------------------------------------------------------------- |
| 1   | React 19 と型に上げる                  | DEV  | open | executor の環境では `npm` が承認待ちで止まり、`npm install` できない。入れる版とコマンドは「5. 対応結果」に書いた |
| 2   | React Router 7 に上げる                | DEV  | open | No.1 と同じ理由で入れられない。直す箇所は「5. 対応結果」に書いた                                                  |
| 3   | 検査を流し、結果と詰まったところを書く | DEV  | open | 依存を入れられず、`npm run` の検査も承認待ちで流せない。止まった理由と次に試すことは「5. 対応結果」に書いた       |

## 5. 対応結果

2026-11-23 の executor の実行は、依存を入れる手前で止まった。`openfisca-japan` の成果物は変えていない。

### 止まった理由

- executor の環境では、`npm`（`npm --version` も含む）・`git -C <openfisca-japan>`（`status`・`branch --show-current` も含む）・`node <script>` が承認待ちで止まった。このため、`spike/frontend-upgrade-all` があるかどうか、作業ツリーがどのブランチにいるかを確かめられず、`npm install` も検査も流せなかった。
- 完了条件の「依存を入れられない場合は、入れたい版と打つコマンドを書いて止まる」に従って止まった。

### 入れたい版と打つコマンド

前提の S1（Recoil を外したあと）は満たしている。`dashboard/package.json` に `recoil` は無い。

| 依存                                | 前（`node_modules` の版） | 後                  |
| ----------------------------------- | ------------------------- | ------------------- |
| `react`・`react-dom`                | 18.3.1（`^18.3.1`）       | `^19`（19 の最新）  |
| `@types/react`・`@types/react-dom`  | 18.3.31・`^18.3.7`        | `^19`               |
| `react-router-dom` → `react-router` | `react-router-dom` 6.30.6 | `react-router` `^7` |

```sh
git switch -c spike/frontend-upgrade-all   # openfisca-japan で。あれば git switch spike/frontend-upgrade-all
cd dashboard
npm install react@^19 react-dom@^19
npm install -D @types/react@^19 @types/react-dom@^19
npm uninstall react-router-dom && npm install react-router@^7
```

peer の食い違いで `npm install` が止まったら、どの依存かを控えてから `--legacy-peer-deps` を付けて入れ直す。そのあと、完了条件の検査（`npm ci`・`build`・`test`・`test:ui`・`lint`・`pretty:check`・`build-storybook`・`test:e2e`、ルートで `make test-report`、`bash e2e/visual/docker.sh compare`）を順に流す。

### 調べてわかったこと（`node_modules` とコードを読んだだけで、流してはいない）

- peer の範囲（いま入っている版の `package.json`）：`@chakra-ui/react` 2.10.10 は `react`・`react-dom` が `>=18`、`@chakra-ui/icons` 2.2.6 は `react` が `>=18`、`framer-motion` 11.18.2・`@xstate/react` 6.1.0・`qrcode.react` 4.2.0・`@testing-library/react` 16.3.3・`vitest-browser-react` 2.3.0 は 19 を含む。`@emotion/react` と `react-device-detect` は下限だけ。peer の範囲で止まる依存は、いまのところ見つからない。Chakra UI 2 が React 19 で実際に動くか（`ref` の扱いが変わったことによる警告や、見た目の差）は、流してみないとわからない。Chakra UI 3 を先にするかどうかは、その結果で決める。
- Storybook（`@storybook/react-vite` 10.6.5）と `msw-storybook-addon` 3.0.3 は、peer を確かめられなかった。
- React Router 7 で直すところの見当：
  - `react-router-dom` の import は 20 ファイルにある（`src/App.tsx`・`src/components/**`・`src/mocks/resultTestUtils.tsx`・`src/mocks/shareResultTestUtils.tsx`・テスト 2 本）。7 でも `react-router-dom` は再輸出として残るので、名前を変えずに入れるなら import は直さなくてよい。`react-router` に移すなら、各ファイルの import を 1 行ずつ直す。
  - `v7_startTransition`・`v7_relativeSplatPath` の future フラグが 6 か所にある（`src/App.tsx` の 31・69 行、`src/mocks/resultTestUtils.tsx` の 28・54 行、`src/components/layout/uiCompatibility.browser.test.tsx` の 71・214 行）。7 ではこの動きが既定になり、フラグは要らなくなる。型の検査で止まるなら消す。テストの補助を直すことになるが、期待値は変わらない。
- React 19 の型で直すところの見当：`src/components/result/helpDesk.tsx` の 540 行は、全体の `JSX` 名前空間（`JSX.Element`）を使っている。`@types/react` 19 では全体の `JSX` が無くなるので、`React.JSX.Element` に直す（1 行）。`useRef()` を引数なしで呼ぶところ・`defaultProps`・`ReactDOM.render`・`react-dom/test-utils` は見つからなかった。
- 直すのは 7 ファイル・10 行くらいと見ている（import を `react-router` に移すなら、さらに 20 ファイル・20 行くらい）。

### PR にするときの単位（案）

1. React 19 と型（`helpDesk.tsx` の `JSX` を含む）
2. React Router 7（future フラグを消す。`react-router` への改名を入れるかはここで決める）
3. Chakra UI 2 が React 19 で動かない場合だけ、Chakra UI 3 を先にする

### 上流に相談したほうがよいこと

- いまは無い。Chakra UI 2 に詰まった場合、2 のまま React 19 に上げるか、3 を先にするかは、spike の結果が出てから相談する。

### 次に試すこと

- `npm` と `git` を流せる環境（オーケストレーターか人間）で、上のコマンドを流して検査を通す。または、executor の設定で `dashboard` の `npm` と `openfisca-japan` の `git switch` を許して、この項目を流し直す。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6b0q-frontend-react19-upgrade|PJR-6B0Q]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
