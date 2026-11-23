---
specdojo:
  id: prj-0001:pjr-v1p3-spike-chakra-ui-v3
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
  registered_at: "2026-11-23T07:19:58Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-23T09:09:43Z"
  conclusion: Chakra UI 3.38.0 に上げ、約 30 ファイルの部品の置き換えと、スマホ幅の 2 か所（AbsoluteCenter の display、ボタンの flexShrink）の直しで、型・テスト・E2E（スマホ幅を含む）が通った。見た目は 26 画面すべてで差が出たが、配置は保たれ、差はテーマの色・文字の太さ・部品の既定の引き継ぎ漏れによる（spike/frontend-upgrade-all の 10c0427）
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

- 2 回目の実行（2026-11-23、specdojo-orchestrator）：`spike/frontend-upgrade-all` は、1 回目の Chakra UI 3 への置き換え（`9b9f738`）と依存（`@chakra-ui/react` 3.38.0）を含む。2 回目はスマホ幅だけを直す。落ちているのは、`test:ui` の `uiCompatibility.browser.test.tsx` の「UI at 390 CSS pixels」の 1 件（中身の幅が 520.5px で、390px の幅からはみ出す）と、E2E の `mobile-chromium` の 3 件（「次へ」のボタンの上に別の `div` が重なってクリックを受け取り、時間切れになる）である。原因（幅の固定、`Container`・`Stack`・`Flex` の既定の違い、選択や入力の部品の幅、`Dialog` や `Portal` の重なりなど）を `dashboard/node_modules` の `@chakra-ui/react` v3 の型定義とレシピを読んで探し、直す。npm や vitest を流せなくても止まらず、原因の見立て・直したファイル・自信のないところを「5. 対応結果」の「2 回目」の節に書いて完了にする（1 回目の記録は消さない）。直せなければ、見立てを書いて完了にしてよい。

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

| No  | 作業                                       | 担当 | 状態 | メモ                                                                                                                                                        |
| --- | ------------------------------------------ | ---- | ---- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Chakra UI 3 に上げ、使っている部品を直す   | DEV  | done | 依存の入れ替えはオーケストレーター、`dashboard/src` の 31 ファイルの書き換えは executor が行った（5.2）。executor の環境では `tsc` を流せず、型の確認は未済 |
| 2   | テストを流し、通らないものを分ける         | DEV  | done | オーケストレーターが流した。1 回目はスマホ幅の 4 件だけが落ち、2 回目の直しのあとはすべて通った（5 の「1 回目の検査の結果」と「2 回目の検査の結果」）       |
| 3   | 見た目の差を画面ごとにまとめる             | DEV  | done | オーケストレーターが `compare` を流し、26 画面すべてで差が出た（合否にしない）。画面ごとのまとめは、オーケストレーターがあとで足す                          |
| 4   | スマホ幅のはみ出しと重なりを直す（2 回目） | DEV  | done | `narrowWidth.tsx` と `questionFrame.tsx` を直した（5 の「2 回目」）。オーケストレーターが `test:ui` と E2E（`mobile-chromium` を含む）で直ったのを確かめた  |

## 5. 対応結果

### 5.1 依存の版（`dashboard`）

| 依存               | 前                 | 後                                        |
| ------------------ | ------------------ | ----------------------------------------- |
| `@chakra-ui/react` | 2.10.10            | 3.38.0                                    |
| `@emotion/react`   | `^11.14.0`         | 11.14.0                                   |
| `@chakra-ui/icons` | 2.2.6              | 外した                                    |
| `framer-motion`    | 11.18.2            | 外した                                    |
| `@emotion/styled`  | `^11.14.1`         | 外した                                    |
| アイコン           | `@chakra-ui/icons` | `react-icons` 5.7.0（もとから依存にある） |

入れ替えは 2026-11-23 にオーケストレーターが `spike/frontend-upgrade-all` の f7042c4 からの worktree で `npm install @chakra-ui/react@^3 @emotion/react@^11` と `npm uninstall @chakra-ui/icons framer-motion @emotion/styled` を流して行った。そのときの `npx tsc --noEmit -p .` は誤り 97 件（30 ファイル）で、全文は `openfisca-japan` の `tmp/spike-s3-tsc.txt` にある。

### 5.2 直したファイルと方針

`dashboard/src` の 31 ファイル（変更 30、新規 1）。行の数の見当は追加 約 450、削除 約 350（executor の環境では `git diff --stat` を流せず、手で数えた見当）。`package.json` と `package-lock.json` は触っていない。

| 区分                 | v2 の書き方 → v3 の書き方                                                                                                                                                                                                                                                                     | ファイル                                                                                                                                                   |
| -------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| プロバイダーとテーマ | `extendTheme` → `createSystem(defaultConfig, defineConfig({ globalCss, theme.tokens.fonts }))`、`ChakraProvider theme` → `value={system}`                                                                                                                                                     | `main.tsx`                                                                                                                                                 |
| テストの補助         | `<ChakraProvider>` → `<ChakraProvider value={defaultSystem}>`。v3 で `value` が必須になったため。v2 でもアプリのテーマを渡さず既定のテーマだったので、それに合わせた                                                                                                                          | `questionTemplateTestUtils.tsx`                                                                                                                            |
| リスト               | `UnorderedList` / `OrderedList` → `List.Root as="ul"` / `as="ol"`。`ListItem` は v3 にも残っているので変えていない                                                                                                                                                                            | `Description.tsx`、`PrivacyPolicy.tsx`、`Terms.tsx`、`spouseExistsButSingleParent.tsx`、`emptyResults.tsx`                                                 |
| リンク               | `Link isExternal` → `target="_blank" rel="noopener noreferrer"`                                                                                                                                                                                                                               | `PrivacyPolicy.tsx`                                                                                                                                        |
| ボタンのリンク       | `Button as={RouterLink} to` / `as="a" href` → `Button asChild` の中に `RouterLink` / `a`。`onClick`・`data-testid` は `Button` に残し、子へ渡る                                                                                                                                               | `TermsModal.tsx`、`GenericError.tsx`、`NotFoundError.tsx`、`FormResponseError.tsx`、`linkButton.tsx`、`externalLinks.tsx`、`topPage.tsx`、`result.tsx`     |
| props の名前         | `isDisabled` → `disabled`、`isLoading` → `loading`、`useDisclosure().isOpen` → `open`、`Spinner` の `thickness` / `speed` → `borderWidth` / `animationDuration`                                                                                                                               | `questionFrame.tsx`、`TermsModal.tsx`、`result.tsx`、`topPage.tsx`                                                                                         |
| 同意のモーダル       | `Modal*` → `Dialog.Root`（`open`・`onOpenChange`・`closeOnInteractOutside={false}`）、`Portal`・`Backdrop`・`Positioner`・`Content`・`Header`・`Body`・`Footer`、閉じるは `Dialog.CloseTrigger asChild` + `CloseButton`（名前は v2 と同じ「Close」）。中の「一覧」も同じ形の入れ子の `Dialog` | `TermsModal.tsx`                                                                                                                                           |
| チェックボックス     | `Checkbox isChecked onChange colorScheme` → `Checkbox.Root checked onCheckedChange colorPalette` + `HiddenInput`・`Control`・`Label`。`data-testid` は `Root`（`label`）に置いた                                                                                                              | `TermsModal.tsx`                                                                                                                                           |
| アコーディオン       | `Accordion allowMultiple` → `Accordion.Root multiple collapsible`、`AccordionItem` に `value`（添字の文字列）、`AccordionButton` / `AccordionIcon` / `AccordionPanel` → `ItemTrigger` / `ItemIndicator` / `ItemContent` + `ItemBody`                                                          | `benefit.tsx`、`applicable.tsx`、`loanAccordion.tsx`                                                                                                       |
| ツールチップ         | `Tooltip label isOpen bg` → `Tooltip.Root open` + `Trigger asChild` + `Portal` + `Positioner` + `Content`。v2 のテーマの `Tooltip` の `baseStyle`（余白・角）は、アプリで 1 か所の `Tooltip.Content` に直に書いた                                                                             | `loan.tsx`                                                                                                                                                 |
| フォーム             | `FormControl` / `FormLabel` → `Field.Root` / `Field.Label`                                                                                                                                                                                                                                    | `questions/template/` の 8 ファイル（address・age・amountOfMoney・childrenAge・multipleSelection・personNum・selection・yesNo の `*QuestionTemplate.tsx`） |
| セレクト             | `Select placeholder` → `NativeSelect.Root`（幅）+ `NativeSelect.Field`（値・高さ・文字・`data-testid`・`placeholder`）+ `Indicator`。ネイティブの `select` のまま（テストは `combobox` と `selectOptions` を使う）                                                                            | `addressQuestionTemplate.tsx`、`childrenAgeQuestionTemplate.tsx`                                                                                           |
| その他の部品         | `Progress` → `Progress.Root` + `Track` + `Range`、`Tag variant="unstyled"` → `Tag.Root unstyled` + `Tag.Label`                                                                                                                                                                                | `questionFrame.tsx`、`calculationLabel.tsx`                                                                                                                |
| アイコン             | `@chakra-ui/icons` の `ExternalLinkIcon` / `InfoIcon` → 新しい `components/icons.tsx`（`Icon asChild` で `react-icons/md` の `MdOpenInNew` / `MdInfo` を包み、`Tooltip.Trigger asChild` で使えるよう ref を渡す）                                                                             | `icons.tsx`（新規）、`result.tsx`、`helpDesk.tsx`、`benefit.tsx`、`applicable.tsx`、`loanAccordion.tsx`、`loan.tsx`                                        |

テストのコード（`*.test.tsx`・`*.spec.ts`）と期待値は変えていない。`uiCompatibility.browser.test.tsx` の `isOpen` は `TermsModal` 自身の props なので、そのままでよい。

### 5.3 自信のないところ（オーケストレーターの `tsc`・テストで見てほしいところ）

executor の環境では `tsc`・`npm`・`git diff` を流せなかったため、型と動きはどれも確かめていない。v3 の型定義（`node_modules/@chakra-ui/react/dist/types`）を読んで合わせた。

- 型：`Icon` を `forwardRef` で包み `asChild` で `react-icons` を渡す形、`Tag.Root` の `unstyled` と `size` の併用、`Spinner` の `animationDuration`、`Field.Root` の `paddingRight` は、新しい誤りになるかもしれない。
- 同意のモーダル：Escape で閉じたときに起点へフォーカスが戻るのは Zag の `restoreFocus` の既定に頼っている。入れ子の `Dialog` で Escape が内側だけを閉じるかは未確認。v2 で使っていなかった `onOpen` を、`onOpenChange` の `open: true` のときに呼ぶようにした（トリガーが無いので、実際には呼ばれない見込み）。
- 開始のボタン：`asChild` の `a` に `disabled` 属性が付く。v2 も同じだったと見ている。テストは `href` で同意の門を見ているので影響しない見込み。
- アコーディオン：矢印キーでのフォーカス移動と、Enter / Space での開閉は Zag の動きに頼っている。`value` を添字にしたので、並びが変わると開いている項目がずれる（v2 も添字で同じ）。
- ツールチップ：`open` だけを渡し `onOpenChange` を渡していないので、Zag のホバーやフォーカスの動きは効かず、アイコンの `onMouseEnter` などで開閉する（v2 と同じ）。アイコンの `svg` はフォーカスを受けない。
- `Field.Root`：v2 と同じく、住所の 2 つの `select` は 1 つの `Field` の中にあり、同じ id を受ける。v3 の `Field.Root` の DOM（属性・`role`）が v2 と違うと、ARIA のスナップショットに差が出る。
- テストの補助の `buttonBackground`：Emotion のクラスの規則の `background` を読む。v3 で `bg` が `background` に出るか、規則の `selectorText` が `.クラス名` のままかは未確認。
- jsdom のテスト：v3（Zag）が jsdom に無い API（`ResizeObserver` など）を使うと、`vitest` の設定に補いが要る。

### 5.4 検査

`dashboard` の `npm ci`・`npm run build`・`npm run test`・`npm run test:ui`・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`npm run test:e2e`、ルートの `make test-report`、`bash e2e/visual/docker.sh compare` は、executor の環境では流せなかった（`npm` と `node_modules/.bin` の実行が承認待ちで止まる）。オーケストレーターが流す。整形だけは、プロジェクトのリポジトリの Prettier 3.8 を直したファイルに当てて見た。差は、`dashboard` の Prettier 3.0.3 と 3.8 とで書き方の違う入れ子の三項演算子だけで、直す前からある。`dashboard` の 3.0.3 での `pretty:check` はまだ流していない。通らないテストは、次のように分けて書く。

- 直し漏れ：`tsc` の誤り、v2 の props の名前の残り、5.3 の型の不安。
- Chakra UI 3 の動きの違い：フォーカスの戻り先、Escape・矢印キー、`aria-*` の付き方、開閉の時間（アニメーション）。

### 5.5 見た目の差の見込み（`compare` の前）

`compare` の結果はまだ無い。v3 では既定のトークン（色・余白・文字の大きさ・角の丸み）と部品の形が変わるため、ほぼすべての画面で差が出ると見ている。とくに、質問の画面（`Field.Label` の余白、`NativeSelect` の形、`Progress` の太さ）、結果の画面（アコーディオンの矢印、`Spinner`、ボタン）、同意のモーダル（`Dialog` の幅・影、チェックボックスの形）、規約とプライバシーポリシー（リストの印と字下げ）。アイコンは `react-icons` に変わり、形が少し違う。

### 5.6 PR にするときに分けたほうがよい単位

1. 依存の入れ替え、`createSystem` とテストの補助、`icons.tsx`、ボタンのリンク（`asChild`）、props の名前（型を通すための機械的な置き換え）
2. リスト・フォーム（`Field`）・`NativeSelect`・`Progress`・`Tag`
3. `Accordion`・`Dialog`・`Checkbox`・`Tooltip`（開閉とフォーカスの動きが変わるため、[[prj-0001:pjr-t3w9-frontend-chakra-v3-readiness-tests|PJR-T3W9]] のテストと合わせて見る）

1 だけでは型が通らないので、実際には 1〜3 を 1 つの PR にし、コミットを分けるのが現実的と見ている。

### 5.7 上流に相談したほうがよいこと

- v3 で見た目が変わるのを受け入れるか（既定のトークンに合わせるか、v2 の見た目に寄せるテーマを書くか）。
- アイコンを `react-icons` にそろえてよいか（今回は `react-icons/md` を使った）。
- テストの補助で、アプリと同じ `system` を渡すか、今のまま既定の `defaultSystem` にするか。

### 1 回目の検査の結果（オーケストレーター、2026-11-23）

- 1 回目の変更（`openfisca-japan` の `9b9f738`）は、記帳のファイルのぶつかりで runner が統合できなかったため、オーケストレーターが `spike/frontend-upgrade-all` を `9b9f738` まで進めた（早送り）。
- `npx tsc --noEmit` の誤りは 97 件から 0 件になった。`npm ci`・`npm run build`・`npm run test`（1,100 件）・`npm run lint`・`npm run pretty:check`・`npm run build-storybook`・`make test-report`（未分類 0）は通った。
- 落ちたのはスマホ幅だけだった。`test:ui` の `uiCompatibility.browser.test.tsx` の「UI at 390 CSS pixels」の 1 件で、中身の幅が 520.5px になり、390px の幅からはみ出した。E2E の `mobile-chromium` の 3 件では、「次へ」のボタンの上に別の `div` が重なってクリックを受け取り、時間切れになった。デスクトップの幅の E2E は通った。
- 見た目の比較は、26 画面すべてで差が出た（合否にしない）。
- スマホ幅の直しは、2 回目の実行で行う。

### 2 回目：スマホ幅の直し（executor、2026-11-23）

原因の見立て（`dashboard/node_modules/@chakra-ui/react` 3.38.0 の `components/absolute-center/absolute-center.js` と `theme/recipes/button.js`・`field.js` を読んだ）：

1. 主因は `AbsoluteCenter` の既定の違い。v3 の `AbsoluteCenter` の基本のスタイルは `display: flex`・`alignItems: center`・`justifyContent: center`。v2 は位置と `transform` だけの block だった。`NarrowWidth` はこれを使っているため、v3 では子が横に並ぶ flex の項目になる。子の幅は親の幅ではなく中身の幅になり、中央に寄せたまま親の左右へはみ出す。テストの「結果」では `Benefit` と `Loan` が横に並び、質問の画面では中の `div` が中身の幅に縮む。「中身の幅が 520.5px」はこれと見ている。
2. 次の原因は `Button` の既定の違い。v3 のボタンのレシピの基本のスタイルには `flexShrink: "0"` がある。`QuestionFrame` の「前へ」「次へ」は、どちらも `width="100%"` で、同じ `Center`（flex）に並ぶ。v2 は縮んで分け合っていたが、v3 では縮まず、2 つで親の約 2 倍の幅になる。E2E の `mobile-chromium` で「次へ」の上に `div` が重なるのは、1 と 2 のはみ出しで「次へ」が画面の右の外へずれ、クリックの点に別の要素が来るためと見ている。デスクトップの幅では、`NarrowWidth` が 50〜80% の幅で、はみ出しても「次へ」の中央が画面に残るため、通る。

直したファイル（`openfisca-japan` の `dashboard/src`、2 ファイル、追加 5 行）：

| ファイル                                          | 直したこと                                                                                                                                   |
| ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `components/layout/narrowWidth.tsx`               | `AbsoluteCenter` に `display="block"` を足し、v2 と同じ block に戻した（理由は英語のコメントにした）。`NarrowWidth` を使うすべての画面に効く |
| `components/questions/template/questionFrame.tsx` | 「前へ」「次へ」の `Button` に `flexShrink={1}` を足し、v2 と同じく 2 つで幅を分け合うようにした                                             |

テストのコードと期待値は変えていない。`Dialog`・`Portal` の重なりは原因でないと見て、触っていない。デスクトップの E2E が通っているうえ、同意のモーダルは開始のボタンで `/` から離れると外れる。

残っていること：

- 520.5px が 1 と 2 のどちらから出ていたかは、切り分けていない（2 つとも直して通った）。
- E2E の重なりの `div` が何だったかは特定していない。
- `Field.Root` は v3 で縦の flex・`alignItems: flex-start` になり、ラベルと入力が左に寄る。はみ出しの原因ではないので直しておらず、見た目の差として残る。

### 2 回目の検査の結果（オーケストレーター、2026-11-23）

オーケストレーターが、2 回目の変更（`narrowWidth.tsx` の `display="block"`、`questionFrame.tsx` の `flexShrink={1}`）を worktree で確かめた。コードは変えていない。

- `dashboard` で `npm ci`・`npx tsc --noEmit`・`npm run build`・`npm run test`（1,100 件）・`npm run lint`・`npm run build-storybook` が通った。
- `npm run test:ui` は 141 件が通り、`it.fails` の 2 件は期待どおりに失敗した。「UI at 390 CSS pixels」も通った。
- `npm run test:e2e` は 30 件が通った。`mobile-chromium` の 3 件も通った。
- `npm run pretty:check` は `dashboard` の Prettier 3.0.3 で通った。ルートの Prettier 3.8 での指摘（入れ子の三項演算子の書き方）は検査の対象外。
- リポジトリのルートの `make test-report` は未分類 0 件で通った。
- 見た目の比較（`compare`）は、26 画面すべてで差が出た（合否にしない）。画面ごとのまとめは、オーケストレーターがあとで足す。

### 見た目の差のまとめ（オーケストレーター、2026-11-23）

2 回目の変更のあと、`bash e2e/visual/docker.sh compare` で 26 画面（13 画面 × 2 幅）すべてに差が出た。差の画素の割合は 0.61〜0.95 で、部品ごとの差ではなく、全体にかかる差である。`simple-q3-spouse` のスマホ幅の期待値と実際の画像を見比べると、画面の並びと部品の場所は保たれ、違いは次のとおりだった。

| 箇所             | 期待値（Chakra UI 2）              | Chakra UI 3                      |
| ---------------- | ---------------------------------- | -------------------------------- |
| 背景・ボタンの色 | 水色、「次へ」は青緑               | 少し違う水色、「次へ」は濃い青緑 |
| 進み具合のバー   | 青                                 | 黒                               |
| 文字の太さ       | 「はい」「前へ」「次へ」などが太字 | 太字でない                       |
| 質問の見出し     | 中央寄せ                           | 左寄せ                           |
| 選択肢のボタン   | 横幅いっぱい                       | 文字の幅だけ                     |

結果の画面は、高さが 15〜63px 低くなった（例: `result-none` のスマホ幅は 1,270px から 1,207px）。同意のモーダルとトップの画面も 1〜5px 低くなった。

見立て：v2 の `extendTheme` で決めていた色・文字・部品の既定（ボタンの太さと幅、見出しの寄せ、進み具合のバーの色）が、v3 の `createSystem` とレシピに引き継がれていない。期待値に近づけるには、テーマを v3 の書き方で作り直す作業が要る。PR にするときは、部品の置き換えとテーマの作り直しを分けるか、期待値を撮り直して上流に見ていただくかを、上流に相談する（S5 で決める）。

## 6. 関連ドキュメント

- 元の項目: [[prj-0001:pjr-erdk-frontend-chakra-ui-v3|PJR-ERDK]]
- 関連: [[prj-0001:pjr-t3w9-frontend-chakra-v3-readiness-tests|PJR-T3W9]]（Chakra UI 3 に備えたテスト。spike には入れない）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]
