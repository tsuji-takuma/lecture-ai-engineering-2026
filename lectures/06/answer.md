# 第6回 解答

## 演習

回答モデルは `gemini-3.5-flash-lite` を使った。

### STEP 1　ツール一覧

直接登録したエージェントには `search_materials`、`make_quiz`、`save_learning_log` の3個が見えた。MCP経由では、最初は `glossary_search_glossary` の1個だけだった。

### STEP 2　用語集

```text
[tool call]   glossary_search_glossary({'query': '3レベル'})
```

講座の用語集から「宿題の3レベル」の定義が返った。

### STEP 3　Webページの取得

```text
[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
```

`app/mcp_servers.json` にfetchを追加すると、ツールが2個になった。今回はMCP公式サイトの冒頭を要約するため、`--allowed-hosts` で取得先を `modelcontextprotocol.io` に限定した。

### STEP 4　AWSのドキュメント検索

```text
[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})
[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
```

日本語での検索では先頭に `querying-aws-s3` が返った。2回目は英語に切り替えて検索対象を `general` に絞り、先頭の結果に「S3 Versioning」の説明が含まれた。最終回答だけでは分からない検索のやり直しをトレースで確認できた。

用語集とfetchは手元で起動し、AWS KnowledgeにはURLで接続した。呼び出し方が似ていても、どこで処理され、どの引数が外部に送られるかは設定ごとに確認する必要があると感じた。

## 宿題

**基礎**を選んだ。演習終了時の接続設定を維持し、`app/mcp_server.py` に次の1行を追加した。

```python
server.tool()(tools.get_lecture_summary)
```

- `uv run python -m app.mcp_agent --list-tools` で、ツールの総数が7個から8個に増えた。用語集サーバーのツールは `glossary_search_glossary` と `glossary_get_lecture_summary` の2個になった。
- 「第2回では何を学びますか？」と質問すると、次の呼び出しが1回あり、「第2回 ファインチューニングとLoRA」の要点が返った。
- `uv run pytest -q` は33件すべて通過した。

```text
[tool call]   glossary_get_lecture_summary({'lecture': 2})
```

エージェント側のコードを変更せずに、追加したツールを使えた。起動時にサーバーからツール一覧を取得するため、公開する関数をサーバー側で管理できる。今回、用語を尋ねると文字列の `query`、講義回を尋ねると整数の `lecture` が渡された。今後似た機能を増やすときは、どの質問で使うかが区別できるように関数の説明を書きたい。
