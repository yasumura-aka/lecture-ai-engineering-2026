# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- - STEP 4 の [tool call]:
  aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要'})

- STEP 4 の [tool call]:
  aws_aws___search_documentation({'search_phrase': '"What is versioning" Amazon S3'})
- 気づき・疑問：
## 宿題

### 取り組んだレベル
基礎

### やったこと
`app/mcp_server.py` に次の1行を追加した。

```python
server.tool()(tools.get_lecture_summary)
###結果
エージェントに第2回の内容を質問したところ、次のツールが呼び出された。
[tool call] glossary_get_lecture_summary({'lecture': 2})
ツールの結果として、次の内容が返された。
# 第2回 ファインチューニングとLoRA
2回の講義概要を取得できたため、get_lecture_summaryの追加と呼び出しに成功した。

###気づき・疑問
MCPサーバーに関数を登録すると、エージェントからその関数をツールとして呼び出せることが分かった。

特に重要なのは、この行です。

```text
[tool call] glossary_get_lecture_summary({'lecture': 2})
