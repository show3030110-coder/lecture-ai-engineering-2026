# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
モデルに見えているツール: 1 個

[glossary_search_glossary]
- STEP 2 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
- STEP 3 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/ "HTTP/1.1 307 Temporary Redirect"
HTTP Request: GET https://modelcontextprotocol.io/robots.txt "HTTP/1.1 200 OK"
HTTP Request: GET https://modelcontextprotocol.io/docs/2026-07-28/getting-started/intro.md "HTTP/1.1 200 OK"
- STEP 4 の [tool call]：[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
- 気づき・疑問：講義の内容はわかるがエラー修正などの実務的対応は理解が不十分で、生成AIの指示通りにして終了できた。復習してしっかり理解したい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py
に最後の 1 行を書き足し。
server.tool()(tools.search_glossary)
# TODO(宿題・基礎 ): get_lecture_summary も公開しよう
server.tool()(tools.get_lecture_summary)
- 結果：$ uv run python -m app.mcp_agent --list-tools
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
モデルに見えているツール: 8 個

[glossary_search_glossary]
  講座の用語集から用語を検索し、定義と、どの回で扱うかを返す。
  
  AIエンジニアリングの用語や、この講座（AIE2026）に固有の言葉について
  答える前に使うこと。query には調べたい用語を1つだけ入れる（例: "LoRA"）。
  引数: {"query": {"title": "Query", "type": "string"}}

[glossary_get_lecture_summary]
  指定した回（1始まりの整数）の講義の要点を返す。
  
  「第3回では何を学ぶ？」のように、回の内容や関係を聞かれたときに使う。
  引数: {"lecture": {"title": "Lecture", "type": "integer"}}

[fetch_fetch]（以下省略）
uv run python -m app.mcp_agent --trace \
"第2回では何を学びますか？ "
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、**「ファインチューニングとLoRA」**について学びます。

### 主な内容
- **事前学習とファインチューニングの違い**：ファインチューニングが向く場面・向かない場面の理解。
- **SFT（教師あり微調整）**：入力と望ましい出力のペアを使った学習。
- **PEFTとLoRA**：全パラメータを更新するのではなく、小さな低ランク行列だけを学習させて必要なメモリや容量を抑える仕組み。
- **演習**：Google Colab上で小さなモデル（Qwen3.5-0.8B）を使い、架空のFAQデータでLoRA学習させて出力の変化を体験します。

---
関連する回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,944 tokens / 出力 183 tokens / モデル応答 2 回
(aie2026-exercises) @show3030110-coder ➜ /workspaces/lecture-ai-engineering-2026 (lec06) $ uv run pytest -q
.....................                                           [100%]
21 passed in 4.86s

- 気づき・疑問：
ツールを追加する際の格納位置の理解が不足しており、生成AIの補助を受けて実行できた。復習して理解を深めるとともに、実装・発展にも取り組みたい。
