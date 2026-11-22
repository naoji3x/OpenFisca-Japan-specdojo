---
specdojo:
  id: prj-0001:pjr-7wpd-test-note-overview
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
  registered_at: "2026-11-22T11:36:46Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T12:28:25Z"
  conclusion: docs/test_note.md を docs/frontend_test_note.md に改め、バックエンド・フロントエンド・道具・契約テストの今の状況と残りを書いた全体の入口の docs/test_note.md を置いた。数え方は PyYAML の Python のコマンドにした（OpenFisca-Japan 47b9ec7・92bb8f1、feature/frontend-test-report）
  derived_from:
    - PJR-DX50
---

# PJR-7WPD テストの文書を frontend_test_note.md に改め、全体の状況と残りを書いた test_note.md を置く

## 1. 概要

フロントエンドのテストの文書を docs/frontend_test_note.md に改名し、バックエンド・フロントエンド・道具・契約テストの今の状況と残っていることを書いた全体の入口 docs/test_note.md を新しく置く（区切り 6）

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の指摘（2026-11-22）: `docs/test_note.md` はフロントエンドのテストを書いているので `frontend_test_note.md` にしたほうがよい。`test_note.md` にはバックエンドと契約テストも含め、全部のテストを網羅した記載が要る。さらに、バックエンドがどこまで実装されていて何が残りか、契約テストの何が残っているかなど、現状と今後を書く。
- naoji の判断（2026-11-22）: specdojo-orchestrator の推奨を採る。区切り 6 で改名し、全体の入口として `test_note.md` を新しく置く。「今後」は予定や期限ではなく、残っていること（事実としての空き）として書く。バックエンドの数は、数え方のコマンドと時点を添えて手で書き、変数ごとの一覧の道具化と、何を保証しているかの中身は PJR-GE4R に分ける。担当は DEV、期限は 2026-11-30、難しさは medium。
- 今の状態（2026-11-22、`openfisca-japan:feature/frontend-test-report` の `4ae1587`、specdojo-orchestrator が確かめた）:
  - `test_note` を参照するファイルは、`openfisca-japan:docs/dev_note.md`・`docs/index.md`・`tools/test_report/README.md`・`report.py`（`--test-note` の既定のパスと `frontend.md` の案内の文）・`test_report.py`・`viewpoints.schema.json`・`viewpoints.yaml`（`git grep -l test_note`）。
  - バックエンド: `openfisca-japan:openfisca_japan/tests/` に YAML（`*.yaml`・`*.yml`）のテストが 95 ファイルある（`generated/` を含む）。`make test`（`openfisca test`）で流れ、CI は `.github/workflows/test_backend.yml`（`make build`・`make check-style`・`make test`・`make check-docs`）。`openfisca_japan/variables/` の `class …(Variable)` は 301 個で、テストの YAML に名前が出てくるのは 234 個（名前の部分一致による粗い数え方。入力に使うだけのものも数えている）。`docs/dev_note.md` に流し方はあるが、何を保証しているかの記載はない。
  - フロントエンド: 単体 1,087・コンポーネント 136・E2E 25 の 1,248 件。CI は `.github/workflows/test_frontend.yml`。保証の中身は今の `docs/test_note.md`。
  - 道具: `tools/make_docs/test_make_docs.py` と `tools/test_report/test_report.py`（56 件）の pytest がある。`Makefile` と CI に `pytest` はない。
  - 契約テスト（フロントエンドが送る世帯の JSON・モックの応答と、本物の API・`/spec` の突き合わせ）はない。今の `docs/test_note.md` の「保証していないこと」に「ない」と書いてある。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。

## 3. 完了条件

- `openfisca-japan:docs/test_note.md` を `docs/frontend_test_note.md` に `git mv` で改名する。中身（生成した区間を含む）は名前とリンクの変更のほかは変えない。
- 改名に合わせて、参照するところをすべて直す: `tools/test_report/report.py`（`--test-note` の既定のパス、`frontend.md` の案内の文、エラーの文）、`test_report.py`、`README.md`、`viewpoints.yaml` の注釈、`viewpoints.schema.json` の `description`、`docs/index.md`、`docs/dev_note.md`。`git grep -n "test_note"` の結果が、新しい `docs/test_note.md` を指すものと `frontend_test_note` だけになる。
- 全体の入口として新しい `openfisca-japan:docs/test_note.md` を置く。層はバックエンド（制度の計算）・フロントエンド・道具・契約テストの 4 つとし、層ごとに次を書く。
  - 何があるか（置き場所・テストの形式）
  - どこまでか（数。数は数え方のコマンドと「何年何月何日の時点」を添えて手で書く。バックエンドは、変数の定義の数と、テストの YAML の `output` で確かめている変数の数を正しく数え直し、入力に使うだけのものと分ける。数え方は executor が決め、コマンドを文書に書く）
  - 流し方と CI（どの workflow のどの段で流れるか。CI で流れないものは流れないと書く）
  - 残っていること（事実としての空き。例: 保証の中身の記載がない、`output` で確かめていない変数がある、契約テストがない）
  - 詳しい文書へのリンク（フロントエンドは `frontend_test_note.md`、流し方は `dev_note.md`、道具は `tools/test_report/README.md`）
- 契約テストの節には、契約テストがまだないことと、残っている突き合わせ（フロントエンドが送る世帯の JSON と API、モックの応答の形と `/spec` の `SituationInput`・`SituationOutput`、フロントエンドが使う変数の名前と制度の定義）を書く。
- 予定・期限・区切り・登録簿の ID は、上流の文書とコードに書かない。事実を確かめられない箇所は推測で埋めず、個票の対応結果に挙げる。
- `docs/index.md` から新しい `test_note.md` と `frontend_test_note.md` の両方へ案内し、`docs/dev_note.md` のテストの節からも新しい `test_note.md` へ案内する。Jekyll のページとして見出しのリンク（`#…`）が切れない。
- `python -m pytest tools/test_report` がすべて通る。`python tools/test_report/report.py --write-test-note` で作り直しても `docs/frontend_test_note.md` に差が出ない。`make test-report` の出力は、案内の文のパスのほかは変わらない。`npx markdownlint-cli2` を使えるなら、足した文書で通す。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。依存は足さない。テストとアプリのコードは変えない。

### 2 回目の完了条件（2026-11-22 に追加）

specdojo-orchestrator が 1 回目の統合（`openfisca-japan:47b9ec7`）のあとに確かめた事実: 文書の数は、YAML を読む Python で数え直しても同じ（95・1,829・301・151・80・70）だった。ただし、文書のバックエンドの数え方の `grep -P` のコマンドは、devcontainer の ugrep 7.8.4 では文書の数を出すが、Debian の GNU grep 3.11（`LANG=C.UTF-8`）ではすべて 0 になる（日本語の変数の名前が `\w` に一致しない）。naoji の判断で、次を足して流し直す。

- `openfisca-japan:docs/test_note.md` のバックエンドの数え方のコマンドを、既にある PyYAML で YAML を読む Python のコマンドに置き換える（`python -c` か、`python - <<'EOF'` のヒアドキュメント。道具のファイルは足さない）。変数の定義は `openfisca_japan/variables/` の `class …(Variable)`、ケースの `input` と `output` は YAML として読んだ値のキー（入れ子を含む）と変数の定義の名前の完全一致で数える。`generated/` を含め、ファイル・ケース・3 つの区分の数が今の文書の数と一致することを、そのコマンドを実際に流して確かめる。数え方の説明の文も、新しいコマンドに合わせて直す。
- 文書のほかのコマンド（ファイル・ケースの数、pytest の `--collect-only`、見た目の比較の `--list`、契約テストを探す `grep`）も、GNU grep などの一般の環境で同じ結果になる書き方か確かめ、ならないものは直す。確かめ方を対応結果に書く。
- `docs/` の外を指すリンク（`../tools/test_report/README.md`）を、`docs/_config.yml` の `source_base_url` と同じ `https://github.com/project-inclusive/OpenFisca-Japan/blob/main/` から始まる絶対の URL にする。`docs/` の中の文書どうしのリンクは今のままにする。
- 1 回目の完了条件は、引き続き満たす。`python -m pytest tools/test_report` が通り、`--write-test-note` で `docs/frontend_test_note.md` に差が出ない。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。上流のコードと文書に登録簿の ID と予定を書かない。

## 4. 作業内容

| No  | 作業                                                        | 担当 | 状態 | メモ                                                                                                                                           |
| --- | ----------------------------------------------------------- | ---- | ---- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | `frontend_test_note.md` に改名し、参照をすべて直す          | DEV  | done | 中身は先頭の案内の 1 文（新しい `test_note.md` へのリンク）のほかは同じ。`git mv` は実行環境で使えず、内容を写して置き換えた（対応結果を参照） |
| 2   | 層ごとの数を数え直し、数え方を決める                        | DEV  | done | バックエンドは `output`・`input` の区間のキーを変数の定義と完全一致で数える。コマンドは `test_note.md` に書いた                                |
| 3   | 全体の入口の `test_note.md` を書き、案内を足す              | DEV  | done | 4 つの層の節。`docs/index.md` と `docs/dev_note.md` のテストの 2 つの節から案内した                                                            |
| 4   | 数え方を Python に置き換え、外へのリンクを絶対の URL にする | DEV  | done | 2 回目。文書の書き換えは executor、検証は specdojo-orchestrator が流した（対応結果を参照）                                                     |

## 5. 対応結果

- 改名: `openfisca-japan:docs/test_note.md` の内容を `docs/frontend_test_note.md` に写し、変えたのは先頭の段落に全体の入口へのリンクを 1 文足したことだけである。`docs/test_note.md` は新しい全体の入口で置き換えた。実行環境では product リポジトリの `git mv`・`mv` の実行が承認待ちで止まったため、Git の上では「`test_note.md` の変更と `frontend_test_note.md` の追加」に見える。履歴をたどるときは `git log --follow -C` を使う。
- 参照を直したところ: `tools/test_report/report.py`（`--test-note` の既定のパス、`frontend.md` の案内の文 2 か所、docstring、エラーの文 2 か所、`--help` の文。`--write-test-note`・`--test-note` の引数の名前は変えず、内部の `dest` を `write_frontend_test_note`・`frontend_test_note` にした）、`test_report.py`（パス・docstring・`test_test_note_*` の関数名を `test_frontend_test_note_*` に）、`README.md`、`viewpoints.yaml` の注釈、`viewpoints.schema.json` の `description`、`docs/index.md`、`docs/dev_note.md`。`test_note` を含む行は、新しい `docs/test_note.md` へのリンクと `frontend_test_note` だけになった（`git grep` が承認待ちで使えなかったため、`.git`・`node_modules`・`tmp` を除いた `grep -rn` で確かめた）。
- 数（2026-11-22 の時点）: バックエンドは YAML 95 ファイル（`generated/` 3）・1,829 ケース（`generated/` 319）、変数の定義 301 のうち `output` で確かめているもの 151、`input` に使うだけ 80、どのテストにも出てこないもの 70。登録時の粗い数（名前の部分一致で 234）は、完全一致で数え直すと `input` か `output` に出てくるものが 231 になった。フロントエンドは `make test-report` の 1,248 件（単体 1,087・コンポーネント 136・E2E 25）と見た目の比較 26 件、テストのない確認ケース 123。道具の pytest は 62 件（`test_make_docs.py` 6・`test_report.py` 56）。契約テストは 0 件。
- バックエンドの数え方: `output:`・`input:` の行から次の 2 字下げ以下の行までをその区間とし、区間にあるキーのうち変数の定義の名前と完全に一致するものを数える。この環境で Python のスクリプトを流すと承認待ちになったため、`grep -P`（ugrep 7.8.4）・`tr`・`sort`・`comm` だけのコマンドにした。_ASSUMPTION_: GNU grep の `-P -z` でも同じ結果になる前提で書いた。GNU grep ではまだ流していない。数がずれたら、YAML を読む Python のコマンドに置き換える。
- 検証: `python -m pytest tools/test_report`（56 件）と `tools/make_docs`（6 件）が通った。`python tools/test_report/report.py --write-test-note` のあと `docs/frontend_test_note.md` はバイト単位で変わらなかった。`make test-report` の出力の差は、案内の文の `docs/test_note.md` → `docs/frontend_test_note.md` の 2 行だけだった。`dashboard` で `npm run lint`・`npm run pretty:check` が通った。`markdownlint-cli2` は product リポジトリに入っていないため流していない。
- 未確定: 新しい `test_note.md` から `tools/test_report/README.md` へは `../tools/test_report/README.md` の相対リンクにした。GitHub では開けるが、`docs/` だけを公開する Jekyll のページでは開けない（`docs/` の文書から `docs/` の外を指すリンクの前例がない）。見出しへのリンク（`#…`）は kramdown の GFM の規則（`（）`・`・` を除き、空白を `-` にする）で付けた。Jekyll を起動して確かめてはいない。

### 2 回目の対応結果（2026-11-22）

- 数え方: `openfisca-japan:docs/test_note.md` のバックエンドの `grep -P`・`tr`・`comm` のコマンドを、`python - <<'EOF'` のヒアドキュメント 1 つに置き換えた。PyYAML（`setup.py` の `dev` の依存の `PyYAML == 6.0`）で `openfisca_japan/tests/` の `*.yaml`・`*.yml`（`generated/` を含む）を読み、ファイル・ケース（一覧の要素。一覧でないファイルは 1 ケース）・`generated/` の数と、`class …(Variable)` の名前と `input`・`output` の値の入れ子を含むキーの完全一致で 3 つの区分を出す。数え方の説明の文も合わせて直した。ファイル・ケースの `grep` もこのコマンドにまとめたため、別のコマンドは消した。道具のファイルは足していない。
- ほかのコマンド: 契約テストを探す `grep -rln "/spec\b\|SituationInput\|SituationOutput"` は、`\|` と `\b` が GNU の拡張の BRE で BSD grep では効かないため、POSIX の ERE だけの `grep -rlE '/spec([^A-Za-z0-9_]|$)|SituationInput|SituationOutput'` にした（`-n` は `-l` と一緒では意味がないため外した）。`python -m pytest … --collect-only -q` と `npx playwright test … --list` は grep の実装に依らないため変えていない。確かめ方は、各コマンドが使う正規表現の構文を、GNU grep 3.11 と POSIX の ERE の範囲に入るかで読み比べただけで、GNU grep で流してはいない。
- リンク: `docs/test_note.md` の `../tools/test_report/README.md` の 2 か所を `https://github.com/project-inclusive/OpenFisca-Japan/blob/main/tools/test_report/README.md` にした。`docs/` の中のリンクは変えていない。
- 未検証（人か runner が流す）: executor の環境では product リポジトリでのコマンドの実行が承認待ちで止まり、次を流せていない。`docs/test_note.md` の Python のコマンド（出力が `files 95`・`generated files 3`・`cases 1829`・`generated cases 319`・`variables 301`・`output 151`・`input only 80`・`not in tests 70` になるか）、契約テストの `grep -rlE`（何も出ないか）、`python -m pytest tools/test_report`、`python tools/test_report/report.py --write-test-note` のあとの `docs/frontend_test_note.md` の差、`dashboard` での `npm run lint`・`npm run pretty:check`。今回変えたのは `docs/test_note.md` だけで、`frontend_test_note.md`・道具・`dashboard` は変えていない。数がずれたら、Python のコマンドか文書の数を直す。
- 消し忘れ: 確かめるために置いた `openfisca-japan:tmp/backend-count.sh` と `tmp/backend_count.py` が残っている（`tmp/` はコミットされない）。

### 2 回目の specdojo-orchestrator の確かめ（2026-11-22）

executor の環境で流せなかった検証を、exec の worktree の `openfisca-japan` で specdojo-orchestrator が流した。

- `docs/test_note.md` の Python のコマンドを取り出して流し、`files 95`・`generated files 3`・`cases 1829`・`generated cases 319`・`variables 301`・`output 151`・`input only 80`・`not in tests 70` と、文書の数と一致した。
- 契約テストを探す `grep -rlE` は、devcontainer の ugrep 7.8.4 と、Debian のコンテナの GNU grep 3.11 のどちらでも何も出さなかった（終了コード 1）。GNU grep で `/spec` を含む小さなファイルには一致することも確かめた。
- `python -m pytest tools/test_report` は 56 件すべて通った。`python tools/test_report/report.py --write-test-note` のあと、`docs/frontend_test_note.md` に差は出なかった。`dashboard` で `npm run lint`・`npm run pretty:check` が通った。`docs/test_note.md` に登録簿の ID はない。
- executor が残した `openfisca-japan:tmp/backend-count.sh`・`tmp/backend_count.py` を消した。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-dx50-frontend-test-note|PJR-DX50]]（今の `docs/test_note.md` を作った）
- 後続: [[prj-0001:pjr-ge4r-backend-test-note|PJR-GE4R]]（バックエンドの変数ごとの一覧の道具化と、保証の中身）、[[prj-0001:pjr-xbtj-frontend-backend-contract-tests|PJR-XBTJ]]（契約テストを足したら `test_note.md` の節を直す）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
