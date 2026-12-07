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

- STEP 4 の apply の最後の行：`Apply complete! Resources: 36 added, 0 changed, 0 destroyed.`
- STEP 4 の `cloudfront_distribution_id`：`E1O3XZFSWVW5ED`
- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：`HTTP/2 401`
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-07T04:44:24.782000+00:00 2026/12/07/[$LATEST]2f4410b209a14d768c1b129b388c8a35 Using model: us.amazon.nova-lite-v1:0
2026-12-07T04:44:26.764000+00:00 2026/12/07/[$LATEST]2f4410b209a14d768c1b129b388c8a35 Switching to the shared Bedrock role (temporary, for lecture 7): arn:aws:iam::<ACCOUNT_ID>:role/simplechat-shared-bedrock
2026-12-07T04:44:29.966000+00:00 2026/12/07/[$LATEST]2f4410b209a14d768c1b129b388c8a35 Bedrock response: {"output": {"message": {"content": [{"text": "量子コンピュータと古典コンピュータの違いは大きく、以下の要点に集約できます：\n\n1. **基本単位**：\n   - **古典コンピュータ**：ビット（0または1）を基本単位として使用します。\n   - **量子コンピュータ**：量子ビット（クビット）を使用し、0と1のスーパーポジション（重ね合わせ）を表現できます。\n\n2. **情報処理**：\n   - **古典コンピュータ**：論理ゲート（AND、OR、NOTなど）を用いてビットを操作し、計算を行います。\n   - **量子コンピュータ**：量子ゲート（ハドマード、パウリ、CNOTなど）を用いてクビットを操作し、並列処理が可能になります。\n\n3. **並列処理能力**：\n   - **古典コンピュータ**：一度に一つのタスクを実行します。\n   - **量子コンピュータ**：量子並列性により、多くの計算を同時に実行できる可能性があります。\n\n4. **計算能力**：\n   - **古典コンピュータ**：特定のアルゴリズムに対して特定の時間で計算できます。\n   - **量子コンピュータ**：特定の問題（例：素因数分解、データベース検索）に対して古典コンピュータよりも効率的なアルゴリズム（例：Shorのアルゴリズム、Groverのアルゴリズム）があります。\n\n5. **状態**：\n   - **古典コンピュータ**：明確な状態（0または1）しか持てません。\n   - **量子コンピュータ**：クビットの重ね合わせ状態により、一度に多数の状態を表現できます。\n\n6. **デコヒーレンス**：\n   - **古典コンピュータ**：影響を受けません。\n   - **量子コンピュータ**：環境との相互作用により、デコヒーレンス（情報の損失）が発生し、量子状態を保持することが難しい。\n\nこれらの違いにより、量子コンピュータは特定の複雑な問題に対して、古典コンピュータよりも優れた性能を発揮する可能性がありますが、現在の技術ではまだ実用化が進んでおらず、多くの課題が残されています。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 19, "outputTokens": 483, "totalTokens": 502, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-07T04:44:29.983000+00:00 2026/12/07/[$LATEST]2f4410b209a14d768c1b129b388c8a35 REPORT RequestId: b80f122d-1a7e-4e36-8f2e-c2788844c59f        Duration: 6913.07 ms    Billed Duration: 7243 ms        Memory Size: 128 MB Max Memory Used: 92 MB  Init Duration: 329.13 ms
```

- 気づき・疑問：Terraform の plan で作成対象と変更・削除件数を事前に確認できた。自分のアカウントで Bedrock を直接呼ぶと ThrottlingException が発生したが、アプリでは共有 Bedrock への切り替えがログに記録され、回答が返ることを確認できた。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：基礎
- やったこと：Codespaces の再構築、AWS SSO 設定、S3 state の準備、フロントエンドのビルド、Terraform の初期化・検証・plan・apply、Cognito によるログイン、質問への回答生成、未認証 API 呼び出し、Lambda のログと state の確認を行った。
- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
  - 動作：2026-12-07 04:44:24〜04:44:29 UTC（日本時間 13:44）に、量子コンピュータと古典コンピュータの違いを質問した。モデルは `us.amazon.nova-lite-v1:0`、入力 19、出力 483、合計 502 トークン。共有 Bedrock に切り替わり、回答生成に成功した。Lambda の Duration は 6913.07 ms、Billed Duration は 7243 ms、Init Duration は 329.13 ms、メモリ 128 MB のうち最大 92 MB を使用した。
  - 公開範囲：CloudFront の画面は URL を知っていればアクセスできるが、チャット API の POST は Cognito の認証が必要である。未認証の curl では HTTP 401 が返った。S3 の直接公開は禁止されている。Cognito は管理者作成ユーザーのみ許可する設定であり、一般利用者によるサインアップはできない。登録済みのユーザーがログインしてチャットを利用できる。未登録ユーザーのログイン拒否は設定に基づく確認であり、別アカウントでは試していない。
  - 構成：`terraform state list` で管理対象 36 件とデータソース 8 件を確認した。主要な役割とリソースの対応は以下の通り。
    
    | 役割 | リソース |
    | --- | --- |
    | 画面配信 | `aws_cloudfront_distribution.website`、`aws_cloudfront_origin_access_control.website` |
    | 静的ファイル保存 | `aws_s3_bucket.website`、`aws_s3_object.frontend`、`aws_s3_object.index_html`、`aws_s3_object.config_js` |
    | 認証 | `aws_cognito_user_pool.chatbot`、`aws_cognito_user_pool_client.chatbot`、`aws_cognito_user.allowed[0]` |
    | API 受付・認証確認 | `aws_api_gateway_rest_api.chatbot`、`aws_api_gateway_authorizer.cognito`、`aws_api_gateway_method.chat_post`、`aws_api_gateway_integration.chat_post`、`aws_api_gateway_stage.prod` |
    | アプリ処理 | `aws_lambda_function.chat`、`aws_lambda_permission.api_gateway` |
    | LLM 推論 | Amazon Bedrock（既存サービス）、`aws_iam_role.chat_lambda`、`aws_iam_role_policy.chat_lambda_bedrock` |
    | ログ | `aws_cloudwatch_log_group.chat_lambda` |
    | Terraform state | STEP 2 のスクリプトで作成した別の S3 バケット（上記 36 件には含まれない） |

  - 月額試算：利用者 100 人 × 1 日 10 回 × 20 日 = 月 20,000 回と仮定する。Nova Lite のオンデマンド推論の参考単価は入力 $0.06/100万トークン、出力 $0.24/100万トークン。参照先：[Amazon Bedrock 料金ページ](https://aws.amazon.com/bedrock/pricing/)、[単価の照合（ModelEOL、2026-12-05 更新）](https://modeleol.com/pricing)。公式料金ページの該当モデルの単価を直接抽出できなかったため、照合先の標準料金を試算の前提とした。
    - 入力費用：20,000 × 19 × 0.06 / 1,000,000 = $0.0228
    - 出力費用：20,000 × 483 × 0.24 / 1,000,000 = $2.3184
    - 合計：**$2.3412/月**（約 $2.34）
    - 無料利用枠・クレジットを差し引く前の推論費用のみ。Lambda、API Gateway、CloudFront、S3、CloudWatch Logs、Cognito などの料金は含まない。無料利用枠の適用条件や実請求額は未確認。今回は共有 Bedrock で実測したが、この試算は通常のオンデマンド料金を仮定したものであり、実際の請求額ではない。1回の質問の測定値であり、会話履歴や出力の長さにより費用は変動する。
- AI ツールを使った箇所と、自分で確かめた範囲：ChatGPT を用いて環境構築手順の確認、エラーの解釈、plan の確認、ログの整理、月額試算、答案の文章化を行った。Codespaces でのコマンド実行、AWS 認証、デプロイ、アプリでのログインと質問、curl、ログ取得、state list の確認は自分で行った。
- 気づき・疑問：認証の有無で API の利用可否が変わることを実際に確認できた。また、今回の推論では出力トークン数が入力より大幅に多く、費用の大部分を出力が占めた。会話が長くなった場合や同時アクセスが増えた場合には、処理時間と費用がどの程度変化するかが気になった。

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

- 片付けの状況：済（Terraform 管理対象 36 件と state 用 S3 バケットの削除完了。AWS コンソールでの残存リソースの最終確認は未実施）
- `terraform destroy` の最後の行：`Destroy complete! Resources: 36 destroyed.`
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：`バケット simplechat-tfstate-<ACCOUNT_ID>-us-east-1 を削除しました。`
  - state に管理中のリソースがないことを確認。Versions 9 件、DeleteMarkers 5 件を削除した。
