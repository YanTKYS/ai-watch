# 選定ルール変更の比較記録（2026-10-24）

> **過去の技術評価。** `docs/selection-dry-run.md` にあった変更前後の比較を、内容を変えずに分離した（[移動前の全文](https://github.com/YanTKYS/ai-watch/blob/11eb289ad7dbd21e793b8d2b403a1c531e25ff39/docs/selection-dry-run.md)）。F17はリリース分類（第1段階、[#18](https://github.com/YanTKYS/ai-watch/pull/18)）とニュース選定（第2段階、[#20](https://github.com/YanTKYS/ai-watch/pull/20)）の改善、F18は期待値評価の導入（[#16](https://github.com/YanTKYS/ai-watch/pull/16)）。「今回」「次節」は当時の文書での表現。現行の手順と基準結果は[選定ルールのdry-run](../selection-dry-run.md)を参照。

## F17第1段階の変更前後と適用範囲

| セット | 変更前（F18時点） | 変更後 | 記事単位の改善 / 悪化 / 未変化 / 保留 |
| --- | --- | --- | --- |
| 調整用 | 一致6・不一致4・pending7 | 一致9・不一致1・pending7 | 3 / 0 / 7 / 7 |
| 検証用 | 一致9・不一致2・pending0 | 一致11・不一致0・pending0 | 2 / 0 / 9 / 0 |

変更はリリース項目の分類だけ。明示されたinternal/CI/docs/examples等の作業スコープ・対象、雑務の見出しを考慮し、`remove`一般を除外しない。Conventionalの `!` や明示的なBREAKING CHANGEを尊重し、雑務見出しでも公開CLIフラグ/API引数の削除は残す。既知の定型修正文だけをfixとし、未知の記述は従来どおりother/unknownで採用する。見出しだけの定型修正文は1項目と扱い、具体的な項目が続く場合は二重計上しない。強調・inline codeのMarkdown記号は分類時だけ外し、抜粋テキストを書き換えない。

調整用の定型修正文・CI削除・examples修正の3例は、期待する採否・件数を変えず `required` へ昇格した。定型修正文は実際の [Claude Code v2.1.303](https://github.com/anthropics/claude-code/releases/tag/v2.1.303)、作業文脈は [Anthropic SDK v2.3.0](https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.3.0) でも確認し、公開フラグ削除は [Claude Code v2.1.300](https://github.com/anthropics/claude-code/releases/tag/v2.1.300) と対照した。短い抜粋と別表現の単体テスト、通常収集→集約→検索インデックスまでの統合テストで再発を保護する。検証用JSONは本文・期待値・requiredを含めて未変更で、分類器の修正後に回帰確認した。

第1段階の変更は今後の通常収集とdry-runで共通に使われる。既存のMarkdown正本・seen・インデックスの一括修正や再収集は行わない。既存の不採用履歴は自動で再評価されない。作業スコープ・言い回しに基づく機械分類なので、すべての利用者影響を理解できるとは主張しない。第1段階ではニューススコアを変更せず、第2段階の変更は次節のとおり。情報源・未知のリリース内容の採用方針は維持する。

## F17第2段階の判断保留・運用への影響

Terminal X、生物学のagents活用、OpenAI models on Google Cloud、low-resource programming languages、地域アクセス変更の5例はexpected:nullを維持した。今回も公式ニュース3フィードの取得がプロキシCONNECT 403で、実タイトル・説明文を追加確認できなかった。投資・研究の一括除外や、特定クラウド名だけでの加点は行わない。地域アクセス例は加点で採用に動いたが、正解が確定したとは集計しない。

追加例では、具体的な推論APIのクラウド提供、APIエンドポイントが追加される地域アクセス、Copilot data residency、モデル廃止・料金・制限、技術的な活用事例と再現可能な研究評価を保護する。単にクラウド名・言語名・地域があるだけの元の未確定例と区別する。APIの語による報告記事の減点除外も機械的な手掛かりで、すべてのAPI記事が有用だと保証するものではない。

今後の収集では、Changelogの新たな不採用はadoption_reporting等の理由とfirst_seenをseenへ残すため、再実行で自動復活しない。過去のseen・記事はそのままで、除外再評価は必要な場合だけ明示的に行う。上限超過は従来どおり履歴へ除外保存せず、次回の候補に残す。通常収集の統合テストで、重要5記事の保存、管理記事の除外履歴、既存履歴の保持、7件中5件→次回残り2件の採用を確認する。

今後も調整用で比較し、既存検証用は固定したまま最後の回帰確認に使う。公開された小規模合成例は統計的な代表標本ではなく、件数をニュース全体の精度・採用率とは呼ばない。検証例を見て調整した場合はその事実を明記し、新しい未調整例を加える。

## 再現できる比較例（F17第2段階）

同じ現在の分類器・固定日付・フィクスチャで、変更前の設定と今回のニュース設定を比較する。過去の記事や履歴は書き換えない。

```sh
# 第2段階の変更前の設定を一時ファイルへ取り出す（Git履歴が必要）
git show 839e171:config/sources.yml > /tmp/ai-watch-before-news.yml
python scripts/collect.py --dry-run --evaluate --reconsider-excluded \
  --config /tmp/ai-watch-before-news.yml --compare-config config/sources.yml
python scripts/collect.py --dry-run --check-quality --reconsider-excluded \
  --config /tmp/ai-watch-before-news.yml --compare-config config/sources.yml \
  --fixtures tests/fixtures/selection-validation.json
python scripts/collect.py --dry-run --check-quality --reconsider-excluded \
  --config /tmp/ai-watch-before-news.yml --compare-config config/sources.yml \
  --fixtures tests/fixtures/selection-news-validation.json
```

採用した変更はGitHub Changelogのscore化と2規則だけ。`adoption_reporting` は組織のimpact/adoption/usageのダッシュボード・分析・ROI等を限定的に減点し、タイトルにAPI/SDK/CLI（複数形を含む）がある場合は適用しない。`developer_operations` はポリシーAPI・データ所在・地域エンドポイント・明示的なAPIアクセス拡大を加点し、政治・地域関連の減点だけで利用条件の技術更新が落ちることを防ぐ。閾値2・各規則の既存重み・1フィード最大5件は変えない。

score化だけの候補では、新ニュース境界例が一致8/不一致5のままで、policy APIやデータ所在が政治/地域語で落ちたため採用しなかった。投資家・生物分野等の語を追加して一括減点する案、Google Cloudやprogramming languagesを含むだけで加点する案、policy系の減点を一律に緩める案も採用しない。

| 評価セット | 変更前 → 変更後の一致/不一致 | 改善 / 悪化 / 未変化 / 保留 |
| --- | --- | --- |
| 既存調整用（確定10、保留7） | 9/1 → 10/0 | 1 / 0 / 9 / 7 |
| 既存検証用（確定11） | 11/0 → 11/0 | 0 / 0 / 11 / 0 |
| 追加ニュース境界例（確定13） | 8/5 → 13/0 | 5 / 0 / 8 / 0 |

既存調整用の採用・除外・集約後カード数は両設定とも9・6・9。ただし内訳は変わり、dashboardを除外し、未確定の地域アクセス例が採用側に動く。件数が同じことを無変更・品質同等の証拠にはしない。

追加ニュース例は規則比較前に採否・根拠を記述し、本文・期待値を変更せず比較した。管理レポート2件が採用枠を占めて重要記事2件が上限超過になる例も含み、変更後は管理記事を除外して重要5件を採用する。上限を増やして解消したわけではない。追加例は今回のリスクに合わせて作った公開の合成例で、未知データへの一般化の証拠ではない。
