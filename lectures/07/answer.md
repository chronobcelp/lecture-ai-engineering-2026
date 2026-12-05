# 第7回 解答

## 演習

### STEP 3 の plan の最後の行

```text
Plan: 36 to add, 0 to change, 0 to destroy.
```

新規に36個のリソースを作成する計画であり、既存リソースの変更や削除がないことを確認した。

### STEP 3 の plan のうち、aws_lambda_function.chat のブロック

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
    + response_streaming_invoke_arn   = (known after apply)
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
            + "MODEL_ID" = "us.amazon.nova-lite-v1:0"
            + "SHARED_BEDROCK_ROLE_ARN" = "arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock"
          }
      }

    + ephemeral_storage (known after apply)

    + logging_config (known after apply)

    + tracing_config (known after apply)
  }
```

Lambdaの実行環境はPython 3.14、メモリは128 MB、タイムアウトは30秒であり、環境変数MODEL_IDにAmazon Nova Liteが設定されていることを確認した。

### STEP 4 の apply の最後の行

```text
Apply complete! Resources: 36 added, 0 changed, 0 destroyed.
```

planで確認した36個のリソースが予定どおり作成された。

Lambdaの作成には17秒、CloudFrontの作成には3分1秒かかった。AWSサービスによってリソースの作成に必要な時間が異なることを確認した。

### STEP 4 の cloudfront_distribution_id

```text
E2O8QFBL97UUXC
```

### STEP 5 のログイン前の API の結果

```text
HTTP/2 401
```

認証情報を付与せずにcurlでAPIを呼び出したところ、HTTP 401 Unauthorizedが返された。

API Gatewayに設定したCognito認証によって、未認証の利用者からのチャットAPIへのアクセスが拒否されることを確認できた。

### STEP 5 の Lambda のログ

```text
2026-12-05T15:03:00.867000+00:00 2026/12/05/[$LATEST]94476cfcbe754201aac729028aa36592 Using model: us.amazon.nova-lite-v1:0

2026-12-05T15:03:03.942000+00:00 2026/12/05/[$LATEST]94476cfcbe754201aac729028aa36592 Bedrock response: {"output": {"message": {"content": [{"text": "LoRA（Low-Rank Adaptation）は、大規模言語モデルのパラメータを低ランク近似で更新することで、パラメータの変更を最小限に抑える技術です。QLoRA（Quick Low-Rank Adaptation）は、LoRAの更新手法を高速化し、さらに効率的なモデル適応を可能にします。主な違いは、QLoRAがLoRAよりも迅速かつ効率的にモデルを適応させる点です。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 15, "outputTokens": 108, "totalTokens": 123, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}

2026-12-05T15:03:03.948000+00:00 2026/12/05/[$LATEST]94476cfcbe754201aac729028aa36592 REPORT RequestId: abddcfdc-fd08-4a31-83b1-e4a251d0cca7    Duration: 4993.97 ms    Billed Duration: 5346 ms      Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 351.23 ms
```

ログから、Amazon Nova Liteによる回答生成が完了し、トークン数、実行時間、メモリ使用量が記録されていることを確認した。

### 気づき・疑問

今回の演習では、Terraformを利用することで、複数のAWSサービスをコードで定義し、まとめて構築できることを学んだ。

特に、planで作成・変更・削除されるリソースを事前に確認し、その結果をapplyで反映する仕組みは、意図しない構成変更を防ぐうえで重要だと感じた。

また、CloudFront、S3、Cognito、API Gateway、Lambda、Bedrockがそれぞれ異なる役割を担っており、機能を分離することで、管理や拡張が容易になると考えた。

認証されていない状態でAPIを呼び出すとHTTP 401が返されたことから、アプリケーションの動作確認だけでなく、アクセス制御の確認も重要であると理解した。

---

## 宿題

### どこまで進んだか

基礎

### やったこと

GitHub CodespacesからTerraformを使用し、Amazon Bedrockを利用したチャットアプリケーションをAWS上にデプロイした。

terraform planで構築計画を確認した後、terraform applyを実行し、36個のリソースを作成した。

構築後は、APIの認証、Amazon Nova Liteによる回答生成、CloudWatchに記録されたLambdaの実行ログを確認した。

さらに、terraform state listを用いてAWSリソースの構成を整理し、実測した入力・出力トークン数から月額推論費用を試算した。

### 基礎の記録

#### 1. 動作

Lambdaのログから以下の情報を確認した。

| 評価項目 | 実測結果 |
|---|---|
| 実行時刻（日本時間） | 2026年12月6日 00:03頃 |
| 使用モデル | Amazon Nova Lite |
| モデルID | us.amazon.nova-lite-v1:0 |
| AWSリージョン | us-east-1 |
| 入力トークン数 | 15 |
| 出力トークン数 | 108 |
| 合計トークン数 | 123 |
| Lambda実行時間 | 4,993.97 ms |
| 課金対象時間 | 5,346 ms |
| 初期化時間 | 351.23 ms |
| 割り当てメモリ | 128 MB |
| 最大使用メモリ | 92 MB |
| キャッシュ読み取りトークン数 | 0 |
| キャッシュ書き込みトークン数 | 0 |
| 停止理由 | end_turn |

LoRAとQLoRAの違いに関する質問に対し、Amazon Nova Liteから回答が生成された。

ただし、回答内容には以下の誤りがあった。

- QLoRAの正式名称をQuick Low-Rank Adaptationと説明していた。
- QLoRAの特徴をLoRAよりも高速な学習手法として説明していた。
- ベースモデルの重みを4bitに量子化するというQLoRAの重要な特徴が説明されていなかった。

正しくは、QLoRAはQuantized Low-Rank Adaptationであり、量子化したベースモデルの重みを固定し、LoRAのアダプタを学習することで、主にGPUメモリの使用量を削減する手法である。

第5回のRAG演習では、講義資料を検索することによってLoRAとQLoRAの違いを正しく説明できていた。一方、今回のアプリケーションでは講義資料を検索する仕組みがなく、モデルの内部知識による回答に誤りが見られた。

使用モデルやプロンプトなどの条件も異なるため、今回の誤答がRAGの有無だけに起因するとは断定できないが、アプリケーションが正常に動作することと、LLMが正確に回答することは別の評価項目であると考えた。

#### 2. 公開範囲

今回構築したアプリケーションのWeb画面は、CloudFrontのURLからアクセスできる構成である。

一方、チャットAPIにはCognitoによる認証が設定されており、ログインしていない利用者は回答生成機能を利用できない。

Terraformのplanから、以下の設定を確認した。

- API GatewayのPOSTメソッドの認証方式：COGNITO_USER_POOLS
- Cognitoのユーザー作成：allow_admin_create_user_only = true
- S3のパブリックアクセス：ブロック
- CloudFrontの通信：HTTPからHTTPSへのリダイレクト
- CloudFrontからS3へのアクセス：Origin Access Control（OAC）を利用

Cognitoでは管理者によるユーザー登録が必要であり、一般の利用者が自由にサインアップすることはできない。

認証情報を付与せずにAPIを呼び出した結果、HTTP 401が返されたため、未認証の利用者がチャット機能を利用できないことを確認した。

なお、登録されていない利用者によるサインアップ操作や、S3への直接アクセスの拒否については、設定内容から確認したものであり、個別のアクセス試験までは行っていない。

#### 3. 構成

terraform state listを実行し、作成されたAWSリソースの一覧を確認した。

主な構成を以下に示す。

| 役割 | AWSサービス | Terraformリソース |
|---|---|---|
| Web画面の配信 | CloudFront | aws_cloudfront_distribution.website |
| S3へのアクセス制御 | CloudFront OAC | aws_cloudfront_origin_access_control.website |
| Web画面の保存 | S3 | aws_s3_bucket.website |
| S3の公開制限 | S3 | aws_s3_bucket_public_access_block.website |
| S3のアクセスポリシー | S3 | aws_s3_bucket_policy.website |
| HTMLファイルの配置 | S3 | aws_s3_object.index_html |
| JavaScript設定の配置 | S3 | aws_s3_object.config_js |
| CSS・JavaScriptの配置 | S3 | aws_s3_object.frontend |
| 利用者の認証 | Cognito | aws_cognito_user_pool.chatbot |
| 認証クライアント | Cognito | aws_cognito_user_pool_client.chatbot |
| 許可された利用者 | Cognito | aws_cognito_user.allowed[0] |
| APIの受付 | API Gateway | aws_api_gateway_rest_api.chatbot |
| APIの公開ステージ | API Gateway | aws_api_gateway_stage.prod |
| APIの認証 | API Gateway | aws_api_gateway_authorizer.cognito |
| チャット処理 | Lambda | aws_lambda_function.chat |
| Lambdaの実行権限 | IAM | aws_iam_role.chat_lambda |
| Bedrockの利用権限 | IAM | aws_iam_role_policy.chat_lambda_bedrock |
| 実行ログの保存 | CloudWatch Logs | aws_cloudwatch_log_group.chat_lambda |

アプリケーションの処理の流れは以下のとおりである。

1. ブラウザがCloudFrontを通じてS3に保存されたWeb画面を取得する。
2. Cognitoによって利用者を認証する。
3. 利用者の質問をAPI Gatewayで受け付ける。
4. Lambdaが質問を処理し、Amazon Bedrockを呼び出す。
5. Amazon Nova Liteが回答を生成する。
6. 回答がブラウザへ返される。
7. Lambdaの実行情報がCloudWatch Logsに記録される。

Amazon Bedrockの基盤モデルそのものをTerraformで新規作成しているわけではなく、既存のマネージドサービスをLambdaから利用している。

また、Lambdaのログ保存期間は7日間に設定されていることを確認した。

#### 4. 月額費用の試算

利用者100人が1日10回、月20日間利用すると仮定した。

**利用条件**

- 利用者数：100人
- 1人あたりの質問数：10回/日
- 月間稼働日数：20日
- 月間質問数：100 × 10 × 20 = 20,000回

**使用モデル**

Amazon Nova Lite（us.amazon.nova-lite-v1:0）

**推論単価**

AWS公式の解説に掲載されている以下の単価を使用した。

| 項目 | 100万トークンあたりの単価 |
|---|---:|
| 入力 | $0.06 |
| 出力 | $0.24 |

**1回あたりのトークン数（実測値）**

- 入力：15 tokens
- 出力：108 tokens

**月間トークン数**

- 入力：20,000 × 15 = 300,000 tokens
- 出力：20,000 × 108 = 2,160,000 tokens

**月額入力費用**

300,000 ÷ 1,000,000 × $0.06 = $0.0180

**月額出力費用**

2,160,000 ÷ 1,000,000 × $0.24 = $0.5184

**月額推論費用**

$0.0180 + $0.5184 = $0.5364

| 費用項目 | 月額費用（USD） |
|---|---:|
| 入力トークン費用 | $0.0180 |
| 出力トークン費用 | $0.5184 |
| 合計 | $0.5364 |

今回の条件では、月額推論費用は約0.54ドルと試算された。

出力トークン費用が全体の約96.6%を占めており、回答の長さや最大出力トークン数の設定が、推論費用に大きく影響することが分かった。

ただし、今回は1回の短い質問に基づいた試算である。会話履歴を含む長い質問や、RAGによって外部資料を追加する場合には、入力トークン数が増加し、費用も増加する可能性がある。

また、今回の試算はBedrockの推論料金のみであり、Lambda、API Gateway、CloudFront、S3、Cognito、CloudWatch Logsなどの料金や税金は含んでいない。無料利用枠も考慮していない。

**参照URL**

- Amazon Bedrock料金ページ：https://aws.amazon.com/jp/bedrock/pricing/
- AWS公式のNova Lite料金解説：https://aws.amazon.com/blogs/machine-learning/customizing-text-content-moderation-with-amazon-nova/

参照日：2026年12月6日

### AIツールを使った箇所と、自分で確かめた範囲

ChatGPTを利用して、AWSへのデプロイ手順、Terraformの各コマンドの意味、AWSサービスの役割、月額費用の計算方法を整理した。また、実行ログの分析やanswer.mdの作成にも活用した。

一方、Terraformのplanとapplyの実行、APIの認証確認、Lambdaのログ取得、terraform state listによるAWSリソースの確認は、実際に自分でコマンドを実行して結果を取得した。

作業中には、terraform showの出力をsedで処理するコマンドとterraform applyのコマンドが連結され、sedの構文エラーが発生した。

その後、terraform apply day7.tfplanを独立したコマンドとして実行することで、36個のリソースの作成が正常に完了した。

AIから提示されたコマンドについても、そのまま実行するのではなく、コマンドの区切りや処理内容を確認することが重要だと感じた。

### 気づき・疑問

今回の演習では、AIアプリケーションを開発するだけではなく、利用者が安全かつ安定して利用できるように公開・運用するための仕組みを理解できた。

特に、Terraformでインフラをコードとして管理するInfrastructure as Codeの考え方は、環境構築の再現性を高めるうえで有効だと感じた。

また、Lambdaの実行時間は約4.99秒であり、128 MBの割り当てメモリに対して最大使用量は92 MBであった。初期化時間も351.23 ms記録されていたため、今後はメモリ割り当てや初期化処理の違いが応答時間と費用に与える影響について検証したい。

さらに、今回のAmazon Nova Liteの回答では、QLoRAについて誤った説明が生成された。システムとして正常に動作していても、回答の正確性が保証されるわけではないことを実感した。

第4回で学んだLLM-as-a-Judgeによる評価や、第5回で学んだRAGを組み合わせることで、回答品質を継続的に評価・改善できる仕組みを構築したい。

今後は、回答精度、応答速度、セキュリティ、運用費用を総合的に評価し、用途に適したモデルとクラウド構成を検討したい。

### 実装の記録

未実施。

### 発展1の記録

未実施。

### 発展2の記録

未実施。

---

### 片付け

- 片付けの状況：済
- terraform destroyの最後の行：Destroy complete! Resources: 36 destroyed.
- state用のバケットの削除結果：バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。

terraform destroyの実行後、stateに管理中のリソースが残っていないことを確認した。その後、state保存用のS3バケットを削除した。