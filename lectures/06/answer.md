# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：[search_materials]
[glossary_search_glossary]
- STEP 2 の [tool call]：[tool call]   glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：
適切なツールが呼び出されて使われていることが分かった

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：演習で使った用語集の MCP サーバーに、ツールをもう 1 つ公開します（`get_lecture_summary`）
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})
- 気づき・疑問：
mcp_server.pyに新しいツールを登録するだけで使えるようになることが分かった