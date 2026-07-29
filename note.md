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

- `query`: 文字列または**文字列の配列**。配列を渡すと `parallel_search_web` と同じ並列検索が内部で実行される（公式ドキュメント明記）。モデルによって singleton + 配列か parallel_* か好みが分かれるが、どちらでも機能する。
- `tbs`: 时间絞り込み。`qdr:h`（1時間）, `qdr:d`（1日）, `qdr:w`（1週間）, `qdr:m`（1ヶ月）, `qdr:y`（1年）
- `hl`: 言語コード（`ja`, `en`, `zh-cn` 等）
- `gl`: 国コード
- `location`: 地名
- `num`: 1-100（デフォルト10）。**上限であり、指定件数の返却は保証されない**（公式: "Results are not guaranteed to have the number of results specified in num"）。`num` を上げるとレイテンシ増加・specialized result types（ニュースボックス等）の除外が起きる可能性あり。

### parallel_search_web のパラメータ

- `searches`: オブジェクト配列（最大5件）。各オブジェクトは `query`（必須）, `num`, `tbs`, `hl`, `gl`, `location` を個別に指定可能。
- 各検索は独立して実行され、結果が `query:` ラベルで区切られて返る。

## 公式仕様の知見（jina.ai/api-dashboard/llm-serp + GitHub jina-ai/MCP より）

### num パラメータの保証

`num` は最大件数の**上限**。指定した件数が返ることは保証されない。実際の観測:
- `num: 10` → 7〜11件とばらつく
- `num: 5` → 1件しか返らないこともある（該当結果が少ない場合）

### singleton ツールの配列対応

`search_web`, `read_url` 等の singleton ツールは `query` / `url` に**配列を渡せる**。配列を渡すと内部で並列実行され、`parallel_*` ツールと同じ挙動になる。用途に応じてどちらでも使える。

### Jina MCP の全ツール（19種）と tool filtering

Jina MCP は全体で19ツール。URL クエリパラメータで server-side filtering が可能:
- `include_tools=read_url,search_web,parallel_read_url,parallel_search_web`（現在の構成）
- 除外されたツールは MCP クライアントに登録されず、トークンを消費しない
- `include_tags` / `exclude_tags` でタグ単位のフィルタリングも可能（`search`, `parallel`, `read`, `utility`, `rerank`）
- 現在4ツールだけ有効なので、context 圧迫は最小限に抑えられている

### 25k token 制限

Claude Code, Claude Desktop, Cursor は MCP ツール応答に 25k token の固定制限を課す。これらのクライアントでは `read_url` / `parallel_read_url` で大型ページを取得すると比例_truncation が発生する。Hermes が該当するかは未確認。OpenAI Codex は `tool_output_token_limit` で設定可能。

## parallel_search_web のユースケース検証

### ユースケースA: 多言語比較（Steam Machine で検証）

同じ話題を `hl: ja` / `hl: en` / `hl: zh-cn` で同時検索。結果:

| 項目 | 日本語 | 英語 | 中国語 |
|---|---|---|---|
| メディアの中心 | 国内ゲームメディア | 欧米大手（IGN等） | 台湾・香港メディア |
| ローカル価格 | 189,980円 | $1,049 | 8,180 HKD |
| 公式ストア | ヒットせず | 上位ヒット | 上位ヒット |
| レビュー | まとめ記事 | IGN本格レビュー | なし |
| トーン | 中立〜好意的 | 中立（レビュー中心） | **批判的** |

**所感:**
- 言語ごとに情報源・トーン・ローカル文脈が明確に異なる。3回の `search_web` を順に呼ぶより往復コストが1/3
- 多言語比較は `parallel_search_web` の最適ユースケースの一つ
- `num` の件数が言語ごとにばらつく（日本語8件、英語7件、中国語11件）のは仕様（上限保証なし）

### ユースケースB: 多角的リサーチ（Steam Machine で検証）

1つのプロダクトを「スペック」「レビュー」「価格・販売」の3角度で同時検索。結果:
- スペック角度: CPU/GPU/RAM の詳細、RX 7600M 相当、Gigazine や Gamers Nexus のベンチマーク
- レビュー角度: Automaton「ザ・アベレージ・スペック・マシン」、Reddit で賛否両論、静音性と SteamOS は高評価
- 価格・販売角度: 189,980円〜、KOMODO STATION 販売、発売後即完売→7月17日再入荷

**A（多言語比較）との違い:**

| | A: 多言語比較 | B: 多角的リサーチ |
|---|---|---|
| クエリの独立性 | 完全に独立（別言語・別情報源） | 同じ話題の別側面（情報源が被る） |
| 結果の重複 | ほぼなし | **あり**（automaton 記事がスペック・レビュー両方にヒット） |
| 並列の恩恵 | 大きい（3言語圏を1往復で） | 中程度（往復削減はあるが内容が被る） |

**所感:**
- 切り口が明確に異なればそれぞれ独立した情報が手に入り有用
- ただしAほどの「並列ならではの相乗効果」は弱い。同じ情報源が複数クエリにまたがってヒットする
- snippet レベルなら重複を眺めて除外できるので実害は少ないが、`read_url` に回す前に重複除外のステップを挟むべき
- `search_web` を3回呼ぶのと結果の質は大差なく、往復コスト削減が主なメリット。3つの側面を横並びで把握する目的には適している

### ユースケースC: 時系列比較（tbs パラメータの検証）

同じクエリで `tbs` を `qdr:d`（1日）/ `qdr:w`（1週間）/ `qdr:m`（1ヶ月）に変えて同時検索。

**結果: 機能していない。** 以下の問題を確認:

1. **`parallel_search_web` で結果が統合される**: 3つの異なる `tbs` を指定しても、`query:` ラベルが1つしか返らず、3つの時間枠の区別ができない
2. **`parallel_search_web` で `num` も無視される**: `num: 3` を指定しても10件近く返る
3. **`search_web`（singleton）でも `tbs` が効いていない可能性**: `qdr:y`（1年）を指定しても直近1ヶ月以内の結果しか返らない。1年前の結果が1件も含まれない

**考察:**
- `tbs` は Google 検索の URL パラメータを Jina API が通す仕組みだが、MCP 経由では正しく伝わっていない可能性
- または Jina API 側で `tbs` をサポートしていない / MCP ラッパーでドロップしている可能性
- 先述の熊本地震検索（`qdr:w`）で直近1週間の結果が返ったのは、話題自体が直近だったため偶然一致しただけと判断できる

**結論: `tbs` パラメータは `search_web` / `parallel_search_web` ともに信頼性がない。** 時間絞り込みが必要な場合は、クエリ文字列に日付や期間を直接含める（例: `"2026年7月"`, "最近" 等）べきで、`tbs` には頼らない方がよい。

## 今後の検討事項

- [x] `parallel_search_web` の使い所（複数クエリ同時投げの実用性検証）→ 多言語比較で有効性確認
- [x] `search_web` の `query` に配列を渡した場合の挙動 → 公式ドキュメントで並列実行と確認
- [ ] `read_url` で取得できないサイトがあるか（JavaScript 重視ページ等）
- [x] MCP 経由の context 圧迫度合い → tool filtering で4ツールだけ有効化済み、19ツール中最小構成
- [ ] 25k token 制限が Hermes に適用されるか確認
- [ ] ユースケースB（多角的リサーチ）, C（時系列比較）, D（異なる国の視点）の検証
- [x] ユースケースB（多角的リサーチ）→ 同じ話題の別側面は有用だがAほどの相乗効果なし
- [x] ユースケースC（時系列比較）→ `tbs` が機能していない。クエリ文字列で日付を直接指定すべき