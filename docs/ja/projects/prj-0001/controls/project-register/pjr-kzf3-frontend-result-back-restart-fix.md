---
specdojo:
  id: prj-0001:pjr-kzf3-frontend-result-back-restart-fix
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
  registered_at: "2026-12-02T11:53:29Z"
  due_on: "2026-12-10"
  completed_at: "2026-12-02T13:12:22Z"
  conclusion: 結果の画面からブラウザーで戻ったときと、結果のあとにモードを選び直したときに、答え直せるようにした（feature/frontend-result-restart-fix の 19eb942）
  derived_from:
    - PJR-J6W1
    - PJR-W014
  commit_type: fix
  commit_scope: dashboard
---

# PJR-KZF3 結果のあとにブラウザーで戻ったときとモードを選び直したときに、答え直せるようにする

## 1. 概要

結果の画面からブラウザーで戻ると答え直せない不具合と、結果のあとにトップから同じモードを選ぶと前の結果に戻される不具合を、両方の調査の案 A で 1 つの変更として直す

## 2. 入力

- naoji の判断（2026-12-02）: PJR-J6W1（結果の画面からブラウザーで戻ると答え直せない）と PJR-W014（結果のあとにトップから同じモードを選ぶと前の結果に戻される）を、1 つの変更で、両方の対応結果の案 A で直す。直す時期は区切り 6.5 のすぐあとで、区切り 6.6 とは別の小さな PR にする。
- naoji の判断（2026-12-02）: 結果のあとにモードを選び直したとき、前の回の答えは消さずに残す（質問の途中でモードを選び直すときの今の動きと同じ）。
- 原因と行の位置は、PJR-J6W1 と PJR-W014 の対応結果の「原因」と「直し方の案」にある。状態の機械は App で 1 つだけ作られ、結果の状態は `back` だけを受け付ける。質問の画面の effect は、状態が結果なら、結果へ移ったときだけでなく開き直したときにも結果の画面へ移す。
- プロダクトのリポジトリの統合先は、`develop`（上流の #517 の merge `c08192c`）から 2026-12-02 に切ったこの項目用のブランチである。
- executor はサンドボックスで、プロダクトのリポジトリの npm・node・make・git や、ブラウザーを流せないことがある。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。

## 3. 完了条件

- **結果の画面への移り方（PJR-J6W1 の案 A）**: `dashboard/src/components/questions/question.tsx` で、状態が結果へ「移ったとき」だけ結果の画面へ移す。質問の画面を開いたときに状態が結果なら `back` を送り、最後の質問へ戻す。React の StrictMode で effect が 2 回動いても `back` が 2 回送られないことを確かめ、確かめ方を対応結果に書く。
- **結果のあとのやり直し（PJR-W014 の案 A）**: `dashboard/src/state/questionState.ts` の結果の状態に `reset` の遷移を足し、`reset` の状態を抜けるときに質問の履歴（`histories`）を空に戻す。答えは消さない。トップのモードのボタンの送り方（`reset`・見積もりモード・`next`）は変えない。
- **前の答えの混ざり**: 結果のあとに別のモードを選んで答え直したとき、前のモードで答えて新しいモードでは聞かれない値が、計算に送る世帯の JSON に混ざるかを、コードを読んで確かめる。直さず、混ざるかどうかとその根拠（関数と行）を対応結果に書く。
- **テスト**: `dashboard/src/appFlow.browser.test.tsx` の、この 2 つの不具合を残した 2 件の `it.fails` を `it` に戻す。テストの名前とタグは変えない。`dashboard/src/state/questionState.test.ts` に、結果のあとに `reset` を送ると見積もりモードの質問に戻り、履歴が空になり、答えが残ることを確かめるテストを足す。名前は、そのファイルのほかのテストと同じ形にする。状態の機械の道すじのテストが、変えずに通ることを確かめる。
- **文書**: フロントエンドのテストの文書（frontend_test_note）の「保証していないこと・既知の制約」の、結果の画面から戻って答え直せないという項目と、答え直しの `it.fails` の記載を、直したあとの今の動きに合わせる。手で書く区間だけを直し、生成の区間はテストのレポートの道具（`report.py --write-test-note`）で作り直す。予定や登録簿の ID は書かない。
- **検査**: `dashboard` で `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui`・`npm run build` が通り、`npm run build` のあとの `npm run test:e2e`（30 件）が通る。テストのレポートの README の手順で `make test-report` を流し、未分類のテストが 0 件であり、テストの文書に生成の差が残らない。サンドボックスで流せない検査は `requires_human` とし、統合のあとに orchestrator が流す。
- 上流の文書・コード・コメント・テストの名前に、登録簿の ID やリンクを書かない。登録簿との対応は commit メッセージの `Refs:` 行だけで取る。
- 保護された設定（CI の workflow・agent の skill・Claude Code の設定・npm のパッケージの定義など）は書き換えない。変える必要があれば、案を対応結果と報告の `handoff` に書く。
- CHANGELOG はプロダクトのリポジトリにないため、書かない。

## 4. 作業内容

| No  | 作業                                              | 担当 | 状態 | メモ                                                                                                                               |
| --- | ------------------------------------------------- | ---- | ---- | ---------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 結果の画面への移り方と、結果のあとの reset を直す | DEV  | done | 5.1                                                                                                                                |
| 2   | `it.fails` を戻し、状態の機械のテストを足す       | DEV  | done | 5.1                                                                                                                                |
| 3   | 前の答えの混ざりを調べて書く                      | DEV  | done | 5.2                                                                                                                                |
| 4   | 文書を直し、統合のあとに検査とレポートを流す      | DEV  | open | 文書と `make test-report` は済み。npm・npx の検査（5.3）は executor のサンドボックスで許可されず、統合のあとに orchestrator が流す |

## 5. 対応結果

PJR-J6W1 と PJR-W014 の案 A を 1 つの変更で入れた。行番号は `openfisca-japan:` からの相対パスで書く。

### 5.1 変更

| ファイル                                                       | 内容                                                                                                                                                                                                                                                                            |
| -------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dashboard/src/components/questions/question.tsx` 312–355 行   | 直前に見た状態を `useRef`（初期値 `null`）で持つ。`result` に「移ったとき」（直前が `result` 以外）だけ世帯を作って `/result` へ移す。画面を開いたとき（直前が `null`）に `result` なら `back` を送り、最後の質問へ戻す                                                         |
| `dashboard/src/state/questionState.ts` 1438–1444・1586–1590 行 | `result` に `reset: { target: 'reset' }` を足した。`reset` の状態の `exit` で `histories` を空に戻す。答えは消さない。`topPage.tsx` の送り方は変えていない                                                                                                                      |
| `dashboard/src/appFlow.browser.test.tsx` 262・278 行           | 2 件の `it.fails` を `it` に戻し、「Known defect」の注記を今の動きに直した。名前とタグは変えていない                                                                                                                                                                            |
| `dashboard/src/state/questionState.test.ts` 6537 行〜          | 「結果のあとに最初の質問に戻り、履歴を空にして回答を残す」を足した（かんたん見積もりで `result` まで進め、`reset` のあと `見積もりモード`・`histories` が空・`currentMember` があなた・答えが残ることを確かめる）                                                               |
| `tools/test_report/viewpoints.yaml`                            | 足したテストを既存の `reset` のテストと同じ `classification_rules`（`transition:back`）に入れた。`test_descriptions`（`questionState.test.ts`・`questionState.model.test.ts`・`appFlow.browser.test.tsx`）と「質問」の `risks` から `it.fails` の記載を除き、今の動きに合わせた |
| `docs/frontend_test_note.md`                                   | 手で書く「保証していないこと・既知の制約」の 6 と「答え直し」の根拠を、別のモードを選び直したときに前の回の答えが送る世帯に入ることと、それを確かめるテストがないことに書き換えた。生成の区間は `report.py --write-test-note` で作り直した                                      |

StrictMode で `back` が 2 回送られないことの確かめ方: `main.tsx` は `React.StrictMode` で描き、React 18.3 の StrictMode は同じ fiber で effect を 2 回動かすため ref は保たれる。1 回目は直前が `null` で `back` を送って ref を `result` にし、2 回目は同じ描画の `state.value`（`result`）と直前の `result` を比べて何もしない。テストの `TestProviders` は StrictMode を使わないため、画面のテストではこれを確かめられない。人の確かめは、`npm run dev` でかんたん見積もりを結果まで進め、ブラウザーで戻ったときに `子どもの人数`（`back` が 2 回なら `配偶者はいますか？`）が出ることを見る（`requires_human`）。

### 5.2 前の答えの混ざり

混ざる。直していない。

- `dashboard/src/state/convert.ts` の `toOpenFiscaHousehold`（83 行〜）は、見積もりモードで分けずに context のすべての答えを読む。分けるのは地震被災者支援だけの項目（90–92 行の `isDisasterMode` と 343・606・1367 行の分岐）である。
- 例: くわしく見積もりで答えたあと、結果のあとにかんたん見積もりを選ぶと、かんたん見積もりで聞かない「あなた」の `年齢`（98–102 行、誕生年月日）・`預貯金`（113–116 行）・`仕事`（119–122 行）・`家を借りたいですか？`（1358–1363 行、住宅入居費）が送る世帯に入る。`toFrontendHousehold`（1433 行〜）も `困りごとはありますか？` を読み、候補の制度に入る。
- 地震被災者支援から別のモードへ選び直したときは、被災の項目は `isDisasterMode` で外れるため混ざらない。子どもは `子どもの人数`（633–636 行）の数だけ送るため、減らした分は混ざらない。
- 同じことは、質問の途中でモードを選び直すときにも今までどおり起きる。

### 5.3 確かめに使ったコマンドと結果

| 確かめ                                                                                                                                            | 結果                                                                                                                                        |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `python tools/test_report/report.py --write-test-note`（プロダクトのリポジトリのルート）                                                          | 生成の区間を作り直した。手で直したあとにもう一度流し、`sha256sum` が同じ（生成の差が残らない）ことを確かめた                                |
| `make test-report`                                                                                                                                | 961 件（単体 788・コンポーネント 143・E2E 30）を集め、未分類のテストは 0 件。足したテストは `transition:back` に分類された                  |
| `python -m pytest tools/test_report`                                                                                                              | 64 件が通った                                                                                                                               |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui`・`npm run build`・`npm run test:e2e` | `requires_human`。executor のサンドボックスでプロダクトのリポジトリの npm・npx が許可されず、流していない。統合のあとに orchestrator が流す |
| StrictMode での `back` の回数（5.1）                                                                                                              | `requires_human`。開発サーバーとブラウザーを使うため                                                                                        |

残課題: 5.2 の混ざりは直していない。直すかどうかは naoji の判断が要る。ブラウザーの進むで `/result` へ移ったときは、前の世帯の結果が出る（案 A の欠点）。

### 検査（specdojo-orchestrator、統合のあと、2026-12-02）

プロダクトのリポジトリの `feature/frontend-result-restart-fix` の `19eb942` を、別の作業ツリー（`npm ci` 済み）で流した。

| 検査                                                                                       | 結果                                                                                                                                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run build` | 通った                                                                                                                                                                                                                                                                                  |
| `npm run test`                                                                             | 788 件が通った                                                                                                                                                                                                                                                                          |
| `npm run test:ui` を 3 回                                                                  | 3 回とも 143 件が通った（戻した 2 件を含む）                                                                                                                                                                                                                                            |
| `npm run build` のあと `npm run test:e2e`                                                  | 30 件が通った                                                                                                                                                                                                                                                                           |
| StrictMode での `back` の回数                                                              | 開発サーバー（`main.tsx` の `React.StrictMode` が効く）に Playwright の使い捨てのテストを当て、かんたん見積もりを結果まで進めてブラウザーで戻ると、1 秒待っても「子どもの人数」が出たままで「配偶者はいますか？」に戻らず、答え直すと結果が出ることを確かめた。使い捨てのテストは消した |
| `python -m pytest tools/test_report tools/make_docs`                                       | 70 件が通った                                                                                                                                                                                                                                                                           |
| `python tools/test_report/report.py --write-test-note`                                     | 作り直しても差が出なかった                                                                                                                                                                                                                                                              |
| 上流に出す差分の登録簿の ID                                                                | `c08192c` からの差分に含まれない                                                                                                                                                                                                                                                        |

`make test-report` は、executor が流した結果（961 件、未分類 0 件）を使い、orchestrator は流し直していない。

### 上流の PR（specdojo-orchestrator、2026-12-05）

naoji が `feature/frontend-result-restart-fix` を fork に push し、上流の `develop` へ PR を出した。

| 項目  | 内容                                                                         |
| ----- | ---------------------------------------------------------------------------- |
| PR    | #518（<https://github.com/project-inclusive/OpenFisca-Japan/pull/518>）      |
| head  | `19eb942`（fork の push とローカルのブランチが一致）                         |
| base  | 上流の `develop`（`c08192c`、#517 の merge。取り込み直しは不要）             |
| CI    | `test` 2 件・`visual`・`build` の 4 件がすべて成功（2026-12-05 時点）        |
| merge | 2026-12-05、Syuparn。merge の commit `5966fdc`。レビューのコメントはなかった |

PR を出す前に、このブランチで `bash e2e/visual/docker.sh compare` を流し、期待値と一致することを確かめた。PR の本文には、naoji が開発サーバーで、直す前の `develop` で 2 つの不具合が再現し、このブランチで解消することを確かめた結果を書いた。

## 6. 関連ドキュメント

- [[prj-0001:pjr-j6w1-frontend-back-from-result|PJR-J6W1]]: 結果の画面からブラウザーで戻ると答え直せない不具合の原因と案 A（派生元）。
- [[prj-0001:pjr-w014-frontend-restart-after-result|PJR-W014]]: 結果のあとにモードを選び直すと前の結果に戻される不具合の原因と案 A（派生元）。
