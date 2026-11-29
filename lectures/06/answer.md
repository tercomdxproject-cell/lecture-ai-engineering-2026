# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})

  aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：AWSでは、STEP2,3と違い、2回tool callが行われた。これは、ＬＬＭが自動で「回答に不足する情報がある」と判断して実施したのか、AWSのツールの仕様（一度は深堀をすること、等）なのか、気になった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 
- やったこと：演習で使用したMCPサーバー（mcp_server.py)にツールをもう一つ追加(get_lecture_summary)
- 結果：
#####
uv run python -m app.mcp_agent --trace "第2回では何を学びますか？"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第2回では、「ファインチューニングとLoRA」をテーマに学習します。

具体的なねらいや要点は以下の通りです。

- **事前学習とファインチューニングの違い**：事前学習で汎用的な能力を身につけたモデルを、目的に合わせて追加学習させる仕組みや、ファインチューニングが向く場面・向かない場面を理解します。
- **SFT（教師あり微調整）**：入力と望ましい出力のペアを用いて学習する方法を学びます。
- **PEFTとLoRAの考え方**：全パラメータを更新するのではなく、小さな低ランク行列だけを学習させることでメモリやコストを大幅に抑えるLoRAの仕組みを学びます。
- **演習（Google Colab）**：小さなモデル（Qwen2.5/3.5ベースなど）を使い、架空のFAQデータを用いたLoRA学習を実際に体験し、学習前後での変化を確認します。

関連回：第2回

--- trace ---
[tool call]   glossary_get_lecture_summary({'lecture': 2})
[tool return] glossary_get_lecture_summary -> # 第2回 ファインチューニングとLoRA

## この回のねらい

- 事前学習とファインチューニングの違い、ファインチューニングが向く場面と向かない場面を理解する
- LoRAの考え方を理解し、Google Colab上で小さなモデルを…
[usage] 入力 5,942 tokens / 出力 231 tokens / モデル応答 2 回
#####
- 気づき・疑問：MCPサーバへのツールの追加が容易であることを学んだ。また、ツール作成する際に、これまでは「人が読むこと」を想定して注釈・コメントを書いていたが、今後は「LLMが読むこと」を意識して書く必要があると感じた。

- 取り組んだレベル：実装
- やったこと：演習で使用したMCPサーバー（mcp_server.py)に、server.tool()(tools.make_quiz)を追加
- 結果：
#####成功パターン#####
$ uv run python -m app.mcp_agent --trace "第6回のクイズを作って"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第6回の内容から確認問題をお出しします！

**【確認問題】**
外部ツールの意味は何でしょうか？（第6回で学ぶ概念です）

---
💡 **ヒント：**
LLM（大規模言語モデル）の推論や学習データの中だけで完結するのではなく、Webページの取得、ファイル操作、データベース、他社のAPIなど、プログラムの外にあるさまざまな機能を呼び出して使う仕組みのことです。

考えてみてくださいね！

（関連：第6回）

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 6})
[tool return] glossary_make_quiz -> {"question": "外部ツールの意味は？", "answer": "Webページの取得、ファイル操作、データベース、他社のAPIなど、エージェントのプログラムの外にある機能をツールとして使うこと。第3回の関数ツールは同じプロセスの中…
[usage] 入力 5,673 tokens / 出力 122 tokens / モデル応答 2 回
#####

#####失敗パターン#####
$ uv run python -m app.mcp_agent --trace "第99回のクイズを作って"
[server] glossary: コマンドで起動（uv run python -m app.mcp_server）
[server] fetch: コマンドで起動（uvx mcp-server-fetch==2026.11.11 --no-readability-js）
[server] aws: URL に接続（https://knowledge-mcp.global.api.aws）
[model] gemini-3.5-flash-lite
[tools] MCP サーバー（app/mcp_servers.json）
第99回の講義や用語は用語集に登録されていません。

（関係する回：第99回）

--- trace ---
[tool call]   glossary_make_quiz({'lecture': 99})
[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。…
[usage] 入力 5,611 tokens / 出力 45 tokens / モデル応答 2 回
#####

- 気づき・疑問：TOOLへの記載・動作指示が、自然言語で済む点が大変優位である反面、人の言語による表現力の重要性を感じる。また、これまでは決まった文法で書かれたプログラムで会ったため他社のコードを再利用しやすかった反面、今後は改めて文章の読解力が重要になると考える。