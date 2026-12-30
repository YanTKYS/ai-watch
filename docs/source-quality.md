# 情報源と記事選定

収集対象・選定方法・変更時の判断基準の正本。日々の実行・障害調査は[収集運用](collection-operations.md)、2026年10月時点の代表記事・取得実績・候補フィードの調査は[過去の評価](archive/source-evaluation-2026-10.md)を参照。

## 現在の記事選定

設定の正本は[config/sources.yml](../config/sources.yml)、実装は[collect.py](../scripts/collect.py)・[selection.py](../scripts/selection.py)。基本基準は「読むとAI・AIコーディングツールについて新しい技術的知見が得られるか」。現在の7フィードのURL・選定方式は[生成一覧](source-inventory.md)で確認し、変更時は下の生成手順に従う。生成一覧の保存件数は記載期間の実績であり、常時更新ではない。

- **ニュース**: OpenAI・DeepMind・GitHub Changelogは`score`方式。タイトル・説明文・RSS等のカテゴリに設定の加減点を適用する。新モデル、提供開始、API・料金変更、技術検証等を優先し、導入事例・政策・教育等は原則低優先。ただし十分な技術信号があれば採用される。ChangelogはタイトルのAI関連必須語を通した後に採点する。組織の効果測定とAPI/SDK/CLI・ポリシーAPI・データ所在・API提供範囲の変更を区別する。
- **採用上限**: 現在は閾値2、1回・1ニュースフィード最大5件。上限超過の`over_limit`はseenに除外保存しないため、次回もフィードに残り公開7日以内なら再評価できる。取得・解析側の上限と採用上限は別。
- **リリース**: Claude Code・Codex・MCP仕様・Anthropic SDKは`release_notes`方式。ノートを新機能・変更・破壊的変更・修正・雑務等に機械分類し、修正・雑務だけなら除外。判定不能は見落としを避けて採用する。明示的な内部・CI・ドキュメント・サンプル作業や定型修正文を区別し、公開CLIフラグ/API引数の削除や具体的新機能を残す。未知の文章まで一律に除外しない。
- **集約・抜粋**: 同じ収集・フィードの採用リリースを1記事にまとめ、項目数`Notes`、破壊的変更→新機能→変更の優先順で最大3項目の`Highlight`（原文・バージョン付き）、集約時の個別`Release`リンクを付ける。全文・生成要約・翻訳は保存せず、判定不能なら抜粋しない。集約後カード数と元リリース数は異なる。
- **履歴と再評価**: 不採用は理由を`excluded`としてseenへ保存し、通常実行では復活させない。手動の[除外記事再評価](collection-operations.md#手動実行と除外記事の再評価)はフィードに残る対象だけで、採用済み記事の訂正ではない。

ログの通常項目は`URL`・`Source`・`Feed`・`Published`・`Retrieved`。リリースには上の`Notes`・`Highlight`・`Release`が加わる。説明文・ノート本文は選定中だけ扱い、全文は保存しない。公式配信や公開リポジトリであることだけで任意の転載を許可されたとは扱わない。過去に確認した利用条件の範囲は[2026年10月の候補調査](archive/source-evaluation-2026-10.md#追加入れ替え候補の調査)にあるが、現在の条件の保証ではない。

### 設定の入口

コードを変えずに[config/sources.yml](../config/sources.yml)で次を調整できる。詳細な例・制約は設定ファイル内のコメント、変更案の検証操作は[dry-run](selection-dry-run.md)を参照する。

| キー | 役割 |
| --- | --- |
| `categories` / `classify_order` | ログのカテゴリ・表示順・タイトル分類語と分類の優先順位 |
| `feeds` | 公式フィード（上限10）。`category`・`classify`・`select`（`all` / `score` / `release_notes`）・`require_keywords`・`title_prefix`・`exclude_title_patterns` |
| `max_age_days` | 公開日の対象範囲。現在7日。フィード解析後は新しい順に最大30エントリを扱うため、全履歴の取り込みは保証しない |
| `selection` | `min_score`・`max_new_per_feed`・`rules`。規則は`label`・`weight`・`in`（`title` / `summary` / `any` / `categories`）と`terms` / `patterns` |
| `brave.queries` / `brave.daily_limit` | 検索語の`id`・`kind: x\|web`・`category`・`q`・`search_lang`・`country`・`freshness`、日次上限。X系は`site:x.com`を含める |
| `quality` | Brave集計の根拠語・誇張語。記事の採用スコアとは別の品質観測 |

Braveの厳密な回数制御・保存制約・メトリクスは[収集運用](collection-operations.md#braveの利用制御と保存制約)に集約する。新フィードや検索語を追加する前に、合成入力で[dry-runと固定品質チェック](selection-dry-run.md)を行う。

## 7フィードの役割と対象外

すべて提供元の公式サイトか、提供元が管理するGitHubリポジトリ。公式であることと、個人の開発に有用であることは別に判断する。

| 情報源 | 主に拾うもの | 注意点 |
| --- | --- | --- |
| OpenAI News | GPT・ChatGPT・API・エージェントの発表 | 導入事例・政策等も多く配信される |
| Google DeepMind News | Gemini等のモデル・研究 | Gemini APIのSDK変更や料金改定の網羅的な通知元ではない |
| GitHub Changelog | Copilot、モデル廃止、API、開発支援 | 必須語を通っても、組織管理・効果測定の記事が混ざる |
| Claude Code Releases | CLI・IDE・実行環境の更新 | 修正だけのリリースも多い |
| OpenAI Codex Releases | Codex CLIの更新（プレリリース除外） | ChatGPT内のCodex等の更新は網羅しない |
| MCP Specification Releases | MCP仕様の改定 | 低頻度で、0件が続いても取得失敗を意味しない。SDK・個別サーバーは対象外 |
| Anthropic SDK Releases | Python SDKを通じたClaude APIの変更（プレリリース除外） | カテゴリはMCP固定だが、API一般の変更も含む |

他社・オープンウェイトモデルの一次発表、Cursor等の他IDE、各社のAgents SDK、MCP SDK・個別サーバー、価格表やレート上限の告知なしの変更は、直接追っていない。設定に製品名のキーワードがあっても、その情報源があることを意味しない。Braveは品質集計だけで、これらの不足を記事として補わない。

## 情報源・選定ルールを変えるとき

- 情報源は公式の7件を基本とし、上限は10件。追加は1件ずつ別のIssueで判断し、既存フィードとの重複、プレリリース・別パッケージのタグ、実フィードの取得可否を先に確認する。
- 配信元の利用条件は採用時に改めて確認する。公開フィードやOSSライセンスの存在だけで、本文の保存・翻訳・再配布が許されるとは判断しない。HTMLの無断収集を前提にしない。
- 変更案は[dry-runと固定品質チェック](selection-dry-run.md)で前後を比較する。採用上限や閾値を増やして通す、企業名・分野名だけで一律に加減点する、といった調整は避け、新API・モデル・廃止・料金の記事を落とさないことを優先する。
- リリースの種別は機械分類で、判定不能は「影響なし」を意味しない。破壊的変更の有無を断定する表示には使わない。
- 要約・翻訳・関連性判定などの外部AIは既定で呼ばない。採用する場合は需要・精度・費用・利用条件を別途評価し、生成文と公式の原文を区別して出典を残す。

## 既知の制約

- **GitHub Changelogの新旧ホスト**: 記事URLは2026-12-03の収集分から`github.blog`ではなく`blog.github.com`になった（フィードの設定URLは`github.blog`のまま）。この2ホストの`/changelog/YYYY-MM-DD-…`だけを同じ記事とみなし、採用・除外の履歴、再評価、下の生成一覧の除外URLの推定に使う。URLは配信されたまま保存し、書き換えない。対応前に両方のURLで保存された2記事（11/30公開分。12/1と12/3に収集）は、ログ・検索に重複したまま残っている。
- **同日のリリース順**: 公開日時を日本時間の日付にしてから並べるため、同じ日のリリースはフィード内の順序に従う。集約記事の見出し・代表リリースもその順序で決まる。
- **カテゴリは1記事に1つ**: `classify_order`で最初に一致したもの、またはフィードの固定値になる。製品・用途など複数の軸では分類しない。
- **話題の重複**: URLが違う同じ話題は統合しない（[収集運用](collection-operations.md#公式フィードの診断)）。

## 一覧と更新方法

[生成された情報源一覧](source-inventory.md) に、現行設定のURL・カテゴリ・選定方法・保存記事数・集約数・除外URL数をまとめた。数値を本書で二重管理せず、次で更新する。

```sh
python scripts/source_report.py --since 2026-10-18 --until 2026-10-24 > /tmp/source-inventory.md
# 成功後に内容を確認し、資料の期間・定性評価も見直してから反映
cp /tmp/source-inventory.md docs/source-inventory.md
```

仮想環境では `.venv/bin/python` を使う。コマンド自身は標準出力のみで通信せず、収集・Brave呼び出し・ログの再生成はしない。設定を変更すると一覧の行と選定方式も追従する。古い期間の実績を現行設定と比較する用途であり、過去時点の設定を復元する機能ではない。

集計は検索インデックスを入力にせず、正本のMarkdownログを既存のパーサーで読む。一覧の保存記事数は集約後のカード数で、個々のリリース数や採否候補数とは異なる。除外のFeed情報はseenにないため、同一ホスト（Changelogは新旧2ホスト）／GitHubリポジトリからの**推定**を明示し、曖昧なURLは未帰属にする。年齢・必須語・重複などで候補になる前に落ちた件数は復元できない。採用率・取得成功率の分母として使わない。
