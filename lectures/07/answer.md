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

- STEP 4 の apply の最後の行：Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
- STEP 4 の `cloudfront_distribution_id`：cloudfront_distribution_id = "E214X4S0AT8P0D"
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：HTTP/2 401
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：


```text
(aie2026-exercises) @yamaguchitke ➜ /workspaces/lecture-ai-engineering-2026/simplechat/terraform (lec07) $ aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m \ction_name)" --since 10m \
  --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'
2026-12-06T16:51:30.898000+00:00 2026/12/06/[$LATEST]ae0677001f0d44568c826a34caf38b33 Using model: us.amazon.nova-lite-v1:0
2026-12-06T16:51:31.750000+00:00 2026/12/06/[$LATEST]ae0677001f0d44568c826a34caf38b33 Bedrock response: {"output": {"message": {"content": [{"text": "こんにちは！今日はどんなお手伝いをしましょうか？質問があれば、なんでも聞いてくださいね。楽しい時間を過ごしましょう！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 2, "outputTokens": 31, "totalTokens": 33, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-06T16:51:31.759000+00:00 2026/12/06/[$LATEST]ae0677001f0d44568c826a34caf38b33 REPORT RequestId: 332b11dd-2880-4d32-a66d-a0b2112df730    Duration: 2596.84 ms    Billed Duration: 2930 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 333.13 ms
```

- 気づき・疑問：
  - Terraform の plan では 36 リソースが新規作成され、apply の結果も同じ件数だった。適用前に変更対象や設定を確認できるため、意図しない変更・削除を防ぐ上で有効だと感じた。
  - 未認証の API 呼び出しは HTTP 401 となり、ログには Nova Lite の正常な応答が記録されていた。画面の公開と API の認証を分離する構成になっていることが理解できた。
  - Lambda のログから実行時間、メモリ使用量、LLM のトークン数を確認できた。初期化時間も出力されていたため、コールドスタートの有無による応答時間の差や、同時利用者が増えた際の性能を確認してみたい。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：
  - Terraform で AWS 上にチャットアプリを初回デプロイし、plan と apply の結果を確認した。未認証の API 呼び出しで HTTP 401 が返ること、および Lambda のログで Bedrock の回答が生成されていることを確認した。
  - 配布された Terraform 定義と Lambda のコードから、各サービスの役割、認証・公開範囲、推論処理の流れを整理し、ログのトークン数に基づいて月額費用を試算した。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  **1. 動作**

  | 項目 | 確認結果 |
  |---|---|
  | 実行時刻（日本時間） | 2026年12月7日 01:51:30.898（モデル利用ログ） |
  | 利用モデル | Amazon Nova Lite（`us.amazon.nova-lite-v1:0`） |
  | 入力トークン数 | 2 |
  | 出力トークン数 | 31 |
  | 合計トークン数 | 33 |
  | 終了理由 | `end_turn`（正常終了） |
  | Lambda 実行時間 | 2,596.84 ms |
  | Lambda 課金対象時間 | 2,930 ms |
  | Lambda 初期化時間 | 333.13 ms |
  | 割当メモリ / 最大使用量 | 128 MB / 90 MB |
  | 未認証 API 呼び出し | HTTP/2 401 |

  Bedrock の応答ログには日本語の挨拶が出力されており、LLM による回答生成まで実行できていることが分かった。なお、共有 Bedrock への切り替えを示すログは今回の抽出条件に含まれていないため、どちらのアカウントで推論したかは判定していない。

  **2. 公開範囲**

  - CloudFront の画面は URL を知っていれば未ログインでも閲覧できる。HTTPS で配信され、S3 バケットの直接の一般公開は禁止されている。CloudFront が OAC を使って S3 にアクセスする。
  - API Gateway の POST /chat はインターネットから到達できるが、Cognito の有効なトークンが必要である。ログインしていない利用者が質問を送ると 401 が返り、Lambda や Bedrock は呼び出されない。なお、CORS の OPTIONS は認証なしで利用できる。
  - Cognito は管理者によるユーザー登録のみを許可しており、terraform.tfvars の allowed_emails に指定して登録したユーザーがログインできる。一般利用者によるサインアップはできない。
  - 未認証 API の 401 は実際の試験で確認し、それ以外の公開範囲は配布された Terraform 定義とコードから整理した。

  **3. 構成**

  配布された Terraform ファイルから、主要リソースと役割の対応を整理した（terraform state list の実行結果は未確認）。

  | 役割 | AWS サービス | 主な Terraform リソース |
  |---|---|---|
  | 画面の配信 | CloudFront | `aws_cloudfront_distribution.website` |
  | 画面ファイルの保存 | S3 | `aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html`、`aws_s3_object.config_js` |
  | 利用者の認証 | Cognito | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed` |
  | API の入口 | API Gateway | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post` |
  | アプリの処理 | Lambda | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
  | 回答の生成 | Bedrock | `aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock`（モデルは既存の Bedrock API を利用し、Terraform で新規作成しない） |
  | ログ | CloudWatch Logs | `aws_cloudwatch_log_group.chat_lambda` |
  | Terraform state の保存 | S3 | setup-state-bucket.sh で作成する state 用バケット（アプリの Terraform 管理外） |

  処理の流れは、ブラウザが CloudFront 経由で S3 の React アプリを取得し、Cognito で認証してから API Gateway に質問を送る。API Gateway がトークンを検証して Lambda を呼び出し、Lambda が IAM ロールの権限で Bedrock に推論を要求する。応答は Lambda、API Gateway を経由してブラウザに返り、処理の記録は CloudWatch Logs に保存される。

  **4. 月額試算**

  利用者100人が1日10回、月20日利用するケースを仮定した。今回のログに基づき、1回の質問で入力2トークン・出力31トークンを使用するとした。

  | 項目 | 前提 |
  |---|---:|
  | 月間質問数 | 100人 × 10回 × 20日 = 20,000回 |
  | 月間入力トークン数 | 20,000 × 2 = 40,000 |
  | 月間出力トークン数 | 20,000 × 31 = 620,000 |
  | 入力単価（100万トークンあたり） | 0.06 USD |
  | 出力単価（100万トークンあたり） | 0.24 USD |

  - 入力費用：40,000 ÷ 1,000,000 × 0.06 = 0.0024 USD
  - 出力費用：620,000 ÷ 1,000,000 × 0.24 = 0.1488 USD
  - **月間推論費用：0.0024 + 0.1488 = 0.1512 USD（約0.15 USD）**

  単価は米国内の Amazon Nova Lite の Standard 従量料金を使用した参考試算（講義資料95ページおよび AWS 公式解説に基づく。無料枠・キャッシュ・バッチ割引なし）。実際の請求額ではない。

  参考：
  - [Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/)
  - [AWS 公式解説：Prompting for the best price-performance](https://aws.amazon.com/blogs/machine-learning/prompting-for-the-best-price-performance/)

  今回は短い質問1件のログを使用したため、実運用では過小な試算になる可能性がある。会話履歴も入力に含まれるため、仮に平均入力2,000・出力500トークンで同じ回数を利用すると、40 × 0.06 + 10 × 0.24 = 4.80 USD/月となる。

  この金額は推論費用のみであり、Lambda の呼び出し回数・実行時間、API Gateway のリクエスト、CloudFront の転送量、S3 の保存・リクエスト、CloudWatch Logs の取り込み・保存、Cognito の利用者数などに応じた費用は別途考慮する必要がある。無料利用枠の適用条件もサービスごとに確認する。
- AI ツールを使った箇所と、自分で確かめた範囲：
  - ChatGPT を使用して、problem.md に沿った解答の整理、Terraform 定義と各 AWS サービスの役割の対応付け、ログの読み取り、月額費用の計算を行った。
  - 自分で実行した範囲は、Terraform の plan・apply、認証なしの API 呼び出しおよび Lambda ログの取得である。構成と費用の説明には配布コードおよび参考資料に基づく整理を含む。
- 気づき・疑問：
  - AWS のマネージドサービスを組み合わせることで、サーバーの常時管理をせず、認証付き AI アプリを構築できることを理解した。一方、実運用では認証に加えて、利用者ごとの呼び出し制限や予算アラート、ログの機密情報管理なども必要だと感じた。
  - 会話履歴が長くなると入力トークン数が増え、同じ質問数でも費用が変わる。実際の運用では、複数の質問を用いてトークン数や応答時間の分布を測定し、費用・品質・性能を比較する必要があると考えた。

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
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：バケット simplechat-tfstate-XXXXXXXXXXXX-us-east-1 を削除しました。
