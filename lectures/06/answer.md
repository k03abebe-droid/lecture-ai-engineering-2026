# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`（`app.agent` では `search_materials` と、第3回で作った `make_quiz`）
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 versioning overview'})`
- 気づき・疑問：
  - 設定を足すだけで、ツールは 1 個 → 2 個（fetch）→ 7 個（aws）に増えた。エージェントのコードは変えていない
  - 入力トークンは STEP 2 が 715、STEP 3 が 2,230、STEP 4 が 6,359 だった。質問もツールの結果も違うので単純比較はできない
  - `fetch_fetch` の説明文には「以前はインターネットに接続できず断るよう言われていたが、このツールで接続できる」という趣旨の、モデルへの指示のような文がある。ほかの人が書いた説明文がそのままモデルに渡るので、足す前に `--list-tools` で読む必要がある
  - aws では、モデルが作った検索語 `Amazon S3 versioning overview` が AWS に送られた

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装
- やったこと：
  - 第3回で作った `make_quiz` を、`app/mcp_server.py` に `server.tool()(tools.make_quiz)` の 1 行を足して公開した
  - 範囲外の回には「第99回の用語はありません。問題を作れる回: …」と返す処理が `make_quiz` にあるので、それが MCP 越しにモデルへどう伝わるかを調べた
  - 比較のため、範囲外のときの返し方だけを変えたサーバーをリポジトリの外に作り、用語集サーバーだけの構成で「第99回のクイズを作って」を各 3 回実行した（`gemini-3.5-flash-lite`）
  - 提出するコードの返し方は `return` のまま
- 結果：
  - 一覧に `glossary_make_quiz` が増え、ツールは 8 個になった（glossary 2、fetch 1、aws 5）
  - 範囲内：「第2回の内容から確認問題を1問出して」で `[tool call]   glossary_make_quiz({'lecture': 2})`
  - 範囲外（ツールが呼ばれたとき）：

    ```text
    [tool call]   glossary_make_quiz({'lecture': 99})
    [tool return] glossary_make_quiz -> 第99回の用語はありません。問題を作れる回: 1, 2, 3, 4, 6…
    ```

  - 返し方の比較（各 3 回。12 回すべてで `glossary_make_quiz({'lecture': 99})` が呼ばれ、モデル応答は 2 回）：

    | 範囲外のときの返し方 | MCP の `isError` | モデルに渡った内容 | 回答 |
    |---|---|---|---|
    | メッセージを `return` | false | 第99回の用語はありません。問題を作れる回: 1, 2, 3, 4, 6 | 3 回とも、作れる回を正しく案内 |
    | 同じメッセージで `raise ToolError` | true | Error executing tool make_quiz: 第99回の用語はありません。問題を作れる回: 1, 2, 3, 4, 6 | 3 回とも、作れる回を正しく案内 |
    | 同じメッセージで `raise ValueError` | true | Error executing tool make_quiz | 作れる回を案内できず、1 回は「第1回〜第10回など」と推測 |
    | `raise IndexError`（範囲チェックなしを想定） | true | Error executing tool make_quiz | 作れる回を案内できず、2 回は「第1回〜第15回」「第1回〜第10回など」と推測 |

  - 実際の設定（3 サーバー、ツール 8 個）では、同じ質問 6 回のうち 2 回しか `make_quiz` が呼ばれなかった。残り 4 回は、ツールを呼ばずに「第99回は設定されていない」などと答えた
  - `uv run pytest -q`：22 件成功
- 気づき・疑問：
  - 普通の例外では、SDK が例外の文章をモデルに渡さない。直し方を伝えたいときは、`return` か `ToolError` を使う必要がある
  - 直し方が伝わらないと、モデルは存在する回を推測で補った。この講座は全13回なので「第1回〜第15回」は誤り。エラーの文章も回答の正しさに影響する
  - ツールを呼ばなかった回答も、自然に読めるが根拠を確認していない。`--trace` を見ないと気づけなかった
  - 用語集サーバーだけの構成では 12 回中 12 回呼ばれ、3 サーバーでは 6 回中 2 回だった。ツールの数が影響した可能性があるが、試行が少なく、原因は確かめていない
  - 疑問：「存在しない回に見えても、まず呼ぶ」と説明文に書けば、呼ばれる割合は上がるか
