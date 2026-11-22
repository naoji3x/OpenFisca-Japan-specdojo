---
specdojo:
  id: prj-0001:pjr-zbg0-test-report-maintenance-guide
  type: project
  status: ready
  rulebook: specdojo:pjr-rulebook
  part_of:
    - prj-0001:pjr-index
  item_type: todo
  item_status: done
  priority: medium
  difficulty: easy
  owner: DEV
  registered_at: "2026-11-22T13:00:44Z"
  due_on: "2026-11-30"
  completed_at: "2026-11-22T13:13:44Z"
  conclusion: テストを足す・名前を変える・消すときに viewpoints.yaml で直すところと、直さないときの動きを docs/dev_note.md にまとめ、tools/test_report/README.md から案内した（OpenFisca-Japan 62df2ad、feature/frontend-test-report）
  derived_from:
    - PJR-7WPD
---

# PJR-ZBG0 テストを足すときに viewpoints.yaml で直すことを、開発ドキュメントに書く

## 1. 概要

フロントエンドのテストを足す・名前を変える・消すときに、タグと viewpoints.yaml のどこを直す必要があり、直さないとどうなるかを docs/dev_note.md に短く書く（区切り 6）

## 2. 入力

<!-- 対話で得た前提・制約・委任範囲を記録する。完了・回答の判定条件とは分ける。 -->

- naoji の指摘（2026-11-22）: 今後テストを足すと `viewpoints.yaml` も直さないといけないので大変ではないか。
- naoji の判断（2026-11-22）: specdojo-orchestrator の推奨を採る。区切り 6 の PR（push の前）に、テストを足すときの手順を `docs/dev_note.md` に短く書いて入れる（案 A）。新しいファイルの `bindings` を import から推す改善は PJR-EXR4 に分ける（案 B）。ファイルごとの説明をテストのファイルに置く案（案 C）は、区切り 6 の PR で上流の意見を聞いてから決める。担当と期限は未定（naoji に確かめる）。
- specdojo-orchestrator が `openfisca-japan:tools/test_report/README.md` と `report.py` の `check_definitions` を読んで整理した事実（2026-11-22、`feature/frontend-test-report` の `13f419f`。executor が確かめ直す）:
  - 既にあるファイルにテストを足すときは、テストにタグ（`{ tags: ['input:empty'] }`、Playwright は `@` 付き、story は `tags`）を書けば YAML は直さなくてよい。`classification_rules` で名前の規則で分類しているファイルは、規則に合う名前ならタグも要らない。タグも規則もなければ「未分類」に出るが、エラーにはならない。
  - 新しいテストのファイルを足すときは、確認ケースを埋めるために `bindings` にファイルと対象を書く。書かなくてもテストは数えられ、説明のないファイルとして挙がるが、エラーにはならない。`test_descriptions` は任意。
  - 新しい観点・条件を使うときは `viewpoints` に足し、`python tools/test_report/report.py --write-tags` で `dashboard/testReportTags.ts` を生成し直す。足さないと、知らないタグとして生成がエラーになる。
  - テストのファイルの名前を変える・消すときは、`bindings`・`classification_rules`・`test_descriptions` などの古いパスを直す。直さないと、古いパスとして生成がエラーになる。
  - 機能ごとの文書（`docs/frontend_test_note.md`）に載せるときは `features` と `test_descriptions` を書いて `--write-test-note` で生成し直す。説明があるのに機能に属さないファイルは、生成がエラーになる。
  - 上流の CI はレポートを流さないため、YAML を直し忘れても PR は止まらない。
- 統合先は `--integration-branch openfisca-japan=feature/frontend-test-report`。

## 3. 完了条件

- `openfisca-japan:docs/dev_note.md` の「テスト、linter実行」の節の中か直後に、「テストを足すときに、テストのレポートの定義で直すこと」の小節を足す。する作業ごと（既にあるファイルにテストを足す・新しいファイルを足す・新しい観点や条件を使う・ファイルの名前を変える・消す・機能ごとの文書に載せる）に、直すところ、直さないとどうなるか（エラーで止まるか、未分類や説明のないファイルとして挙がるだけか）、確かめるコマンド（`make test-report`・`--write-tags`・`--write-test-note`）を、表か短い箇条で書く。10〜25 行ほどにし、詳しい書き方は `tools/test_report/README.md` の該当の節（「タグと分類の正本」「対象と期待する条件の編集」「`viewpoints.yaml` の構成」）への案内にする。上流の CI がレポートを流さないことも 1 文で書く。
- 書く前に、上の「入力」の事実を、`README.md` と `report.py` を読んで確かめる。違っていれば、確かめた事実のほうを書き、違いを対応結果に書く。可能なら、`tmp/` の下にコピーした `viewpoints.yaml` を使って `python tools/test_report/report.py`（`--config` などの引数は `--help` で確かめる）で、古いパス・知らないタグがエラーで止まることを確かめる。確かめられなかったものは、読んで判断したと対応結果に書く。
- `docs/frontend_test_note.md` の「レポートの読み方」か `tools/test_report/README.md` の冒頭から、この小節へ 1 行で案内する（どちらにするかは executor が決め、理由を対応結果に書く）。`frontend_test_note.md` の生成の区間は変えない。
- `python -m pytest tools/test_report` が通り、`python tools/test_report/report.py --write-test-note` で `docs/frontend_test_note.md` に差が出ない。`dashboard` で `npm run lint`・`npm run pretty:check` が通る。テストとアプリのコード、道具のコードは変えない。上流の文書に登録簿の ID と予定を書かない。

## 4. 作業内容

| No  | 作業                                     | 担当 | 状態 | メモ                                                                                                                                                                       |
| --- | ---------------------------------------- | ---- | ---- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | 直すところと直さないときの動きを確かめる | -    | done | `README.md` と `report.py`（`check_definitions`・`build_matrix`・`feature_lines`）を読んで確かめた。`tmp/` での試しの実行は sandbox で `python` が許可されず、できなかった |
| 2   | `dev_note.md` に小節を書き、案内を足す   | -    | done | `dev_note.md` に小節を足し、`tools/test_report/README.md` の冒頭から案内した                                                                                               |

## 5. 対応結果

- `openfisca-japan:docs/dev_note.md` の「テスト、linter実行」の直後に「テストを足すときに、テストのレポートの定義で直すこと」の小節を足した（約 22 行）。作業ごとの直すところ・直さないときの動きの表、確かめるコマンド、上流の CI がレポートを流さないことの 1 文、README の 3 つの節への案内を書いた。
- `openfisca-japan:tools/test_report/README.md` の冒頭に、この小節への 1 行の案内を足した。`frontend_test_note.md` ではなく README にした理由: `viewpoints.yaml` を直す人が最初に開くのが README で、`frontend_test_note.md` は公開の文書として、テストで何を保証しているかを読む人向けだから。`frontend_test_note.md` は変えていない。
- 入力の事実と、読んで確かめた事実の違い（文書には確かめた事実のほうを書いた）:
  - 既にあるファイル: タグも規則もないテストだけでなく、タグが、結び付いた対象の期待する条件に合わないテストも「未分類」になる（`build_matrix`）。Playwright のキーは `tag`（`{ tag: ['@input:empty'] }`）。
  - 新しいファイル: `bindings` がないと、テストは対象に結び付かず「未分類」に出る（説明のないファイルとして挙がるのは `test_descriptions` がないとき）。状態機械の質問と E2E の端末は `bindings` に書かなくても結ぶ（README）。どちらもエラーにはならない。
  - 新しい観点・条件: 知らないタグ（`Unknown test tags`）のほか、`--write-tags` を流し忘れると YAML と `testReportTags.ts` の食い違い（`Tag definition drift`）として `make test-report` が止まる。
  - 名前を変える・消す: `bindings`・`classification_rules` の古いパスは `make test-report` が止まる（`Stale binding file`・`Stale classification file`）。`test_descriptions`・`features` の古いパスは `make test-report` では検査されず、`--write-test-note` が止まる（`Feature file missing` または `test_descriptions files without a feature`）。
  - 機能ごとの文書: 生成し直さないと、生成の結果と commit 済みの文書を比べる `python -m pytest tools/test_report` が失敗する（README）。
  - 上流の CI: `.github` に `test-report`・`test_report` を参照するものはなく、`Makefile` の `test-report` だけである。入力のとおり。
- 古いパス・知らないタグでエラーで止まることは、`tmp/` にコピーした `viewpoints.yaml` での試しの実行ができず（sandbox で `python`・`mkdir` が許可されない）、`report.py` を読んで判断した。
- `python -m pytest tools/test_report`、`python tools/test_report/report.py --write-test-note` で `docs/frontend_test_note.md` に差が出ないこと、`dashboard` での `npm run lint`・`npm run pretty:check` は、同じ理由で実行できなかった。人か runner が実行して確かめる。変えたのは Markdown の 2 ファイルだけで、テスト・アプリ・道具のコードと `frontend_test_note.md` は変えていない。上流の文書に登録簿の ID と予定は書いていない。

### specdojo-orchestrator の確かめ（2026-11-22）

executor の環境で流せなかった検証を、統合したあとの `openfisca-japan:feature/frontend-test-report`（`6bdbad3`）で specdojo-orchestrator が流した。

- `python -m pytest tools/test_report` は 56 件すべて通った。`python tools/test_report/report.py --write-test-note` のあと、`docs/frontend_test_note.md` に差は出なかった。`dashboard` で `npm run lint`・`npm run pretty:check` が通った。上流の文書に登録簿の ID はない。
- `tmp/` にコピーした `viewpoints.yaml` を `report.py --offline --definitions` に渡して、表の動きを確かめた。今の YAML は通る。`bindings` と `classification_rules` のパスを存在しないファイルにすると `Stale classification file` で止まる。`progress.test.ts` の `bindings` を外すと、エラーにならずに未分類のテストが 13 件出る。`viewpoints` から `ime` を外すと `Tag definition drift`（`testReportTags.ts` だけにある `input:ime`）で止まる。
- `dev_note.md` の見出し「テストを足すときに、テストのレポートの定義で直すこと」は、README からのリンク（`#テストを足すときにテストのレポートの定義で直すこと`）と一致する。
- commit のタイトルの type が `feat` だが、変更は Markdown の 2 ファイルだけなので `docs` が合う。push の前に naoji が直す。

## 6. 関連ドキュメント

- 由来: [[prj-0001:pjr-7wpd-test-note-overview|PJR-7WPD]]
- 後続: [[prj-0001:pjr-exr4-test-report-infer-bindings|PJR-EXR4]]（新しいファイルの対象を import から推す）
- 区切り: [[prj-0001:pjr-1eb8-frontend-pr-assurance|PJR-1EB8]]（区切り 6）
