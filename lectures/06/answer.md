# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：

  MCP 版（`app.mcp_agent`）では `glossary_search_glossary` が1個表示された。比較用の `app.agent` では `search_materials` と `make_quiz` の2個が表示された。

- STEP 2 の [tool call]：

  ```text
  [tool call]   glossary_search_glossary({'query': '3レベル'})
  ```

- STEP 3 の [tool call]：

  ```text
  [tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
  ```

- STEP 4 の [tool call]：

  ```text
  [tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  [tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning S3 bucket Amazon Simple Storage Service'})
  ```

- 気づき・疑問：

  STEP 3 で fetch を追加すると、モデルに見えるツールは1個から2個に増え、STEP 4 で AWS に接続すると7個になった。特に印象に残ったのは、S3 の質問に対し、モデルが日本語で検索したあと、英語に言い換えて同じツールをもう一度呼んだ点だ。2回目の検索結果には S3 FAQ の「What is Versioning?」が含まれ、モデル応答は合計3回だった。


## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展

  **選択したレベルは「発展」。**

- やったこと：

  VS Code の Copilot で MCP サーバーを登録する方法を公式ドキュメントで調べ、演習の用語集サーバーと AWS Knowledge サーバーを例に、設定方法を比較した。

- 結果：

  | 比較項目 | 第6回のエージェント | VS Code（Copilot） |
  |---|---|---|
  | 設定場所 | `app/mcp_servers.json` の `mcpServers` に書く。 | ワークスペースのルートに置く `.mcp.json`、またはユーザー設定の `~/.copilot/mcp-config.json` に書く。どちらも最上位のキーは `mcpServers`。`COPILOT_HOME` を指定した場合はその配下にユーザー設定を置く。 |
  | コマンドで起動 | 用語集は `command` に `uv`、`args` に `["run", "python", "-m", "app.mcp_server"]` を指定する。 | 公式例は `type` に `stdio` を指定する。起動コマンドと引数を書くキーは演習と同じ `command` と `args`。 |
  | URL で接続 | AWS は `url` に `https://knowledge-mcp.global.api.aws` を指定する。エージェントは `url` の有無で接続方法を選ぶ。 | 公式例は `type` に `http`、`url` に接続先を指定する。 |
  | 有効になる範囲 | このファイルを読み込む講座の MCP エージェントに適用される。 | ルートの設定はそのワークスペースに適用される。ユーザー設定は同じ実行環境の複数のワークスペースで使える。 |

  調査日：2026年11月30日。参照した公式資料：[VS Code で MCP サーバーを追加・利用する方法](https://code.visualstudio.com/docs/agent-customization/mcp-servers)、[MCP 設定リファレンス](https://code.visualstudio.com/docs/agents/reference/mcp-configuration)。

- 気づき・疑問：

  用語集の起動コマンドは講座リポジトリ内の `app.mcp_server` を参照する。VS Code でこの定義を共有するなら、講座リポジトリの `.mcp.json` に置くのが自然だと考えた。一方、AWS の設定に含まれるのは外部の接続先なので、複数の演習で使う場合はユーザー設定にまとめられる。

