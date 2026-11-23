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
  block_reason: "integrate failed: project: git commit failed: markdownlint: docs/ja/projects/prj-0001/execution/runs/register/PJR-V1P3/pjr-v1p3-20261123T075821Z-9c8f2213/plan.md:71:662 error MD049/emphasis-style Emph…"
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

| No  | 作業                                     | 担当 | 状態 | メモ                                                                                                                                                                                                  |
| --- | ---------------------------------------- | ---- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Chakra UI 3 に上げ、使っている部品を直す | DEV  | open | 2026-11-23 の executor の環境では `npm` と `openfisca-japan` での `git` が権限で止まり、依存を入れられず `spike/frontend-upgrade-all` にも切り替えられなかった。直す範囲だけを洗い出した（5. を参照） |
| 2   | テストを流し、通らないものを分ける       | DEV  | open | 1 が済んでいないため流していない                                                                                                                                                                      |
| 3   | 見た目の差を画面ごとにまとめる           | DEV  | open | 1 が済んでいないため流していない。`compare` はオーケストレーターが流す                                                                                                                                |

## 5. 対応結果

### 5.1 止まった理由（2026-11-23 の executor の実行）

- executor のサンドボックスでは、`npm`（`npm --version` も含む）、`openfisca-japan` の worktree での `git`、`node -e` が承認待ちで止まった。完了条件のとおり、依存を入れずにここで止めた。`openfisca-japan` のコードは変えていない。
- 今の版（`dashboard/node_modules` で確かめた）：`@chakra-ui/react` 2.10.10、`@chakra-ui/icons` 2.2.6、`framer-motion` 11.18.2。`@emotion/react` と `@emotion/styled` は `package.json` の `^11.14.0` と `^11.14.1`。

### 5.2 入れたい版と打つコマンド

`openfisca-japan` の `spike/frontend-upgrade-all` で、`npm` と `git` を使える環境から流す。

```bash
git switch spike/frontend-upgrade-all   # 無ければ PJR-NH2K の結果（S2）から作る
cd dashboard
npm install @chakra-ui/react@^3 @emotion/react@^11
npm uninstall @chakra-ui/icons framer-motion @emotion/styled
```

- `@chakra-ui/react` は 3 系の最新を入れる。3 は `framer-motion` と `@emotion/styled` を使わず、`@chakra-ui/icons` もなくなる。アイコンは、もう依存にある `react-icons` に置き換える（たとえば `ExternalLinkIcon` は `react-icons/lu` の `LuExternalLink`）。
- _ASSUMPTION_：Chakra UI 公式の移行の道具（`@chakra-ui/codemod` など）が 3 への書き換えに使えるかは確かめていない。使えるなら、手で直す前に流して差分を見る。

### 5.3 直すところの見当（`dashboard/src` を grep した数）

Chakra UI か `framer-motion` を import しているファイルは 36。v3 で書き方の変わるものは次のとおり。

| 区分                 | 今の書き方（使っている数）                                                                          | v3 での書き方                                                                                               | 主なファイル                                                                                      |
| -------------------- | --------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| プロバイダーとテーマ | `ChakraProvider theme`（6）、`extendTheme`（2）、`defineStyleConfig`（2。`Tooltip` の `baseStyle`） | `ChakraProvider value={system}` と `createSystem(defaultConfig, …)`、recipe                                 | `src/main.tsx`、`src/components/questions/template/questionTemplateTestUtils.tsx`（テストの補助） |
| リスト               | `UnorderedList`（22）、`ListItem`（116）                                                            | `List.Root` / `List.Item`                                                                                   | `Terms.tsx`、`PrivacyPolicy.tsx`、`Description.tsx` など                                          |
| フォーム             | `FormControl`（28）、`FormLabel`（26）                                                              | `Field.Root` / `Field.Label`                                                                                | `questions/template/*QuestionTemplate.tsx`                                                        |
| 開閉する部品         | `Accordion*`（約 47）、`Modal*`（約 33）、`Tooltip`（4）、`useDisclosure`（2）                      | `Accordion.Root` / `Item` / `ItemTrigger` / `ItemContent`、`Dialog.*`、`Tooltip.*`、`open` / `onOpenChange` | `result/loanAccordion.tsx`、`TermsModal.tsx`、`result/*.tsx`                                      |
| 選ぶ部品             | `Checkbox`（5）、`Select`（8）                                                                      | `Checkbox.Root` / `Control` / `Label`、`NativeSelect.*` か `Select.*`                                       | `multipleSelectionQuestionTemplate.tsx`、`addressQuestionTemplate.tsx` など                       |
| props の名前         | `isOpen`（11）、`isChecked`（6）、`isDisabled`（2）、`isLoading`（1）、`colorScheme`（2）           | `open`、`checked`、`disabled`、`loading`、`colorPalette`                                                    | 上の各ファイル                                                                                    |
| アイコン             | `ExternalLinkIcon`（15）、`InfoIcon`（2）、`AccordionIcon`（6）                                     | `react-icons` と `Accordion.ItemIndicator`                                                                  | `result/*.tsx`、`Description.tsx` など                                                            |
| その他               | `Progress`（2）、`Tag`（3）                                                                         | `Progress.Root` / `Track` / `Range`、`Tag.Root` / `Label`                                                   | `src/state/progress.ts` の名前と取り違えないよう見る                                              |

- 見当：書き換えは 30 ファイル前後、数百行。部品を組み立てる形（`X.Root` / `X.Item`）に変わるものが多く、置き換えの大半は機械的にできる見込み。
- テストに触れそうなもの：`questionTemplateTestUtils.tsx`（`ChakraProvider` の包み）と `src/components/layout/uiCompatibility.browser.test.tsx`（`isOpen` などを使う）。`ChakraProvider` の包みは、アプリと同じ `system` を渡すように直すことになる見込み。期待値は変えない。
- 見た目：v3 では既定のトークン（色・余白・文字の大きさ・角の丸み）と `Tooltip` / `Accordion` / `Modal`（`Dialog`）の形が変わるため、`compare` で差が出るのは質問の画面、結果の画面、規約の `Modal` が中心になると見ている。差の数と中身は、流してから書く。

### 5.4 まだ流していない検査

`dashboard` での `npm ci`・`npm run build`・`npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`、ルートでの `make test-report`、`bash e2e/visual/docker.sh compare` は、いずれも 5.1 の理由で流していない。

### 5.5 PR にするときに分けたほうがよい単位（流す前の見立て）

1. 依存の入れ替えと、プロバイダーとテーマ（`createSystem`）とテストの補助
2. props の名前の置き換えとアイコン（機械的に直せる）
3. リスト・フォーム・`Checkbox`・`Select`
4. `Accordion`・`Modal`（`Dialog`）・`Tooltip`（開閉とフォーカスの動きが変わるため、[[prj-0001:pjr-t3w9-frontend-chakra-v3-readiness-tests|PJR-T3W9]] のテストと合わせて見る）

上流に相談したほうがよいこと：v3 で見た目が変わることを受け入れるか（既定のトークンに合わせるか、v2 の見た目に寄せるテーマを書くか）と、アイコンを `react-icons` にそろえてよいか。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-erdk-frontend-chakra-ui-v3|PJR-ERDK]]
- 関連: [[prj-0001:pjr-t3w9-frontend-chakra-v3-readiness-tests|PJR-T3W9]]（Chakra UI 3 に備えたテスト。spike には入れない）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
