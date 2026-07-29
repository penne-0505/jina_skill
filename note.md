# Jina MCP Search Skill — 知見メモ

## 現状の構成

- Hermes の MCP 経由で `mcp-remote` → `https://mcp.jina.ai/v1` に接続
- API キーは `~/.hermes/config.yaml` の `mcp_servers.jina-mcp-server.args` に平文で埋め込む
- `redact_secrets: false`（マスク表示だと実物かマスクか区別がつかず、キー欠損に気付けないため）
- 4ツール: `search_web`, `read_url`, `parallel_search_web`, `parallel_read_url`

## 使い方の知見

### 基本パイプライン: search_web → read_url

1. `search_web` で検索し、snippet を確認
2. snippet で概要が足りればそこで止まる
3. 深掘りが必要なページだけ `read_url`（または `parallel_read_url`）で全文取得

### snippet vs read_url の token 効率

| | search_web のみ（snippet） | + read_url（全文） |
|---|---|---|
| 取得文字数 | ~2,000 chars（10件） | ~9,000+ chars（2ページ） |
| 得られる情報 | 概要・キーワード・日付 | アーキテクチャ詳細・ベンチマーク数値・脚注 |
| 適切な場面 | 「何が起きたか」を把握 | 「どう実装されたか」「正確な数値」が必要 |

**結論**: まず snippet で概要を掴み、必要なページだけ `read_url` で絞って取得するのが token 効率が良い。`parallel_read_url` で複数ページ一気取得は便利だが、脚注や BibTeX の著者リストなど使わない情報も大量に流れてくるので、読むページを明確に絞ってから使うべき。

### 検索結果のノイズ

- YouTube や Reddit が混じる。ニュース記事として読みたい場合はノイズになりがち
- 同じ事件でも複数メディアで内容が被るため、snippet の段階で重複を除外すると良い

## スキーマの罠

### parallel_read_url の urls 引数

`urls` は文字列の配列ではなく、**オブジェクトの配列**:

```json
// ❌ 誤り
{"urls": ["https://example.com", "https://example.org"]}

// ✅ 正しい
{"urls": [{"url": "https://example.com"}, {"url": "https://example.org"}]}
```

各オブジェクトは `url`（必須）、`withAllLinks`（任意）、`withAllImages`（任意）を持つ。最大5件。

### search_web のパラメータ

- `query`: 文字列または文字列の配列（配列の場合は並列検索になる？要検証）
- `tbs`: 时间絞り込み。`qdr:h`（1時間）, `qdr:d`（1日）, `qdr:w`（1週間）, `qdr:m`（1ヶ月）, `qdr:y`（1年）
- `hl`: 言語コード（`ja`, `en`, `zh-cn` 等）
- `gl`: 国コード
- `location`: 地名
- `num`: 1-100（デフォルト30）

## 今後の検討事項

- [ ] `parallel_search_web` の使い所（複数クエリ同時投げの実用性検証）
- [ ] `read_url` で取得できないサイトがあるか（JavaScript 重視ページ等）
- [ ] `search_web` の `query` に配列を渡した場合の挙動
- [ ] Brave Search との比較（※実装上は Jina に統合済みなので比較不要とのこと）
- [ ] MCP 経由の context 圧迫度合いの測定