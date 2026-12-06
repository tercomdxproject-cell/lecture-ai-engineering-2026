# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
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
      + source_code_hash               = "97za2F2JQ5p2DkQFhVZZKgsRebHPG5rElraaqnXIPoM="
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

- STEP 4 の apply の最後の行：website_bucket_name = "simplechat-web-2e0a139dc629b8baacd25546af"
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E10GESCR7MOW0Y"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-06T05:31:09.746000+00:00 2026/12/06/[$LATEST]dedfd168974644dd95196d242e717d85 Using model: us.amazon.nova-lite-v1:0
2026-12-06T05:31:10.584000+00:00 2026/12/06/[$LATEST]dedfd168974644dd95196d242e717d85 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！こちらはAIアシスタントですので、ご機嫌という感情はありませんが、お手伝いできることがあれば喜びます。今日は何かお手伝いできますか？質問や相談などがあれば、どうぞお知らせください。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 10, "outputTokens": 55, "totalTokens": 65, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T05:31:10.587000+00:00 2026/12/06/[$LATEST]dedfd168974644dd95196d242e717d85 REPORT RequestId: ef8cf7a1-e38e-42ef-8ba3-2e915e5aab9b    Duration: 3083.55 ms    Billed Duration: 3375 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 290.76 ms
```

- 気づき・疑問：手順化されていたので容易に実施できたが、全体を自分で構成し実施するのは難易度が高く思える。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：下記を確認
- 基礎の記録（動作・公開範囲・構成・月額試算）：
| 記録すること | 書く内容 |
|---|---|
| 動作 | ログで確かめたこと（時刻、使ったモデル、トークン数、実行時間） |
1. 時刻：2026-12-06T05:31:09.746000+00:00
2. 使ったモデル：Using model: us.amazon.nova-lite-v1:0
3. "usage": {"inputTokens": 10, "outputTokens": 55, "totalTokens": 65, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
4. Init Duration: 290.76 ms　Duration: 3083.55 ms  Billed Duration: 3375 ms 

| 公開範囲 | 画面の URL・API・サインアップを、誰が使えるか。ログインしないと何ができないか |
1. 画面のURL：誰でも使える
2. API：認証情報を知っている人のみ
3. サインアップ：メールアドレスを事前に登録した人間のみ
4. ログインしないと、401が返る
| 構成 | 「演習で作るアプリ」の表の役割が、どのリソースにあたるか（`terraform state list` で一覧を表示できます） |
1. CDN：
aws_cloudfront_distribution.website
aws_cloudfront_origin_access_control.website
data.aws_cloudfront_cache_policy.caching_optimized
data.aws_cloudfront_response_headers_policy.security_headers
2. ストレージ：
aws_s3_bucket.website
aws_s3_bucket_cors_configuration.website
aws_s3_bucket_policy.website
aws_s3_bucket_public_access_block.website
aws_s3_object.config_js
aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
aws_s3_object.index_html
data.aws_iam_policy_document.website_bucket
3. 認証基盤：
aws_cognito_user.allowed[0]
aws_cognito_user_pool.chatbot
aws_cognito_user_pool_client.chatbot
4. APIの入り口
aws_api_gateway_authorizer.cognito
aws_api_gateway_deployment.chatbot
aws_api_gateway_gateway_response.cors["DEFAULT_4XX"]
aws_api_gateway_gateway_response.cors["DEFAULT_5XX"]
aws_api_gateway_integration.chat_post
aws_api_gateway_integration.options["chat"]
aws_api_gateway_integration.options["root"]
aws_api_gateway_integration_response.options["chat"]
aws_api_gateway_integration_response.options["root"]
aws_api_gateway_method.chat_post
aws_api_gateway_method.options["chat"]
aws_api_gateway_method.options["root"]
aws_api_gateway_method_response.options["chat"]
aws_api_gateway_method_response.options["root"]
aws_api_gateway_resource.chat
aws_api_gateway_rest_api.chatbot
aws_api_gateway_stage.prod
aws_lambda_permission.api_gateway
5. アプリの処理
aws_lambda_function.chat
data.archive_file.chat_lambda
aws_cloudwatch_log_group.chat_lambda
aws_iam_role.chat_lambda
aws_iam_role_policy_attachment.chat_lambda_basic
data.aws_iam_policy_document.lambda_assume_role
6. LLM API
aws_iam_role_policy.chat_lambda_bedrock
data.aws_iam_policy_document.chat_lambda_bedrock
7. その他（構成には表れない全体共通・補助的リソース）
data.aws_caller_identity.current
data.aws_region.current

| 月額試算 | 下の手順で計算した、推論の月額と、その前提 |
1. 1 か月の質問数を仮定します
     利用者 100 人 × 1 日 10 回 × 20 日 = 20,000 回
2. 1 回あたりの入力・出力のトークン数を、STEP 5 のログの `usage` で確かめます（会話を続けると、それまでの会話も入力に含まれます）
      "usage": {"inputTokens": 10, "outputTokens": 55, "totalTokens": 65, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}
3. 使ったモデル（`terraform output model_id`）の入力・出力の単価を、[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) で調べます
     | Amazon Nova models|Price per 1M input tokens|Price per 1M output tokens|
     |---|---|---|
     |Amazon Nova 2 Lite|USD 0.30|USD 2.50|

4. 推論の月額 = 質問数 ×（入力トークン数 × 入力単価 ＋ 出力トークン数 × 出力単価）で計算します
     20,000 * (10 * 0.3 + 55 * 2.5) / 1,000,000 = 2.81 USD
     
- AI ツールを使った箇所と、自分で確かめた範囲： 構成について、`terraform state list`で表示した一覧と表の役割との対比をAIを用いて確認
- 気づき・疑問：月額料金の計算の尺度を持つことの重要性。自分が提案する場合にも、提案を受ける場合にも重要と思料



- どこまで進んだか：基礎 / 実装 / 発展1 / 発展2
- やったこと：
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
- AI ツールを使った箇所と、自分で確かめた範囲：
- 気づき・疑問：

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

- 片付けの状況：済 
- `terraform destroy` の最後の行：Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-123456789012-us-east-1 を削除しました。
