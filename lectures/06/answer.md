# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})
aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：STEP4でtool callが２回行われていた。日本語で質問していることから、ドキュメントの検索が最初に日本語で行われ、リソースを消費しているものと思慮。試しに、英語で質問したところ、tool callも１回となった。usageの結果も、入力 11,153 tokens / 出力 133 tokens / モデル応答 3 回　→　入力 6,341 tokens / 出力 75 tokens / モデル応答 2 回　となり、リソースが節約される結果となった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：mcp_server.pyにserver.tool()(tools.get_lecture_summary)を追加。
list-toolsでglossary_get_lecture_summaryの公開を確認。
mcp_agentからtool callでglossary_get_lecture_summaryが呼ばれていることを確認。
pytestですべてのテストを通ることを確認。
- 結果：mcp_server.pyの更新のみで、公開ツールを追加し、エージェントから利用することができた。
- 気づき・疑問：mcp_server.pyにget_lecture_summaryを追加しただけで、glossary(サーバ名)_get_lecture_summaryととして、モデルに認識され、テストもすべて通り、問題なく利用することができた。簡単に公開ツールを増やすことができる一方、ツールが増えたときに、ツールの使い分けをきちんと定義（指示）しておかないと、精度に影響するものと考える。