# 第6回 解答

## 演習

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：未実施
- STEP 4 の [tool call]：未実施
- 気づき・疑問：モデルは用語集を検索し、返ってきた定義をもとに回答した。トレースではモデル応答が2回だった。

## 宿題

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加した。エージェント本体と接続設定は変更していない。
- 結果：ツール一覧が1個から2個になった。「第2回では何を学びますか？」と質問すると、`[tool call]   glossary_get_lecture_summary({'lecture': 2})` が記録され、第2回の要点が返った。テストは21件すべて通った。
- 気づき・疑問：エージェントは起動時にMCPサーバーからツール一覧を取得するので、サーバー側に関数を登録するだけで、既存のエージェントから使えた。
