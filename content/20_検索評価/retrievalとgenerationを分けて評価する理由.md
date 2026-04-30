---
title: "retrievalとgenerationを分けて評価する理由"
description: "RAGの悪い回答を、検索失敗と生成失敗に切り分けて評価する必要性を整理する。"
aliases:
  - "検索と生成を分けて評価する理由"
  - "RAGの検索失敗と生成失敗の切り分け"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG評価
research_question: "悪い回答が検索失敗か生成失敗かを切り分ける必要性は何か。"
source_policy: "RAG原論文、LangSmith/Microsoft/Ragas公式資料、情報検索評価の標準資料を優先し、日本語資料はMicrosoft Learn日本語版と国内技術記事を補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# retrievalとgenerationを分けて評価する理由

## このノートの問い

RAGの回答が悪いとき、その原因は「必要な情報を検索できなかった」のか、「検索できていたのに生成で誤った」のか。retrievalとgenerationを分けて評価する理由は、失敗原因に応じて打つべき改善策がまったく違うからである。

## 先に要点

- RAGは、外部知識を検索するretrievalと、その文脈を使って答えるgenerationを組み合わせる設計であり、片方だけのスコアではシステム全体の故障箇所を特定できない[1]。
- LangSmithはRAG評価を「回答対正解」「回答対質問」「回答対取得文書」「取得文書対質問」のように、評価対象と照合対象の組で整理している[2]。
- Microsoft Foundryも、検索工程をみるProcess evaluationと、最終回答をみるSystem evaluationを分け、Document Retrieval/RetrievalとGroundedness/Relevance/Response Completenessを別評価器として扱う[3]。
- 情報検索では、qrelsのような関連性判定を使ってPrecision、Recall、MAP、MRR、NDCGなどを測る伝統があり、retrieval評価には生成品質とは別の測定対象がある[4][5]。
- RAGASは、context precision/recall、faithfulness、answer relevancyなどを分けて、検索された文脈の質と回答生成の質を多面的に測る枠組みを提示した[6][7]。
- 実務上は「検索は良いが生成が悪い」「検索が悪いが生成は文脈に忠実」「検索も生成も悪い」「検索も生成も良いが期待仕様とずれる」の4象限で見ると、改善対象を決めやすい。

## 背景

RAGは、LLMのパラメータ内部の知識だけに頼らず、外部コーパスから関連文書を取り出し、その文書を条件として回答を生成する方法である[1]。この設計は、知識更新、出典提示、ドメイン固有知識への接続に強い一方で、失敗箇所が増える。悪い回答は、少なくとも次のどれかで起こる。

1. クエリ変換、検索方式、chunking、embedding、ranking、top-k設定が悪く、必要な文書がコンテキストに入らない。
2. 必要な文書は入ったが、生成モデルが文脈を読み違える、根拠外の内容を足す、質問に直接答えない。
3. 検索文脈も回答も一見もっともらしいが、評価用の正解・業務要件・安全要件とずれる。

この3つは、同じ「回答が悪い」というユーザー体験として現れる。しかし、改善策は異なる。検索失敗なら検索クエリ、index、chunk粒度、reranker、metadata filter、top-kを調整する。生成失敗ならプロンプト、引用制約、回答形式、モデル選択、faithfulness監視、拒否ルールを調整する。したがって、RAG評価は最終回答の合否だけでなく、retrieval工程とgeneration工程の測定を分ける必要がある。

## 基本概念

**Retrieval評価**  
検索器が、質問に対して必要な文書・chunkを取得し、上位に並べられているかを測る。関連性ラベルがあるなら、Precision@k、Recall@k、MAP、MRR、NDCGのような情報検索指標を使える[4]。TRECでは、topic、document、qrels、run、test collectionを分け、関連性判定を検索評価の基盤にしてきた[5]。

**Generation評価**  
生成された回答が、質問に答えているか、取得文脈に忠実か、根拠外の内容を作っていないか、参照回答と整合するかを測る。LangSmithは、correctness、relevance、groundedness、retrieval relevanceを別の評価観点として扱う[2]。

**Groundedness / Faithfulness**  
回答が取得文脈に支えられているかを見る。Microsoft FoundryのGroundednessは、生成応答が与えられたcontextにどれだけ合っており、context外の内容を作っていないかを測る評価器として説明されている[3]。RAGASのfaithfulnessも、回答内の主張が取得contextから支持されるかを測る生成側の重要指標である[6][7]。

**Context precision / Context recall**  
RAGASでは、取得されたcontextの中に有用情報がどれだけ上位に集中しているか、正解回答に必要な情報がcontextにどれだけ含まれているかを分けて扱う[7]。これは、単に「文書が取れたか」ではなく、「生成に使える文脈が取れたか」を見る橋渡しの指標である。

## 主要論点

### 1. 最終回答スコアだけでは原因が曖昧になる

最終回答が不正確な場合、検索結果が空振りだったのか、検索結果は正しいのにLLMが無視したのかを、回答スコアだけからは判定しにくい。LangSmithのRAG評価チュートリアルは、回答のcorrectness、回答のrelevance、回答のgroundedness、取得文書のretrieval relevanceを分けて実装する例を示している[2]。この分割により、同じ不合格でも「検索を直すべきか」「生成を直すべきか」が見える。

### 2. retrievalとgenerationでは改善レバーが違う

retrievalが悪いときの改善は、検索クエリ生成、embedding、BM25/ベクトル/ハイブリッド検索、chunking、metadata、reranking、top-k、インデックス更新に向かう。一方、generationが悪いときの改善は、プロンプト、モデル、temperature、引用制約、根拠外回答の抑制、回答形式、拒否方針に向かう。Microsoft FoundryがProcess evaluationとSystem evaluationを分けるのは、この改善対象の違いを評価設計に反映したものと読める[3]。

### 3. 「検索失敗」と「生成失敗」は逆方向の誤差を作る

検索失敗では、回答に必要な情報がそもそもcontextにない。生成モデルが忠実に振る舞うほど「わからない」と答えるか、不完全な回答になる。生成失敗では、contextに正解があるのに、モデルが無関係な推論を足したり、根拠外の断定をしたりする。したがって、faithfulnessだけが高くてもcontext recallが低ければ回答は不十分になり、context recallだけが高くてもfaithfulnessが低ければハルシネーションが出る。

### 4. 情報検索指標はgeneration品質を測らない

Precision@kやNDCGは、検索結果の関連文書の有無と順位を評価する指標であり、最終回答の言い回し、論理、根拠外主張の有無までは測らない[4]。TRECのqrelsも、検索runの評価のためにtopicとdocumentの関連性を与えるもので、生成回答の忠実性評価とは別物である[5]。そのため、検索指標が高いRAGでも、生成プロンプトが悪ければ回答は壊れる。

### 5. LLM-as-a-judgeは便利だが、関連性判定の代替として過信しない

RAGASやLangSmith、Microsoft FoundryはLLM judgeを使った評価を提供しており、参照回答や人手ラベルが少ない段階では有用である[2][3][7]。ただし、NISTのSoboroffはTREC型の関連性判定をLLMで代替することに慎重で、評価コレクションの関連性判定は訓練・監督された人手評価を前提にしてきたと述べている[8]。実務では、LLM judgeは高速なスクリーニングや回帰監視に使い、重要なベンチマークや高リスク領域では人手ラベル・専門家レビューを混ぜるのが安全である。

## 信頼できるソースの読み方

- RAGの基本構造は、RAG原論文とRAGAS論文のような研究文献で確認する。特に、retrieval moduleとgeneration moduleを分ける設計上の前提を押さえる[1][6]。
- 評価実装の実務的な分け方は、LangSmithとMicrosoft Foundryの公式ドキュメントを見る。どの入力を評価器に渡すか、ground truthが必要か、LLM judgeか、プロセス評価かシステム評価かが整理されている[2][3]。
- retrieval単体の評価は、情報検索の標準資料を見る。qrels、Precision/Recall、NDCG、MRRなどはRAG以前からある評価語彙である[4][5]。
- LLM judgeを使う資料は、評価対象と限界を分けて読む。特に「検索の関連性ラベルをLLMで作る」ことと「既存の評価データ上で補助的にLLM judgeを使う」ことは区別する[8]。

## 日本語ソースで確認した点

Microsoft Learn日本語版では、RAG evaluatorsが「取得結果の関連性」「生成応答のコンテキストとの整合性」「最終応答の関連性・完全性」という3側面で説明されている[9]。これは英語版のProcess evaluation/System evaluationの整理と同じ方向であり、日本語で用語を説明するときは「取得」「接地性」「応答の完全性」という訳語が使われている。

国内技術記事では、Context Precision/Context Recall、Faithfulness、Answer Relevancyを、検索段階と生成段階に分けて説明する整理が見られる[10]。ただし、これは一次資料ではないため、定義の根拠はRAGAS公式docsや論文に戻って確認するのがよい。

## 限界と未解決問題

- RAGASやLangSmithのLLM judge評価は実用的だが、judge model、prompt、言語、ドメインによって判定が揺れる。
- 関連性ラベルを作るにはコストがかかる。qrelsがない場合、retrieval評価はLLM judgeや弱い代理指標に寄りやすい。
- context precisionが高くても、重要な情報を取りこぼせば回答は不完全になる。逆にcontext recallが高くても、ノイズが多いと生成が迷う。
- generation評価では、groundednessが高い回答でも、質問意図への直接性、網羅性、法務・医療・社内規程などの安全要件を満たすとは限らない。
- 日本語RAGでは、形態素、固有名詞、表記ゆれ、英日混在、社内文書の文体差により、英語ベンチマークの指標をそのまま使うだけでは不十分な場合がある。

## 次に学ぶべき概念

- qrels
- Precision@k / Recall@k
- Mean Average Precision
- Mean Reciprocal Rank
- NDCG
- context precision
- context recall
- faithfulness / groundedness
- answer relevancy
- LLM-as-a-judge
- query rewriting
- reranking
- error taxonomy for RAG

## 関連ノート

- [[generation評価の基本]]
- [[retrieval評価の基本]]
- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」にある「retrieval と generation の分離評価」配下へ本ノートを追加する。
- 追加候補リンク: `[[retrievalとgenerationを分けて評価する理由]]`
- 将来、検索指標、生成指標、LLM-as-a-judge、運用監視を分けたMOC小見出しを作ると整理しやすい。

## 参考文献

[1] Patrick Lewis et al. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." arXiv. https://doi.org/10.48550/arXiv.2005.11401

[2] LangChain. "Evaluate a RAG application." LangSmith docs. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[3] Microsoft Learn. "Retrieval-Augmented Generation (RAG) evaluators." Microsoft Foundry. https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[4] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schutze. "Introduction to Information Retrieval: Evaluation in information retrieval." Cambridge University Press / Stanford IR book. https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html

[5] NIST. "Text REtrieval Conference (TREC) Data - English Relevance Judgements." https://trec.nist.gov/data/reljudge_eng.html

[6] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. (2024). "RAGAS: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. https://doi.org/10.18653/v1/2024.eacl-demo.16

[7] Ragas. "Metrics." Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/

[8] Ian Soboroff. (2025). "Don't Use LLMs to Make Relevance Judgments." Information Retrieval Research / NIST. https://doi.org/10.54195/irrj.19625

[9] Microsoft Learn. "生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター." https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[10] Tech Fun Magazine. "RAGの評価指標 ─ 何を・どう測るかを整理する." https://www.techfun.co.jp/services/magazine/generative-ai/rag-evaluation-metrics.html

## 更新ログ

- 2026-04-30: 初版作成。RAG原論文、LangSmith、Microsoft Foundry、RAGAS、情報検索評価資料、日本語資料を確認して整理。
