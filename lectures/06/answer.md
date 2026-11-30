# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
  `[tool call]   glossary_search_glossary({'query': 'MCP'})`
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：
  - 第3回で作成したツール（`search_glossary`）が、MCPサーバー経由で接続するとサーバー名のプレフィックスが付いて `glossary_search_glossary` という名前でエージェントに認識されることが分かった。
  - `app/mcp_servers.json` に `fetch` サーバーを追加しただけで、エージェント側のコードを変更することなく外部Webページを取得する `fetch_fetch` ツールが自動的に利用可能になり、複数のMCPサーバーのツールを組み合わせて回答できる点が非常に便利だと感じた。
  - STEP 4 で3つ目のMCPサーバーを追加する際、`app/mcp_servers.json` の3行目付近のカンマ（`,`）抜けによるJSON構文エラーが発生し、設定ファイルの厳密なJSONフォーマットの重要性を実感した。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装 
- やったこと：
  - `app/mcp_agent.py` を用いて、ローカルの `glossary` MCPサーバーおよび外部の `fetch` MCPサーバー（`mcp-server-fetch`）のツール一覧確認（`--list-tools`）と、トレース付き実行（`--trace`）によるツール呼び出しの挙動検証を行った。
- 結果：
  - `glossary` MCPサーバー接続時は `glossary_search_glossary` が認識され、「AIE2026の講座の宿題にある『3レベル』とは何ですか？」に対して用語集を検索し正確に回答できた（入力 715 tokens / 出力 151 tokens / モデル応答 2回）。
  - `fetch` MCPサーバー追加後は `glossary_search_glossary` と `fetch_fetch` の2つのツールが認識され、「`https://modelcontextprotocol.io/` の冒頭を日本語で3行に要約して」に対して `fetch_fetch` でWebページを取得しつつ `glossary_search_glossary` で講座内の関連回（第3回・第6回）も補完して回答できた（入力 4,244 tokens / 出力 150 tokens / モデル応答 3回）。
- 気づき・疑問：
  - MCP（Model Context Protocol）を利用することで、異なるプロセスや外部パッケージ（`uvx` 経由）で動くツールを JSON 設定ファイル（`app/mcp_servers.json`）だけで疎結合に拡張できる仕組みが理解できた。
  - 一方で、外部Webページを `fetch_fetch` で取得すると入力トークン数が大幅に増加する（715 tokens → 4,244 tokens）ため、`max_length` などの引数制御や必要な情報だけを抽出する設計がコスト・速度面で重要になると気づいた。
