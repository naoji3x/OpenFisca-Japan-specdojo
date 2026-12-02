---
specdojo:
  id: prj-0001:xep-pjr-xbtj-20261202t113901z-93c2c4a3
  type: exec-plan
  rulebook: none
  task_id: PJR-XBTJ
  name: "フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る"
  mode: edit
  status: ready
  project_id: prj-0001
  origin: register
  owner: DEV
---

# Edit Plan: PJR-XBTJ フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る

## 1. このタスクで行うこと

プロジェクト登録簿の項目 PJR-XBTJ「フロントエンドとバックエンドの契約テストと、smoke を本物のバックエンドで流す切り替えを作る」に対応する。

フロントエンドが作る世帯の JSON を OpenFisca が計算できることを、条件の組み合わせごとにブラウザーなしで確かめる。モックの応答を本物から作り直す道具、変数の名前の照合、E2E を本物のバックエンドで流す切り替えを作る。

## 2. 対象項目

- `id`: PJR-XBTJ
- `type`: todo
- `priority`: medium
- `owner`: DEV
- `due`: 2026-12-10
- `個票`: `docs/ja/projects/prj-0001/controls/project-register/pjr-xbtj-frontend-backend-contract-tests.md`
- `result`: `docs/ja/projects/prj-0001/execution/runs/register/PJR-XBTJ/pjr-xbtj-20261202T113901Z-93c2c4a3/result.md`

## 個票の入力（前提）

次の入力を作業の前提として参照する。完了条件は別節に従う。

- naoji の判断（2026-11-03）: シナリオテストは作らない。フロントエンドとバックエンドの結合は、契約テストと、今の smoke の E2E を本物のバックエンドでも流せるようにすることで確かめる。条件の組み合わせは、ブラウザーを使わない契約テストの層で確かめる。
- 結合を 4 つの段に分けて考える。① 答え → 世帯の JSON（フロントエンドの単体テスト）、② 世帯の JSON → バックエンドが受け付けて計算する（この項目の契約テスト）、③ 計算 → 金額が正しい（バックエンドの YAML のテスト）、④ 応答 → 結果の画面（story と Browser Mode）。
- 今の E2E（4 ファイル・5 つの project・30 件（2026-12-02、`c08192c` で数えた））は、`page.route('**/calculate', …)` で `src/mocks/calculate/*.response.json` を返し、本物のバックエンドを呼ばない。CI もバックエンドを起動しない。
- `src/mocks/calculate/` に、`benefit-only`・`both`・`loan-only`・`none` の `*.request.json` と `*.response.json` の組がある。
- `src/hooks/calculate.ts` は、`VITE_BRANCH` が `production`・`branch` 以外のとき `http://localhost:50000` に送る。手元のバックエンドは `make serve-dev`（または `docker compose`）で 50000 番で起動する。
- OpenFisca-Core の `openfisca_web_api.app.create_app` で、サーバーを起動せずに Python の中から `/calculate` を呼べる。
- テストのレポート（`tools/test_report/` の `make test-report`）に契約テストの段階を足す。`feature/frontend-backend-contract`（上流の `develop` の #517 の merge `c08192c` から 2026-12-02 に切った）に積む。
- 仮想環境 `../OpenFisca-Japan/.venv` の editable install は `../OpenFisca-Japan` の作業ツリーを指す。exec の worktree で Python を流しても、worktree のバックエンドのコードではなく `../OpenFisca-Japan` のコードが import される。この項目ではバックエンドのコード（`openfisca_japan/`）を変えない。
- executor はネットワークに出られず、サンドボックスではブラウザーや preview・開発サーバーを起動できないことがある（`listen EPERM`）。流せない検査は `requires_human` としてよく、統合のあとに orchestrator が流す。`npm ci` と `npx playwright install` は流さない。依存は足さない（Python は標準ライブラリと、仮想環境にある PyYAML 6.0・pytest・OpenFisca-Core だけを使う）。
- 区切りの組み替え（2026-11-22、PJR-1EB8）で、この項目は区切り 6.6（区切り 6.5 の merge の後、区切り 7 の前）になった。naoji の判断（2026-12-02）で、モックを本物から作り直す道具・OpenAPI の仕様での検査・smoke を本物のバックエンドで流す切り替えを、別の todo（PJR-GJS0）に分けた。PJR-GJS0 はこの項目のあとに流す。

## 3. 進め方

1. 個票（存在する場合）を読み、目的・完了条件・制約を把握する。登録簿の一覧は大きいため読まない。
2. 個票に完了条件がある場合はそれを作業の基準にする。無い場合はタイトルと説明から完了条件の仮説を立て、記録する。pipeline では個票の対応結果と executor の報告の `handoff` に書き、result を直接書ける実行形式では result に明記する。
3. 関連する成果物・設計書・実装を確認し、対象ファイルを特定して変更する。
4. 個票が存在する場合は、個票の作業内容・対応結果セクションを実施内容で更新する。作業内容の表は、各行の状態とメモを実績に合わせる。終えた行は状態を `done` にし、`_TODO_` を残さない。executor が実行できない行（grade の起動など）は状態を `open` のまま残し、その理由をメモに書く。理由のない `done` 以外の行や `_TODO_` の残る行があると、post-review と `register close` は完了にしない。
5. 個票の完了条件が result への記載を求める場合、pipeline の executor は個票の対応結果と報告の `handoff` の両方に書く。reporter と runner が result の申し送りへ反映する。executor は result を直接編集しない。
6. 判断に迷う箇所は _TODO_ / _ASSUMPTION_ で残し、根拠と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。

### grade result から展開された finding

- なし

plan に展開された finding は、message と同じ viewpoint ID の判定根拠に照らして解消する。未解消、根拠不足、または判断不能の場合は、理由と次のアクションを記録する。pipeline では個票の対応結果と報告の `handoff` に書き、result を直接書ける実行形式では result に書く。grade result サイドカーは再評価時に更新されるため、本タスクでは直接編集しない。

## 4. 完了手順

1. 「進め方」に従って対応を完了する。
2. 共通規約に従って、必要な整形・静的検査を実行する。
3. result に実施内容・変更ファイル・申し送りを記入する。pipeline では executor は実施内容・変更ファイル・検証結果を報告し、申し送りを `handoff` に記載する。reporter と runner が result を記入する。これはタスク完了に必須であり、_TODO_ を残したまま終了しない（詳細は共通規約を参照）。
4. 登録簿（`pjr-index.md`）の行と個票のステータス項目は変更しない。状態遷移（review / close など）は runner と人間が行う。

## 5. 異常終了の条件

- 前提不足・対象ファイル不明・静的検査未解消の場合は異常終了する（終了コード 1）。
- 標準エラー出力に理由を出力する（例: `blocked: <reason>; need=<next action>; ref=<path>`）。
- agent 自身は登録簿の状態を変更せず、終了コードと標準エラー出力で runner に結果を返す。

`共通規約 sha256:7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede` `docs/ja/projects/prj-0001/execution/conventions/7df19548152f67a1d702788c5ecb9f16962afb81e96be39b8c7eca27055e1ede.txt`
