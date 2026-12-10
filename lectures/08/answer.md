# 第8回 解答

## Memo
・ローカル環境で uv run を走らせる場合は、uv run のすぐ後に --env-file .env を付けてやること


## 演習の準備

- MLflow（機械学習やAIアプリの実験結果を記録・比較するためのツール）を導入する

	```bash
	uv run --with mlflow==3.18.0 python -c "import mlflow; print(mlflow.__version__)"
	```
### STEP 1でひっかかったところ

1. エージェントがゲートを通ることを確かめる
	```bash
		uv run --with mlflow==3.18.0 python -m app.gate
	```
	- 結果
	```test
	2026/12/07 21:04:14 INFO mlflow.store.db.utils: Creating initial MLflow database tables...
	2026/12/07 21:04:14 INFO mlflow.store.db.utils: Updating database tables
	[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 25464a0（未コミットの変更あり）
	[段階0] テストを実行します（LLM を呼びません）
	3 failed, 27 passed in 4.93s
	ベースラインから変わったもの: 行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
	d.call_tool(name, tool_args, ctx, tool)
			^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
	.venv/lib/python3.12/site-packages/pydantic_ai/toolsets/combined.py:101: in call_tool
		return await tool.source_toolset.call_tool(
	.venv/lib/python3.12/site-packages/pydantic_ai/toolsets/function.py:721: in call_tool
		return await tool.call_func(tool_args, ctx)
			^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
	.venv/lib/python3.12/site-packages/pydantic_ai/_function_schema.py:89: in call
		return await await_maybe(await run_in_executor(function, *args, **kwargs))
								^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
	.venv/lib/python3.12/site-packages/pydantic_ai/_utils.py:199: in run_in_executor
		return await run_sync(call_with_sync_agent_guard, abandon_on_cancel=_abandon_on_cancel.get())
			^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
	/home/vscode/.cache/uv/archive-v0/gOZOWYND4zG-yZlQ/lib/python3.12/site-packages/anyio/to_thread.py:65: in run_sync
		return await get_async_backend().run_sync_in_worker_thread(
	/home/vscode/.cache/uv/archive-v0/gOZOWYND4zG-yZlQ/lib/python3.12/site-packages/anyio/_backends/_asyncio.py:2706: in run_sync_in_worker_thread
		return await future
			^^^^^^^^^^^^
	/home/vscode/.cache/uv/archive-v0/gOZOWYND4zG-yZlQ/lib/python3.12/site-packages/anyio/_backends/_asyncio.py:1100: in run
		result = context.run(func, *args)
				^^^^^^^^^^^^^^^^^^^^^^^^
	.venv/lib/python3.12/site-packages/pydantic_ai/_utils.py:186: in call_with_sync_agent_guard
		return func(*args, **kwargs)
			^^^^^^^^^^^^^^^^^^^^^
	app/tools.py:97: in search_materials
		return json.dumps({"results": add_neighbor_pages(search(query))}, # 第5回 実装レベルの宿題のために変更
									^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
	_ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ _ 

	hits = [{'page_id': 'lec02-main-p052', 'lecture': 2, 'page': 52, 'content': '元の重みは固定し、差分だけを学習する'}]

		def add_neighbor_pages(hits: list[dict]) -> list[dict]: # 第5回 実装レベル宿題：前後1ページも取得するための関数
			pages_by_location = {
				(page['document_id'], page['page']): page for page in load_pages()
			}
		
			expanded = list(hits)
			seen = {hit['page_id'] for hit in hits}
		
			for hit in hits:
				for page_number in (hit['page'] - 1, hit['page'] + 1):
	>               page = pages_by_location.get((hit['document_id'], page_number))
												^^^^^^^^^^^^^^^^^^
	E               KeyError: 'document_id'

	app/retrieval.py:150: KeyError
	=========================== short test summary info ============================
	FAILED tests/test_gate.py::test_case_passes_with_citation - KeyError: 'docume...
	FAILED tests/test_gate.py::test_case_result_can_be_saved_as_json - KeyError: ...
	FAILED tests/test_gate.py::test_case_fails_without_citation - KeyError: 'docu...
	3 failed, 27 passed in 4.93s

	[判定] 不合格：段階0のテストが通りません。段階1（LLM を呼ぶ検査）は走らせずに止めます
	```

	- エラーとなった原因

		どうやら第5回 宿題・演習において、ベクトル検索で見つかったページに同じ資料内の前後1ページを追加する処理を追加実装したことによる影響のようだ
		
		- 起きている問題は2つ
		
			1. テスト用データに document_id がなく、追加処理が止まる
			2. 隣接ページも返るため、第8回テストの「検索結果はヒットした1ページ」という期待と異なる

			いずれも第5回で追加した隣接ページ処理に由来する。

	- 対応
	
		document_id だけ補って処理を通すと、今度は隣接ページも返り、第8回のテストが想定する検索結果とずれてしまう。
		Quriとも本演習を進め方について相談した上で、app/tools.pyの検索部分について、検索ツールから第5回で追加した隣接ページを追加する処理を呼ばないよう一時的に改変し、演習を進めることとする。


## 演習

<!-- 終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1〜3 の判定（合格／不合格）：
	以下にまとめた通りではあるが、STEP 1 は合格、STEP 2 は不合格（原因は後述）、STEP 3 は合格

- STEP 1
	```text
	[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 25464a0（未コミットの変更あり）
	[段階0] テストを実行します（LLM を呼びません）
	30 passed in 2.89s
	ベースラインから変わったもの: 行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
	[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
	モデルが混み合っています（503）。少し待ってから再実行してください。（30 秒待って再実行します）
	lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・6.4 秒）
	lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・6.0 秒）
	lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・6.5 秒）
	[集計]
	退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
	出典付与率: 1.00（ベースライン 1.00 ± 0.00）
	検索エラーの割合: 0.00（ベースライン 0.00）
	1回の質問のモデル応答: 2.33（ベースライン 2.33）
	1回の質問の時間: 平均 6.3 秒・中央値 6.4 秒・最大 6.5 秒（ベースライン 平均 2.6 秒）
	[判定] 合格：退行ケースはすべて合格しました
	[run] MLflow に記録しました（experiment: lec08-gate ／ run: 25464a0+未コミットの変更）
	```

	- MLflowのメモ
	最初に左上のGenAIってなっているところを、Model trainingに切り替えてやる必要がある。で、目的の実行を開いてやる感じ

- STEP 2 で不合格になった原因（run の比較とトレースから分かったこと）：
	- STEP 2
	```text
	[条件] モデル gemini-3.5-flash-lite ／ 指示 f5b3ae3f5037 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 25464a0（未コミットの変更あり）
	[段階0] テストを実行します（LLM を呼びません）
	30 passed in 2.97s
	ベースラインから変わったもの: 指示、行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
	[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
	lec01-5steps   出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・3.0 秒）
		回答の冒頭: 第1回講義資料によると、AIエンジニアリングは以下の5つの工程の繰り返し（改善サイクル）として説明されています。  1. **問題設定**    - 入力と出力…
	lec02-lora     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 3 回・4.5 秒）
		回答の冒頭: 第2回の講義資料によると、LoRAでは以下のように固定と学習を行います。  * **固定するもの**：   * 元のモデルの重み（本体）を固定し、学習しません。…
	lec03-loop     出典 ✗  検索 ✓  検索エラーなし ✓  根拠の回 ✗  → 不合格（モデル応答 2 回・3.5 秒）
		回答の冒頭: 第3回の講義資料によると、エージェントの「ループ」は、**ツールの結果を自動的にモデルに入力する仕組み**として説明されています。  具体的な仕組みの流れとして…
	[集計]
	退行ケースの合格率: 0.00（ベースライン 1.00 ± 0.00）
	出典付与率: 0.00（ベースライン 1.00 ± 0.00）
	検索エラーの割合: 0.00（ベースライン 0.00）
	1回の質問のモデル応答: 2.33（ベースライン 2.33）
	1回の質問の時間: 平均 3.6 秒・中央値 3.5 秒・最大 4.5 秒（ベースライン 平均 2.6 秒）
	[判定] 不合格：退行ケースのうち 3 件が不合格です。この変更はゲートで止まります
	[run] MLflow に記録しました（experiment: lec08-gate ／ run: 出典の指示なし）
	```

	- 不合格になった原因
	app/agent.pyのINSTRUCTIONSから、「- 根拠ごとに「第N回・PDF p.N」を付ける。資料に記載された例・誤答・過去の仕様を区別する。」を落としたために、検索結果にはページがあるけれど、指定された出典形式「第N回・PDF p.N」がなく、ゲートの「出典」と「根拠の回」の両方が不合格になっている。

- 気づき・疑問：

	MLflowを使うことで、traceで検索結果と回答を確認できるため、比較や原因調査がしやすくなることは分かった。一方、MLflowは初見で触るにはかなりとっつきづらく感じ、今回のように原因が分かっている小さな変更においてはMLflowを利用する利点は実感しにくかった。どの程度の回数や規模から、手元のログよりMLflowが有効になるのか疑問に思った。

- STEP1とSTEP2の違い

	| STEP| instructions_sha| tools_sha|
	|---|---|---|
	| 1| b922c00126d0| d24f84ede652|
	| 2| f5b3ae3f5037| d24f84ede652|

	STEP 1 と STEP 2 の間においてtools_shaは同じであるが、instructions_shaが変わっている・・つまりapp/agent.pyのINSTRUCTIONSは変更されているけれど、ツールの定義は同じということ

- STEP 3

	```text
	[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット b03f1d6（未コミットの変更あり）
	[段階0] テストを実行します（LLM を呼びません）
	30 passed in 4.24s
	ベースラインから変わったもの: 行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
	[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
	lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・3.8 秒）
	lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 2 回・2.8 秒）
	lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  → 合格（モデル応答 3 回・9.8 秒）
	[集計]
	退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
	出典付与率: 1.00（ベースライン 1.00 ± 0.00）
	検索エラーの割合: 0.00（ベースライン 0.00）
	1回の質問のモデル応答: 2.33（ベースライン 2.33）
	1回の質問の時間: 平均 5.4 秒・中央値 3.8 秒・最大 9.8 秒（ベースライン 平均 2.6 秒）
	[判定] 合格：退行ケースはすべて合格しました
	[run] MLflow に記録しました（experiment: lec08-gate ／ run: 元に戻した）
	```

- 各ステップ毎の`instructions_sha`及び `tools_sha`

	| STEP| instructions_sha| tools_sha|
	|---|---|---|
	| 1| b922c00126d0| d24f84ede652|
	| 2| f5b3ae3f5037| d24f84ede652|
	| 3| b922c00126d0| d24f84ede652|

	上の通り、元に戻っていることが確認できた。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：実装

- やったこと：
	- `problem.md`に基づいた`app/gate.py`の改変
		1. 2つの正規表現の追加
			PAGE: 回答の中のページ部分だけ取り出す
			CITATION_WITH_PAGES: 回とページを取り出す
		2. `cited_pages` の追加
			回答に書かれた出典を (回, ページ) の組にして `cited_pages` に集める処理の追加
		3. 回答に書いたページが `retrieved` に含まれるか　の判定追加
			return に `"cited_pages_retrieved": cited_pages <= retrieved` を追加
		4. CHECK_NAMES への表示名の追加
			CHECK_NAMES に　`"cited_pages_retrieved": "出典のページ"` を追加

- 結果：

	```test
	[条件] モデル gemini-3.5-flash-lite ／ 指示 b922c00126d0 ／ 評価セット data/eval/lec08_regression.jsonl v1 ／ コミット 499dfbc（未コミットの変更あり）
	[段階0] テストを実行します（LLM を呼びません）
	30 passed in 2.91s
	ベースラインから変わったもの: 行動（ツール）（答えが変わりうるので、段階1で測る必要があります）
	[段階1] 退行ケース 3 件で回答を作り、ルールで判定します（LLM を呼びます）
	lec01-5steps   出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・10.1 秒）
	lec02-lora     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・10.0 秒）
	lec03-loop     出典 ✓  検索 ✓  検索エラーなし ✓  根拠の回 ✓  出典のページ ✓  → 合格（モデル応答 2 回・3.4 秒）
	[集計]
	退行ケースの合格率: 1.00（ベースライン 1.00 ± 0.00）
	出典付与率: 1.00（ベースライン 1.00 ± 0.00）
	検索エラーの割合: 0.00（ベースライン 0.00）
	1回の質問のモデル応答: 2.00（ベースライン 2.33）
	1回の質問の時間: 平均 7.8 秒・中央値 10.0 秒・最大 10.1 秒（ベースライン 平均 2.6 秒）
	[判定] 合格：退行ケースはすべて合格しました
	```

- 気づき・疑問：
	本改変により、課題指定の「p.52 は合格、検索結果にない p.99 は不合格」と、出典のページが検索結果に含まれるかを判定できるようになった。ただ、検索していないページを出典とする誤りは検出可能であるものの、回答の内容とページ内容と合っているかどうかは、このルールでは分からない。
	とはいえ、今回の宿題もCopilotに伴走してもらってなんとか・・という感じであったが、他の受講生はそんなこともないのだろうか・・・他人と比べることに何の意味もないが、自身の学習理解度の低さに不安を感じた。