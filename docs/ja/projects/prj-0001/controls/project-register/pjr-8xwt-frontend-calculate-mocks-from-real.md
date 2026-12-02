---
specdojo:
  id: prj-0001:pjr-8xwt-frontend-calculate-mocks-from-real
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
  registered_at: "2026-12-02T14:33:55Z"
  due_on: "2026-12-10"
  completed_at: "2026-12-02T22:05:48Z"
  conclusion: 計算の API のモック 3 組を本物のバックエンドから作り直し、story・Browser Mode・E2E の金額の期待値を合わせ、既知の差（KNOWN）を空にした（feature/frontend-backend-contract の 2fc6f31）。見た目の期待値は 2fc6f31 から撮り直した（b6c8d00）
  derived_from:
    - PJR-GJS0
  commit_type: test
---

# PJR-8XWT 計算の API のモックを本物のバックエンドから作り直し、テストの金額の期待値を合わせる

## 1. 概要

本物と金額が違うモック 3 組を契約テストの道具で本物から作り直し、story・Browser Mode・E2E の金額の期待値と文書を合わせる。見た目の比較のスナップショットは統合のあとに撮り直す

## 2. 入力

- naoji の判断（2026-12-02）: 計算の API のモックのうち本物と金額が違う 3 組（`benefit-only`・`both`・`loan-only`）を、区切り 6.6 の PR の中で本物から作り直す。モックと本物の比べは、バックエンドの CI の契約テストで続けて流す。
- specdojo-orchestrator が 2026-12-02 に使い捨ての作業ツリー（`f6e616b`）で作り直して確かめた結果: 変わる値は 7 つ（`benefit-only` の児童扶養手当の最小 10000 → 11010・最大 45000 → 46680、`both` の児童扶養手当の最小 10000・最大 45000 → どちらも 46690、生活支援費 150000 → 200000、緊急小口資金 200000 → 100000、`loan-only` の緊急小口資金 200000 → 100000）。unit は 787 件とも通り、`test:ui` は 11 件（結果の story 3・画面の操作で流れを確かめるテスト 5・画面幅のテスト 3）、E2E は 15 件が落ちた。落ちたのは、どれも金額を含むボタンの名前の期待値である。
- `both` の児童扶養手当は最小と最大が同じになるため、結果の story と E2E では幅のある金額（`1~4.5 万円/月` の形）の表示が出なくなる。幅のある表示は、結果の詳細の story が自前のデータで確かめ続ける。
- 見た目の比較のスナップショット（結果の 3 画面、PC とスマートフォン）は Docker の中でしか撮り直せない。executor は撮り直さず、統合のあとに specdojo-orchestrator が撮り直し、差分を確かめて別の commit にする。
- executor はサンドボックスで、プロダクトのリポジトリの npm・npx・make・ブラウザーを流せないことがある。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない。

## 3. 完了条件

- **モックを作り直す**: 契約テストのモックを書き直す道具（`make calculate-mocks`、または同じ pytest に `--update-calculate-mocks` を付けたもの）で、`dashboard/src/mocks/calculate/` の `*.response.json` を本物から書き直す。手で値を書かない。`*.request.json` は変えない。
- **既知の差を消す**: `tests/contract/test_calculate_mocks_real.py` の `KNOWN` から 3 組を消す。仕組みを残すか消すかは executor が決め、理由を対応結果に書く。作り直したあと、モックと本物の比べ（`make check-calculate-mocks`）が `xfail` なしで通る。
- **期待値を直す**: 金額を含むボタンの名前の期待値を、作り直したモックの表示に合わせる。対象は、結果の story（`dashboard/src/components/result/result.stories.tsx`）、`dashboard/src/appFlow.browser.test.tsx`、`dashboard/src/components/layout/uiCompatibility.browser.test.tsx`、`dashboard/e2e/helpers.ts`、`dashboard/e2e/DetailedCalculation.spec.ts` と、ほかに同じ理由で落ちるものである。表示の金額は、結果の画面の丸め方（0.1 万円で切り捨て）から求め、求め方を対応結果に書く。テストとストーリーの名前・タグは変えない。期待値をゆるめて（正規表現で金額を省くなど）通すことはしない。
- **文書**: 開発ドキュメント（dev_note）の「計算 API の固定データと再記録」、テストの全体の文書（test_note）の契約テストの節の「どこまでか」と残っていることの「モックの金額は本物と違う」、フロントエンドのテストの文書（frontend_test_note）の金額と判定の記載を、モックが本物から作った値であることに合わせて直す。数は時点つきで書く。生成の区間はテストのレポートの道具（`report.py --write-test-note`）で作り直す。予定や登録簿の ID は書かない。
- **見た目の比較**: スナップショットは撮り直さない。撮り直しが要る画面を対応結果に書く。
- **検査**: `make test-contract` と `make check-calculate-mocks` が `xfail` なしでモックの比べを通す（`住宅入居費` の既知の食い違いの `xfail` は残る）。`python -m pytest tools/test_report tools/make_docs` が通る。`dashboard` で `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run test`・`npm run test:ui`・`npm run build` と、`npm run build` のあとの `npm run test:e2e`（30 件）が通る。`make test-report` で未分類 0 件、契約の「モックと本物の差」が 0 になる。サンドボックスで流せない検査は `requires_human` とし、統合のあとに orchestrator が流す。
- 上流の文書・コード・コメント・テストの名前に、登録簿の ID やリンクを書かない。登録簿との対応は commit メッセージの `Refs:` 行だけで取る。
- 保護された設定（CI の workflow・agent の skill・Claude Code の設定・npm のパッケージの定義など）は書き換えない。変える必要があれば、案を対応結果と報告の `handoff` に書く。
- CHANGELOG はプロダクトのリポジトリにないため、書かない。

## 4. 作業内容

| No  | 作業                                                             | 担当 | 状態 | メモ                                                                                        |
| --- | ---------------------------------------------------------------- | ---- | ---- | ------------------------------------------------------------------------------------------- |
| 1   | モックを本物から作り直し、既知の差を消す                         | DEV  | done | `--update-calculate-mocks` の pytest で作り直し、`KNOWN` は空                               |
| 2   | テストと story の金額の期待値を直す                              | DEV  | done | 5 ファイルとも作り直したモックの表示と一致を確かめた                                        |
| 3   | 文書を直す                                                       | DEV  | done | 生成の区間は `report.py --write-test-note` で作り直した                                     |
| 4   | 統合のあとに検査を流し、見た目の比較のスナップショットを撮り直す | DEV  | open | executor は Docker で撮り直せない。統合のあとに orchestrator が撮り直し、別の commit にする |

## 5. 対応結果

再開のときに、作業ツリーの変更（書いた agent が分からないもの）を読み直し、完了条件に照らして確かめた。誤りは見つからず、生成の区間が古いことだけを直した。

- **モック**: `python -m pytest tests/contract/test_calculate_mocks_real.py --no-showlocals --update-calculate-mocks`（`make calculate-mocks` の中身。`make` はサンドボックスで流せない）で 4 組の `*.response.json` を書き直した。`*.request.json` は変えていない。入力の 7 つの値と比べ、すべて一致した: `benefit-only` 児童扶養手当 最小 11010・最大 46680、`both` 児童扶養手当 最小 46690・最大 46690、生活支援費 200000、緊急小口資金 100000、`loan-only` 緊急小口資金 100000。`none` はすべて 0 のまま。
- **既知の差**: `tests/contract/test_calculate_mocks_real.py` の `KNOWN` は空（`{}`）で、仕組みは残した。制度の変更などですぐに作り直せない差が出たときに理由つきで記録でき、strict の `xfail` で差が消えたことを知らせるためである。
- **金額の求め方**: 結果の画面と同じく、円を `Math.floor(円 / 1000) / 10` で 0.1 万円に切り捨てる（給付は `benefit.tsx`、貸付は `loanAccordion.tsx`）。最小と最大が同じなら 1 つの値、違えば `最小~最大`。これで `benefit-only` 児童扶養手当 `1.1~4.6 万円/月`、`both` 児童扶養手当 `4.6 万円/月`、生活支援費 `both` `~20 万円/月`・`loan-only` `~15 万円/月`、緊急小口資金 `~10 万円`、児童手当 `1.5 万円/月` になる。
- **期待値**: `result.stories.tsx`・`appFlow.browser.test.tsx`・`uiCompatibility.browser.test.tsx`・`e2e/helpers.ts`・`e2e/DetailedCalculation.spec.ts` の金額は、どれも上の表示と一致した。ほかに古い金額を見るテストはない（`resultDetails.stories.tsx` は自前のデータで幅のある表示 `1~4.5 万円/月` を確かめ続ける）。名前・タグはゆるめていない。
- **文書**: `docs/dev_note.md` の「計算 API の固定データと再記録」、`docs/test_note.md` の契約テストの「どこまでか」と残っていることの 3、`docs/frontend_test_note.md` の金額と判定は、モックが本物から作った値であること（2026 年 12 月 2 日の時点で既知の差 0）に合っていた。`docs/frontend_test_note.md` の生成の区間が `tools/test_report/viewpoints.yaml` と合わず `test_frontend_test_note_region_matches_definitions` が落ちたため、`python tools/test_report/report.py --write-test-note` で作り直した。
- **検査**（2026-12-02、サンドボックス）: 契約テスト（`make test-contract` と同じ pytest）220 件のうち 219 件が通り、1 件は `住宅入居費` の既知の `xfail`。モックの仕様と本物の比べ 15 件が `xfail` なしで通った。`python -m pytest tools/test_report tools/make_docs` 72 件、`npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`、`npm run test` 787 件、`npm run test:ui` 143 件（141 件が通り、2 件は `it.fails` の想定の失敗）、`npm run build`、`npm run test:e2e` 30 件がすべて通った。`python tools/test_report/report.py`（`make test-report` の中身）は未分類 0 件、契約の「モックと本物の差」0（既知 0）/ 4。`make` そのものはサンドボックスで流せないため、同じコマンドを直接流した。
- **見た目の比較**: 撮り直していない。撮り直しが要るのは結果の 3 画面（`result-benefit-only`・`result-both`・`result-loan-only`）の PC（`desktop`）とスマートフォン（`mobile`）で、ARIA スナップショットには `児童扶養手当 1~4.5 万円/月` などの古い表示が残る。統合のあとに orchestrator が Docker で撮り直し、差分を確かめて別の commit にする。
- **残課題**: 作業内容の 4（統合のあとの検査とスナップショットの撮り直し）。

### 検査と見た目の期待値の撮り直し（specdojo-orchestrator、統合のあと、2026-12-02）

実行の経過: 最初の実行で opus-executor が利用の上限に達し、runner が gemma-executor に切り替えた。naoji の承認で gemma の実行を止め、opus-executor（代わりは sol-executor）で executor の段からやり直した。統合は、止めた実行の古い `pipeline-state.json` が親の作業ツリーに残っていたために止まり、その古いファイルを退けて統合だけを流し直した。

プロダクトのリポジトリの `feature/frontend-backend-contract` で確かめた。

| 検査                                                                                       | 結果                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| モックの値                                                                                 | 3 ファイルの 7 つの値が、入力に書いた試しの作り直しの値と一致した                                                                                                                                                                                                                                                                                      |
| `make check-style`・`make check-docs`                                                      | 通った                                                                                                                                                                                                                                                                                                                                                 |
| `make test-contract`                                                                       | 219 件が通り、1 件が `xfail`（`住宅入居費` の既知の食い違い）                                                                                                                                                                                                                                                                                          |
| `make check-calculate-mocks`                                                               | 5 件が `xfail` なしで通った                                                                                                                                                                                                                                                                                                                            |
| `make check-contract-households`                                                           | 37 件が通った                                                                                                                                                                                                                                                                                                                                          |
| `python -m pytest tools/test_report tools/make_docs`                                       | 72 件が通った                                                                                                                                                                                                                                                                                                                                          |
| `dashboard` の `npx tsc --noEmit`・`npm run lint`・`npm run pretty:check`・`npm run build` | 通った                                                                                                                                                                                                                                                                                                                                                 |
| `dashboard` の `npm run test`・`npm run test:ui`・`npm run test:e2e`                       | 787 件、141 件と `it.fails` 2 件、30 件。どれも期待どおり                                                                                                                                                                                                                                                                                              |
| 見た目の比較                                                                               | 撮り直す前の compare は、結果の 3 画面（給付だけ・貸付だけ・両方）の PC とスマートフォンの 6 件だけが落ちた。`bash e2e/visual/docker.sh capture 2fc6f31` で撮り直し、ARIA の差は児童扶養手当の金額だけ（貸付の金額は正規表現で書かれているため変わらない）、画像も金額のほかに崩れがないことを確かめた。撮り直したあとの compare は通った（`b6c8d00`） |
| `make test-report`                                                                         | 960 件がすべて通り、未分類 0 件、遷移 273 / 330。契約は「モックと本物の差: 0（うち既知 0）/ 4」                                                                                                                                                                                                                                                        |

## 6. 関連ドキュメント

- [[prj-0001:pjr-gjs0-frontend-mock-regen-spec-real-smoke|PJR-GJS0 モックを本物のバックエンドから作り直す道具と、仕様での検査と、smoke を本物で流す切り替えを作る]]: 作り直しの道具と `KNOWN` の仕組みの由来
