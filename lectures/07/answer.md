# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：`Plan: 36 to add, 0 to change, 0 to destroy.`
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text
  # aws_lambda_function.chat will be created
  + resource "aws_lambda_function" "chat" {
      + architectures                  = (known after apply)
      + arn                            = (known after apply)
      + code_sha256                    = (known after apply)
      + filename                       = "./.build/chat_lambda.zip"
      + function_name                  = "simplechat-chat"
      + handler                        = "index.lambda_handler"
      + id                             = (known after apply)
      + invoke_arn                     = (known after apply)
      + last_modified                  = (known after apply)
      + memory_size                    = 128
      + package_type                   = "Zip"
      + publish                        = false
      + qualified_arn                  = (known after apply)
      + qualified_invoke_arn           = (known after apply)
      + region                         = "us-east-1"
      + reserved_concurrent_executions = -1
      + response_streaming_invoke_arn  = (known after apply)
      + role                           = (known after apply)
      + runtime                        = "python3.14"
      + signing_job_arn                = (known after apply)
      + signing_profile_version_arn    = (known after apply)
      + skip_destroy                   = false
      + source_code_hash               = "wLaoooYIl62rRhr3LpcUN2ME5TSAPDCbkJJ6kz9TmP8="
      + source_code_size               = (known after apply)
      + tags_all                       = {
          + "Environment" = "Dev"
          + "ManagedBy"   = "Terraform"
          + "Project"     = "simplechat"
        }
      + timeout                        = 30
      + version                        = (known after apply)

      + environment {
          + variables = {
              + "MODEL_ID"                = "us.amazon.nova-lite-v1:0"
              + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
            }
        }

      + ephemeral_storage (known after apply)

      + logging_config (known after apply)

      + tracing_config (known after apply)
    }
```

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E3SHPE1OGVAO0I`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`401 Unauthorized`（未認証の POST を送信し、API Gateway の応答を確認）
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-14 17:19:24 +09:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14 17:19:25 +09:00 Bedrock response usage: {"inputTokens": 2, "outputTokens": 32, "totalTokens": 34, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
2026-12-14 17:19:25 +09:00 REPORT Duration: 2748.00 ms	Billed Duration: 3106 ms	Memory Size: 128 MB	Max Memory Used: 90 MB	Init Duration: 357.85 ms
2026-12-14 17:25:21 +09:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14 17:25:22 +09:00 Bedrock response usage: {"inputTokens": 43, "outputTokens": 118, "totalTokens": 161, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
2026-12-14 17:25:22 +09:00 REPORT Duration: 1026.31 ms	Billed Duration: 1027 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
2026-12-14 17:25:33 +09:00 Using model: us.amazon.nova-lite-v1:0
2026-12-14 17:25:35 +09:00 Bedrock response usage: {"inputTokens": 171, "outputTokens": 261, "totalTokens": 432, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
2026-12-14 17:25:35 +09:00 REPORT Duration: 1925.43 ms	Billed Duration: 1926 ms	Memory Size: 128 MB	Max Memory Used: 90 MB
```

- 気づき・疑問：`terraform plan` で作成だけであることを確認し、適用後のログで使用モデルと Lambda の実行時間を確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：AWS CLI の SSO 設定、S3 の準備、画面のビルド、Terraform による初回デプロイを行い、チャットの処理を CloudWatch Logs で確認した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：17:25:22（JST）の Nova Lite の実行は入力 43、出力 118 トークン、Lambda の実行時間 1,026.31 ms。
  - 公開範囲：CloudFront の画面は開けるが、アプリで質問するには Cognito でのログインが必要。サインアップは無効で、許可したメールの利用者だけがログインできる。ログインなしで API に送ったリクエストは 401 になった。
  - 構成：CloudFront と S3 が画面を配信し、Cognito が認証、API Gateway が API の入口、Lambda が Bedrock（Nova Lite）を呼び、CloudWatch Logs に処理を記録する。
  - 月額試算：月 20,000 回、1 回あたり実測例の入力 43・出力 118 トークンと仮定。AWS が公開している [Nova Lite の参考単価](https://aws.amazon.com/blogs/machine-learning/effective-cost-optimization-strategies-for-amazon-bedrock/)（米国東部・オハイオ、入力 $0.06／出力 $0.24、各 100 万トークン）で、20,000 × (43 × 0.06 + 118 × 0.24) ÷ 1,000,000 = $0.618／月。推論のみの概算で、無料枠と他サービスの料金は含めない。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT を環境準備、手順の確認、ログの整理と試算に使用。SSO ログインとデプロイは手元で実行し、管理画面を開いた。
- 気づき・疑問： 同じ構成でも、会話履歴が入力に含まれるとリクエストごとにトークン数が変わるため、短いやり取りを基にした費用は目安にすぎない。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->

- 変更したところと理由：
- plan の差分（最後の行と、変わるリソース）：
- 変更の前後の結果（同じ質問での違い）：
- 戻し方と、戻した結果：

### 発展1 の記録

<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
- API の仕様（認証・リクエストとレスポンスの形）：
- API キーの渡し方：
- 観測した失敗と、その原因・修正の根拠：
- 動作の結果（Lambda のログなど）：
- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

### 発展2 の記録

<!-- 発展2 まで進んだら書きます。plan やログは、必要な部分を貼り付けてかまいません（アカウント ID・メールアドレスは伏せます。plan は STEP 3 の手順 5 のコマンドの結果から貼ります）。 -->

- 2-1 判断の基準（Green を出す前に決めたもの）：
- 2-1 Green の変更：
- 2-1 各段階の plan の最後の行（エイリアス化・カナリア・切り替え・切り戻し）：
- 2-1 カナリアの結果（バージョンごとの回数、ログで見た違い）：
- 2-1 切り替えたか、切り戻したか、その理由：
- 2-1 切り戻しにかかった時間：
- 2-1 Terraform を通さずに切り戻したときの plan と、どちらにそろえたか：
- 2-2 使った AI と、指示（貼り付け）：
- 2-2 ① デプロイの報告と、自分の判断：
- 2-2 ② カナリアの状況の報告と、自分の判断：
- 2-2 ③ 切り替えの報告と、自分の判断：
- 2-2 AI の誤り・ルールに反した動き、自分で行った 2-1 との違い：

## 片付け

<!-- 宿題まで書き終え、もう AWS を使わないと決めたときに片付けて、この欄を書いて push します。
     期限を過ぎても発展を続ける場合は「後で行う」を選んで予定の時期を書き、片付けたらこの欄を書き直して push します。 -->

- 片付けの状況：済（2026-12-14）
- `terraform destroy` の最後の行： `Apply complete! Resources: 0 added, 0 changed, 36 destroyed.`（削除専用の plan を適用。state が空であることを確認）
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）： AWS CLI で記録用の state バケットを削除し、HeadBucket が 404 を返すことを確認。
