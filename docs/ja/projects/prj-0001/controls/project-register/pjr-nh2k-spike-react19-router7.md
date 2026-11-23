---
specdojo:
  id: prj-0001:pjr-nh2k-spike-react19-router7
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: hard
  owner: DEV
  registered_at: "2026-11-23T07:19:53Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T07:58:13Z"
  conclusion: React・React DOM 19.3.1 と React Router 7.18.6 に上げ、future のフラグ・fallbackElement・JSX の名前空間の型の誤りだけを直して、Chakra UI 2 のまま今のテストと見た目の比較が期待値を変えずに通った（spike/frontend-upgrade-all の f7042c4）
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

| No  | 作業                                   | 担当 | 状態 | メモ                                                                                                            |
| --- | -------------------------------------- | ---- | ---- | --------------------------------------------------------------------------------------------------------------- |
| 1   | React 19 と型に上げる                  | DEV  | done | 依存はオーケストレーターが入れた。`helpDesk.tsx` の `JSX.Element` を `React.JSX.Element` に直した               |
| 2   | React Router 7 に上げる                | DEV  | done | 依存はオーケストレーターが入れた。`future` フラグ 6 か所と `fallbackElement` を消した                           |
| 3   | 検査を流し、結果と詰まったところを書く | DEV  | done | 直す前の検査はオーケストレーターが流した。直したあとの検査はオーケストレーターが流す（「5. 対応結果」に書いた） |

## 5. 対応結果

1 回目の executor は、`npm` と `git -C` が承認待ちで止まり、依存を入れる手前で止まった。そのあと、オーケストレーターが依存を入れて検査を流し、2 回目の executor が型の誤り 6 つを直した。

### 上げた依存

`dashboard` で `npm install react@19 react-dom@19 @types/react@19 @types/react-dom@19 react-router-dom@7` を流した（オーケストレーター）。peer の誤りは出ず、`--legacy-peer-deps` は使っていない。前提の S1（`dashboard/package.json` に `recoil` が無い）は満たしている。

| 依存                               | 前                 | 後     |
| ---------------------------------- | ------------------ | ------ |
| `react`・`react-dom`               | 18.3.1             | 19.3.1 |
| `@types/react`・`@types/react-dom` | 18.3.31・`^18.3.7` | 19.3.0 |
| `react-router-dom`                 | 6.30.6             | 7.18.6 |

`react-router-dom` は 7 でも `react-router` の再輸出として使えるので、パッケージ名も import も変えていない。

### 直す前の検査（オーケストレーターが流した）

- `npm run test`：1,100 件が通った。
- `npm run test:ui`：141 件が通り、`it.fails` の 2 件は期待どおりに失敗した。
- `npx tsc --noEmit -p .`：誤りは次の表で直した 6 つだけだった。

### 通すために変えたファイル

`openfisca-japan` の `dashboard` で 4 ファイル、削除が約 15 行、書き換えが 1 行。テストの期待値は変えていない。

- `src/App.tsx`：`RouterProvider` の `fallbackElement={<GenericError />}` と `future={{ v7_startTransition: true }}`、`createBrowserRouter` の `future: { v7_relativeSplatPath: true }` を消した。使わなくなった `GenericError` の import も消した。7 では `fallbackElement` と `RouterProvider` の `future` が無くなり、`v7_*` の動きが既定になったため。
- `src/mocks/resultTestUtils.tsx`（テストの補助）：`MemoryRouter` の `future` を 2 か所消した。7 では `MemoryRouter` に `future` が無いため。
- `src/components/layout/uiCompatibility.browser.test.tsx`（テストのコード）：同じ理由で `MemoryRouter` の `future` を 2 か所消した。
- `src/components/result/helpDesk.tsx`：540 行の `JSX.Element` を `React.JSX.Element` にした。`@types/react` 19 では全体の `JSX` 名前空間が無くなったため。型の位置で使うだけなので、`React` の import は足していない。

動きの違い：

- `future` フラグ：6 で `v7_startTransition`・`v7_relativeSplatPath` を有効にしていたので、7 の既定の動きと同じで、変わらない。
- `fallbackElement`：6 では、ルーターの最初の読み込み（`loader` の完了待ち）の間だけ表示されるものだった。このアプリのルートには `loader` が無く、最初から読み込み済みになるので、`GenericError` は表示されていなかった。消しても表示は変わらない。7 で同じものが要るなら、ルートの `HydrateFallback` に置く。`loader` を足すときに見直す。

### 直したあとの検査

`tsc`・`build`・`test`・`test:ui`・`lint`・`pretty:check`・`build-storybook`・`test:e2e`、ルートの `make test-report`、見た目の比較（`bash e2e/visual/docker.sh compare`）は、オーケストレーターが流す。executor の環境では `npm`・`npx` が承認待ちで止まるため流していない。結果はオーケストレーターの記録を正とする。

### 詰まったこと

- 依存の更新そのものは詰まらなかった。peer の食い違いは無く、Chakra UI 2.10.10（`react >=18`）のまま 19 を入れても、直す前の単体テストと UI のテストは通った。いまのところ、Chakra UI 3 を先にする必要は見えていない。Storybook・E2E・見た目の比較での Chakra UI 2 の動き（`ref` の扱いが変わったことによる警告や差）は、直したあとの検査で確かめる。
- 型の誤りは、React Router 7 で無くなった API（`future`・`fallbackElement`）と、`@types/react` 19 で無くなった全体の `JSX` だけだった。

### PR にするときの単位（案）

1. React 19 と型（`helpDesk.tsx` の `React.JSX.Element` を含む）。React Router 6 は peer に React 19 を含むので、単独で出せる。
2. React Router 7（`future` フラグと `fallbackElement` を消す。`react-router` への改名を入れるかはここで決める）。
3. 見た目の比較や Storybook で Chakra UI 2 に差が出た場合だけ、Chakra UI 3 を先にする。

### 上流に相談したほうがよいこと

- `fallbackElement` を消してよいか（`loader` が無いので表示は変わらないが、読み込み中の表示を `HydrateFallback` として残したいか）。
- `react-router-dom` のまま上げるか、`react-router` に改名するか。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-6b0q-frontend-react19-upgrade|PJR-6B0Q]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
