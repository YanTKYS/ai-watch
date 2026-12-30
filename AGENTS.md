# AGENTS.md

AIが作業時に守る固有ルール。仕様の詳細は正本を参照し、ここでは繰り返さない。着手前に [README](README.md)・[情報源・選定](docs/source-quality.md)・[収集運用](docs/collection-operations.md)・[収集状況と鮮度](docs/collection-health.md) の該当箇所を確認する。

## 守るべき制約

- **Brave**: 現行方針では利用件数と品質の集計のみ。検索結果のURL・タイトル・説明文を、記事ログ・seen・検索インデックス・Actionsログ・公開データへ出さない。保存方式を変える場合は、先にプランの保存権限を確認する（[保存制約](docs/collection-operations.md#braveの利用制御と保存制約)）。
- **公式フィード**: 保存するのはタイトル・URL・日付・配信元とリリースの短い抜粋まで。本文全文・生成要約・翻訳は保存しない。公式配信であることを転載許可とみなさない。
- **正本と派生**: 日刊記事の正本は `logs/`。`data/` の `seen.json`・`months.json`・`search-index.json`・`collection-status.json`・`brave-usage.json` はスクリプトの出力で、手で編集しない。`brave-usage.json` を消して回数を戻さない。過去の収集状態を推測で埋め戻さない。
- **`imports/`（Grok・Perplexity・Muse）**: 別枠で閲覧する原記録。公式ログ・検索へ自動で取り込まず、内容を書き換えない。PoC・評価（PLaMo・BeatAPI・Gemini週次等）は本番へ取り込まない。
- **`docs/archive/`**: 過去の技術評価。現行仕様や現在の利用条件の根拠にせず、現在の実装に合わせて書き換えない。
- **成否の区別**: 収集成功・検索インデックス生成・commit・Pages配信は別段階。Actions成功を全フィード成功と読み替えず、新着0件と取得失敗を区別する（[境界](docs/collection-health.md#actionsでの記録と配信の境界)）。
- **秘密情報**: `BRAVE_API_KEY` などの値をコード・ログ・文書・PRに書かない。Secretを使うワークフロー（`collect.yml`）を `push` / `pull_request` で動かさない。

## 作業方法

- 検証で実フィード収集やBrave APIを実行しない。選定・設定の確認は `python scripts/collect.py --dry-run`、テストは `python -m unittest discover -s tests`、画面変更は[Chromium E2E](docs/browser-tests.md)。
- 設定の入口は [config/sources.yml](config/sources.yml)。
- 主要な変更のPRでは [CHANGELOG](CHANGELOG.md) の運用に従って追記する。版・日付・根拠を推測で書かない。
- Issueの範囲だけを変更する。要件外の再設計・追加ルール・テストを入れない。未確認事項はPRに明記する。実装担当はマージせず、レビューを待つ。
- 詳細の説明をここに複製せず、READMEと `docs/` を更新して参照する。機能を変えたら関係する現行ガイドも直し、変更履歴はCHANGELOG、採否待ち・未完了・実機確認はGitHub Issuesに置く。
