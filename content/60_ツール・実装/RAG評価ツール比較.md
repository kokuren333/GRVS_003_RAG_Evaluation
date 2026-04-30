---
title: "RAG評価ツール比較"
description: "Ragas、TruLens、DeepEval、LangSmith、LlamaIndex evaluators、Azure AI Foundry evaluatorsを、指標・必要データ・運用性の観点で比較する。"
aliases:
  - "RAG評価ツール比較"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/RAG評価
  - topic/評価ツール
research_question: "Ragas、TruLens、DeepEval、LangSmith、LlamaIndex evaluators、Azure AI Foundry evaluatorsは、どの指標を持ち、どのデータを必要とし、どの運用フェーズに向いているのか。"
source_policy: "各ツールの公式docsを一次資料として優先し、RAGAS論文で指標設計の背景を確認した。日本語ソースはMicrosoft Learn日本語版を確認し、他ツールは公式日本語資料が限定的だったため英語公式docsを主根拠にした。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価ツール比較

## このノートの問い

RAG評価では、検索が悪いのか、生成が悪いのか、回答が根拠文書に支えられていないのかを分けて見る必要がある。このノートでは、Ragas、TruLens、DeepEval、LangSmith、LlamaIndex evaluators、Azure AI Foundry evaluatorsを、指標、必要データ、運用性の3軸で比較する。

## 先に要点

- Ragasは、context precision、context recall、faithfulness、response relevancyなどを持つ、RAG評価指標そのものに強いライブラリである。論文版RAGASは、人手の正解アノテーションなしにRAGの複数側面を評価する発想を示した[1]。
- TruLensは、RAG Triadとしてcontext relevance、groundedness、answer relevanceを前面に出す。RAGの失敗を「検索文脈」「根拠性」「回答の問いへの適合」に切り分ける説明力が高い[3]。
- DeepEvalは、Answer Relevancy、Faithfulness、Contextual Precision、Contextual Recall、Contextual Relevancyなどをテストケース単位で走らせやすい。ローカルテスト、CI、Confident AIでのリモート評価に向く[4][5]。
- LangSmithは、RAG評価指標だけでなく、dataset、trace、experiment、online evaluator、monitoringまで含む運用プラットフォームである。公式チュートリアルはcorrectness、relevance、groundedness、retrieval relevanceを例示する[6][7]。
- LlamaIndex evaluatorsは、LlamaIndexで作ったRAGの開発中評価に近い。FaithfulnessEvaluator、RelevancyEvaluator、CorrectnessEvaluator、RetrieverEvaluatorなどを、query engineやretrieverに直接当てやすい[8][9]。
- Azure AI Foundry evaluatorsは、Azure環境での組織運用に向く。RAG用にDocument Retrieval、Retrieval、Groundedness、Groundedness Pro、Relevance、Response Completenessを提供し、必要入力も明示されている[10][11]。
- どのツールも万能ではない。最小構成なら「query、response、retrieved contexts」を保存し、正解比較や検索精度まで見るなら「reference answer、relevant document/chunk labels、qrels相当」も追加する。

## 背景

RAGAS論文は、RAGをretrieval moduleとLLM-based generation moduleからなるシステムとして捉え、検索器が関連文脈を見つける能力、LLMが文脈を忠実に使う能力、生成品質を分けて評価する必要があると整理した[1]。この発想は、現在のRAG評価ツール群に広く反映されている。

ただし、各ツールは同じ言葉を少し違う意味で使う。たとえばfaithfulness、groundedness、response groundednessは近いが、必要入力、判定粒度、出力形式、運用場所は一致しない。したがって、比較では「指標名」だけでなく、「何と何を比較するか」「正解データが必要か」「開発中・CI・本番監視のどこで使うか」を分ける必要がある。

## 基本概念

**評価対象の分解**

RAG評価は少なくとも4層に分けると読みやすい。

| 層 | 見たい失敗 | 典型指標 |
|---|---|---|
| retrieval | 必要な文書が取れていない、無関係文書が多い、順位が悪い | context precision、context recall、retrieval relevance、NDCG、MRR |
| grounding / faithfulness | 回答が取得文脈にないことを言う | faithfulness、groundedness、response groundedness |
| answer quality | 問いに答えていない、正解と違う、不完全 | answer relevancy、response relevancy、correctness、similarity、response completeness |
| operations | 評価を継続できない、traceできない、回帰比較できない | dataset管理、experiment、online evaluation、monitoring、CI連携 |

**最小データセット**

RAG評価の最小フィールドは、多くの場合 `query`、`response`、`retrieved_contexts` である。正解と比較するcorrectness、context recall、retrieval rankingを厳密に見るなら、`reference_answer`、`expected_output`、`relevant_doc_ids`、`relevant_chunk_ids`、qrels相当のラベルが必要になる[5][10]。

## 主要論点

### 1. 指標で選ぶなら、まずRagasとDeepEvalを見る

Ragasは、RAG用の代表指標としてcontext precision、context recall、context entities recall、noise sensitivity、response relevancy、faithfulnessを公式docsに並べている[2]。また、factual correctness、semantic similarity、ROUGE、exact matchなど、RAG以外の自然言語比較指標も扱える[2]。RAG評価指標を研究・比較・自作する出発点として使いやすい。

DeepEvalは、Answer Relevancy、Faithfulness、Contextual Precision、Contextual Recall、Contextual RelevancyをRAGカテゴリの主要指標として提示する[4]。Contextual Precisionは取得コンテキストの順位品質、Contextual Recallは期待出力に必要な情報が取得文脈で支えられるか、Contextual Relevancyは取得文脈内の記述が問いに関連するかを測る[5]。単体テストやCIに組み込みたい場合はDeepEvalが扱いやすい。

### 2. 失敗説明で選ぶなら、TruLensのRAG Triadが読みやすい

TruLensのRAG Triadは、context relevance、groundedness、answer relevanceの3点でRAGを評価する[3]。context relevanceは取得文脈が入力クエリに関連するか、groundednessは回答の個別claimが取得文脈に支えられるか、answer relevanceは最終回答が問いに役立つかを見る[3]。運用ダッシュボード以前に、チーム内で「どの失敗を直すのか」を説明する分類として強い。

### 3. 本番運用まで見るなら、LangSmithかAzure AI Foundryが強い

LangSmithは評価指標だけでなく、dataset作成、評価実験、trace、online evaluator、monitoringを含む。公式docsは、RAG評価をcorrectness、relevance、groundedness、retrieval relevanceに分け、offline evaluationとonline evaluationを使い分ける流れを説明している[6][7]。LangChain/LangGraphを使っていなくても、traceと評価管理のプラットフォームとして検討対象になる。

Azure AI Foundry evaluatorsは、Azure上の組織運用、認証、Azure OpenAI、Azure AI Content Safetyとの接続を前提にしやすい。RAG用にはDocument Retrieval、Retrieval、Groundedness、Groundedness Pro、Relevance、Response Completenessが用意され、Document Retrievalはqrels的な検索正解ラベル、Groundedness ProはAzure AI Content Safetyを使う厳格な二値判定を特徴とする[10]。Microsoft Learn日本語版でも同じRAG evaluator群と必要入力が確認できる[11]。

### 4. LlamaIndex evaluatorsは、LlamaIndexアプリの内側で使いやすい

LlamaIndexのFaithfulnessEvaluatorは、回答がcontextsに支えられているかを評価する[8]。RelevancyEvaluatorはquery、retrieved contexts、responseを見て関連性を評価し、CorrectnessEvaluatorはreference answerを使って1から5のスコアと理由を返す[8]。RetrieverEvaluatorはhit-rate、MRR、precision、recall、AP、NDCGなどを、ground-truth contextと照合してretrieverに直接適用できる[9]。LlamaIndexでインデックス、retriever、query engineを組んでいるなら、外部プラットフォームに出す前の開発中評価に向く。

### 5. 比較表

| ツール | 代表指標 | 主な必要データ | 正解データなしで使える範囲 | 運用性 | 向いている用途 |
|---|---|---|---|---|---|
| Ragas | context precision / recall、response relevancy、faithfulness、factual correctness、semantic similarity | query、response、retrieved contexts、指標によりreference | faithfulness、response relevancy、context系の一部 | Pythonライブラリ、評価dataset、LLM/embedding wrapper、カスタム指標 | 指標比較、研究寄り評価、RAG評価の標準化 |
| TruLens | context relevance、groundedness、answer relevance | input、retrieved context、response、trace/record | RAG Triadは参照正解なしで設計しやすい | tracing、feedback functions、dashboard | 失敗原因の説明、RAG Triadでの品質監視 |
| DeepEval | answer relevancy、faithfulness、contextual precision / recall / relevancy、G-Eval | input、actual_output、retrieval_context、contextual recall/precisionではexpected_output | answer relevancy、faithfulness、contextual relevancyなど | pytest風テスト、CI、Confident AI連携、remote eval | 開発テスト、CI回帰、カスタムLLM judge |
| LangSmith | correctness、relevance、groundedness、retrieval relevance、custom evaluator | dataset inputs/outputs/reference_outputs、retrieved docs、trace | relevance、groundedness、retrieval relevance | dataset、experiment、trace、online evaluator、monitoring | 本番ログから評価ループを回す運用 |
| LlamaIndex evaluators | faithfulness、relevancy、correctness、answer relevancy、context relevancy、retriever metrics | query、response、contexts、reference、retriever gold labels | faithfulness、relevancy、context/answer relevancy | LlamaIndex内部のquery engine/retrieverに近い | LlamaIndex実装の開発中評価 |
| Azure AI Foundry evaluators | Document Retrieval、Retrieval、Groundedness、Groundedness Pro、Relevance、Response Completeness | query、context、response、ground_truth、retrieval_ground_truth、retrieved_documents | Retrieval、Groundedness、Relevanceは参照正解なしで使いやすい | Azure評価ジョブ、Azure OpenAI、Content Safety、組織運用 | Azure環境での評価・監視・ガバナンス |

### 6. 実務での選び方

小さく始めるなら、RagasかDeepEvalで `query,response,retrieved_contexts` を評価ログとして固定する。すでにLlamaIndexでRAGを組んでいるなら、FaithfulnessEvaluator、RelevancyEvaluator、RetrieverEvaluatorから始める。LangChain/LangGraphや本番trace中心の運用ならLangSmith、Azure上で評価・安全性・組織管理までまとめるならAzure AI Foundry evaluatorsが自然である。

一方で、検索順位の良し悪しを精密に見るには、LLM judgeだけでなく、relevant document/chunk labelsが必要になる。AzureのDocument RetrievalやLlamaIndexのRetrieverEvaluatorのような検索評価は、qrels相当のデータを持つほど強くなる[9][10]。この点は [[golden datasetの設計]] と直接つながる。

## 信頼できるソースの読み方

この分野では、ツール仕様が頻繁に変わるため、一次資料として公式docsを優先する。特に、必要入力、出力スケール、preview表記、サポートするjudge model、online/offline evaluationの有無は、ブログより公式docsで確認するべきである。

論文は指標の背景を読むのに向く。RAGAS論文は、RAG評価を検索、文脈利用、生成品質に分ける基礎資料として読む価値がある[1]。ただし、実装名、API、デフォルトモデル、クラウド運用機能は公式docsの更新に従う。

## 日本語ソースで確認した点

日本語で確認できた信頼ソースとして、Microsoft Learn日本語版の「生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター」を確認した。英語版と同様に、Retrieval、Groundedness、Groundedness Pro、Relevance、Response Completeness、Document Retrievalの役割と必要入力が説明されている[11]。

Ragas、TruLens、DeepEval、LangSmith、LlamaIndexについては、今回確認した範囲では日本語の公式docsまたは同等の一次資料は限定的だった。そのため、各ツールの比較本文では英語公式docsを主根拠にした。

## 限界と未解決問題

- LLM-as-a-judgeの結果は、judge model、prompt、出力形式、文脈長、温度、評価対象モデルとの関係に左右される。スコアだけでなく、評価プロンプトと実行ログを保存する必要がある。
- faithfulnessやgroundednessが高くても、取得文書そのものが古い、誤っている、アクセス権限上見せてはいけない場合は安全とは言えない。
- context recallやDocument Retrievalを厳密に測るには、人手または専門家による関連文書ラベルが必要になる。参照正解なし評価は速いが、検索漏れの検出には限界がある。
- 各ツールの指標名は似ていても、分母、判定粒度、出力スケールが異なる。ツール間でスコアを単純比較しない方がよい。

## 次に学ぶべき概念

- [[RAG評価の全体像]]
- [[retrievalとgenerationを分けて評価する理由]]
- [[golden datasetの設計]]
- [[LLM-as-a-judgeの基礎]]
- [[LLM-as-a-judgeの限界]]
- [[faithfulness指標の読み方]]
- [[context precisionの意味]]
- [[context recallの意味]]
- [[answer relevancyの評価]]
- qrels
- NDCG / MRR / Recall@k
- online evaluation / offline evaluation
- evaluation trace
- evaluator prompt versioning
- human-in-the-loop review

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「ツール別」または「運用」カテゴリに「RAG評価ツール比較」を追加する候補。
- 「RAGAS/Ragas」「TruLens」「DeepEval」「LangSmith」「LlamaIndex」「Azure AI Foundry」などのツール別サブカテゴリを作る候補。
- 「offline evaluation / online evaluation / monitoring」カテゴリに LangSmith と Azure AI Foundry の運用比較ノートを追加する候補。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. 2024. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[2] Ragas. "Metrics." Official documentation. https://docs.ragas.io/en/latest/concepts/metrics/index.html

[3] TruLens. "The RAG Triad." Official documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] Confident AI. "LLM Metrics on Confident AI." Official documentation. https://www.confident-ai.com/docs/documentation/metrics/introduction

[5] Confident AI. "Contextual Precision / Contextual Recall / Contextual Relevancy." Official documentation. https://www.confident-ai.com/docs/metrics/single-turn/contextual-precision-metric ; https://www.confident-ai.com/docs/metrics/single-turn/contextual-recall-metric ; https://www.confident-ai.com/docs/metrics/single-turn/contextual-relevancy-metric

[6] LangChain. "Evaluate a RAG application." LangSmith official documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[7] LangChain. "LangSmith Evaluation." Official documentation. https://docs.langchain.com/langsmith/evaluation

[8] LlamaIndex. "Usage Pattern (Response Evaluation)" and evaluator API reference. Official documentation. https://docs.llamaindex.ai/en/stable/module_guides/evaluating/usage_pattern/

[9] LlamaIndex. "Retrieval Evaluation." Official documentation. https://docs.llamaindex.ai/en/stable/examples/evaluation/retrieval/retriever_eval/

[10] Microsoft. "Retrieval-Augmented Generation (RAG) Evaluators for Generative AI - Microsoft Foundry." Microsoft Learn. https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators

[11] Microsoft. "生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター - Microsoft Foundry." Microsoft Learn 日本語版. https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

## 更新ログ

- 2026-04-30: 初版作成。Ragas、TruLens、DeepEval、LangSmith、LlamaIndex evaluators、Azure AI Foundry evaluatorsの公式docsを確認し、指標・必要データ・運用性で比較した。
