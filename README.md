# 製品のサポート終了日（EOL）と CVE の MCP サーバー（it-navi EOLチェッカー）

AI アシスタントから、OS・言語・データベース・ミドルウェアなどのサポート終了日（EOL）と、製品に関係する CVE を検索できる、読み取り専用のリモート MCP サーバーです。利用には、EOLチェッカーの PRO か、組織の契約が必要です。

[English](#english)

このリポジトリには、接続の設定例と使い方を置いています。サーバーのソースコードは含みません。

## できること

- 「PostgreSQL 14 のサポートはいつ終了しますか」
- 「90日以内に期限を迎える OS を教えてください」
- 「最近、サポート期限が変わった製品はありますか」
- 「Ubuntu に関係する深刻な CVE を一覧にしてください」

## 始め方

1. [EOLチェッカーに会員登録](https://eolmanager.it-navi.com/login/)（無料）をして、ログインします。PRO か組織の契約がない場合は、[プラン](https://eolmanager.it-navi.com/upgrade/)から申し込みます。
2. [アカウントのページ](https://eolmanager.it-navi.com/account/#mcp)の「MCP サーバ」で、API キーを発行します。キーは、発行した直後の1回だけ表示します。
3. 利用する AI アシスタントに、接続先と API キーを設定します。

| 項目 | 値 |
|---|---|
| 接続先 | `https://mcp.it-navi.com/eol` |
| 通信方式 | Streamable HTTP |
| 認証 | `Authorization: Bearer <API キー>` |
| 対応する MCP の仕様 | 2025-06-18・2025-03-26・2024-11-05 |

リクエストのヘッダー（Authorization）を設定できる MCP クライアントで利用できます。OAuth だけに対応するクライアントでは利用できません。

### Claude Code

```bash
claude mcp add --transport http it-navi-eol https://mcp.it-navi.com/eol --header "Authorization: Bearer <API キー>"
```

### 設定ファイル（.mcp.json）

[examples/mcp.json](examples/mcp.json) を、プロジェクトに `.mcp.json` という名前で置きます。API キーは環境変数 `IT_NAVI_API_KEY` から読み込むため、ファイルを共有してもキーは漏れません。

```json
{
  "mcpServers": {
    "it-navi-eol": {
      "type": "http",
      "url": "https://mcp.it-navi.com/eol",
      "headers": {
        "Authorization": "Bearer ${IT_NAVI_API_KEY}"
      }
    }
  }
}
```

API キーを、リポジトリや Issue に書き込まないでください。

## ツールの一覧

| ツール | 利用できる人 | 内容 |
|---|---|---|
| `eol_search_products` | PRO・組織 | 製品の検索と、製品ごとの次の期限 |
| `eol_get_product` | PRO・組織 | 1つの製品の、バージョンごとのサポート期限 |
| `eol_upcoming_deadlines` | PRO・組織 | 指定した日数以内に期限を迎える製品 |
| `eol_recent_changes` | PRO・組織 | 期限や最新バージョンの変更履歴 |
| `cve_for_product` | PRO・組織 | 製品に関係する CVE（直近120日） |
| `cve_get` | PRO・組織 | CVE の番号からの検索 |
| `my_watchlist` | PRO | 自分のウォッチと、それぞれの次の期限 |
| `org_watchlist` | 組織 | 参加している組織のウォッチと、それぞれの次の期限 |

すべてのツールは、データの読み取りだけを行います。

## 料金と回数

- PRO か、契約が有効な組織に参加している会員が、回数の制限なく利用できます。PRO の7日間お試しの期間中も利用できます。
- 料金は [EOLチェッカーのプラン](https://eolmanager.it-navi.com/upgrade/)に記載しています。

## データの取得元

- サポート期限: [endoflife.date](https://endoflife.date/) と、提供元の公式ページ
- CVE: NVD と、CISA の KEV カタログ（直近120日）

値の取得と反映に、生成 AI は使っていません。

## 関連する MCP サーバー

- [it-navi-mcp](https://github.com/it-navi-jp/it-navi-mcp): SaaS・クラウドの障害情報（`https://mcp.it-navi.com/mcp`。無料）

API キーは共通です。両方を利用するときは、2つとも設定します。

## 関連するページ

- [EOLチェッカーの MCP サーバの使い方](https://eolmanager.it-navi.com/mcp/)
- [サポート終了日の一覧](https://eolmanager.it-navi.com/products/)（閲覧は無料）
- [利用規約](https://eolmanager.it-navi.com/terms/)・[プライバシーポリシー](https://eolmanager.it-navi.com/privacy/)

ご質問や不具合の報告は、このリポジトリの Issue か contact@it-navi.com までお寄せください。

## English

A read-only remote MCP server for IT product end-of-life dates and related CVEs. Requires the EOLチェッカー PRO plan or an organization contract. This repository contains setup examples only, not the server source code.

- **Endpoint**: `https://mcp.it-navi.com/eol` (Streamable HTTP)
- **Authentication**: send `Authorization: Bearer <API key>`. Create a free account, then issue a key on the [account page](https://eolmanager.it-navi.com/account/#mcp). OAuth is not supported.
- **Tools**: product search, support dates per version, upcoming deadlines, change history, CVEs, and your watchlist
- **Price**: PRO plan or organization contract, no daily call limit
- **Dates**: YYYY-MM-DD (JST)
- **MCP protocol versions**: 2025-06-18, 2025-03-26, 2024-11-05
- **Language**: tool descriptions and most text values are in Japanese.
- **Support**: open an issue or email contact@it-navi.com
