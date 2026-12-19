# Yahoo Finance MCP Serverを利用する
# 概要
LLMで株価や出来高を取得しやすくするために、Yahoo Finance MCP Serverを利用する。  

# 構成
非公式ツール [Yahoo Finance MCP Server](https://github.com/Alex2Yang97/yahoo-finance-mcp.git) を利用する。  
MCP Client から ローカル MCP Server と、yfinanceライブラリを介して、Yahoo Finance の株価を取得するというもの。  

# 手順
## uvコマンド取得
uvコマンドは、MCP Serverを入れた際に自動的に環境を整えてくれるツール。

* Mac: Terminalを開く
```
% curl -LsSf https://astral.sh/uv/install.sh | sh
----
installing to /Users/(ユーザ名)/.local/bin
  uv
  uvx
everything's installed!
----
→ 「everything's installed!」と表示されること.

Terminal画面を閉じる
```

* Windows: Pwershellを開く
```
$ powershell -ExecutionPolicy Bypass -c "irm https://astral.sh/uv/install.ps1 | iex"
→ 「everything's installed!」と表示されればOK.

PowerShellを閉じる。
```

## LLMへの設定
### ChatGPTの場合
* MCP 設定  
[設定] → [プラグイン] → [MCP サーバを追加する]
```
名前: yahoo-finance-mcp-server
起動コマンド: /Users/(ユーザ名)/.local/bin/uvx
引数: --python
引数: 3.15
引数: yahoo-finance-mcp-server
```
* ChatGPT 再起動  
CHatGPTを終了 → 起動させる。

### Claude の場合
* Claudeへの設定  
「設定」→「デスクトップアプリ」→「拡張機能」を開く。  
「ローカル MCP サーバー」→「設定を編集」→「claude_desktop_config.json」を開く。  
以下を追記
```
  "mcpServers": {
    "yahoo-finance-mcp-server": {
      "command": "/Users/(ユーザ名)/.local/bin/uvx",
      "args": [
        "--python",
        "3.15",
        "yahoo-finance-mcp-server"
      ]
    }
  },
```
* Claude Desktopアプリを再起動  
アプリを終了 → 起動させる。  
* 反映確認  
「設定」→「Plugin」を表示。  
「yahoo-finance-mcp-server」が「有効」と表示されればOK。  

## テスト投稿
ChatGPTアプリの場合は「Codex」へ切り替えて使用する。

```
Q: yahoo-finance-mcp-server を用いて、 285A キオクシアの直近5営業日の株価と出来高を教えてください。
A: 実行例  
* ChatGPT
----
作業時間: 13s

Yahoo Finance MCP の取得結果です。株価は終値、出来高は株数です。
日付	終値	出来高
2026/12/14	8,820円	113,105,800株
2026/12/15	8,702円	131,959,800株
2026/12/16	8,752円	157,784,800株
2026/12/17	9,690円	175,465,700株
2026/12/18	9,623円	165,043,000株
取得銘柄コードは 285A.T です。
----

* Claude
----
キオクシアホールディングス(285A)の直近5営業日の株価と出来高です。単位は円と株で、日付は日本時間です。

日付	始値	高値	安値	終値	前日比(終値)	出来高
12/14(月)	8,850	8,968	8,555	8,820	-	113,105,800
12/15(火)	8,810	9,154	8,525	8,702	-118(-1.34%)	131,959,800
12/16(水)	8,415	8,994	8,163	8,752	+50(+0.57%)	157,784,800
12/17(木)	9,190	9,799	9,033	9,690	+938(+10.72%)	175,465,700
12/18(金)	9,500	9,798	9,310	9,623	-67(-0.69%)	165,043,000
終値は週初の8,820円から週末の9,623円まで、5日間で約+9.1%上昇しています。
12/17(水)に約+10.7%の大幅上昇があり、出来高もこの週のピーク(約1.75億株)でした。
出来高は週を通じて1億株超と多く、売買は活発です。
日中の値幅が大きく、たとえば12/16は8,163〜9,799円のレンジでした。

12/14(月)の前日比は、前週末の終値が今回の取得範囲に含まれないため算出していません。この回答は株価データの紹介であり、投資判断を促すものではありません。
----
```

以上