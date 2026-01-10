# discover-stocks 開発環境の準備
開発環境を準備する手順を書いていなかったので、用意しておく。

## 対象
* https://github.com/ogalush/discover-stocks
forked from [kita-develop/discover-stocks](https://github.com/kita-develop/discover-stocks)

## 環境
### 動作環境
2026.1.10時点の環境

|Key|Value|
|---|---|
|Platform|MS Azure AppService|
|Language|Python3|
|Framework|Streamlit|
|DataBase|SQLite3|

### 開発環境
手元の開発環境

|Key|Value|
|---|---|
|OS|macOS 26|
|Language|Python3.11|
|IDE|Visual Studio Code|

## セットアップ方法
### vscodeインストール
https://code.visualstudio.com/  
→ `Download for macOS` からダウンロードする。  
ダウンロードファイルを解凍後, `Visual Studio Code.app` を `アプリケーション` へ移動することでインストールが完了する。

### Plugin
以下のPluginを使用する。

|Key|Value|
|---|---|
|GitHub Actions|vscodeとgithubを連携させる|
|GitHub Repositories|同上|
|Python|使用言語|
|Python Environments|使用言語|
|SQLite|DataBase|
|Streamlit Runner|UIのフレームワーク|
|Azure Repos|Azureの開発をする時は必要|
|Docker|Azure AppServiceへ配布する時にDockerImageが要るためインストールする。(開発のみであれば不要)|
|Docker DX|同上|

### venv用意
開発用のPython環境を用意する。
```
% brew install python@3.11
% python3.11 --version
Python 3.11.14

% python3.11 -m venv .venv
% source .venv/bin/activate

% pip install --upgrade pip
% pip install -r https://raw.githubusercontent.com/kita-develop/discover-stocks/refs/heads/main/requirements.txt
```

## 使用方法
### ソース取得
既に個人リポジトリへforkしてあるので、自身のリポジトリでcheckoutする。
```
% git clone git@github.com:ogalush/discover-stocks.git
% mv -v discover-stocks discover-stocks_ブランチ名
```

### discover-stocks Develop読み込み
 `discover-stocks` へPullRequestする際に `develop` branch へPullRequestすることを求めらている。  
  `develop` から更新版を用意することで、gitのcommit履歴がズレる事がないのでそうする。
```
% cd discover-stocks_ブランチ名
% git remote add upstream https://github.com/kita-develop/discover-stocks.git
% git fetch upstream
```

### 開発用Branchの用意
 `upstream/develop` からBranchを分岐させる。
```
% git checkout upstream/develop
% git checkout -b feature-ブランチ名
% git branch -a
* feature-hoge
  main
  remotes/origin/HEAD -> origin/main
...
  remotes/origin/main
  remotes/upstream/HEAD -> upstream/main
  remotes/upstream/develop
...
  remotes/upstream/main
%
```

### venvをプロジェクト直下へ置く
> VS Code は「workspace 外の venv」を信用しない
という制約があるためvenvをコピーしておく.

```
% cp -Rv ~/Documents/github/.venv .
% ls -l .venv/bin/python3
----
lrwxr-xr-x  1 ogalush  staff  10  1月 11 01:28 .venv/bin/python3 -> python3.11
----
→ ファイルがあればOK.
```

### vscodeからvenv実行を選ぶ
```
% mkdir -v ~/Documents/github/discover-stocks_feature-hoge/.vscode                     
/Users/ogalush/Documents/github/discover-stocks_feature-hoge/.vscode

% echo '{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python3"
}' > ~/Documents/github/discover-stocks_feature-hoge/.vscode/settings.json
```

### 開発
ソースコードを書く。

### デバッグ方法
#### Treminalから起動させる方法
Streamlit拡張は、OSのPythonを起動してしまう。  
venvのPythonを起動する事ができないためTerminal経由で起動する。
```
% python -m streamlit run app.py
```
→ ブラウザが表示されるため、そこから確認する。  
  
#### ブラウザから起動させる方法
 `launch.json` 準備
```
% vim .vscode/settings.json 
{
  "python.defaultInterpreterPath": "${workspaceFolder}/.venv/bin/python3"
  "python.terminal.activateEnvironment": true
}

% vim .vscode/launch.json 
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Streamlit (venv)",
      "type": "python",
      "request": "launch",
      "module": "streamlit",
      "args": ["run", "app.py"],
      "console": "integratedTerminal"
    }
  ]
}
```
  
vscodeからの実行方法  
* [ファイル] → [フォルダを開く] → [discover-stocks_feature-hoge]を開く
* 左サイドバー [実行とデバッグ] → 画面上のDebugger [Streamlit (venv)] → 左側にある [▶︎] を押す  
→ ブラウザが起動する。


以上