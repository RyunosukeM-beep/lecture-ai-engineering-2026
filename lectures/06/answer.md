# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'}) / aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Using versioning in S3 buckets'})
- 気づき・疑問：fetch サーバーの説明文に「元々ネットにアクセスできなかったが、このツールでできるようになった」という、モデルへの指示のような文があった。最初はモデルが自分で学習したように見えて驚いたが、実際は重みが変わったのではなく、サーバーの作者が書いた説明文が毎回モデルの入力に入り、その指示に従っていただけだと分かった。説明文が毎回入るので、ツールを1個から7〜9個に増やすと、同じような質問でも入力トークンが約8倍（715 → 5,942）になった。設定ファイルに数行足すだけで他人の書いた指示がモデルに届くので、今後は信頼できるサーバーかを確認し、ツールを足しすぎて想定外の誤作動を起こさないようにしたい。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py に server.tool()(tools.get_lecture_summary) を1行追加し、get_lecture_summary を MCP ツールとして公開した。エージェント側（mcp_servers.json、mcp_agent.py）は変更していない。
- 結果：--list-tools の一覧に glossary_get_lecture_summary が増えた。「第2回では何を学びますか？」の質問で glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、第2回の要点をもとに回答した（モデル応答2回）。uv run pytest -q は 23 passed。
- 気づき・疑問：エージェント側（mcp_servers.json、mcp_agent.py）を一切変えず、サーバー側の mcp_server.py に1行足すだけで、ツールが一覧に増えて質問で呼ばれた。エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、コードにツール名を書いておく必要がないためだと分かった。ツールを提供する側と使う側を別々に更新できるのが、MCP で役割を分ける利点だと感じた。