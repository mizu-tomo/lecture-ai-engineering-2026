# 第7回 解答

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック（`# aws_lambda_function.chat will be created` の行から、対応する `}` まで）：

```text

```

- STEP 4 の apply の最後の行：Plan: 36 to add, 0 to change, 0 to destroy.
- STEP 4 の `cloudfront_distribution_id`：(known after apply)
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-04T13:20:59.756000+00:00 2026/12/04/[$LATEST]0660d1570bf244099e5ee5d86e986713 Using model: us.amazon.nova-lite-v1:0
2026-12-04T13:21:01.096000+00:00 2026/12/04/[$LATEST]0660d1570bf244099e5ee5d86e986713 Bedrock response: {"output": {"message": {"content": [{"text": "ありがとうございます！😊✨お祝いのお言葉、とてもうれしいです。何がつながったのか具体的には分かりませんが、新しいつながりができてとても良いことですね。それがネット環境、友人、サービスなど、どんなつながりであれ、きっと素敵な経験になるでしょう。これからが楽しみですね！何かサポートできることがあれば、いつでもお知らせください。引き続き、良い日をお過ごしください！🎉🌟"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 78, "outputTokens": 102, "totalTokens": 180, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T13:21:01.117000+00:00 2026/12/04/[$LATEST]0660d1570bf244099e5ee5d86e986713 REPORT RequestId: ec6fd4c1-c14f-4784-9ad4-44ea955675c2    Duration: 3202.22 ms    Billed Duration: 3589 ms  Memory Size: 128 MB      Max Memory Used: 90 MB  Init Duration: 386.54 ms
```

- 気づき・疑問：

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：problem.mdと講義動画を参考に初回デプロイ・Bedrock チャットボットの動作確認
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
     - 動作：
          - 時刻　2026/12/4 22:20:59 ～ 2026/12/4 22:21:01（日本時間）
          - 使ったモデル　us.amazon.nova-lite-v1:0
          - トークン数　入力：78、出力：102、合計：180
          - 実行時間　処理時間：3202.22 ms、課金対象時間：3589 ms、初期化時間：386.54 ms
     - 公開範囲：terraform.tfvarsのallowed_account_idsで指定したAWSアカウント、allowed_emailsで指定したユーザのみ利用可能。ログインしていないとHTTP/2 401エラーとなる。
     - 構成：
		data.archive_file.chat_lambda
		data.aws_caller_identity.current
		data.aws_cloudfront_cache_policy.caching_optimized
		data.aws_cloudfront_response_headers_policy.security_headers
		data.aws_iam_policy_document.chat_lambda_bedrock
		data.aws_iam_policy_document.lambda_assume_role
		data.aws_iam_policy_document.website_bucket
		data.aws_region.current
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
		aws_cloudfront_distribution.website
		aws_cloudfront_origin_access_control.website
		aws_cloudwatch_log_group.chat_lambda
		aws_cognito_user.allowed[0]
		aws_cognito_user_pool.chatbot
		aws_cognito_user_pool_client.chatbot
		aws_iam_role.chat_lambda
		aws_iam_role_policy.chat_lambda_bedrock
		aws_iam_role_policy_attachment.chat_lambda_basic
		aws_lambda_function.chat
		aws_lambda_permission.api_gateway
		aws_s3_bucket.website
		aws_s3_bucket_cors_configuration.website
		aws_s3_bucket_policy.website
		aws_s3_bucket_public_access_block.website
		aws_s3_object.config_js
		aws_s3_object.frontend["assets/index-CcxwEGk7.css"]
		aws_s3_object.frontend["assets/index-Y9S7VBKr.js"]
		aws_s3_object.index_html
     - 月額試算
          - 利用量仮定　利用者100人、１日10回*20日=20,000回、１セッション平均５往復
          - １回あたりの入力・出力トークン数　入力：78≒80、出力：102≒100
          - モデル料金　Price per 1M input tokens：USD 0.06、Price per 1M output tokens：USD 0.24
          - us.amazon.nova-lite-v1:0　100 * 2 * ((((80 + (80*2 + 100) + (80*3 + 100*2) + (80*4 + 100*3) + (80*5 + 100*4)) * 20) * (0.06/1000000)) + ((100 + 100 + 100 + 100 + 100) * 20 * (0.24/1000000))) = USD 1.008
          - AWS Lamba　(3589 * 20000 * 0.0000000021) + (20000 * (0.2 / 1000000)) = USD 0.154738
          - Amazon API Gateway　レスポンスサイズ：5KBと仮定 (20000/1000000 * 3.50) + ((20000 * 5)/(1024*1024) * 0.09) = USD 0.078583
          - Amazon CloudFront　定額料金プラン USD 15
          - Amazon S3　ファイルサイズ：308.6 KiB index-CcxwEGk7.css、765.7 KiB index-Y9S7VBKr.js、222 Bytes config.js、874 Bytes index.html　(308.6 + 765.7 + (222 + 874)/1024)/(1024*1024) * 0.023 = USD 0.00000235
          - Amazon CloudWatch Logs　USD 0.50
     - 無料枠
          - AWSLamba　月間 100 万リクエストと 400,000 GB/秒
          - Amazon API Gateway　REST API コール受信数 100 万件 | HTTP API コール受信数 100 万件 | メッセージ数 100 万件 | 接続時間 750,000 分　/月
          - Amazon CloudWatch Logs　5 GB データ


- AI ツールを使った箇所と、自分で確かめた範囲：
     - AIツール利用箇所：ログの読み方、月額試算方法
     - 自分で確かめた範囲：各種サービスの料金ページ、月額算出、ファイルサイズ
- 気づき・疑問：推論コスト（us.amazon.nova-lite-v1:0の料金）が想像以上に安かった。その他のAWSサービスにも無料枠があるため、学習目的の小規模な利用であればコストの心配はそれほど必要ないと感じた。一方で、無料枠を超える規模で利用するとなると、会話の蓄積によって推論コストが膨れ上がる恐れがあるため、過去履歴を送信する範囲を定めるなどの工夫が必要だと分かった。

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

- 片付けの状況：済 / 後で行う（予定の時期：　　）
- `terraform destroy` の最後の行：
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
