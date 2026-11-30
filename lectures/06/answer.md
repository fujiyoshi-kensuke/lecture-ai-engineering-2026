# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：
- STEP 2 の [tool call]：
- STEP 3 の [tool call]：
- STEP 4 の [tool call]：
- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎

- やったこと：

  `app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` の1行を追加し、既存の関数をMCPサーバーのツールとして公開した。`app/mcp_agent.py` と `app/mcp_servers.json` は変更せず、変更前後のツール一覧と実際の呼び出しを確認した。

- 結果：

  `uv run python -m app.mcp_agent --list-tools` を実行した結果、公開ツール数は1個から2個に増えた。変更前は `glossary_search_glossary` のみであり、変更後は `glossary_get_lecture_summary` が追加された。追加されたツールの引数 `lecture` は整数型であった。

  モデル `gemini-3.5-flash-lite` で「第2回では何を学びますか？」と質問し、次の呼び出しを確認した。

  ```text
  [tool call]   glossary_get_lecture_summary({'lecture': 2})
  ```

  第2回の講義の要点が返され、事前学習とファインチューニングの違い、SFT、PEFT、LoRA、演習内容についての回答が生成された。入力1,274トークン、出力251トークン、モデル応答2回であった。

  `uv run pytest -q` の実行結果は以下のとおりであり、全21件のテストが成功した。

  ```text
  21 passed in 4.54s
  ```

- 気づき・疑問：

  MCPではサーバー側でツールを公開するだけで、エージェント本体や接続設定を変更せずに新しい機能を利用できることを確認した。ツールの定義とエージェントを分離することで、機能の追加や保守が容易になると感じた。また、関数のdocstringや型ヒントがツールの説明や引数の定義に利用される点も興味深かった。今後は公開ツールの数や説明文の類似性がツールの選択精度に与える影響についても検証したい。
