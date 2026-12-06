# Chatwork MCP Serverを利用する
# 概要
Chatworkの書き込み量が増えてきたため、人の目でChatworkの投稿を追いかけるのが難しくなってきた。  
MCP Server を利用して必要な情報をSummaryで取得できるようにする。


# 構成
Chatwork公式 [chatwork-mcp-server](https://github.com/chatwork/chatwork-mcp-server) を利用する。  
  
MCP Client (ChatGPT Codex, Claude code etc...) から、ローカルのMCP Serverを介してChatworkのチャットを取得する構成。  
認証認可はChatworkに依存するため、自身の持っているChatworkの権限の範囲で利用可能。  
```
[Mac] → [MCP Client(ChatGPT codex等)] → (Chatwork API Token) → [Chatwork 認証] → [Chatworkチャットルーム]
```

# 手順
## API Token取得
[Chatwork → API → APIトークン](https://www.chatwork.com/service/packages/chatwork/subpackages/api/token.php)から、API Tokenを取得する。  
※ APIトークンは第三者に開示しないよう、取り扱いに注意して管理すること。  
※ APIトークンはチャットなどへ貼らないでください。  
漏れた場合、ご自身としてなりすまし投稿されてしまうリスクがあるためです。
  
参考:  
* [Chatwork: APIトークンを発行する](https://help.chatwork.com/hc/ja/articles/115000172402-API%E3%83%88%E3%83%BC%E3%82%AF%E3%83%B3%E3%82%92%E7%99%BA%E8%A1%8C%E3%81%99%E3%82%8B)
* [Chatwork APIへようこそ!](https://developer.chatwork.com/docs/getting-started)

## MCP Clientの設定
各々のMCP Clientに合わせた設定を行う。
### Claude Desktop, code の場合
[chatwork-mcp-server](https://github.com/chatwork/chatwork-mcp-server)  
→ 「セットアップ」→  「Claude Desktop」 or 「Claude Code」 を参照。  

2026.12.7 追記  
Claude Desktop (Mac版)では以下で出来ました。  
#### 設定を開く
「設定」 → 「デスクトップアプリ」→「拡張機能」→「ローカル MCP サーバー」を開く。  
「設定を編集」から「claude_desktop_config.json」を開く。

#### 設定の編集
既存の設定が開かれるため、 `mcpServers` セクションを追記する。
```
{
  "preferences": {
    (既存の内容。ここは変更しない)
  },
  "mcpServers": {
    "chatwork": {
      "command": "npx",
      "args": ["@chatwork/mcp-server"],
      "env": {"CHATWORK_API_TOKEN": "API token文字列"}
    }
  }
...(略)...
}
```

#### 設定の反映
Claude アプリを終了させ、その後起動させる。


#### 設定の反映確認
「設定」→「デスクトップアプリ」→「拡張機能」→「ローカル MCP サーバー」を開く。  
→ `chatwork` が表示されていることを確認する。  

以下の表示であればOK。

|項目|値|
|---|---|
|Chatwork|実行中|
|コマンド|npx|
|引数|@chatwork/mcp-server|
|詳細オプション: 環境変数| `CHATWORK_API_TOKEN=API Token文字列` |


### ChatGPT codex アプリケーション 場合
1. ChatGPT アプリ → 「設定」 → 「プラグイン」を開く
2. 「プラグイン」 → 「追加」 → 「MCP サーバを追加」を開く
3. 以下の項目を入力する

|項目|値|
|---|---|
| 名前 | Chatwork MCP Server |
| タイプ | STDIO |
| 起動用コマンド | npx |
| 引数 | `-y` <br> `@chatwork/mcp-server` |
| 環境変数 | キー: `CHATWORK_API_TOKEN` <br> 値: APIトークンの値 |

4. 保存する
「プラグイン」メニューに「chatwork_mcp_server」の項目があればOK。

5. ChatGPT アプリを再起動する。  
MCP Server の情報をアプリで読み込むため、アプリを終了・開始する。

### ChatGPT codex CLI の場合
#### codexインストール
```
% brew install --cask codex
※ homebrew が入っている事が前提.
```
#### codex設定
```
% vim ~/.codex/config.toml
----
[mcp_servers.chatwork]
command = "npx"
args = ["-y", "@chatwork/mcp-server"]

[mcp_servers.chatwork.env]
CHATWORK_API_TOKEN = "YOUR_CHATWORK_API_TOKEN"
----
```

#### codex 確認
```
% codex
> /mcp
→ MCP 一覧にChatwork一覧が表示されていること.
----
/mcp
🔌  MCP Tools
  • chatwork: connected (31 tools) ・・・ ★ これ。
  • codex_app (environment local): disabled (0 tools)
  • codex_apps: connected (28 tools)
  • codex_tui: connected (13 tools)
  • computer-use: disabled (0 tools)
  • cua_repl (environment local): connected (3 tools)
  • node_repl: connected (4 tools)
----
```

## Chatwork から情報を取得する。
1. チャットルーム一覧を取得する
最初の例としてチャットルーム一覧を取得する。
```
Q: chatwork_mcp_server から入室中のページ一覧を取得して
A: Chatwork から、入室中のルーム一覧を取得しました。全 28件 です。
- トレーダーズコミュニティ（CLEAR TRADE全体チャット）
- マイチャット
...(略)...
```

2. その日のサマリを取得する
本来やりたい会話のまとめを取得する。
```
Q: 2026.12.6 の 「日常会話｜CLEAR TRADE」チャンネルではどんな事が話されているかサマリを教えて。
A: 
----
2026年12月6日の「日常会話｜CLEAR TRADE」では、取得できた投稿は5件でした。主な話題は次のとおりです。
- **モンティ・ホール問題と投資の考え方**：直感と確率のずれを話題に、予測や思い込みを控えてチャートを観察すること、期待値を考えることについてやりとりしていました。
- **動画の共有で息抜き**：笑える動画が紹介されました。キオクシアの値動きに翻弄されている、という投稿者も関連動画を共有していました。
- **日常の雑談**：自分の思い込みやネガティブな想像について、相場より世間のほうがわかりにくい、という話がありました。
----
```

以上