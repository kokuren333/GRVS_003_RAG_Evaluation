---
title: "LlamaIndexのRAG評価"
description: "LlamaIndex公式docsを中心に、retriever evaluator、faithfulness evaluator、response evaluator、dataset generationをRAG評価の分解軸として整理する。"
aliases:
  - "LlamaIndexのRAG評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/LlamaIndex
  - topic/RAG評価
research_question: "LlamaIndexのretriever evaluator、faithfulness evaluator、response evaluator、dataset generationは、RAGのどの失敗をどの単位で測るための仕組みか。"
source_policy: "LlamaIndex公式docs/API referenceを最優先し、RAG原論文、RAGAS論文、LLM-as-a-judge論文、AWS日本語公式資料を補助線として読む。日本語ソースはLlamaIndex固有の一次資料が乏しいため、RAG評価とLLM-as-a-judgeの実務用語確認に限定する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# LlamaIndexのRAG評価

## このノートの問い

LlamaIndexの評価機能を、RAGパイプラインのどこを測る道具として読めばよいかを整理する。特に、`RetrieverEvaluator`、`FaithfulnessEvaluator`、response evaluator系、`LabelledRagDataset`や合成dataset generationを、検索、生成、根拠整合性、正解照合、評価データ作成の役割に分けて理解する。

## 先に要点

- LlamaIndexのRAG評価は「retrieval evaluation」と「response evaluation」を分けて考えるのが基本である。公式docsも、retrieved sourcesがqueryに関連するかを測るretrieval評価と、responseがcontext、query、reference answer、guidelinesに合うかを測るresponse評価を分けている[1]。
- `RetrieverEvaluator`は、retrieverが返したnodeを期待node IDや関連contextと比較し、hit rate、MRR、precision、recall、AP、NDCGなどで検索品質を測るための仕組みである[2]。
- `FaithfulnessEvaluator`は、生成回答がretrieved contextに支持されるか、つまりcontext外のunsupported claimやhallucinationを含まないかを見る評価器である[3]。
- response evaluator系は一枚岩ではない。`AnswerRelevancyEvaluator`はqueryとresponseの関連性、`RelevancyEvaluator`はquery、retrieved contexts、responseの関連性、`CorrectnessEvaluator`はreference answerつきの正解性を扱う[4][5]。
- dataset generationは便利だが、合成質問だけで評価を閉じると、評価対象corpusの偏り、LLM生成質問の癖、負例不足を持ち込みやすい。LlamaIndexでも旧`DatasetGenerator`/`QueryResponseDataset`は`LabelledRagDataset`へ移行する流れが示されており、評価datasetにはquery、reference answer、reference contexts、作成者情報を明示する設計が望ましい[6][7]。
- LlamaIndexの評価器は、RAG評価の実装部品であって、安全性や品質保証の完結した制度ではない。LLM-as-a-judgeを使う場合は、評価prompt、judge model、閾値、human spot check、回帰テストを固定し、評価器そのものの偏りを監視する必要がある[9][10]。

## 背景

RAGは、parametric memoryだけに頼るLLMでは知識更新、根拠提示、知識集約タスクが難しいという問題に対し、外部のnon-parametric memoryを検索して生成に渡す設計として整理された[8]。このためRAGの評価では、最終回答だけでなく、少なくとも「必要な情報を取れたか」「余計な情報を混ぜていないか」「取った情報に忠実に答えたか」「ユーザーの問いに答えているか」を分けて見る必要がある。

LlamaIndex公式docsもこの分解を実装上の入口にしている。overviewでは、response evaluationは「retrieved contextと合うか」「queryと合うか」「reference answerやguidelinesと合うか」を見るもの、retrieval evaluationは「retrieved sourcesがqueryに関連するか」を見るものとして説明されている[1]。つまりLlamaIndexの評価機能は、RAGの全体スコアを一発で出すものではなく、パイプラインの部位別診断に使う部品群として読むのがよい。

## 基本概念

### RetrieverEvaluator

`RetrieverEvaluator`は、LlamaIndex内の任意のretrieverを評価するための評価器である。公式exampleでは、node化したcorpusから評価用のquestion-context pairsを作り、retrieverを走らせ、hit rate、MRR、precision、recall、AP、NDCGなどを計算する流れが示されている[2]。

この評価器が答える問いは「LLMがよい回答を書いたか」ではなく、「回答に必要な根拠候補をretrieverが上位に返せたか」である。したがって、改善対象はembedding model、chunking、metadata filtering、top-k、hybrid search、reranking、query rewritingなどになる。生成promptやLLM modelを変える前に、retrieval failureを切り分けるための道具として使う。

### FaithfulnessEvaluator

`FaithfulnessEvaluator`は、response stringとcontext stringsを見て、回答がcontextに支持されているかを判定する評価器である。公式API referenceは、これを「responseがcontextsにfaithfulか、つまりcontextsに支持されるかhallucinatedか」を評価するものとして説明している[3]。

重要なのは、faithfulnessが「世界知識として正しいか」を直接保証しない点である。検索されたcontext自体が古い、誤っている、権限外情報を含む場合、faithfulな回答でも実務上は不適切になりうる。この区別は [[faithfulnessと正解性の違い]] と同じ論点である。

### Response evaluators

LlamaIndexのresponse evaluatorは、回答を別々の基準で評価する複数の部品である。

| 評価器 | 主な入力 | 見ているもの | RAGでの典型用途 |
|---|---|---|---|
| `FaithfulnessEvaluator` | response, contexts | 回答がcontextに支持されるか | unsupported claim、hallucination検出 |
| `AnswerRelevancyEvaluator` | query, response | 回答が質問に関連するか | 的外れ、冗長、質問未回答の検出 |
| `RelevancyEvaluator` / `QueryResponseEvaluator` | query, response, contexts | query、context、responseの関連性 | queryに対して取得文脈と回答が噛み合うか |
| `CorrectnessEvaluator` | query, response, reference | 参照回答に照らした正解性 | golden answerつき評価、回帰テスト |
| `GuidelineEvaluator` | response, guidelines | 任意のrubricへの適合 | 文体、拒否方針、業務ルール確認 |

`AnswerRelevancyEvaluator`はquery stringとresponse stringを考慮してresponse relevanceを測る評価器であり、`RelevancyEvaluator`はquery、retrieved contexts、responseを考慮する[4]。`CorrectnessEvaluator`はreference answerを必要とし、1から5のスコアと理由を返し、既定では閾値以上ならpassingとする[5]。

### Dataset generation

LlamaIndexには、documentやnodeから評価用の質問やQA datasetを作る機能がある。retrieval evaluation exampleでは、`generate_question_context_pairs`を使ってcontext chunkごとの合成質問を作り、`EmbeddingQAFinetuneDataset`として保存・再読込する流れが示されている[2]。

一方、API referenceでは旧`DatasetGenerator`が`RagDatasetGenerator`推奨に、旧`QueryResponseDataset`が`LabelledRagDataset`推奨に移る旨が示されている[7]。`LabelledRagDataset`は、各exampleに`query`、`reference_answer`、`reference_contexts`を持たせ、RAG systemのpredictionをreference answerと比較するための抽象である[6]。この設計は、単なる「質問リスト」ではなく、評価対象、正解、根拠、作成者を分ける点で重要である。

## 主要論点

### 1. LlamaIndex評価器は「部位別診断」として使う

RAG評価で最も避けたいのは、最終回答のよし悪しだけを見て、retrieverが悪いのか、generatorが悪いのか、評価データが悪いのかを区別できなくなることである。LlamaIndex公式docsはretrieval evaluationとresponse evaluationを分けており、`RetrieverEvaluator`はretrievalの品質、response evaluatorは生成回答の性質を測る[1][2]。

実務では次の順で見ると原因が追いやすい。

1. `RetrieverEvaluator`で、必要なnodeがtop-kに入るかを見る。
2. `RelevancyEvaluator`やcontext relevancy系で、取れたcontextがqueryに合うかを見る。
3. `FaithfulnessEvaluator`で、回答が取れたcontextから逸脱していないかを見る。
4. `CorrectnessEvaluator`で、reference answerと合うかを見る。
5. 重要ケースだけ人手レビューでjudgeの判断を校正する。

### 2. RetrieverEvaluatorの指標は「RAG向けに解釈し直す」

hit rateやMRRは情報検索では古典的な指標だが、RAGでは「関連文書が検索結果にある」だけでは足りない。回答に必要な最小根拠、複数根拠の組み合わせ、最新性、文書権限、チャンク境界が生成品質に影響する。LlamaIndex exampleがprecision、recall、AP、NDCGを含めているのは、単に当たりがあるかだけでなく、上位順位、ノイズ、網羅性を見る必要があるためである[2]。

例えば、FAQ型ならhit rate@kでも十分なことがある。一方、multi-hop QAや規程照会では、必要な複数chunkが揃うかを見るrecallや、重要根拠が上位に来るかを見るNDCGのほうが有用になりやすい。関連する基礎は [[retrieval評価の基本]]、[[context precisionの意味]]、[[context recallの意味]] に分けて整理済み。

### 3. Faithfulnessは「回答がcontextに忠実か」であって「正しいか」ではない

`FaithfulnessEvaluator`はresponseとcontextsの整合を測る[3]。したがって、検索contextが誤っているケース、古いケース、文脈から切り出されすぎて意味が変わったケースでは、faithfulnessの高い回答でも正解性や安全性は低くなりうる。

逆に、LLMが外部知識で正しい回答をしたが、retrieved contextにその根拠がない場合、faithfulnessは低く評価されるべきである。RAGではこれは「正しいがRAGとしては根拠逸脱」という失敗であり、引用付き回答や監査可能性が必要な用途では危険である。関連論点は [[faithfulness指標の読み方]]、[[unsupported claimの検出]]、[[hallucinationのRAG評価]] に接続できる。

### 4. Response evaluatorはreferenceの有無で使い分ける

reference answerがあるなら、`CorrectnessEvaluator`で正解照合を行える[5]。reference answerがない、または大量回帰テストの初期段階なら、faithfulness、answer relevancy、relevancy、guidelineなどのLLM-as-a-judge系評価で広く見る。ただし、referenceなし評価は「正解そのもの」ではなく、評価promptとjudge modelに依存する近似である。

RAGAS論文も、RAG評価ではretrievalの文脈選択、LLMが文脈をfaithfulに利用する能力、生成品質という複数次元を考える必要があると述べ、ground truth human annotationなしの評価を提案している[9]。これは便利だが、人手正解を完全に置き換えるという意味ではない。[[LLM-as-a-judgeの基礎]] と [[LLM-as-a-judgeの限界]] の観点を併用する。

### 5. Dataset generationは評価サイクルを速くするが、負例と人手基準が必要

LlamaIndexの`generate_question_context_pairs`のような合成質問生成は、評価dataset作成の初速を上げる[2]。しかし、合成質問はcorpus内の情報を素直に問う形になりやすく、実ユーザーの曖昧な質問、権限境界、古い情報、該当なし、拒否すべき質問、複数根拠の統合を十分に含まないことがある。

そのため、datasetは次のように層化するのがよい。

| 層 | 作り方 | 主な評価器 |
|---|---|---|
| 合成QA | nodeから質問・根拠を自動生成 | `RetrieverEvaluator`, faithfulness |
| 人手golden set | 実務上重要なquery、reference answer、reference contextsを人手で作る | correctness, retrieval recall |
| 負例 | corpusに答えがない、権限外、古い、曖昧、攻撃的query | refusal, guideline, hallucination |
| 回帰set | 過去に失敗したqueryを固定 | batch response evaluation |

この観点は [[評価データセットの作り方]]、[[golden datasetの設計]]、[[合成評価データの危険]]、[[負例と拒否ケースの重要性]] と接続する。

## 信頼できるソースの読み方

このテーマでは、LlamaIndex公式docs/API referenceを一次資料として扱う。API名、入力、出力、deprecated情報、推奨dataset抽象はバージョンで変わるため、二次ブログより公式docsを優先する。

RAGの設計思想はNeurIPS 2020のRAG原論文で確認し、RAG評価の多軸性はRAGAS論文で補う[8][9]。LLM-as-a-judgeの限界は、評価器そのもののbiasを扱う研究としてZhengらを参照する[10]。日本語資料はLlamaIndex固有の公式日本語docsが見つからなかったため、AWS日本語公式ブログを、RAG評価やLLM-as-a-judgeが実務機能としてどう説明されるかの確認に使う。

## 日本語ソースで確認した点

日本語の信頼できる一次資料として、AWS公式日本語ブログ「Amazon Bedrock の新しい RAG 評価機能と LLM-as-a-Judge 機能」を確認した。同記事では、RAG評価をLLMでメトリクス計算し、複数設定を比較して調整するものとして説明し、メトリクスサマリー、生成メトリクスの内訳、評価データセット、ground truth、スコア、judge modelの推論を確認する流れを示している[11]。

ただし、この日本語資料はAmazon Bedrockの機能説明であり、LlamaIndexのAPI仕様ではない。そのため、LlamaIndexの`RetrieverEvaluator`、`FaithfulnessEvaluator`、dataset classの仕様確認には使わず、日本語での実務用語確認、RAG評価比較、LLM-as-a-judge運用イメージの補助に限定した。

## 限界と未解決問題

- LlamaIndex docsは更新が速く、`DatasetGenerator`、`QueryResponseDataset`、`RagDatasetGenerator`、`LabelledRagDataset`の推奨関係はバージョン差に注意が必要である。実装時は使用中の`llama-index-core`バージョンのAPI referenceを再確認する。
- `FaithfulnessEvaluator`などのLLM judgeは、judge model、prompt、言語、出力parserに依存する。日本語回答を英語promptのjudgeで評価する場合、判定揺れが増える可能性がある。
- 合成datasetは初期評価には有効だが、本番ユーザー分布、業務上の拒否条件、古い情報、アクセス制御、source attributionの失敗を十分に代表しない。
- `RetrieverEvaluator`のexpected IDsは、chunking変更で壊れやすい。評価単位をdocument ID、chunk ID、semantic spanのどれにするかを固定しないと、改善と評価破壊を混同する。
- LlamaIndexの評価器だけでは、コスト、latency、privacy、prompt injection、権限漏洩、監査ログまでは十分に評価できない。[[プロンプトインジェクションとRAG]]、[[アクセス制御とRAG安全性]] の観点を別に持つ必要がある。

## 次に学ぶべき概念

- `LabelledRagDataset`
- `RagDatasetGenerator`
- `EmbeddingQAFinetuneDataset`
- hit rate / MRR / NDCG
- context precision / context recall
- answer relevancy / response relevancy
- faithfulness / groundedness
- correctness / reference answer
- LLM-as-a-judge calibration
- synthetic query generation
- negative test set
- retrieval regression test
- source attribution evaluation

## 関連ノート

- [[Azure AI FoundryのRAG評価]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「ツール別」または「評価フレームワーク別」に「LlamaIndexのRAG評価」を追加候補。
- `retrieval / generationの分離評価` の下に、`RetrieverEvaluator`、`FaithfulnessEvaluator`、`CorrectnessEvaluator`、`LabelledRagDataset`を並べる小見出しを追加候補。
- 未作成候補として「LlamaIndexとRAGASの評価指標対応表」をMOCの今後テーマに追加候補。

## 参考文献

[1] LlamaIndex. "Evaluating." LlamaIndex Python Documentation. Official URL: https://developers.llamaindex.ai/python/framework/understanding/evaluating/evaluating/

[2] LlamaIndex. "Retrieval Evaluation." LlamaIndex OSS Documentation. Official URL: https://developers.llamaindex.ai/python/examples/evaluation/retrieval/retriever_eval/

[3] LlamaIndex. "Faithfullness." LlamaIndex API Reference. Official URL: https://developers.llamaindex.ai/python/framework-api-reference/evaluation/faithfullness/

[4] LlamaIndex. "Query response." LlamaIndex API Reference. Official URL: https://developers.llamaindex.ai/python/framework-api-reference/evaluation/query_response/

[5] LlamaIndex. "Correctness." LlamaIndex API Reference. Official URL: https://developers.llamaindex.ai/python/framework-api-reference/evaluation/correctness/

[6] LlamaIndex. "Evaluating With `LabelledRagDataset`'s." LlamaIndex OSS Documentation. Official URL: https://developers.llamaindex.ai/python/framework/module_guides/evaluating/evaluating_with_llamadatasets/

[7] LlamaIndex. "Dataset generation." LlamaIndex API Reference. Official URL: https://developers.llamaindex.ai/python/framework-api-reference/evaluation/dataset_generation/

[8] Patrick Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. DOI URL: https://doi.org/10.48550/arXiv.2005.11401 Official proceedings: https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[9] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv, 2023. DOI URL: https://doi.org/10.48550/arXiv.2309.15217

[10] Lianmin Zheng et al. "Judging LLM-as-a-judge with MT-Bench and Chatbot Arena." CoRR abs/2306.05685, 2023. DOI URL: https://doi.org/10.48550/arXiv.2306.05685

[11] Danilo Poccia. "Amazon Bedrock の新しい RAG 評価機能と LLM-as-a-Judge 機能." Amazon Web Services ブログ, 2025-01-15. Official URL: https://aws.amazon.com/jp/blogs/news/new-rag-evaluation-and-llm-as-a-judge-capabilities-in-amazon-bedrock/

## 更新ログ

- 2026-04-30: 初版作成。LlamaIndex公式docs、RAG原論文、RAGAS論文、LLM-as-a-judge論文、AWS日本語公式ブログを確認。
