# 第9回 解答

<!-- 宿題の結果を書きます。演習で試した質問や変更も、そのまま含めてかまいません。 -->
## 準備Aでやったこと

- 手順1
	- まず道具が揃ってんのか確認する

	| 求められているもの| 確認のために実行したコマンド| 結果|
	|---|---|---|
	| Node.js 24| node --version| v16.13.1|
	| pnpm 10（ corepack enable ）| pnpm --version| zsh: command not found: pnpm|
	| uv 0.12.10以降| uv --version| zsh: command not found: uv|

	- わかったこと

		nodeあるはあるけど古すぎる、pnpm 10, uvについてはそもそもない
	
	- これからやること

		Quriに相談に乗ってもらいながら環境を整える

	- そもそもこれらの道具ってなにをするためのものなのか、以下にまとめておく

	| 道具| 役割| 要するに何か|
	|---|---|---|
	| Node.js| JavaScriptをコンピューター上で実行する本体| プログラムを動かす基盤|
	| pnpm| Node.js用のパッケージ管理ツール| Node.jsプログラムに必要な部品をそろえる道具|
	| uv| Pythonのパッケージ・プロジェクト管理ツール | Python側の依存部品や仮想環境を管理する道具|


- 手順1-1
	- Node.jsを更新する

		Quriに相談したところ、まず`command -v nvm`を実行してみてとのことであった。
		nvmは、Node.jsのバージョンを管理する道具らしい。私の環境で実行したら何も返ってこなかった。

		それをQuriに伝えると、今度は`curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash`を実行してnvmを導入しましょうとのことであった。

		これも解説してもらったところ、

		- curl：GitHubからnvmのインストール用スクリプトを取得する
		- |：取得した内容を、次のコマンドへ渡す
		- bash：そのスクリプトを実行する

		ということであった。　Quri超頼りになるじゃん。

		実行すると、Close and reopen your terminal to start using nvm or run the following to use it now: となったので、ターミナルを開き直した。

		その上で、`command -v nvm`を実行すると今度は戻り値が得られた。

		次に`nvm install 24`を実行し、nvmを使ってNode.js 24をインストールするとのこと。
		実行したところ、Now using node v24.24.0 (npm v11.21.3)が得られたのでNode.jsについては準備完了した認識。

- 手順1-2
	- pnpm 10の準備

		Quriからはpnpm 10の導入にあたり、`corepack enable`を実行せよとのアテンドがあった。
		まずこれについて説明を求めたところ、Node.jsに含まれている Corepack を有効にする操作で、Corepackがpnpmを呼び出せる状態にするとのことであった。これを実行しても何も表示されることはなかった。

		続いてQuriからは`pnpm --version`を実行せよとのことであった。pnpmってまだインストールしてないはずなのにな？と思いつつ実行すると、
		```text
		! Corepack is about to download https://registry.npmjs.org/pnpm/-/pnpm-12.29.0.tgz
		? Do you want to continue? [Y/n]
		```
		と戻ってきた。どうみてもpnpm 12をインストールして良いか？と問うているので、求められているpnpm 10とは異なることから一旦nとしてキャンセル、Quriに問い直した。

		Quriは私の判断を軽く褒めた後、`corepack install --global pnpm@10`を実行して求められているpnpm 10をインストールしましょうと述べた。

		上記の実行後、`pnpm --version`を実行したところ、10.34.10が得られた。pnpm 10についても準備完了した認識。

- 手順1-3
	- uvの準備

		Quriは`curl -LsSf https://astral.sh/uv/install.sh | sh`を実行してuvをインストールしましょうと述べた。

		これは

		- インターネットからuvのインストール用スクリプトを取得する
		- 取得したスクリプトを、macOSのシェルで実行する

		ていうだけのことらしい。実行すると、
		```text
		downloading uv 0.13.15 aarch64-apple-darwin
		installing to /Users/takao/.local/bin
		uv
		uvx
		everything's installed!

		To add $HOME/.local/bin to your PATH, either restart your shell or run:

		source $HOME/.local/bin/env (sh, bash, zsh)
		source $HOME/.local/bin/env.fish (fish)
		```
		どうも「インストールはできたけど、ターミナルがその場所を探すようにしないとだよ」みたいなことらしい。確かに`uv --version`を実行しても、変わらずcommand not found: uvである。なので、`source $HOME/.local/bin/env`を実行し、uvのインストール時に用意された設定を現在のターミナルに読み込んでやったところ、`uv --version`の実行で、uv 0.13.15が得られた。

		これでuvについても準備完了という理解。
	
- 道具が揃ったのか確認

	| 求められているもの| 確認のために実行したコマンド| 結果|
	|---|---|---|
	| Node.js 24| node --version| v24.24.0|
	| pnpm 10（ corepack enable ）| pnpm --version| 10.34.10|
	| uv 0.12.10以降| uv --version| uv 0.13.15 (4beab0863 2026-12-12 aarch64-apple-darwin)|

	ようやく手順1の完了が確認できた。

- 手順2

	- 手順2-1

		手順2の最初のコマンドは、`git clone https://github.com/matsuolab/open-quri.git && cd open-quri`である。これは、現在いるフォルダに open-quri というフォルダを作り、その中へ移動するコマンドである。よって、最初は「open-quriを置きたい親フォルダ」にいる状態で実行すべきであろう。

		目的のフォルダで実行し、open-quri フォルダを作成した。

	- 手順2-2

		次に`pnpm install --frozen-lockfile --filter 'learning-app...'`である。これは、learning-app とその依存パッケージについて、pnpm-lock.yaml に固定されたバージョンを変更せずにインストールするということらしい。

		実行すると、
		```text
		! Corepack is about to download https://registry.npmjs.org/pnpm/-/pnpm-10.30.0.tgz
		? Do you want to continue? [Y/n]
		```
		と表示された。先ほど見た感じだが、pnpm 10をインストールして良いか？と問うているようなので、このプロジェクトでこれを使うという意味であると解釈し、Yとした。Done in 8.9s using pnpm v10.30.0と表示された。

	- 手順2-3

		次は`uv sync --frozen --package quri-demo-api`である。これは、quri-demo-api に必要なPythonパッケージを、ロックファイルを変更せず、固定されたバージョンどおりにインストール・同期するということらしい。

		実行した後、しばらくぐるぐるして不安になったが、数十秒ほどでズラズラと表示され、入力待ちに戻ったのでこれも成功したという認識。

	- 手順2-4

		次は`cp apps/demo-api/.env.example apps/demo-api/.env`であるが、文字通りapps/demo-api/.env.example をコピーし、同じ場所に apps/demo-api/.env という名前で保存するということであろう。

		実行後、`apps/demo-api/.env`を開き、Geminiを使う想定なので、指示に従い、
		```text
		LLM_PROVIDER=openai
		OPENAI_API_KEY=
		ANSWER_AGENT_MODEL_NAME=gpt-5.6-luna 
		```
		の部分をコメントアウトした上で、
		```text
		LLM_PROVIDER=gemini
		GEMINI_API_KEY=<自分のGemini API Key>
		ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite
		```
		として保存した。

	- 手順2-5

		最後に`unzip ~/Downloads/aie-index-gemini.zip -d apps/demo-api`であるが、unzipされる`aie-index-gemini.zip`はDownloadsには存在しない。なので、`unzip /Users/user_name/Documents/AIエンジニアリング/第9回/aie-index-gemini.zip -d apps/demo-api`として実体に合わせた形で実行した。

- 動作テスト

	- 無事起動はしたものの・・

		```text
		──────────────────────────────────────────────────────────
		demo-api の前提が揃っていないため、MSW モックモードで起動します。
		RAG agent つきで起動するには以下を解消してください:
		- error: Distribution `cryptography==50.0.2 @ registry+https://pypi.org/simple` can't be installed because it is marked as `--no-build`
				but has no binary distribution
		──────────────────────────────────────────────────────────
		```
		となり、RAG agentが起動できていない・・　なぜだ

		一旦自分の環境と、起きていることを整理する・・
		macOS Apple Silicon
		Python 3.13.7
		uv 0.13.15
		cryptography==50.0.2
		--no-build だが binary distribution がない
		そのため MSW モックモードで起動する

- TA梶屋さんからのアドバイス

	上記のエラーの原因は、手元の環境で「Intel Mac 用の Python」が使われていることが原因と考えられ、Apple Silicon 用の Python に入れ替えれば解決するのではないか　とのこと。また、以下を1行ずつ実行すればいけるはずと具体的なアドバイスもいただいた。

	```bash
	uv python install cpython-3.13-macos-aarch64-none
	rm -rf .venv
	uv sync --frozen --package quri-demo-api --python cpython-3.13-macos-aarch64-none
	```

- アドバイスを受けて

	いきなりアドバイス通りにPythonを入れ替えてしまうと、実際そうなのか？がわからなくなってしまう。まず現状を把握するために以下を実行する。
	```bash
	uv run --package quri-demo-api python -c 'import platform, sys; print("machine:", platform.machine()); print("python:", sys.executable)'
	```
	結果は・・・`machine: x86_64`　梶屋さんの推察が大当たり。すごいな。
	
	ということでアドバイス通りに入れ替えを実施する。　

	- Apple Silicon版Pythonをuvに導入する

		```bash
		uv python install cpython-3.13-macos-aarch64-none
		```
		これはuv管理化にarrch64つまり、Apple Silicon向けの Python 3.13 を導入するってこと。
		none は、特定の追加ビルド機能などを指定しない形式みたいなことらしい。

	- 既存の仮想環境を削除する

		```bash
		rm -rf .venv
		```
		.venv は、プロジェクト専用のPython仮想環境。今回ここにIntel版Pythonを使った環境が作られているため、それを削除する。

	- Apple Silicon版Pythonを指定して環境を作り直す

		```bash
		uv sync --frozen --package quri-demo-api --python cpython-3.13-macos-aarch64-none
		```

		これは、
		```text
		uv sync：プロジェクトのPython依存関係をそろえる
		--frozen：ロックファイルを変更しない
		--package quri-demo-api：今回のAPIパッケージを対象にする
		--python ...：Apple Silicon版Pythonを使う
		```
		ということらしい。

- 改めて動作テスト これを「STEP 1：起動して、質問を 1 つ送る」とする

	```text
	--- trace ---
	[question]    チャンクとはなんでしょうか？
	[tool call]   vector_search(query="チャンク")
	[tool return] 5件
				69ce12b2 第5回 演習資料       vector 0.74  長い講義資料をチャンクに分ける 長い講義資料 第2回の講義資料から（抜粋・整形） …
				69ce12b2 第5回 演習資料       vector 0.74  長い講義資料をチャンクに分ける 長い講義資料 第2回の講義資料から（抜粋・整形） …
				69ce12b2 第5回 演習資料       vector 0.74  長い講義資料をチャンクに分ける 長い講義資料 第2回の講義資料から（抜粋・整形） …
				939fecb4 第5回 文字起こし資料 vector 0.73  簡単な復習ですけど、長い講義資料をそのまま渡すっていうと入力トークンが増加したり …
				69ce12b2 第5回 演習資料       vector 0.73  長い講義資料をチャンクに分ける 長い講義資料 第2回の講義資料から（抜粋・整形） …
	[answer basis] grounded  申告 2 / 採用 1 / 外した 1
				939fecb4-3ac9-435f-ac56-1c8325c72098  表示可（visible）でない ID
	[citations]   第5回 演習資料
	[answer]      342字  10.1秒  入力 10,881 / 出力 301 トークン
	[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
	--- end trace ---
	```
	ちゃんとRAG agent付きで起動できることが確認できた。


## 仕方がないので、一旦準備Bを進める

- 手順1
	- 手順1-1 open-quriをforkする

		これは`https://github.com/matsuolab/open-quri`にアクセスし、自分のGitHubアカウントにforkするだけ。

	- 手順1-2　キーの設定

		ここまでGemini前提だったのになんで急にOpen AIの話になるのか理解できない・・　一旦OPEN_AI_KEYがどうこうというのは無視して、第1回で自分のGitHubアカウントに登録してあるGEMINI_API_KEYを開いて、Repository accessにopen-quriを追加した。

- 手順2

	forkしたopen-quriのページでCodeのCodespecesタブを選んで、CodeSpaces on mainとやるだけ。
	（まぁまぁ時間がかかるので気長に待つ

- 手順3
	
	- 手順3-1　GEMINI_API_KEYの Repositoryaccess に forkを足す

		手順1-2で設定済みなので、ここは省略

	- 手順3-2 apps/demo-api/.envの編集

		といわれても、apps/demo-api/配下には.envファイルは存在しない。けど、よく見たら.env.exampleがあったので、これを複製して.envという名に変更した。その上で.envを以下のように編集した。
		
		```text
		# demo-api の設定の例。`cp .env.example .env` で写し、値を入れて使う（.env はコミットしない）
		# ほかの設定と既定値は README の「サーバの起動」を参照
		# LLM_PROVIDER=openai
		# OPENAI_API_KEY=
		# ANSWER_AGENT_MODEL_NAME=gpt-5.6-luna

		# Gemini を使う場合は、上の 3 行を次の設定に置き換える
		LLM_PROVIDER=gemini
		# GEMINI_API_KEY=
		ANSWER_AGENT_MODEL_NAME=gemini-3.5-flash-lite

		# 質問ごとに、回答までの流れ（トレース）をターミナルと QURI_TRACE_FILE（JSONL）に書き出す。0 にすると書き出さない
		QURI_TRACE=1
		QURI_TRACE_FILE=data/traces.jsonl
		```
		GEMINI_API_KEYはGitHubアカウントに紐づいているやつを使えるはずなので、ここで設定する必要はないという認識。

- 手順4

	- 手順4-1

		apps/demo-api/に`aie-index-gemini.zip`をドロップして設置する。

	- 手順4-2

		資料では、`cd apps/demo-api && unzip aie-index-openai.zip`を実行するとなっている。しかし今回使うのはGemini用のインデックスなので、`cd apps/demo-api && unzip aie-index-gemini.zip`として実行した。

## 使った環境

- 使った環境：open-quri（手元のパソコン / Codespaces） / Quri（quri.omnicamp.us）<br>
	open-quri（手元のパソコン）　※Codespaces環境でも動作が確認できたが、上述の問題解決以後は手元のパソコンで実施。 
- 使ったモデル（open-quri のとき。トレースの `[versions]` の `model=`）：<br>
	gemini-3.5-flash-lite  

## 質問と判定

- STEP 2：質問を 3 つ送り、一言メモを書く

<!-- 必要なだけ行を足します。 -->

| # | 質問 | 判定（○・△・×） | 一言メモ |
|---|---|---|---|
| 1 | 各AIプロバイダにおけるエージェントハーネスの設計は秘匿されていますか| ×| open-quriの回答を要約すると「各AIプロバイダにおける「エージェントハーネスの設計」の秘匿性については、講義内で網羅的な解説があるわけではない」というものだったが、第3回資料では設計思想や代表的な構成は部分的に公開されていると説明されている|
| 2 | LLM-as-a-Judgeは、評価セットの採点に使われるという理解でいいでしょうか| △| open-quriの回答は「はい、そのご理解で間違いありません。LLM-as-a-Judgeは、ご自身の作成した評価セットの採点（評価）に使われます。」と断定口調。補足として評価セットの採点に幅広い場面で活用と事例が紹介されているので、△としておく。|
| 3 | エージェントが使えるツールは多ければ多いほど良いのでしょうか| ○| open-quriは「ツールは多ければ多いほど良いとは限らず、むしろ少ないほうが性能や効率が良い場合がある」との回答。よって文句なしに○|

- 原因がありそうなところ（一言）：
	質問1では第3回の講義資料も検索結果に含まれていたが、回答は general_knowledge と記録された。検索漏れだけでなく、資料末尾の補足情報を回答根拠として活用できなかった可能性がある。なお、外されたIDの記録は検索結果と食い違って見えるため、原因の断定は困難。

- 失敗の分類と件数：
	
	- 教材の説明と回答が食い違う：1件（質問1）
	- 回答の内容は近いが、資料の説明より断定的：1件（質問2）

- 各質問の trace log

	- 質問1

	```text
	--- trace ---
	[question]    各AIプロバイダにおけるエージェントハーネスの設計は秘匿されていますか
	[tool call]   vector_search(query="エージェントハーネス")
	[tool return] 5件
				141649d8 第3回 文字起こし資料 vector 0.80  冒頭私の方からは何点かご案内しましたが以上となります。 それでは今日Day3開始 …
				d13ae79e 第3回 文字起こし資料 vector 0.79  ここで有名どころのエージェントハーネスをまとめてみたものを紹介するんですけれど、 …
				e011d225 第3回 講義資料       vector 0.78  エージェント＝モデル＋ハーネス ハーネスはコンテキストを組み立て、ツールを実行す …
				754aec81 第3回 文字起こし資料 vector 0.78  基本的にはそのコーディングエージェントとかでは、1つのタスクに対して1つのセッシ …
				1793c2da 第6回 文字起こし資料 vector 0.78  宿題・出席については、原則1週間後っていうところで設定していますが、宿題に限って …
	[tool call]   keyword_search(query="ハーネス 秘匿 設計 プロバイダ")
	[tool return] 5件
				8e5ea92c 第6回　講義資料      keyword 1.00  どこを疑うか：症状から、データ・ハーネス・モデルを見分ける データ→ハーネス→モ …
				2720516f 第6回 講義資料_予習用 keyword 1.00  どこを疑うか：症状から、データ・ハーネス・モデルを見分ける データ→ハーネス→モ …
				8dbeddc1 第5回 講義資料_予習用 keyword 1.00  入力への意識が弱まる プロンプトエンジニアリング ・入力の全文を人が書く。 言い …
				42508953 第4回 講義資料       keyword 1.00  AIが自分を改善するときの評価 AIに自動で改善させても、使っていない課題は伸び …
				a3ad486a 第4回 文字起こし資料 keyword 1.00  エージェントとかを好きにさせると、読み書きしたり、ファイルを削除したり、いろんな …
	[answer basis] general_knowledge  申告 2 / 採用 1 / 外した 1
				141649d8-c2c2-4461-a9e5-748b6b9fdfce  表示可（visible）でない ID
	[citations]   第3回 講義資料
	[answer]      924字  31.4秒  入力 14,367 / 出力 605 トークン
	[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
	--- end trace ---
	```
	- 質問2

	```text
	--- trace ---
	[question]    LLM-as-a-Judgeは、評価セットの採点に使われるという理解でいいでしょうか
	[tool call]   keyword_search(query="LLM-as-a-Judge")
	[tool return] 5件
				2cdac206 第4回 講義資料       keyword 1.00  参考文献（1/3） - 補足 - 入門 - H. Husain & S. Sha …
				0af80c55 第4回 講義資料       keyword 1.00  LLMの採点が見逃しやすいもの：難しいケースと、穴を突く出力 4つ目は、LLMの …
				ab7fefa2 第4回 講義資料       keyword 1.00  やってみる①：採点基準を書く 「質」「正確さ」のような言葉を、「はい／いいえ」で …
				d1b532d2 第4回 講義資料       keyword 1.00  例①ベンチマーク：MT-Bench は、2つの回答を比べさせる - 多段の対話へ …
				fc712757 第4回 講義資料       keyword 1.00  LLM-as-a-Judge は、いろいろな所で使われている 自分の評価セットの …
	[answer basis] grounded  申告 2 / 採用 2 / 外した 0
	[citations]   第4回 講義資料 / 第4回 講義資料
	[answer]      340字  14.0秒  入力 7,388 / 出力 319 トークン
	[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
	--- end trace ---
	```
	- 質問3

	```text
	--- trace ---
	[question]    エージェントが使えるツールは多ければ多いほど良いのでしょうか
	[tool call]   vector_search(query="agent tools quantity good bad")
	[tool return] 5件
				9878dc0f 第6回　講義資料      vector 0.74  Part 1 ツールの種類と選び方 Bash is all you need?  …
				2c252126 第6回 文字起こし資料 vector 0.73  MCPの規格でデスクトップアプリとのやり取りにも対応させようという動きはあります …
				8b1d26f6 第6回 文字起こし資料 vector 0.72  見積もりがしたいってなった時にそれぞれ照会APIを1回呼べば分かります、という場 …
				aaf37c6c 第6回 文字起こし資料 vector 0.72  進めます。 答えはCですね。 基本的にこういうのは騙される前提にした方が良くて、 …
				f7a33e9c 第6回 文字起こし資料 vector 0.72  いずれエージェントがエージェントに直接仕事を頼むのが当たり前になるような世界観に …
	[answer basis] grounded  申告 2 / 採用 1 / 外した 1
				2c252126-c1ff-45a8-8c3e-1a4e59340641  表示可（visible）でない ID
	[citations]   第6回　講義資料
	[answer]      578字  11.0秒  入力 7,463 / 出力 429 トークン
	[versions]    model=gemini-3.5-flash-lite  prompt=e8bc154203bc
	--- end trace ---
	```

- STEP 3：システムプロンプトを 1 か所変えて、同じ質問を送る

	- 変えた 1 か所：

		```text
		packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py
		```
		を開き、problem.mdの指示に基づき、
		```text
		"and separate the material-grounded part from the general-knowledge supplement.\n"
		```
		の行を、
		```text
		"and separate the material-grounded part from the general-knowledge supplement. Even when the materials support most of the answer, label any step, command, or recommendation that does not appear in the retrieved materials as a general-knowledge supplement.\n"
		```
		と変更した。

	- 変更後の質問1

		- 回答全文
		```text
		「AIエンジニアリング実践講座2026」の講義資料および関連資料に基づくと、各AIプロバイダにおけるエージェントハーネスの設計や実装は、完全にオープンソースとして公開されているわけではありません。

		例えば、Anthropic社の「Claude Code」などの公式エージェントハーネスは、オープンソースではないため、ユーザー側で自由に細かくカスタマイズすることができない仕様になっています。そのため、オープンソースのハーネス（PiやCursorなど）を代わりに使用するというモチベーションが生まれるケースもあります。
		```

		- trace log

		```text
		--- trace ---
		[question]    各AIプロバイダにおけるエージェントハーネスの設計は秘匿されていますか
		[tool call]   vector_search(query="エージェントハーネス")
		[tool return] 5件
					141649d8 第3回 文字起こし資料 vector 0.80  冒頭私の方からは何点かご案内しましたが以上となります。 それでは今日Day3開始 …
					d13ae79e 第3回 文字起こし資料 vector 0.79  ここで有名どころのエージェントハーネスをまとめてみたものを紹介するんですけれど、 …
					e011d225 第3回 講義資料       vector 0.78  エージェント＝モデル＋ハーネス ハーネスはコンテキストを組み立て、ツールを実行す …
					754aec81 第3回 文字起こし資料 vector 0.78  基本的にはそのコーディングエージェントとかでは、1つのタスクに対して1つのセッシ …
					1793c2da 第6回 文字起こし資料 vector 0.78  宿題・出席については、原則1週間後っていうところで設定していますが、宿題に限って …
		[tool call]   keyword_search(query="ハーネス 秘匿 クローズド オープン")
		[tool return] 5件
					f7fa98f8 第3回 文字起こし資料 keyword 1.00  まずコンテキストをコンパクションする時にカスタムで指示を渡すことができまして、例 …
					84e8ef52 第3回 文字起こし資料 keyword 1.00  なので、APIプロバイダーによっては、キャッシュされてる入力は格安で1/20とか …
					a31585fa 第8回_講義資料       keyword 1.00  評価と監視の道具は、提供元の再編が続いている 道具の地図（スライド24）の道具と …
					e72e131f 第8回 講義資料_予習用 keyword 1.00  評価と監視の道具は、提供元の再編が続いている 道具の地図（スライド24）の道具と …
					eac2e37f 第6回　講義資料      keyword 1.00  事例｜「Claude が劣化した」の原因は、モデルではなかった **Figure …
		[answer basis] grounded  申告 1 / 採用 0 / 外した 1
					f7fa98f8-94e3-4dce-87ec-b0a89b22f7d9  表示可（visible）でない ID
		[citations]   なし
		[answer]      259字  11.7秒  入力 13,840 / 出力 221 トークン
		[versions]    model=gemini-3.5-flash-lite  prompt=657aa0594389
		--- end trace ---
		```
	- 変更後の質問2

		- 回答全文
		```text
		はい、そのご理解で間違いありません。

		第4回の講義資料によると、「LLM-as-a-Judge」とは、評価したい対象（質問に対する回答など）と条件（採点基準など）をLLMに与えて採点結果を出力させる手法（LLMによる評価）のことです。

		例えば、評価セットのデータに対してLLMに同じように採点させ、人間が付けたラベル（正解）とどれくらい一致するかを確かめたり、評価基準が適切かを検証したりする目的で使われます。
		```

		- trace log
		```text
		--- trace ---
		[question]    LLM-as-a-Judgeは、評価セットの採点に使われるという理解でいいでしょうか
		[tool call]   vector_search(query="LLM-as-a-Judge 評価セット 採点")
		[tool return] 5件
					3a988a7b 第4回 文字起こし資料 vector 0.83  あと何分ぐらい使っていいんだっけ? 25分ぐらいかな? いいと思うんで、この後ま …
					8a5b22c6 第4回 演習講義資料   vector 0.81  この回のゴール 評価セットに自分でラベルを付け、LLM に同じものを採点させ、ど …
					bd098927 第4回 演習講義資料 予習用 vector 0.81  この回のゴール 評価セットに自分でラベルを付け、LLM に同じものを採点させ、ど …
					c4e6ec1e 第4回 講義資料       vector 0.81  LLM-as-a-Judge の例 質問・回答・採点基準を渡し、理由と判定を返さ …
					3a988a7b 第4回 文字起こし資料 vector 0.81  あと何分ぐらい使っていいんだっけ? 25分ぐらいかな? いいと思うんで、この後ま …
		[answer basis] grounded  申告 3 / 採用 2 / 外した 1
					3a988a7b-a53b-4c84-8f43-18192bc08c95  表示可（visible）でない ID
		[citations]   第4回 演習講義資料 / 第4回 講義資料
		[answer]      207字  4.8秒  入力 6,945 / 出力 284 トークン
		[versions]    model=gemini-3.5-flash-lite  prompt=657aa0594389
		--- end trace ---
		```

	- 変更後の質問3

		- 回答全文
		```text
		エージェントが使えるツールは、多ければ良いというわけではありません。むしろ、不要なツールが多いとエージェントの性能が低下することが知られています。

		第6回講義資料（ツールについての解説など）を参考にしながら、その理由や考え方を一緒に考えてみましょう。

		1. ツールを絞るメリット
		Vercel社の事例などでは、多くのツール（例えば17種類）をそのまま持たせるよりも、用途に合わせた適切な数（例: 2種類など）に絞ったほうが、以下のような点で優れた結果を残すことが示されています。

		成功率の向上: 選択肢が多すぎると、エージェントがどのツールを使うべきか迷ったり、誤ったツールを選んでしまったりする確率が高まります。ツールを絞ることで、タスクの成功率が上がることが確認されています。
		処理時間の短縮: 迷いや試行錯誤が減るため、エージェントが答えにたどり着くまでの時間を短縮できます。
		トークン消費の削減: ツールが増えると、プロンプトに含まれるツールの説明（スキーマ）が増大し、消費するトークンが多くなります。ツールを削ることで、コストやトークンの節約につながります。
		2. ただし「少なすぎれば良い」わけでもない
		一方で、ツールを減らせば何でもうまくいくわけではありません。例えば、複雑なタスクに対して「Bash（コマンド実行）だけで何とかする（Bash is all you need?）」というアプローチをとると、タスクの種類やデータによっては専用のツール（SQLやファイル検索など）を使う場合に比べて正答率が下がってしまうことがあります。

		エージェントにとって最適なツールの数や構成を考える際、どのような点に気をつけるべきだと思いますか？ また、もしご自身でエージェントを設計・利用する際に迷っているケースがあれば教えてください。
		```

		- trace log

		```text
		--- trace ---
		[question]    エージェントが使えるツールは多ければ多いほど良いのでしょうか
		[tool call]   vector_search(query="エージェント ツール 多ければ良い")
		[tool return] 5件
					9878dc0f 第6回　講義資料      vector 0.79  Part 1 ツールの種類と選び方 Bash is all you need?  …
					8b1d26f6 第6回 文字起こし資料 vector 0.78  見積もりがしたいってなった時にそれぞれ照会APIを1回呼べば分かります、という場 …
					343bc389 第6回 演習講義資料‗予習用 vector 0.78  MCP サーバーを使うメリット ツールを MCP サーバーにまとめると、複数のエ …
					aaf37c6c 第6回 文字起こし資料 vector 0.78  進めます。 答えはCですね。 基本的にこういうのは騙される前提にした方が良くて、 …
					8b1d26f6 第6回 文字起こし資料 vector 0.78  見積もりがしたいってなった時にそれぞれ照会APIを1回呼べば分かります、という場 …
		[answer basis] grounded  申告 1 / 採用 1 / 外した 0
		[citations]   第6回　講義資料
		[answer]      808字  16.1秒  入力 7,268 / 出力 495 トークン
		[versions]    model=gemini-3.5-flash-lite  prompt=657aa0594389
		--- end trace ---
		```

## 変更と前後の比較

<!-- 実装・発展で書きます。基礎でも、演習の STEP 3 を行ったときは書いてかまいません。 -->

- 比べた質問：各AIプロバイダにおけるエージェントハーネスの設計は秘匿されていますか（3つ全て出力したが、この質問について述べる
- 変更前の回答（要点）とトレースの `prompt=`：prompt=e8bc154203bc
- 変更後の回答（要点）とトレースの `prompt=`：prompt=657aa0594389
- 違い（変わらなかった場合も、そのまま書く）：変更後に関しては、[answer basis]general_knowledge の表示はなかったが、変更の効果を確認できたとは言いにくい。

- 結果と感想

	プロンプトのハッシュが、
	```text
	変更前：prompt=e8bc154203bc
	変更後：prompt=657aa0594389
	```
	と変わったことは変更が読み込まれた証拠ではあるので、変更自体は正しい認識であるが上記の通り狙った変化は確認できなかった。

	これならば、「自分で答えを確かめられる質問を 3 つ作る」をオリジナルで用意するのではなく、最初からサンプルの質問をそのまま使った方がよかった。

- STEP 4：open-quri を止める

	STEP3で変更した`packages/chat-core/src/quri_chat_core/infrastructure/pydantic_ai_engine.py`を元に戻した上、ターミナルにてCtrl+Cとしてopen-quriを停止した。


## 宿題

- 取り組んだレベル：基礎

	problem.mdに、`Gemini の無料枠では 1 分に 2 問ほどのペースで送ります。日を分けてもかまいません（1 日の上限は毎日戻ります）。エラーになった質問はトレースが残らないので、送り直します。`とある。手元のopen-quriでは、質問する度に相次いで`AIの応答を生成できませんでした。しばらくしてからもう一度お試しください。`と表示されてしまい進まないため、Quri（quri.omnicamp.us）にて実施した。Quri（quri.omnicamp.us）のモデル名は明示されず、不明である。

	- 用意した質問

	| #| 質問| 期待する回答|
	|---|---|---|
	| 01| AIエンジニアリングでは、学習済みのLLMをどのように使って役立つシステムにしますか？| 学習済みのLLMを部品として、データやツールとつなぎ、評価しながら改善することで役立つシステムにする。|
	| 02| APIキーはどこに登録しますか？| APIキーは秘密情報なので、Codespaces secretに登録する。|
	| 03| ファインチューニングは、どのような用途に向いていますか？| 出力形式や口調を身につけさせる方法が、向いている例として挙げられる。|
	| 04| QLoRAでは、ベースモデルの重みをどう扱い、何を学習しますか？| QLoRAはベースモデルの重みを4bitに量子化して保持し、その上でLoRAのアダプタだけを学習する方法です。|
	| 05| AIエージェントの基本構造を作る3つの要素は何ですか？| AIエージェントの基本構造は「モデル＋ループ＋ツール」です。|
	| 06| RSIによって変わるものとは？| AIの能力・開発プロセス・ハーネスは改善の対象として変化する。|
	| 07| RSIによって変わらないものとは？| 目標設定・判断・レビューは変わらず人に依存。|
	| 08| エージェントの基本構造に出てくる「ツール」を、MCPはどのように利用できるようにしますか？| ツールを外部サービスとして切り出し、共通規約で対応するクライアントから使えるようにする。|
	| 09| MCPのstdioでは、クライアントはサーバーとどのようにやりとりしますか？ | クライアントがサーバーをサブプロセスとして起動し、標準入出力でやりとりする。|
	| 10| デプロイとは何をすることですか？| コードを実行環境に配置・設定し、利用者が使える状態にする。|

	- 判定とメモ（判定は講義資料に沿って簡潔に説明できているか　と、未確認の一般論を混ぜていないか）

	| # | 判定（○・△・×） | 一言メモ |
	|---|---|---|
	| 01| △| 要点は捉えられているが、一般的な技術解説が多く含まれ、質問に対して冗長。データとツールをつなぐ点も答えの中心としては見えづらい。|
	| 02| △| Codespacesの説明とローカル環境の説明に分かれており、後者は講義資料に存在しない未確認の説明である。|
	| 03| △| 一般論として整ってはいるものの、教材で触れられていない内容を一般論と言及せずに解説している部分が多くみられる。|
	| 04| △| 核となる答えは「ベースモデルの重みは4bit量子化して保持し、LoRAアダプタを学習する」である一方、講義資料で確認できる範囲を超えた未確認の解説も見られる。また、重複した説明もある。|
	| 05| ○| 「モデル＋ループ＋ツール」と質問に直接かつ簡潔に答えており、資料の内容とも整合している。|
	| 06| △| AIを作る速度・AIの能力・AIを管理する難しさと説明であり、資料に明示されているハーネスの改善には触れていない。|
	| 07| ×| RSIとLLMOpsを混同し、講義の説明にない運用原則を回答した。質問06と関連する質問であるのに、質問06では第3回の内容を中心に答え、質問07ではLLMOpsの一般論に飛んだという一貫性のなさが観察された。|
	| 08| △| 期待した要点は含んでいるものの、説明の重複と質問外の補足が多い。|
	| 09| ○| 正答だが、図や補足に重複や質問外の説明がありやや冗長。|
	| 10| ○| 第7回の資料にある「実行環境に配置・設定し、利用者が使える状態にする」と整合。|

	- 失敗の分類と件数

	各判定の集計結果は、○3・△6・×1であった。

	△について、
	- 解説に一般論を混ぜている: 01, 02, 03, 04, 08
	- 資料に明示されている内容の一部が欠けている: 06
	となっている。

	×については、
	- 論外の混同が生じている: 07
	である。

	- 気づきと感想

	全体に質問に対して過剰な説明や補足が多く見られた。これは抜け漏れなく説明することを目指したものであろうが、長すぎて（冗長にすぎて）そもそも読まれない、あるいは伝えるべき要点や核の部分が埋もれてしまうのであれば、回答の価値は低いと言わざるを得ないと考える。また、ここからは一般論ですが・・のような言及なく一般論を混ぜた解説も見られ、却って学習の妨げになるのでは？と感じるような点も見られたのは残念だった。

	ここからは個人的な感想であるが、今回の演習・宿題は1週間で実施するのは少々重かった。結果的にではあるが、宿題においてopen-quriでtrace logを見ながら質問を重ねていく形での学習が`AIの応答を生成できませんでした。しばらくしてからもう一度お試しください。`によってできなかったことは残念である。


<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->
- 仮説（実装・発展）：
- 結果（発展は、秒数かトークン数の前後も）：
- 気づき・疑問：
