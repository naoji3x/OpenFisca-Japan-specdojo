---
specdojo:
  id: prj-0001:pjr-edts-spike-recoil-removal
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
  registered_at: "2026-11-23T07:19:47Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T07:42:56Z"
  conclusion: Recoil は useSyncExternalStore の小さな入れ物（atomStore.tsx）と 32 ファイルの機械的な置き換えで外せ、今のテストと見た目の比較が期待値を変えずに通った（spike/frontend-upgrade-all の ae69e02）
  derived_from:
    - PJR-B1ZQ
  commit_type: chore
---

# PJR-EDTS spike：Recoil を外して、今のテストと見た目の比較が通るかを確かめる

## 1. 概要

spike/frontend-upgrade-all で Recoil を React 標準の仕組みに置き換え、今のテストと見た目の比較が期待値を変えずに通るかと、詰まるところを確かめる

## 2. 入力

- 2026-11-23 の naoji の判断（案 A）：PR の merge を待たずに、使い捨ての spike/frontend-upgrade-all で依存の更新を最後まで通し、行けるかを早めに確かめる。PR の単位のブランチは、spike の結果を見てから作る。担当は DEV、期限は 2026-11-30

## 3. 完了条件

- `recoil` を外し、状態を React 標準の `useSyncExternalStore` による小さな入れ物に置き換える（方式は PJR-B1ZQ のとおり）。`dashboard/package.json` から `recoil` を消す。
- 共有 URL から開いたときに状態を入れ直す流れ（`result.tsx`）と、質問の流れ（XState）とのつなぎが、今のテストで通る。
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

| No  | 作業                                    | 担当 | 状態 | メモ                                                                                                                                                                                                           |
| --- | --------------------------------------- | ---- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Recoil を使っているところを洗い出す     | DEV  | done | 25 ファイル。使っていたのは `atom`・`useRecoilState`・`useRecoilValue`・`useSetRecoilState`・`RecoilRoot`（`initializeState`）・`MutableSnapshot`・`SetterOrUpdater`・`snapshot_UNSTABLE`（テスト 1 か所）だけ |
| 2   | 小さな入れ物に置き換え、`recoil` を外す | DEV  | done | コードからの `recoil` の import をなくした。依存からは、オーケストレーターが `npm uninstall recoil` で外した                                                                                                   |
| 3   | 検査を流し、結果と詰まったところを書く  | DEV  | done | オーケストレーターが worktree で流し、すべて通った（5. の検査の結果）                                                                                                                                          |

## 5. 対応結果

### 置き換えの方式

- `openfisca-japan:dashboard/src/atomStore.tsx`（新規、約 120 行）に、`useSyncExternalStore` による小さな入れ物を置いた。`atom({ key, default })`・`useAtomValue`・`useSetAtom`・`useAtomState`・`AtomProvider`（`initializeState` 付き）・`SetterOrUpdater`・`InitializeState` を出す。値ごとに購読し、`Object.is` で同じ値なら知らせない。更新関数は `useCallback` で安定させた（`personNumQuestionTemplate.tsx` が effect の依存に入れているため）。
- `AtomProvider` ごとに入れ物を作るので、アプリは `main.tsx` の 1 つを共有し、テストは mount ごとに新しい入れ物を持つ（Recoil の `RecoilRoot` と同じ挙動）。`AtomProvider` の外で hook を使うと例外を投げる。
- 置き場所は `src/atomStore.tsx` にした。`src/state.ts` と `src/state/` が並んでいるため、`src/state/` の下に置くと `'../../state'` の解決と紛らわしくなるのを避けた。
- `initializeState={({ set }) => ...}` の形を Recoil と同じにしたので、`TestProviders` を使うテストと story の呼び出し側は書き換えずに済んだ。

### 変えたファイル（すべて `openfisca-japan:dashboard/src/` の下）

| 種類         | ファイル                                                                                                                                                                                                                                                                                                                                                                                                             | 変えた内容                                                                                                                                                                     |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 新規         | `atomStore.tsx`                                                                                                                                                                                                                                                                                                                                                                                                      | 入れ物の本体                                                                                                                                                                   |
| アプリ       | `state.ts`・`main.tsx`・`App.tsx`・`components/TermsModal.tsx`・`homeButton.tsx`・`top/topPage.tsx`・`result/{applicable,emptyResults,loan,helpDesk,result,benefit}.tsx`・`forms/validation/ErrorMessage.tsx`・`calculate/calculate.ts`・`questions/question.tsx`・`questions/template/{address,selection,age,amountOfMoney,yesNo,personNum,childrenAge,multipleSelection}QuestionTemplate.tsx`・`questionFrame.tsx` | import 先と hook の名前だけを機械的に置き換えた。`state.ts` では Recoil 専用の `dangerouslyAllowMutability` を 2 か所消した                                                    |
| テストの補助 | `components/questions/template/questionTemplateTestUtils.tsx`                                                                                                                                                                                                                                                                                                                                                        | `TestProviders` の `RecoilRoot` を `AtomProvider` にし、`MutableSnapshot` を `InitializeState` にした                                                                          |
| テスト       | `components/calculate/calculate.test.tsx`                                                                                                                                                                                                                                                                                                                                                                            | `RecoilRoot` を `AtomProvider`、`useSetRecoilState` を `useSetAtom`、`snapshot_UNSTABLE()` で初期値を読むところを `frontendHouseholdAtom.default` にした。期待値は変えていない |
| テスト       | `components/questions/question.browser.test.tsx`                                                                                                                                                                                                                                                                                                                                                                     | `useRecoilValue` を `useAtomValue` にした。期待値は変えていない                                                                                                                |
| コメント     | `mocks/{shareResultTestUtils,resultDetailsTestUtils,resultTestUtils}.tsx`・`questions/template/questionTemplates.device.test.tsx`・`hooks/calculate.ts`                                                                                                                                                                                                                                                              | Recoil に触れたコメントの言葉だけを直した                                                                                                                                      |

行の数の見当：新規の約 120 行のほか、既存の 32 ファイルで約 80 行。アプリの動きは変えていない。

### 依存の前と後

- `recoil`：`^0.7.7`（lock は 0.7.7）→ 削除。ほかの依存は変えていない。
- オーケストレーターが `dashboard` で `npm uninstall recoil` を流した（2026-11-23）。`package.json` から 1 行、`package-lock.json` から 38 行が消えた。

### 検査の結果

依存の変更のあとの状態で、オーケストレーターが worktree で流し、すべて通った（2026-11-23）。

| 場所         | 検査                                | 結果                                                                                    |
| ------------ | ----------------------------------- | --------------------------------------------------------------------------------------- |
| `dashboard`  | `npm ci`                            | 通った                                                                                  |
| `dashboard`  | `npx tsc --noEmit`                  | 通った                                                                                  |
| `dashboard`  | `npm run build`                     | 通った                                                                                  |
| `dashboard`  | `npm run test`                      | 通った（9 ファイル・1,100 件）                                                          |
| `dashboard`  | `npm run test:ui`                   | 通った（14 ファイル・141 件。`it.fails` の 2 件は期待どおりに失敗）                     |
| `dashboard`  | `npm run lint`                      | 通った                                                                                  |
| `dashboard`  | `npm run pretty:check`              | 通った                                                                                  |
| `dashboard`  | `npm run build-storybook`           | 通った                                                                                  |
| `dashboard`  | `npm run test:e2e`                  | 通った（30 件）                                                                         |
| 見た目の比較 | `bash e2e/visual/docker.sh compare` | 期待値を変えずに通った（`tmp/playwright-visual/test-results/.last-run.json` が passed） |
| ルート       | `make test-report`                  | 通った（1,273 件、未分類 0 件）                                                         |

テストの期待値は変えていない。共有 URL から状態を入れ直す流れ（`result.tsx`）と XState とのつなぎも、上のテストで通った。

### 詰まったこと・気をつけること

- 権限：executor から product リポジトリで `npm`・`node`・`git` を打てず、`dashboard/package.json` の編集も拒否されたため、依存の削除と検査はオーケストレーターが流した。
- Recoil は開発時、`dangerouslyAllowMutability` のない値（`questionKeyAtom` など）を凍らせ、その場で書き換えると例外を投げていた。新しい入れ物は凍らせないので、その場での書き換えは例外にならず、知らせも出ない。今のコードに、その場で書き換えて同じ参照を渡すところは見つからなかった。
- XState と重なる値：`questionKeyAtom`・`nextQuestionKeyAtom`・`defaultNextQuestionKeyAtom`・`questionKeyHistoryAtom` は、`homeButton.tsx`・`result.tsx` の `resetQuestionKeys` で初期値に戻すのと、`questionFrame.tsx` が `questionKeyHistoryAtom` を読むだけで、質問の流れは XState が持っている。要らない値の候補として残す（消すかは別に決める）。

### 残課題（PR にするとき）

- テストの名前に Recoil が残っている。`calculate.test.tsx` の「uses the residence at the selected Recoil date ...」は、`tools/test_report/viewpoints.yaml` がこの名前で引いているため、spike では変えていない。変えるなら `viewpoints.yaml` と合わせて直す。
- 入れ物（`atomStore.tsx`）そのものの単体テストがない。足すときは `viewpoints.yaml` への分類も要る（分類しないと `make test-report` の未分類が増える）。
- `docs/dev_note.md`・`docs/add_frontend_question.md` に Recoil の記述が残っている。

### PR にするときの単位の案

1. 入れ物（`atomStore.tsx`）と、その単体テスト・`viewpoints.yaml` への分類。
2. アプリとテストの補助の置き換え（機械的な import と名前の置き換え）。
3. `recoil` を依存から外す（`package.json`・`package-lock.json`）。
4. `docs/dev_note.md`・`docs/add_frontend_question.md` の Recoil の記述の更新。この spike では直していない。

### 上流に相談したほうがよいこと

- 依存を足さずに入れ物を自前で持つこと（Jotai などを使わない判断）の合意。
- XState と重なる 4 つの値を消すかどうか。
- テスト名の「Recoil」を変えるかどうか（変える場合は `viewpoints.yaml` も合わせて直す）。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-b1zq-frontend-recoil-to-jotai|PJR-B1ZQ]]
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
