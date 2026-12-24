---
sidebar_position: 2
---

# AI から使う（MCP）

[`@xrift/mcp`](https://github.com/WebXR-JP/xrift-mcp) は、Claude などの AI アシスタントから XRift を使えるようにする MCP サーバーです。ワールドやイベントを探したり、部屋を作ったりする操作を、ふだんの言葉で頼めます。

- 「今週人気のワールドを 3 つ教えて」
- 「いま人がいる部屋はある？」
- 「年末までのイベントを一覧にして」
- 「フレンドで誰かオンライン？」
- 「このワールドにフレンドだけの部屋を作って」
- 「アバターを切り替えて」

:::note
AI でワールドやアイテムを制作したい場合は、[AI エージェントでワールドを作る](/guides/ai-agents) をご覧ください。
:::

## 必要なもの

- XRift のアカウント
- Node.js 20 以上
- パソコンで動く、MCP に対応した AI アプリ（Claude Code、Claude Desktop など）

ブラウザ版やスマートフォン版の Claude では、まだ使えません。

## 1. API キーを作る

1. [XRift の設定画面](https://app.xrift.net/settings) を開き、「APIキー」の「新規作成」を押します
2. キー名を入力し、使いたい機能のスコープを選んで「作成」を押します
3. 表示されたキーをコピーします。キーが表示されるのは、この一度だけです

スコープは、[できること](#できること) の表から使うものだけを選んでください。

:::caution
API キーはパスワードと同じように扱ってください。人に見せたり、リポジトリに入れたりしないでください。
:::

## 2. AI アプリに登録する

次の例の `xrift_sk_xxx` は見本です。**自分の API キーに置き換えてから**使ってください。

### Claude Code

ターミナルで次のコマンドを実行します。

```bash
claude mcp add xrift --scope user --env XRIFT_API_KEY=xrift_sk_xxx -- npx -y @xrift/mcp
```

登録したあとに始めたセッションから使えます。

### Claude Desktop など

アプリの MCP の設定ファイルに、次の内容を追加します。Claude Desktop では `claude_desktop_config.json` です。保存したら、アプリを再起動してください。

```json
{
  "mcpServers": {
    "xrift": {
      "command": "npx",
      "args": ["-y", "@xrift/mcp"],
      "env": { "XRIFT_API_KEY": "xrift_sk_xxx" }
    }
  }
}
```

## 3. 頼んでみる

「XRift で今週人気のワールドを 3 つ教えて」と頼んでみてください。ワールドの名前とリンクが返ってくれば、準備は完了です（`read:worlds` スコープが必要です）。

## できること

| できること | スコープ | ツール |
|---|---|---|
| ワールドを探す | `read:worlds` | `search_worlds` / `list_popular_worlds` / `get_world` |
| 開いている部屋を見る | `read:instances` | `list_instances` / `get_instance` |
| 部屋を作る | `write:instances` | `create_instance` |
| イベントを見る | `read:events` | `list_events` / `get_event` |
| オンラインのフレンドを見る | `read:friends` | `list_online_friends` |
| ユーザーを探す | `read:users` | `search_users` |
| アイテムを探す | `read:marketplace` | `search_items` |
| 自分のアバターを見る | `read:avatars` | `list_my_avatars` |
| 自分のアバターを切り替える | `write:avatars` | `switch_avatar` |

XRift の内容を変えるのは、部屋を作る操作とアバターを切り替える操作だけです。

:::caution
`read:friends` を付けると、フレンドがいまどこにいるかも AI に渡ります。
:::

### 部屋を作るとき

- 作った部屋のオーナーは、API キーの持ち主になります
- 公開範囲は、公開・プライベート・フレンドのみから選べます
- 名前、定員、ゲストを入れるかどうかも指定できます
- 誰も入らないまま数分たつと、部屋は消えます
- 作れるのは 10 分間に 10 回までです

## うまくいかないとき

| 表示や症状 | 確かめること |
|---|---|
| `Invalid API key` | キーが見本の `xrift_sk_xxx` のままになっていないか、途中で切れていないか |
| `Insufficient scope` | 表示されたスコープがキーに付いているか。付いていなければ、付けたキーを新しく作る |
| XRift のツールが出てこない | 登録したあとに、新しいセッションを始めたか、アプリを再起動したか |

Claude Code でキーを入れ替えるときは、次のコマンドで登録を消してから、もう一度登録します。

```bash
claude mcp remove xrift --scope user
```

## 関連リンク

- [Public API v1](/public-api/v1) — この MCP サーバーが使っている API の仕様
- [xrift-mcp（GitHub）](https://github.com/WebXR-JP/xrift-mcp) — ソースコード
