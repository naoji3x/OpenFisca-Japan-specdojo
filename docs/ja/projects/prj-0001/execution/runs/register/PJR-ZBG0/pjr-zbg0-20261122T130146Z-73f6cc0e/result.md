---
specdojo:
  id: prj-0001:xer-pjr-zbg0-20261122t130146z-73f6cc0e
  type: exec-result
  task_id: PJR-ZBG0
  mode: edit
  status: complete
  project_id: prj-0001
  origin: register
  plan_ref: runs/register/PJR-ZBG0/pjr-zbg0-20261122T130146Z-73f6cc0e/plan.md
  started_at: "2026-11-22T13:01:46.733Z"
  completed_at: "2026-11-22T13:06:45.040Z"
  agent: opus-executor
---

# Edit Result

## 1. 実施内容

- フロントエンドのテストを足す・名前を変える・消すときに、タグと `viewpoints.yaml` のどこを直す必要があり、直さないとどうなるかを `openfisca-japan:docs/dev_note.md` に追記した。
- 案内の置き場として `openfisca-japan:tools/test_report/README.md` の冒頭にも、`dev_note.md` への 1 行の誘導を足した。
- executor は `report.py`（`check_definitions` など）を読んで事実を確かめ、個票入力と異なる点は文書に確かめた事実のほうを書いた。
- 変更は Markdown のみ。sandbox の制約で python・markdownlint・`npm run lint` などの製品側検証は実行できず、`requires_human` として残っている。

## 2. 変更ファイル

- `openfisca-japan:docs/dev_note.md`: テスト・リンタの節の後に、テストを足す・名前を変える・消すときに直す箇所（タグ、`viewpoints.yaml` の `bindings`・`classification_rules`・`viewpoints`・`test_descriptions`・`features`、`--write-tags`・`--write-test-note` での再生成）と、直さない場合に何が起きるか（未分類として挙がる、またはエラーで止まる）を短く説明する小節を追加した。
- `openfisca-japan:tools/test_report/README.md`: YAML を直す人が最初に開くファイルとして、冒頭にテストを足すときの手順が `docs/dev_note.md` にあることを示す 1 行の案内を追加した。

## 3. 申し送り

- 個票の `done` 行の根拠と、入力の事実との違い（例: `bindings` のない新ファイルのテストは「未分類」に出る、`--write-tags` を忘れると `Tag definition drift` で止まる）は executor の handoff に記載されている。文書側は確かめた事実に基づく。
- `pjr-zbg0-test-report-maintenance-guide.md`（個票）は runner 管理の変更として更新されており、`changed_files` には含めていない。
- 担当（`owner`）と期限（`due`）は plan 上 `_TODO_` のままで、naoji への確認が必要。案 B（PJR-EXR4）と案 C（区切り 6 の PR で上流意見を聞いて判断）は本タスクの対象外。
- `tmp/` での試しの実行（コピーした `viewpoints.yaml` で、古いパス・知らないタグがエラーで止まること）は sandbox で `python`・`mkdir` が許可されず、できなかった。`report.py` を読んで判断した。必要なら人が確かめる。
- `openfisca-japan` で `python -m pytest tools/test_report` と、`python tools/test_report/report.py --write-test-note` で `docs/frontend_test_note.md` に差が出ないこと、`dashboard` での `npm run lint`・`npm run pretty:check` を確かめる（executor の sandbox では実行できなかった。変えたのは `docs/dev_note.md` と `tools/test_report/README.md` の Markdown だけ）。
- 入力の事実との違い（文書には確かめた事実のほうを書いた）: `bindings` のない新しいファイルのテストは「未分類」に出る（状態機械の質問と E2E の端末は除く）。タグが対象の期待する条件に合わないときも「未分類」になる。`--write-tags` を忘れると `Tag definition drift` で止まる。`test_descriptions`・`features` の古いパスは `make test-report` ではなく `--write-test-note` で止まる。
- 案内は `frontend_test_note.md` ではなく `tools/test_report/README.md` の冒頭に置いた。理由: YAML を直す人が最初に開くのが README で、`frontend_test_note.md` は保証を読む人向けの公開文書だから。
- 人の確認が必要: `npx markdownlint docs/ja/projects/prj-0001/controls/project-register/pjr-zbg0-test-report-maintenance-guide.md`（Sandbox denied running markdownlint; a human or the runner should lint the ticket）
- 人の確認が必要: `python -m pytest tools/test_report`（Sandbox denied running python in openfisca-japan; a human should run it (only Markdown changed)）
- 人の確認が必要: `python tools/test_report/report.py --write-test-note`（Sandbox denied running python; a human should confirm `docs/frontend_test_note.md` has no diff (the file and its generated region were not edited)）
- 人の確認が必要: `npm run lint`（Run in openfisca-japan dashboard; sandbox denied execution; no dashboard files changed）
- 人の確認が必要: `npm run pretty:check`（Run in openfisca-japan dashboard; sandbox denied execution; no dashboard files changed）

## 4. 進め方

executor evidence の変更ファイル 2 件と executor の最終報告・handoff だけを根拠に、各ファイルでの変更内容を要約した。evidence にない内容は補わず、未実行の検証は executor の handoff に従って人による確認事項として扱った。

## 5. トレーサビリティ

runner がプロダクトリポジトリの処理後に記録した状態と、統合先の commit snapshot です。
プロジェクトリポジトリの統合は、この result を含む merge commit で確認します。
その merge commit には `Refs: prj-0001:PJR-ZBG0` を付けます。
`branch-only` の行は未統合です。exec branch を保持し、push と PR 作成はプロダクト側で行います。
PR が `not applicable` の行では、runner は PR を作成していません。

<!-- markdownlint-disable MD013 -->

| trace key           | repository        | integration branch             | exec branch                             | state  | PR             | commit snapshot                            | recorded at              |
| ------------------- | ----------------- | ------------------------------ | --------------------------------------- | ------ | -------------- | ------------------------------------------ | ------------------------ |
| `prj-0001:PJR-ZBG0` | `openfisca-japan` | `feature/frontend-test-report` | `feature/test-report-maintenance-guide` | merged | not applicable | `6bdbad33a86162bd5e67525baf0f0619eae07448` | 2026-11-22T13:06:58.683Z |

<!-- markdownlint-enable MD013 -->
