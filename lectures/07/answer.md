# 第7回 解答

## 演習

- STEP 3 の plan の最後の行：
  Plan: 36 to add, 0 to change, 0 to destroy.

- STEP 3 の plan のうち、`aws_lambda_function.chat` のブロック：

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

- STEP 4 の apply の最後の行：
  Apply complete! Resources: 36 added, 0 changed, 0 destroyed.

- STEP 4 の `cloudfront_distribution_id`：
  E2UGJTXNR34FN1

- STEP 5 のログイン前の API の結果：
  HTTP/2 401

- STEP 5 の Lambda のログ：

```text
2026-12-14T05:51:25.086000+00:00 2026/12/14/[$LATEST]7101494e6ef344debba37f8623f187ef Using model: us.amazon.nova-lite-v1:0
2026-12-14T05:51:25.934000+00:00 2026/12/14/[$LATEST]7101494e6ef344debba37f8623f187ef Bedrock response: {"output": {"message": {"content": [{"text": "Hello! How can I assist you today? If you have any questions or need information on a particular topic, feel free to ask. Whether it's about science, technology, history, or something else, I'm here to help. If you're looking for advice or just want to chat, I'm all ears! What would you like to discuss?"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 1, "outputTokens": 76, "totalTokens": 77, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-14T05:51:25.947000+00:00 2026/12/14/[$LATEST]7101494e6ef344debba37f8623f187ef REPORT RequestId: e00ff9de-ed7d-4630-ace4-d574b252114e    Duration: 2605.87 ms   Billed Duration: 2933 ms Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 326.73 ms
```

- 気づき・疑問：
  Terraformを使うことで、複数のAWSサービスをまとめて構築できることが分かった。また、デプロイ前にplanを確認することが重要だと感じた。

## 宿題

- どこまで進んだか：実装

- やったこと：
  Terraformを使用してAWSにチャットアプリをデプロイした。ブラウザからログインして質問を送り、回答が返ることを確認した。また、認証されていないAPIへのアクセスとCloudWatch Logsを確認した。

- 基礎の記録：

### 動作

ブラウザから「Hello」と入力し、正常に回答が返ることを確認した。

| 項目 | 結果 |
|---|---|
| 実行日時 | 2026年12月14日 14:51 JST |
| モデル | us.amazon.nova-lite-v1:0 |
| 入力トークン数 | 1 |
| 出力トークン数 | 76 |
| 合計トークン数 | 77 |
| Lambda実行時間 | 2605.87 ms |
| メモリ設定 | 128 MB |
| 最大メモリ使用量 | 90 MB |

### 公開範囲

CloudFrontのURLからログイン画面にアクセスできる。
ただし、チャット機能を利用できるのは、登録されたメールアドレスで認証されたユーザーのみである。
自由にサインアップすることはできない。
未認証の状態でAPIにアクセスした結果、HTTP 401が返った。

### 構成

| AWSサービス | 役割 |
|---|---|
| CloudFront | Web画面の配信 |
| S3 | フロントエンドのファイルとTerraform stateの保存 |
| Cognito | ユーザー認証 |
| API Gateway | APIの受付と認証 |
| Lambda | アプリケーションの処理 |
| Amazon Bedrock | AIによる回答生成 |
| CloudWatch Logs | 実行ログの記録 |

### 月額試算

以下の利用条件を仮定した。

- 利用者：100人
- 1日あたりの質問数：1人10回
- 月間利用日数：20日
- 月間質問数：100 × 10 × 20 = 20,000回
- 1回あたりの入力：1トークン
- 1回あたりの出力：76トークン

Amazon Nova Liteの単価（us-east-1）：

- 入力：100万トークンあたり0.06 USD
- 出力：100万トークンあたり0.24 USD

計算：

20,000 × (1 × 0.06 + 76 × 0.24) / 1,000,000
= 0.366 USD/月

推論の月額費用は約0.37 USDとなった。
無料利用枠は適用していない。
Lambda、API Gateway、CloudFront、S3、
CloudWatch Logsなどの料金は含まれていない。
実際には質問の長さや会話履歴によって費用が変わる。

参考：https://aws.amazon.com/bedrock/pricing/

- AI ツールを使った箇所と、自分で確かめた範囲：
  ChatGPTを利用して、作業手順の確認、料金の計算、
  解答の整理を行った。
  AWSへのログイン、Terraformの実行、ブラウザでの
  動作確認、APIの認証確認、ログの取得は自分で行った。

- 気づき・疑問：
  AWSの複数のサービスを組み合わせることで、
  認証機能を持つAIアプリを公開できることが分かった。
  また、クラウドでは動作だけでなく、
  セキュリティや利用料金も考える必要があると感じた。

### 実装 の記録
- 変更したところと理由：
  `simplechat/lambda/index.py` の `maxTokens` を512から16に変更した。最大出力トークン数が回答の長さや実行時間にどのような影響を与えるかを確認するためである。

- plan の差分（最後の行と、変わるリソース）：
  Lambdaのコードを変更し、再デプロイした。変更対象は `aws_lambda_function.chat` である。

- 変更の前後の結果（同じ質問での違い）：

  同じモデルを使用し、変更前後で「Hello」という質問を送った。

  | 項目 | 変更前 | 変更後 |
  |---|---:|---:|
  | maxTokens | 512 | 16 |
  | 入力トークン数 | 1 | 1 |
  | 出力トークン数 | 76 | 16 |
  | 合計トークン数 | 77 | 17 |
  | 実行時間（ms） | 2605.87 | 2529.88 |
  | 最大メモリ使用量（MB） | 90 | 90 |
  | stopReason | end_turn | max_tokens |

  変更後の回答：

  Hello! How can I assist you today? If you have any questions or need

  出力トークン数は約78.9%減少したが、回答が途中で切れた。実行時間も少し短くなったが、1回の結果だけでは性能が改善したとは判断できない。

- 戻し方と、戻した結果：
  `maxTokens` を16から512に戻し、Terraformで再デプロイした。

  ```text
  Apply complete! Resources: 0 added, 1 changed, 0 destroyed.
  ```

  再び「Hello」と入力したところ、途中で切れずに回答が返ることを確認した。出力トークン数を制限する際には、費用だけでなく回答の品質も考慮する必要があると分かった。

### 発展1 の記録

### 発展2 の記録

## 片付け

- 片付けの状況：済（2026年12月14日）
- `terraform destroy` の最後の行：

```text
Destroy complete! Resources: 36 destroyed.
```

- state 用のバケットの削除：

```text
Versions: 15 件を削除しました。
DeleteMarkers: 8 件を削除しました。
バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。
```