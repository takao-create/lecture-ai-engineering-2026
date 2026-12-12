# 第7回 解答

## 演習の準備（local のVS Codeで第7回の準備をしたい

1. VS CodeにDev Containers拡張機能を用意する
2. コマンドパレットから`Dev Containers: Reopen in Container`を実行する 
3. コマンドパレットから`Developer: Reload Window`を実行する

### VS Codeを開き直したりしたらすること

VS Codeやターミナルを開き直しても、AWSのリソースやTerraformのstateは消えない。ただし、ターミナルの現在位置と`export AWS_PROFILE=...`の設定は引き継がれないことがある。次の順で確認する。

1. 新しいターミナルを開き、Terraformのディレクトリへ移動

```bash
cd /workspaces/aie-exercises/simplechat/terraform
```
`terraform output`はTerraformの設定とstateがあるこのディレクトリで実行する。

2. AWSプロファイルを、このターミナルで使うよう設定

```bash
export AWS_PROFILE=lecture-practical-ai-engineering
```

`export`は環境変数を設定する。新しいターミナルを開くたびに実行。ログイン期限切れのエラーが出た場合だけ、次のコマンドで再ログインする。

```bash
aws sso login --use-device-code --profile lecture-practical-ai-engineering
```

3. APIのURLを取得して確認する

```bash
terraform output -raw chat_api_endpoint

↓ こっちの方が好みかもしれない

printf 'chat_api_endpoint: %s\n' "$(terraform output -raw chat_api_endpoint)"
```

chat_api_endpoint は、チャットの質問を送るAPI の URLです。画面の裏側で使われる。ターミナルから直接呼ぶ場合もこちらを使う。ログイン情報なしで呼ぶと、演習のとおり 401 が返る。

4. APIのcloudfront_urlを取得する

```bash
terraform output -raw cloudfront_url
↓
printf 'cloudfront_url: %s\n' "$(terraform output -raw cloudfront_url)"
```
`terraform output`はstateに保存された出力値を読み、`-raw`はURLを引用符などで囲まずに表示する。`https://...`のURLが表示されることを確認。`Backend initialization required`と出た場合は、このディレクトリで`terraform init -backend-config=backend.hcl`を実行してからやり直す。


### AWSの準備

・STEP 1　でやったこと
1. Vs Codeのターミナルで`aws configure sso --use-device-code`を実行する
2. problem.mdの手順に従って「表示される質問」に対応する「入力する値」を入れていく
3. 途中でブラウザが開くので、 Then enter the code: の後に続くコードがブラウザに表示されているものと同じであることを確認して、ブラウザ側の「確認して続行」→「アクセスを許可」と進む
4. Vs Codeのターミナルに`aws configure list-profiles`を入力して[`lecture-practical-ai-engineering`]が戻るか確認する　※戻るならプロファイルの設定はできている
5. Vs Codeで`aws sts get-caller-identity --profile lecture-practical-ai-engineering`を実行し、JSONでアカウントが戻ってくるならログインできているってことらしい
6. Vs Codeで`export AWS_PROFILE=lecture-practical-ai-engineering`を実行し、以降このプロファイルを使うようにする
7. `aws bedrock-runtime converse --model-id us.amazon.nova-lite-v1:0 --messages '[{"role":"user","content":[{"text":"Hello"}]}]' --query 'output.message.content[0].text' --output text` を実行して返事が戻ってくるのを確認

・STEP 2　でやったこと
1. リポジトリ直下で`./simplechat/scripts/setup-state-bucket.sh`を実行
2. `cd simplechat/frontend`を実行　※ディレクトリを移動する
3. `npm ci`を実行　※ビルドに必要な部品をインストール
4. `npm run build`を実行　※画面をビルドする
5. `cd ../terraform`を実行 ※terraformを実行するディレクトリへ移動

・STEP 3

・作業に入る前に
第7回のproblem.mdに、
- `backend.hcl` にはアカウント ID が含まれます。`.gitignore` で、Git に入らないようにしてあります
とあるが、これは`simplechat/.gitignore`のことを指している リポジトリ直下の`.gitignore`のことではない

※ VS Codeやターミナルを開き直した後の復帰手順は、上の「VS Codeを開き直した後にSTEP 5へ戻る」を参照


1. `cp terraform.tfvars.example terraform.tfvars`を実行し、`simplechat/terraform` に、設定値のファイルを作る
2. `terraform.tfvars`を開く
3. `allowed_account_ids`について、コメントアウトを解除した上`aws sts get-caller-identity --profile lecture-practical-ai-engineering`の戻り値におけるAccountの値に置き換える
4. `allowed_emails` の `you@example.com`について、`aws sts get-caller-identity --profile lecture-practical-ai-engineering`の戻り値にあるメールアドレスに書き換える

※ `Error loading SSO Token`や`token has expired`が出た場合は、`aws sso login --use-device-code --profile lecture-practical-ai-engineering`を実行して再度認証する

5. `terraform init -backend-config=backend.hcl`	を実行する　※ダウンロード中に通信エラーになることがあるが、焦らず再実行すればOK
6. `terraform fmt -check`を実行する　※Terraform の書式を確認する　これは何も出ないのが正常
7. `terraform validate`を実行する　※Terraform の設定が文法的に正しく、設定同士に矛盾がないかを確認 `Success! The configuration is valid.`と出れば正常
8. `terraform plan -out=day7.tfplan`を実行する

・STEP 4
1. `terraform apply day7.tfplan`を実行する　※`no-reply@verificationemail.com`より、Your username is "設定したmail address" and temporary password is "設定された仮パスワード"　が設定したmail addressに送られてくる
2. `terraform output`を実行する ※ここで表示される`cloudfront_url`がアプリのurlらしい

### Webアプリを動かしてみる

・STEP 5
1. `cloudfront_url`にアクセスし、設定したメールアドレス、設定された仮パスワードでログイン、本パスワードを任意に設定する
2. `Bedrock LLM チャットボット`のページにて会話ができることを確認する
3. `curl -i -X POST "$(terraform output -raw chat_api_endpoint)" -H 'Content-Type:application/json' -d '{"message":"hello","conversationHistory":[]}'` を実行　401認証エラーになることを確認

	・3. のコマンドの意味が知りたい
	- `curl`はHTTPリクエストを送る。`-i`はHTTPステータスとヘッダーを表示し、`-X POST`はPOSTリクエストを指定
	- `-H`は「本文はJSON形式」と伝え、`-d`は送信するJSON本文を指定
	- この呼び出しにはログイン情報がないため、`401`が返れば確認成功。これはLambdaを呼び出さないので、Lambdaログは出ない

4. `aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`を実行する

## 演習

<!-- アカウント ID・メールアドレス・トークン・パスワード・画面の URL は書かないでください。`aws sts get-caller-identity` の `Arn` にはメールアドレスが含まれるので貼りません。plan は、problem.md の STEP 3 の手順 5 のコマンド（`terraform show -no-color day7.tfplan | sed ...`）の結果から貼ります。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 3 の plan の最後の行：
	`Plan: 36 to add, 0 to change, 0 to destroy.`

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
      + source_code_hash               = "brxEawySDbKyPxuBaYHMWxOTTst568fAsfmeVyulcu0="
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
	`website_bucket_name = "simplechat-web-26bd6f64ca54c45ba051c097d5"`
- STEP 4 の `cloudfront_distribution_id`：
	`cloudfront_distribution_id = "ETGHMJ34EKGV3"`

- STEP 5 のログイン前の API の結果（`curl` の 1 行目）：
	HTTP/2 401 
- STEP 5 の Lambda のログ（STEP 5 の手順 7 のコマンドで表示された行）：

```text
2026-12-02T21:22:03.090000+00:00 2026/12/02/[$LATEST]9eb6c2b4bcca4236921269717870e407 Using model: us.amazon.nova-lite-v1:0
2026-12-02T21:22:04.061000+00:00 2026/12/02/[$LATEST]9eb6c2b4bcca4236921269717870e407 Bedrock response: {"output": {"message": {"content": [{"text": "おはようございます！今日も素晴らしい一日になりますように。何かお手伝いできることはありますか？朝の時間を有効に使って、目標や計画を立てるのもいいかもしれませんね。楽しい一日をお過ごしください！"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 4, "outputTokens": 55, "totalTokens": 59, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-02T21:22:04.071000+00:00 2026/12/02/[$LATEST]9eb6c2b4bcca4236921269717870e407 REPORT RequestId: e4443fd9-9eb9-4bce-97e7-38694c83548b  Duration: 990.00 ms     Billed Duration: 990 ms Memory Size: 128 MB     Max Memory Used: 90 MB
```

- 気づき・疑問：<br>
STEP 1~5までproblem.mdの手順に沿って進めることはできたものの、全体の構成・仕組みはまだ理解しきれていない。とはいえ、STEP 5においては、ログイン済み画面からの質問と、認証なしのAPI呼び出しでは処理経路が異なることを学んだ。認証なしのcurlは401になり、Lambdaは実行されない。一方、ログイン後の質問ではLambdaが動き、その実行記録がCloudWatch Logsに残る。aws logs tailは質問を送るコマンドではなく、保存済みの記録を探すコマンドで、--since 10mは実行時点から10分前までを対象にするようだ。初回実行においては、手順を確認したり、記録したりしている間に10分が経過してしまったようで、何も出力されずとても混乱した。また、STEP 5の手順7、`aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`の実行における、「Lambdaのログ」とは何か、実行して表示された出力全体を貼れば良いのか？など判断に困った。

## 宿題

<!-- 基礎・実装・発展1・発展2の順に進め、できたところまで書いて提出します。 -->

- どこまで進んだか：発展1

### 基礎 の記録

- やったこと：<br>
	1. cloudfront_url よりログイン
	2. Bedrock LLM チャットボットに対し、「おはようございます」とごく短い文章を送る
	3. 回答が戻ることを確認後、ターミナルで`aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`を実行
	4. 出力されたlambda ログから読み取り、以下のように記録

- 基礎の記録（動作・公開範囲・構成・月額試算。実装・発展1・発展2 は下の欄に書きます）：
	- 動作
	
	| 項目| 内容| 意味|
	|---|---|---|
	| Using model| us.amazon.nova-lite-v1:0| 使ったモデル名|
	| inputTokens| 4| 入力トークン数|
	| outputTokens| 55| 出力トークン数|
	| Duration| 990.00 ms| 関数の実行にかかった時間|
	| ログ時刻（UTC）| 2026-12-02T21:22:04.061000+00:00| 質問が処理された時刻|

	- 公開範囲

	| 項目| 状況|
	|---|---|
	| Web アプリ| cloudfront_url を知っていればログイン画面を開ける|
	| ログイン| allowed_emails に登録されたメールアドレスだけがログイン可能|
	| サインアップ| ログイン画面にはCreate Accountがなく、新規サインアップは不可 仮に増やすなら、管理者が allowed_emails の末尾に追加し、plan(STEP 3)とapply(STEP 4)を実行してやる必要がある|
	| API| APIのURLには chat_api_endpoint でアクセス可能ではあるが、ログインなしのリクエストでは`401`になる|

	- 構成 ※ 回答を生成しているモデルを除き、terraform state listにて確認

	| 役割| リソース|
	|---|---|
	| 画面の配信| aws_cloudfront_distribution.website|
	| 画面ファイルの保存| aws_s3_bucket.website, aws_s3_object.config_js, aws_s3_object.index_html, aws_s3_object.frontend|
	| 認証| aws_cognito_user_pool.chatbot, aws_cognito_user_pool_client.chatbot, aws_cognito_user.allowed[0]|
	| APIの入口| aws_api_gateway_rest_api.chatbot, aws_api_gateway_resource.chat, aws_api_gateway_method.chat_post, aws_api_gateway_authorizer.cognito, aws_api_gateway_integration.chat_post, aws_api_gateway_deployment.chatbot, aws_api_gateway_stage.prod|
	| アプリの処理| aws_lambda_function.chat|
	| 回答の生成| Amazon Bedrock（モデルID: us.amazon.nova-lite-v1:0）|
	| ログ| aws_cloudwatch_log_group.chat_lambda|

	- 月額試算　※ STEP 5のログを参照

	| 項目| 内容|
	|---|---|
	| 月当たり利用数| 20,000回 （利用者100人 × 1日10回 × 20日）|
	| 入出力トークン数| "inputTokens": 4, "outputTokens": 55, "totalTokens": 59|
	| 入力・出力単価（1,000トークンあたり）| 入力：$0.00006、出力：$0.00024　※1|
	
	※1 us.amazon.nova-lite-v1のトークンあたり単価については、公式チャットbotの案内「参考料金: 以前の情報では、Nova Lite の料金は入力トークン1,000あたり $0.00006、出力トークン1,000あたり $0.00024 です。」に基づく　現在のNova Lite v1(us.amazon.nova-lite-v1:0)の単価は確認できなかった

	よって、以下のようになる

	- 入力：20,000 × 4 ÷ 1,000 * $0.00006 = $0.0048
	- 出力：20,000 × 55 ÷ 1,000 * $0.00024 = $0.264
	- 合計:$0.2688(約 $0.27/月)

	また、この試算は毎回の質問がログの1回分と同じトークン数だと仮定した推論料金だけで、会話履歴や他のAWSサービス料金は含まず

- AI ツールを使った箇所と、自分で確かめた範囲：
	Copilot Chatに、Lambdaログの項目、公開範囲・構成の整理、月額試算の計算方法について相談しながら進めた。自分では、Web画面から質問して回答が返ること、ログのモデルID・トークン数・実行時間、ログインなしのAPI呼び出しが401になることを確認した。上述の通りではあるが、Nova Lite v1(us.amazon.nova-lite-v1:0)の料金単価は公式チャットbotの過去の参考情報を用いた。当該モデルの正確な現行価格は確認できていない。

- 気づき・疑問：
	今回の仮定と参考単価による推論費用だけを見ると、1ドル＝160円として換算しても月50円にもならない。企業全体の費用や、チャットbot導入が得かどうかまでは分からないものの、各企業が自社の問い合わせ窓口における初手の対応を、人間の担当者からチャットbotへの置き換えを推進しているのも合点がいくなと思った。一方、チャットbotが顧客体験の入口となることから、その出来栄えが企業価値に直結する部分もあると考えると、その品質は「とりあえずチャットbotを実装しました」では済まないような気がする。
	とはいえ、実際の費用や利用数は業態によって異なり、法改正や情勢の変化で問い合わせ数も大きく上下しうる。企業はこうした変動をどう扱っているのだろうかという疑問はある。

### 実装 の記録

<!-- 実装まで進んだら書きます。 -->
- やったこと
	1. 変更前モデルに、質問を行い、lambdaログを記録
	2. simplechat/terraform/terraform.tfvarsにおける、model_id = "us.amazon.nova-lite-v1:0" を "us.amazon.nova-2-lite-v1:0" と書き換え保存
	3. ターミナルで`terraform plan -out=day7.tfplan`を実行し、差分を記録
	4. ターミナルで`terraform apply day7.tfplan`を実行し、チャットの回答に使うモデルを切り替える


- 変更したところと理由：

	- 変更したところ

	| 対象ファイル| 変更箇所| 変更内容|
	|---|---|---|
	|simplechat/terraform/terraform.tfvars| model_id| us.amazon.nova-2-lite-v1:0|

	- 理由

	宿題・基礎において、Nova Lite v1(us.amazon.nova-lite-v1:0)を用いたが、当該モデルの入力・出力の単価は、[Amazon Bedrock の料金ページ](https://aws.amazon.com/bedrock/pricing/) から正確に得ることができなかった。宿題・実装において試用するAmazon Nova 2 Liteであれば、公式ページに記載があり、宿題・基礎で用いたモデルのコストと比べてどうなったと考えられるか確認可能である。

- plan の差分（最後の行と、変わるリソース）：
	- 差分の確認として`terraform plan -out=day7.tfplan`を実行した結果
		Plan: 0 to add, 1 to change, 0 to destroy.

		- 変わるリソース
		resource "aws_lambda_function" "chat"（環境変数 MODEL_ID の更新、update in-place）

		- 最後の行
		Changes to Outputs:
		~ model_id                   = "us.amazon.nova-lite-v1:0" -> "us.amazon.nova-2-lite-v1:0"


- 変更の前後の結果（同じ質問での違い）：
	- 質問：　運動会における徒競走において、ゴール直前で4位の人を抜くことができました。私は何位でゴールしましたか？

	- 変更前：Nova Lite v1(us.amazon.nova-lite-v1:0)の回答<br>
	ゴール直前で4位の人を抜くことができたとすれば、あなたは4位の人を抜いた時点で3位になりました。そしてそのままゴールしたということなので、あなたは3位でゴールしました。

	- 変更後：Nova 2 Lite(us.amazon.nova-2-lite-v1:0) ※文頭の"\"は見出し扱いを避けるため付与したもの<br>
	\### **運動会における徒競走で、ゴール直前で4位の人を抜いた場合、あなたは何位でゴールしたのでしょうか？**\n\nこの問題の答えは、**3位**です。\n\n#### **理由と説明**\n\n1. **競走における順位の考え方**\n   - 競走では、**先頭にいる人が1位、2番目が2位、3番目が3位、4番目が4位**となります。\n   - 「4位の人を抜く」ということは、その4位の人より先にゴールするということになります。\n\n2. **「4位の人を抜く」とは？**\n   - ゴール直前で「4位の人を抜いた」ということは、あなたはその時点で4位だった人よりも速くゴールしたことを意味します。\n   - つまり、あなたはその4位の人を「5位から4位に」ならした（または4位だった人を抜いて、その位置にいた人を追い越した）ことになります。\n\n3. **順位の変化**\n   - 仮に、ゴール直前の順位が以下のようだったとします（前から順に記載）：\n     - 1位：Aさん  \n     - 2位：Bさん  \n     - 3位：Cさん  \n     - 4位：Dさん（あなた）  \n     - 5位：Eさん  \n   - あなたがDさん（4位）を抜いたとすると、あなたの順位は**3位**になります。\n   - 具体的には、ゴール直前でCさん（3位）を抜いたことになります（もしCさんがあなたを妨げなかったと仮定して）。\n\n4. **結論**\n   - したがって、**「ゴール直前で4位の人を抜くことができた」**ということは、**あなた自身がその時点で5位だった可能性もありますし、4位だった可能性もあります**が、結果として、**その人を抜いて3位になる**ことになります。\n   - （もしあなたがもともと4位だった場合、4位の人を抜くことはできません。なので、あなたがもともと5位で、その人を抜いて4位から3位への昇位という解釈が適切です。）\n\n> ✅ **答え：3位でゴールしました。**\n\n---\n\n### 追加の補足\n\n- このような問題は「論理パズル」の一種で、**「抜く」という行為が現在の順位

	- 結果と感想：<br>
	Nova Lite v1と比較して、Nova 2 Liteは説明がずっと長い上、順位の説明も矛盾している。また、正答は4位である問題に対して「4位の人を抜いたなら3位」という誤りについては両モデルとも同じである。どちらも【会話をクリア】した後に全く同じ質問をしたにも関わらず、変更前は"inputTokens": 30, 変更後は"inputTokens": 74 と値が異なっていた。この差はmodelのトークナイザーの違いによる分割・計上のされかたの違いによって生じている可能性がある。
	まとめとして、今回のNova Lite v1 を Nova 2 Lite に置き換えた試行においては、入力が30から74、出力が42から512トークンに増え、stopReasonもmax_tokensにより途中で切れており、実行時間も長かったことが確認された。

- 戻し方と、戻した結果：<br>
	1. simplechat/terraform/terraform.tfvarsにおける、model_id = "us.amazon.nova-2-lite-v1:0" を "us.amazon.nova-lite-v1:0" と書き換え保存
	2. ターミナルで`terraform plan -out=day7.tfplan`を実行し、差分を確認<br>
		model_id = "us.amazon.nova-2-lite-v1:0" -> "us.amazon.nova-lite-v1:0"
	3. ターミナルで`terraform apply day7.tfplan`を実行し、チャットの回答に使うモデルを切り替える
	4. WebBedrock LLM チャットボットのWebページから適当なチャットを送り、`aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`で返される Using modelの行を確認する<br>
		Using model: us.amazon.nova-lite-v1:0

- コストの比較：<br>
	公式のAmazon Nova 2 LiteにおけるStandard Tierによると、単位は100万トークンあたりで、入力が$0.36、出力が$3.01となっている
	したがって、今回の試行におけるそれぞれのコストは以下の通りとなる

	- Nova 2 Lite(us.amazon.nova-2-lite-v1:0)
		- 入力: 74 ÷ 1,000,000 × $0.36 = $0.00002664
		- 出力: 512 ÷ 1,000,000 × $3.01 = $0.00154112
		- 合計: $0.00156776

	- Nova Lite v1(us.amazon.nova-lite-v1:0)
		- 入力: 30 ÷ 1,000 × $0.00006 = $0.00000180
		- 出力: 42 ÷ 1,000 × $0.00024 = $0.00001008
		- 合計: $0.00001188

#### Lambda log

- Nova Lite v1(us.amazon.nova-lite-v1:0)
	'''
	2026-12-04T23:48:02.737000+00:00 2026/12/04/[$LATEST]e3e9972d0a5e4fde9a00504a1cb5b24f Using model: us.amazon.nova-lite-v1:0
2026-12-04T23:48:03.690000+00:00 2026/12/04/[$LATEST]e3e9972d0a5e4fde9a00504a1cb5b24f Bedrock response: {"output": {"message": {"content": [{"text": "ゴール直前で4位の人を抜くことができたとすれば、あなたは4位の人を抜いた時点で3位になりました。そしてそのままゴールしたということなので、あなたは3位でゴールしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 30, "outputTokens": 42, "totalTokens": 72, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-04T23:48:03.695000+00:00 2026/12/04/[$LATEST]e3e9972d0a5e4fde9a00504a1cb5b24f REPORT RequestId: b592cc00-df79-43b8-8bc9-4827653ded7c  Duration: 3252.74 ms     Billed Duration: 3569 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 315.78 ms
	'''

- Nova 2 Lite(us.amazon.nova-2-lite-v1:0)
	'''
	2026-12-05T00:22:34.624000+00:00 2026/12/05/[$LATEST]b7e214ebaa0b461f906acb7dfbecfb94 Using model: us.amazon.nova-2-lite-v1:0
2026-12-05T00:22:38.573000+00:00 2026/12/05/[$LATEST]b7e214ebaa0b461f906acb7dfbecfb94 Bedrock response: {"output": {"message": {"content": [{"text": "### **運動会における徒競走で、ゴール直前で4位の人を抜いた場合、あなたは何位でゴールしたのでしょうか？**\n\nこの問題の答えは、**3位**です。\n\n#### **理由と説明**\n\n1. **競走における順位の考え方**\n   - 競走では、**先頭にいる人が1位、2番目が2位、3番目が3位、4番目が4位**となります。\n   - 「4位の人を抜く」ということは、その4位の人より先にゴールするということになります。\n\n2. **「4位の人を抜く」とは？**\n   - ゴール直前で「4位の人を抜いた」ということは、あなたはその時点で4位だった人よりも速くゴールしたことを意味します。\n   - つまり、あなたはその4位の人を「5位から4位に」ならした（または4位だった人を抜いて、その位置にいた人を追い越した）ことになります。\n\n3. **順位の変化**\n   - 仮に、ゴール直前の順位が以下のようだったとします（前から順に記載）：\n     - 1位：Aさん  \n     - 2位：Bさん  \n     - 3位：Cさん  \n     - 4位：Dさん（あなた）  \n     - 5位：Eさん  \n   - あなたがDさん（4位）を抜いたとすると、あなたの順位は**3位**になります。\n   - 具体的には、ゴール直前でCさん（3位）を抜いたことになります（もしCさんがあなたを妨げなかったと仮定して）。\n\n4. **結論**\n   - したがって、**「ゴール直前で4位の人を抜くことができた」**ということは、**あなた自身がその時点で5位だった可能性もありますし、4位だった可能性もあります**が、結果として、**その人を抜いて3位になる**ことになります。\n   - （もしあなたがもともと4位だった場合、4位の人を抜くことはできません。なので、あなたがもともと5位で、その人を抜いて4位から3位への昇位という解釈が適切です。）\n\n> ✅ **答え：3位でゴールしました。**\n\n---\n\n### 追加の補足\n\n- このような問題は「論理パズル」の一種で、**「抜く」という行為が現在の順位"}], "role": "assistant"}}, "stopReason": "max_tokens", "usage": {"inputTokens": 74, "outputTokens": 512, "totalTokens": 586, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
2026-12-05T00:22:38.586000+00:00 2026/12/05/[$LATEST]b7e214ebaa0b461f906acb7dfbecfb94 REPORT RequestId: 1af4f30f-5fd8-4b3f-9fc3-d51f936c8d8d  Duration: 5767.06 ms     Billed Duration: 6128 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 359.96 ms
	'''

### 発展1 の記録

- 変更前の確認・準備

	1. `terraform output model_id`を実行し、現在のモデルIDを確認する
		"us.amazon.nova-lite-v1:0"

	2. 環境変数にGEMINI_API_KEYをセット
		- Codespaces
		 	test -n "$GEMINI_API_KEY" && echo "API key is set"

		- VsCode
			1. cd /workspaces/aie-exercises
			2. set -a # 自動エクスポートを有効化
			3. source .env
			4. set +a # 元に戻す
			5. test -n "$GEMINI_API_KEY" && echo "GEMINI_API_KEY is set"

	3. problem.md の Gemini API に接続する手順 に基づき以下を実行

		```bash
		curl -s "https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent" \
  		-H "x-goog-api-key: $GEMINI_API_KEY" -H "Content-Type: application/json" \
  		-d '{"contents":[{"role":"user","parts":[{"text":"桃太郎の話を3行で教えて"}]}]}' 
		```
	4. `aws sts get-caller-identity`を実行し、AWSアカウントを確認する
		JSON形式でアカウント情報が確認できるなら、OK

	5. 作成前の確認として、`aws secretsmanager describe-secret --secret-id simplechat/gemini-api-key --query Name --output text`を実行する
		当たり前だが現時点ではgemini-api-keyが無いので、ResourceNotFoundExceptionが戻る

	6. index.py, lambda.tf, terraform.tfvarsを変更する
		- `simplechat/lambda/index.py`
    		- Gemini API用に、会話履歴を `contents` 形式に変換した。会話履歴の `assistant` は、Geminiへ送るとき `model` に変換した。
    		- `urllib.request` でGemini APIへPOSTし、APIキーはSecrets Managerから取得するようにした。
    		- Geminiの応答から `candidates[0].content.parts[0].text` を読み取るようにした。
		- `simplechat/terraform/lambda.tf`
    		- Secrets Managerのシークレットを名前で参照し、Lambdaにその値を読むIAM権限を追加した。
    		- シークレットのARNをLambdaの環境変数に渡すようにした。APIキーの値はTerraformに渡していない。
  		- `simplechat/terraform/terraform.tfvars`
    		- `model_id` を `us.amazon.nova-lite-v1:0` から `gemini-3.5-flash-lite` に変更した。
	
	7. `terraform show day7.tfplan`を実行する
		Plan: 1 to add, 1 to change, 0 to destroy.

		Changes to Outputs:
		~ model_id                   = "us.amazon.nova-lite-v1:0" -> "gemini-3.5-flash-lite"

	8. `terraform apply day7.tfplan`を実行する
	
<!-- 発展1 まで進んだら書きます。API キーは書きません。 -->

- 接続先と、使ったモデル：
	- 接続先：https://generativelanguage.googleapis.com/v1beta/models/gemini-3.5-flash-lite:generateContent
	- 使ったモデル：gemini-3.5-flash-lite
	- 利用の制限：無料枠では一部モデルへのアクセスに制限があるとのこと [`Gemini Developer API pricing`](https://aistudio.google.com/docs/pricing)
- API の仕様（認証・リクエストとレスポンスの形）：<br>
	- 認証：-H "x-goog-api-key: $GEMINI_API_KEY"　の形でHTTPヘッダーで送っている
	- リクエスト：-d '{"contents":[{"role":"user","parts":[{"text":"桃太郎の話を3行で教えて"}]}]}　の形のJSON
	- レスポンス：candidates[0].content.parts[0].text
- API キーの渡し方：<br>
	- 直接テストでの方法
		上の変更前の確認・準備の通り、環境変数にセットする形でGEMINI_API_KEYを渡す
	- Lambdaにおける方法
		Lambdaが環境変数でシークレットのARNを受け取り、Secrets Managerからキーを取得する
- 観測した失敗と、その原因・修正の根拠：<br>
	- 上の変更前の確認・準備のbash curl -s... を実行した結果、成功のレスポンスを観測しており、429などの利用制限エラーは観測していない
- 動作の結果（Lambda のログなど）：<br>
	2026-12-05T08:17:24.282000+00:00 2026/12/05/[$LATEST]08afb6b5dddb48849e1a741beef52f85 Using model: gemini-3.5-flash-lite
	2026-12-05T08:17:27.126000+00:00 2026/12/05/[$LATEST]08afb6b5dddb48849e1a741beef52f85 Bedrock response: {"candidates": [{"content": {"parts": [{"text": "あなたは**4位**でゴールしました。\n\n解説：\n4位の人を抜いたということは、その人が走っていた「4位の位置」をごぼう抜きして自分がそこに入ったということなので、あなたの順位は4位になります。（抜かれた人は5位になります）", "thoughtSignature": "EqMBCqABAVjVB3uMPK4uYvqbwuxC61uSmpSMgszZeC4lhL7qL8v8BiCN5Vf8kWPS+dYmdYOMnCkdeVxa5Y5PdZc267CiryU/KDdzjiDeXqAGH0MhQlcbaxPC+pFlIqSQ7Cu1b7N8sDD0bN8x8PlmL0GcU2STlEBMJse45IXKY8CWY1sy7HKMor9tqfdBLuii37a8DTCHO8aoVwjVgmeKbcd9cr1dAw=="}], "role": "model"}, "finishReason": "STOP", "index": 0}], "usageMetadata": {"promptTokenCount": 30, "candidatesTokenCount": 57, "totalTokenCount": 87, "promptTokensDetails": [{"modality": "TEXT", "tokenCount": 30}], "serviceTier": "standard"}, "modelVersion": "gemini-3.5-flash-lite", "responseId": "lcgTa_GXCcuo5NoPtcu8-A4"}
	2026-12-05T08:17:27.143000+00:00 2026/12/05/[$LATEST]08afb6b5dddb48849e1a741beef52f85 REPORT RequestId: 285785b8-f118-4c52-b58d-ea5668ee8476  Duration: 4603.99 ms     Billed Duration: 4930 ms        Memory Size: 128 MB     Max Memory Used: 92 MB  Init Duration: 325.72 ms

- 元に戻した結果（発展2 に進む場合。plan の最後の行と、ログの `Using model:`）：

	1. 最新のcommitはGemini APIを使うようになっているので、index.py, lambda.tfだけを変更前のcommitの状態に戻す
		`git restore --source=HEAD~n -- simplechat/lambda/index.py simplechat/terraform/lambda.tf`
		※ --source=HEAD~n：戻す元は、最新commitのnコ前　って意味
	
	2. `terraform.tfvars`のmodel_idを元に戻す
		model_id = "gemini-3.5-flash-lite" → "us.amazon.nova-lite-v1:0"

	3. `terraform plan -out=day7.tfplan`を実行する
		Plan: 0 to add, 1 to change, 1 to destroy.

		Changes to Outputs:
		~ model_id                   = "gemini-3.5-flash-lite" -> "us.amazon.nova-lite-v1:0"

	4. `terraform apply day7.tfplan`を実行する
		Apply complete! Resources: 0 added, 1 changed, 1 destroyed.
	
	5. Webアプリにて質問をした後、`aws logs tail "/aws/lambda/$(terraform output -raw chat_lambda_function_name)" --since 10m --filter-pattern '?"Using model" ?"Bedrock response" ?REPORT'`を実行し、lambda logを確認する

		2026-12-05T22:49:56.479000+00:00 2026/12/05/[$LATEST]ce50efe58d6a47b6b5029de6395ac62c Using model: us.amazon.nova-lite-v1:0
		2026-12-05T22:49:57.418000+00:00 2026/12/05/[$LATEST]ce50efe58d6a47b6b5029de6395ac62c Bedrock response: {"output": {"message": {"content": [{"text": "ゴール直前で4位の人を抜くことができたとすると、その時点であなたは4位のすぐ後ろ、つまり5位にいました。そして、4位の選手を抜いたので、あなたがゴールするときには4位の選手の直後にいるはずです。\n\nしたがって、あなたは4位でゴールしました。"}], "role": "assistant"}}, "stopReason": "end_turn", "usage": {"inputTokens": 30, "outputTokens": 69, "totalTokens": 99, "cacheReadInputTokenCount": 0, "cacheWriteInputTokenCount": 0}}
		2026-12-05T22:49:57.421000+00:00 2026/12/05/[$LATEST]ce50efe58d6a47b6b5029de6395ac62c REPORT RequestId: c463c19b-9229-4d1b-957e-9296ef44f6c4  Duration: 2709.27 ms     Billed Duration: 3039 ms        Memory Size: 128 MB     Max Memory Used: 90 MB  Init Duration: 329.37 ms

	6. `aws secretsmanager describe-secret --secret-id simplechat/gemini-api-key --query Name --output text`を実行し、Secrets Managerを確認する
		simplechat/gemini-api-key　なので、まだawsにAPIキーがSecrets Managerに残っている状態

	7. `aws secretsmanager delete-secret --secret-id simplechat/gemini-api-key --force-delete-without-recovery`を実行する
		これでSeacrets Managerから除かれる

	8. 7を実行後、再度`aws secretsmanager describe-secret --secret-id simplechat/gemini-api-key --query Name --output text`を実行する
		ResourceNotFoundExceptionが戻ったので、削除完了を確認した

- 宿題全般について
	全体にCopilot Chatに相談し、解説をもらいながら進めた。具体的には手順やAPI仕様の理解、コード・Terraformの変更、planの読み取り等に利用した。コードの編集は自分で行い、Copilotには相談と一部の確認コマンドを頼んだ。Terraformのplan/apply、Webアプリからの動作、LambdaログでGemini・Bedrockそれぞれのモデル名、Secrets Managerの作成と削除を確認した。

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

- 片付けの状況：
	済
- `terraform destroy` の最後の行：
	Destroy complete! Resources: 36 destroyed.
- state 用のバケットの削除（`delete-state-bucket.sh` の最後の行。バケット名に含まれるアカウント ID は伏せます）：
	バケット simplechat-tfstate-<アカウントID>-us-east-1 を削除しました。
