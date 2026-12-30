# 変更履歴

ai-watch のサイト・収集・要約パイプラインの**主要な変更**の記録です。現行の使い方・開発手順は [README](README.md) と各仕様書を参照してください。

## この文書の読み方

- **版**: 版番号は `v0.1.0`〜`v0.1.3`（2026-10-18）だけです。コミットメッセージとコード内の注記で確認できる範囲で、README・設定ファイルに版表記はなく、Gitのタグ・GitHub Releasesもありません。それ以降の変更は版を付けず、**日付（Git履歴のコミット・マージ日）とPR/Issue**で記録します。版番号やリリース日は推測で付けません。
- **種別**: **本採用**は本番の収集・公開サイトに組み込まれたもの。**PoC・評価**は独立した手動の検証で、結果を本番へ取り込んでいないもの。PoCの完走や技術的な成功は採用を意味しません。
- **対象外**: 記事・日次収集・Grok/Perplexity/Museの原記録の追加などの自動更新のコミット、軽微な修正、依存関係・ライセンス。秘密情報（APIキー・Secretの値）は記載しません。
- **更新の運用**: サイト・収集・選定・モデル/APIの採否・表示や運用に関わる主要な変更のPRで、このファイルの先頭側に追記します。根拠（PR/Issue/文書）を付け、履歴で裏付けられないことは断定しません。

## 現在の到達点（2026-12-29時点の `main`）

- **本採用**: 公式7フィード（RSS/Atom・GitHub Releases）の日刊収集と技術的な更新の選定、GitHub Pagesでの閲覧・全期間検索・絞り込み・共有URL、収集状況と鮮度の表示、Braveの利用件数・品質の集計（検索結果は保存しない）、Grok・Perplexity・Museの原記録の別枠閲覧（公式ログ・検索への自動取り込みなし）、Chromium E2EのPR CI。
- **PoC・評価（本番未採用）**: PLaMo Web検索API（**採用見送り**）、BeatAPI DeepSeekのニュース要約（**追加検証を停止**）、Gemini 4 Hydrogenの週次レポート。

## 2026-12（版なし）

- **2026-12-30 GitHub ChangelogのURL変更とMuseの出典欄への対応**（本採用・不具合修正）: 記事URLのホストが`github.blog`から`blog.github.com`へ変わっても、同じ記事として重複・除外・再評価を判定する。Museの原記録の`出典`欄を`出典リンク`と同じ出典として表示する。既存のログ・履歴・原記録は変更なし。[#72]（[docs/source-quality.md](docs/source-quality.md#既知の制約)・[docs/import-reader.md](docs/import-reader.md#museの業務活用アイデア)）。
- **2026-12-29 文書の整理**（文書）: 現行ガイドと過去の技術評価（`docs/archive/`）を分け、改善案の一覧 `docs/feature-ideas.md` を廃止（[旧版の全文](https://github.com/YanTKYS/ai-watch/blob/11eb289ad7dbd21e793b8d2b403a1c531e25ff39/docs/feature-ideas.md)）。収集・閲覧の現行仕様を実装に合わせて更新。[#70]。
- **2026-12-13 カテゴリの枝表現**（本採用）: 日刊の「カテゴリ → 記事」と検索結果の所属を線で示す。収集・分類・検索の順序は変更なし。[#67]（[#66]、[docs/accessibility.md](docs/accessibility.md#カテゴリの枝表現)）。

## 2026-11（版なし）

- **2026-11-15〜11-16 Gemini 4 Hydrogen 週次レポート PoC**（PoC・評価）: 既存の公式ニュース（および保存済みのGrok・Perplexity・Museの原記録）から日本語の週次レポートを作れるかを、手動実行の1回で確かめる実験。[#59]で導入（ドライラン既定、固定入力2026-W45）、[#61]で実行入力を `execute` のみに簡素化、[#63]でGrok・Perplexity・Museの原記録を入力に追加（確度の区別を出力検証で強制）。生成物は短期Artifactのみで、公開サイト・収集データには取り込まない。公式のみ版は手動実行 [Actions #43722231617] が成功終了した。**内容の評価と採否、複数ソース版の実測は、この文書の時点で記録なし**。手順と評価基準は [experiments/gemini-hydrogen-weekly](experiments/gemini-hydrogen-weekly/README.md)（[#58]・[#60]・[#62]）。
- **2026-11-08 テストの過剰な固定を緩和**（本採用・開発）: Actionsの特定版への固定、スクリプトの全ファイル名の完全一致などの検査を、目的（旧Nodeランタイムの混入防止など）に絞った。[#57]（[#56]）。
- **2026-11-07〜08 情報源切替と閲覧状態の整合**（本採用）: 切替リンクが現在の公式の表示条件を引き継ぐ。開いた日付・「もっと見る」件数・スクロール位置・Museの詳細を表示ごとに保持し、戻る/切替で復元。320pxでカード下部が切れないよう折り返し。UI/UX調査 [#54] を受けた変更（[#55]）。
- **2026-11-04 DADS参考のUI部分調整**（本採用）: フォーカス表示の統一（黒＋黄の二重表示、ライト/ダーク）、切替ナビの現在地表示と狭幅の2×2配置、ボタン・入力の状態の統一。公式のDADS準拠ではない。変更前後の画像は `docs/images/dads-ui-adjustment/`。[#53]（[#52]）。
- **2026-11-03 BeatAPI DeepSeek ニュース要約 PoC**（PoC・評価）: 既存の公式ニュースの短い要約と横断整理を試す手動PoC。初回実測は通信・認証に成功したが出力上限で打ち切られ、成果物なし。続けて入力を最大3記事・1テーマに縮小して再試行用に調整した。縮小後の2回目も、出力枠のほぼすべてを推論が使って打ち切られ、同日にこの用途の追加検証を停止した（[#51]）。要約品質は未評価で、本番へは取り込まない。[#48]・[#50]（[#47]・[#49]、[docs/archive/beatapi-deepseek-summary-poc.md](docs/archive/beatapi-deepseek-summary-poc.md)）。
- **2026-11-03 Museの業務活用アイデアの閲覧**（本採用）: 「Muse（業務活用）」の切替を追加。製品発表や検証済みニュースとは区別して表示。[#46]（[docs/import-reader.md](docs/import-reader.md)）。
- **2026-11-01 Grokのカード一覧**（本採用）: PCは2列・狭幅は1列で、メタ情報を整理。[#44]。

## 2026-10-24〜10-31（版なし）

- **2026-10-31〜11-01 Grok・Perplexityの原記録の閲覧**（本採用）: `imports/` の日別（Grok）・週次（Perplexity）の記録を別枠で読めるようにした。原記録の「確度」ラベルは保証ではなく、公式ログ・検索への自動取り込みはしない。[#42]（[docs/import-reader.md](docs/import-reader.md)）。
- **2026-10-28 README の入口化**（文書）: READMEを入口にし、運用の詳細を `docs/` に集約。[#40]。
- **2026-10-28 GrokによるXニュースの品質評価**（PoC・評価）: **補完候補の人手検証は継続、本番への自動取り込みは当面見送り**。[#38]（[#37]、[docs/archive/grok-x-evaluation-2026-10.md](docs/archive/grok-x-evaluation-2026-10.md)）。
- **2026-10-28 PLaMo Web検索API 検証**（PoC・評価）: 本番収集と分離した手動ワークフロー（各実行でAPIは最大1回）を追加し、実API検証の結果を総括。**本番収集への採用は見送り、追加の実API検証はいったん終了**。[#33]・[#35]・[#36]（[docs/archive/plamo-evaluation-2026-10.md](docs/archive/plamo-evaluation-2026-10.md)・[docs/plamo-probe.md](docs/plamo-probe.md)）。
- **2026-10-24〜25 検索・閲覧・選定の品質整備**（本採用。F番号は [旧 docs/feature-ideas.md](https://github.com/YanTKYS/ai-watch/blob/11eb289ad7dbd21e793b8d2b403a1c531e25ff39/docs/feature-ideas.md) のID）:
  - 表示状態・記事への共有URL、ブラウザの戻る/進む（F02）[#31]、カテゴリ・情報源・取得日の絞り込み（F01）[#29]（[docs/view-urls.md](docs/view-urls.md)・[docs/article-filters.md](docs/article-filters.md)）。
  - Chromium E2EをPR CIに追加（F13第1段階）[#27]（[docs/browser-tests.md](docs/browser-tests.md)）。
  - 見出し階層・スキップリンク・キーボード操作・完了通知（F06）[#24]（[docs/accessibility.md](docs/accessibility.md)）。
  - 収集状況とインデックス鮮度の記録・表示（F04）[#22]（[docs/collection-health.md](docs/collection-health.md)）。
  - ニュース選定のノイズ削減とリリースノート分類の改善（F17）[#18]・[#20]（[docs/archive/selection-rule-changes-2026-10.md](docs/archive/selection-rule-changes-2026-10.md)）。
  - 選定ルールの期待値評価と品質チェック（CIの固定チェック）（F18）[#16]。
  - 読み込み失敗時の再試行（表示状態を維持）（F05）[#13]。
  - 検索結果でもリリースの詳細・バージョンリンクを保持（F03）[#11]。
  - 通信・書き込みなしの選定ルール比較 dry-run（F11）[#9]（[docs/selection-dry-run.md](docs/selection-dry-run.md)）。
  - 情報源の品質評価と一覧の生成（F12）[#7]（[docs/archive/source-evaluation-2026-10.md](docs/archive/source-evaluation-2026-10.md)）。
  - 改善案の策定と棚卸（文書）[#5]・[#14]・[#25]。

## v0.1.3 〜 v0.1.0（2026-10-18）

コミットメッセージで版が確認できる最初期の4版。

- **v0.1.3**: 技術的に有益な記事を優先する選定処理（`scripts/selection.py`）を追加。OpenAI News・Google DeepMind Newsは点数で、Claude Code・Codex・MCP・Anthropic SDKのリリースは項目の分類で選び、同じ収集のリリースは1件にまとめる。1回の収集で1フィードから採用する上限は5件。不採用の記事は理由とともに記録し復活させない。情報源に**Anthropic SDK Releases**を追加（公式7フィードに）。レビュー対応として、件数上限の超過は永久除外せず、選定ルール変更後の再評価（`reconsider_excluded`）と、リリースの主な変更・各リリースへのリンクの表示を追加。[#4]
- **v0.1.2**: gzip圧縮で配信されるRSS（Google DeepMind News）を展開してから解析。受信・展開後の上限を設け、未対応の圧縮形式は当該フィードのみ失敗扱い。[#3]
- **v0.1.1**: フィード取得の失敗時にHTTPステータス・形式・解析失敗位置などの診断情報をActionsログへ出力（本文全体は出さない）。GitHub Actionsを Node.js 24 対応版へ更新。[#2]
- **v0.1.0**: 生成AIニュースの日刊収集とGitHub Pagesでの閲覧・横断検索。公式6フィードからタイトル・URL・公開日を収集し、`logs/`・`data/` に保存。Brave Search APIは**検索結果を保存せず**利用件数と品質の集計のみ記録（1日最大4リクエスト）。日付別・カテゴリ別の表示、月切替、全期間検索、ライト/ダーク、架空データのサンプル（`?sample`）。news-watchの日刊収集・ログ形式・検索・UIを選択的に流用し、週刊・月刊は持ち込まない。v0.1.0〜v0.1.1の間に、Google DeepMind NewsのRSS URL修正と、出荷時6フィードの形式互換テストの追加（[#1]）がある。

[#1]: https://github.com/YanTKYS/ai-watch/pull/1
[#2]: https://github.com/YanTKYS/ai-watch/pull/2
[#3]: https://github.com/YanTKYS/ai-watch/pull/3
[#4]: https://github.com/YanTKYS/ai-watch/pull/4
[#5]: https://github.com/YanTKYS/ai-watch/pull/5
[#7]: https://github.com/YanTKYS/ai-watch/pull/7
[#9]: https://github.com/YanTKYS/ai-watch/pull/9
[#11]: https://github.com/YanTKYS/ai-watch/pull/11
[#13]: https://github.com/YanTKYS/ai-watch/pull/13
[#14]: https://github.com/YanTKYS/ai-watch/pull/14
[#16]: https://github.com/YanTKYS/ai-watch/pull/16
[#18]: https://github.com/YanTKYS/ai-watch/pull/18
[#20]: https://github.com/YanTKYS/ai-watch/pull/20
[#22]: https://github.com/YanTKYS/ai-watch/pull/22
[#24]: https://github.com/YanTKYS/ai-watch/pull/24
[#25]: https://github.com/YanTKYS/ai-watch/pull/25
[#27]: https://github.com/YanTKYS/ai-watch/pull/27
[#29]: https://github.com/YanTKYS/ai-watch/pull/29
[#31]: https://github.com/YanTKYS/ai-watch/pull/31
[#33]: https://github.com/YanTKYS/ai-watch/pull/33
[#35]: https://github.com/YanTKYS/ai-watch/pull/35
[#36]: https://github.com/YanTKYS/ai-watch/pull/36
[#37]: https://github.com/YanTKYS/ai-watch/issues/37
[#38]: https://github.com/YanTKYS/ai-watch/pull/38
[#40]: https://github.com/YanTKYS/ai-watch/pull/40
[#42]: https://github.com/YanTKYS/ai-watch/pull/42
[#44]: https://github.com/YanTKYS/ai-watch/pull/44
[#46]: https://github.com/YanTKYS/ai-watch/pull/46
[#47]: https://github.com/YanTKYS/ai-watch/issues/47
[#48]: https://github.com/YanTKYS/ai-watch/pull/48
[#49]: https://github.com/YanTKYS/ai-watch/issues/49
[#50]: https://github.com/YanTKYS/ai-watch/pull/50
[#51]: https://github.com/YanTKYS/ai-watch/issues/51
[#52]: https://github.com/YanTKYS/ai-watch/issues/52
[#53]: https://github.com/YanTKYS/ai-watch/pull/53
[#54]: https://github.com/YanTKYS/ai-watch/issues/54
[#55]: https://github.com/YanTKYS/ai-watch/pull/55
[#56]: https://github.com/YanTKYS/ai-watch/issues/56
[#57]: https://github.com/YanTKYS/ai-watch/pull/57
[#58]: https://github.com/YanTKYS/ai-watch/issues/58
[#59]: https://github.com/YanTKYS/ai-watch/pull/59
[#60]: https://github.com/YanTKYS/ai-watch/issues/60
[#61]: https://github.com/YanTKYS/ai-watch/pull/61
[#62]: https://github.com/YanTKYS/ai-watch/issues/62
[#63]: https://github.com/YanTKYS/ai-watch/pull/63
[#66]: https://github.com/YanTKYS/ai-watch/issues/66
[#67]: https://github.com/YanTKYS/ai-watch/pull/67
[#70]: https://github.com/YanTKYS/ai-watch/issues/70
[#72]: https://github.com/YanTKYS/ai-watch/issues/72
[Actions #43722231617]: https://github.com/YanTKYS/ai-watch/actions/runs/43722231617
