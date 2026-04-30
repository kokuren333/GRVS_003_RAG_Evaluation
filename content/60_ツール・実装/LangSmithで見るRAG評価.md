---
title: "LangSmithで見るRAG評価"
description: "LangSmithでRAGのretrievalとgenerationをトレースし、dataset、evaluator、experimentで比較する方法を整理する。"
aliases:
  - "LangSmithで見るRAG評価"
  - "LangSmith RAG評価"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG評価
  - topic/LangSmith
research_question: "LangSmithでretrievalとgenerationをトレースし、dataset、evaluator、experimentで比較するにはどう考えればよいか。"
source_policy: "LangSmith公式ドキュメントを最優先し、RAG原論文、RAGAS論文、Microsoft Learn、国内実践記事を補助資料として確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# LangSmithで見るRAG評価

## このノートの問い

LangSmithでRAGアプリケーションを評価するとき、retrievalとgenerationをどうトレースし、dataset、evaluator、experimentを使ってどのように比較すればよいか。特に、検索失敗と生成失敗を切り分けるための実務的な見方を整理する。

## 先に要点

- LangSmithのRAG評価は、まず実行ログをtraceとして残し、retriever、LLM call、最終出力をrunの階層として観察できる状態にするのが出発点である[1][2]。
- RAGでは「どの文書を取ったか」と「その文書を使ってどう答えたか」を分けて見る。LangSmith公式チュートリアルも、correctness、relevance、groundedness、retrieval relevanceを別々のevaluatorとして扱う[3]。
- Datasetは評価例の集合であり、exampleはinputs、任意のreference outputs、metadataを持つ。Experimentは特定のアプリ版をdataset上で走らせた結果で、outputs、evaluator scores、execution tracesを保持する[4]。
- EvaluatorはHuman、Code、LLM-as-judge、Pairwiseなどで構成できる。LangSmithではevaluatorをworkspace-level resourceとして管理し、複数のtracing projectやdatasetに取り付けられる[4][5]。
- Offline evaluationは開発中の比較・回帰テストに向き、Online evaluationは本番traceの監視に向く。失敗した本番traceをdatasetに戻し、offline experimentで修正を検証する循環を作るのがLangSmithの基本的な運用像である[1]。
- LLM-as-judgeはRAG評価で便利だが、judge model、prompt、reference有無に依存する。重要な評価では人手レビューや固定datasetと組み合わせる[4][6]。

## 背景

RAGは、外部コーパスから関連文書を取得するretrievalと、その文書を条件に回答を生成するgenerationを組み合わせる設計である。RAG原論文は、parametric memoryであるseq2seqモデルと、dense vector indexとしてのnon-parametric memoryを組み合わせる構成を示した[7]。この設計では、最終回答が悪いときに、検索で必要文書を取れなかったのか、取れていた文書を生成器が使い損ねたのかを分ける必要がある。

LangSmithは、この切り分けを実務上扱いやすくするための観測・評価基盤として使える。トレースでRAGパイプラインの各ステップを見えるようにし、datasetに評価例を集め、evaluatorで品質観点をスコア化し、experimentで設定差分を比較する。つまり、LangSmith上のRAG評価は「traceで原因を見る」「datasetで同じ条件を固定する」「evaluatorで観点を分ける」「experimentで変更の効果を見る」という4段階で読むと理解しやすい。

## 基本概念

**Trace / Run**

LangSmithでは、アプリケーションの1回の実行をrunとして扱い、入力、出力、中間ステップ、metadata、latencyなどを記録する。Online evaluationでは、本番trafficから生じるrunやthreadを対象に、reference outputなしで品質低下や異常を検出する[4]。

**Retriever trace**

RAGの検索工程をLangSmith上で見やすくするには、retrieval関数を`run_type="retriever"`としてtraceする。公式ドキュメントは、これによりLangSmith UIがretriever stepとして専用表示し、取得文書を検査しやすくなると説明している[2]。LangChain retrieverを使う場合は自動traceされることもあるが、独自retrieverや外部検索APIを使う場合は、retrieval stepを明示的にtrace対象にする。

**Dataset / Example**

Datasetは評価に使うexampleの集合である。Exampleは、アプリに渡す`inputs`、evaluatorだけが参照する任意の`reference outputs`、絞り込みや分析に使う`metadata`を持つ[4]。RAGでは、`question`、期待回答、関連文書ID、負例タイプ、ドメイン、難易度、リスク区分などをmetadataやreference側に分けて持つと、retrieval評価とgeneration評価を混ぜずに済む。

**Evaluator**

Evaluatorはアプリの出力やtraceを採点する測定層である。LangSmithはHuman、Code、LLM-as-judge、Pairwiseを主要な評価方法として説明している[1][4]。RAGでは、検索文書の関連性、回答の正解性、質問への関連性、取得文書へのgroundednessを別々のevaluatorにするのが扱いやすい[3]。

**Experiment**

Experimentは、特定のアプリケーション版をdataset上で実行した結果である。LangSmithの概念説明では、experimentは各exampleに対するoutputs、evaluator scores、execution tracesを記録し、同じdatasetに対する複数experimentをside-by-sideで比較できる[4]。モデル、prompt、chunking、retriever、reranker、top-kなどを変えた時は、それぞれをexperimentとして比較する。

## 主要論点

### 1. LangSmithでは「trace」と「evaluation」を分けて考える

Traceは「何が起きたか」を見るためのログであり、evaluationは「どれくらい良かったか」を測るための採点である。RAGでは、traceがないと失敗原因が追えない。たとえば回答が不正確な場合、retrieverが無関係な文書を返したのか、必要文書はあったがLLMが無視したのか、回答形式だけが仕様違反だったのかが分からない。

LangSmithのevaluation overviewは、offline evaluationではdatasetを作り、evaluatorを定義し、experimentを実行し、結果を比較する流れを示している[1]。一方、online evaluationでは本番runにevaluatorを自動適用し、失敗traceをdatasetへ戻してoffline experimentで修正を検証する流れを示している[1]。したがって、開発中はdatasetとexperiment、本番後はtraceとonline evaluator、その後は失敗traceのdataset化、という循環で読む。

### 2. Retrievalは文書単位で可視化しないと改善できない

LangSmithのretriever trace資料は、RAGでvector database、knowledge graph、indexなどから文書を取得するstepをdocument-levelで見えるようにすることを目的にしている[2]。`run_type="retriever"`を付けると、取得文書がretriever固有の表示になり、どの文書が入ったか、metadataが何か、順位や内容が妥当かを調べやすい。

RAG評価で見るべきretrieval側の情報は、少なくとも次である。

| 観点 | LangSmithで見たいもの | 失敗時の改善候補 |
|---|---|---|
| retrieval relevance | 質問に関係あるchunkが上位にあるか | query rewriting、embedding、hybrid search、reranker |
| context recall | 必要情報が取得文書内に入っているか | chunking、top-k、metadata filter、index更新 |
| noise | 無関係文書が多すぎないか | reranking、filter、chunk粒度、score threshold |
| provenance | 文書ID、版、更新日、権限情報が残っているか | metadata設計、source attribution設計 |

検索工程をtraceしておくと、[[retrieval評価の基本]]、[[context precisionの意味]]、[[context recallの意味]]で扱う指標を、実際の失敗runに結び付けられる。

### 3. Generationは正解性、関連性、groundednessを分けて評価する

LangSmith公式のRAG評価チュートリアルは、RAG botが`answer`と`documents`を返す形にし、複数のevaluatorを定義している[3]。その中で、correctnessは質問・ground truth answer・student answerを比較し、relevanceは質問と回答だけを見て、groundednessは取得文書と回答を照合し、retrieval relevanceは質問と取得文書を照合する[3]。

この分け方は、RAGの典型的な失敗を切り分けるために重要である。

| 評価観点 | 主に見る入力 | 低い時に疑うもの |
|---|---|---|
| correctness | question、reference answer、answer | 回答が期待正解とずれている |
| answer relevance | question、answer | 質問に答えていない、余計な回答をしている |
| groundedness | retrieved documents、answer | 取得文書にない主張を足している |
| retrieval relevance | question、retrieved documents | 検索結果が質問に合っていない |

RAGASも、RAG評価では検索器が関連文脈を取れるか、生成器が文脈をfaithfullyに利用できるか、生成品質がどうかという複数次元を分ける必要があると述べている[6]。LangSmithのRAG evaluator設計は、この考え方を実装運用へ落とすものとして読める。

### 4. Datasetは「質問集」ではなく比較条件を固定する装置である

Datasetを作る目的は、同じ入力群でシステム変更を比較することである。LangSmithのdataset管理資料は、datasetがversioning、filtering、splitting、exportをサポートし、experimentからfiltered tracesをdatasetへ戻せると説明している[8]。これはRAG評価で特に重要で、失敗した本番traceを集めてdataset化し、次のpromptやretriever変更の回帰テストに使える。

RAG用datasetには、次の情報を持たせるとよい。

```yaml
inputs:
  question: "..."
reference_outputs:
  answer: "..."
  relevant_doc_ids:
    - "doc_123"
metadata:
  task_type: "fact_lookup / multi_hop / policy_check"
  answerability: "answerable / unanswerable / ambiguous"
  risk: "low / medium / high"
  source: "manual / production_trace / incident / synthetic"
  split: "dev / regression / holdout"
```

LangSmithはdatasetの変更ごとにversionを作るため、評価に使ったdataset版を固定しておくと、前回との差がアプリ変更によるものかdataset変更によるものかを分けやすい[8]。これは[[golden datasetの設計]]で扱う評価データ管理と直結する。

### 5. Experiment比較では「平均点」だけでなくtraceを読む

LangSmithのexperimentは、同じdataset上で複数設定を比較する単位である[4]。たとえば次のような比較が考えられる。

| 比較対象 | 変えるもの | 見るevaluator |
|---|---|---|
| Prompt A vs Prompt B | system prompt、引用ルール、拒否ルール | groundedness、answer relevance、correctness |
| Retriever A vs Retriever B | embedding model、BM25、hybrid search | retrieval relevance、context recall |
| Chunk size 500 vs 1000 | chunking、overlap | retrieval relevance、groundedness、latency |
| top-k 4 vs 8 | 取得件数 | context recall、noise、cost、latency |
| Model A vs Model B | generator model | correctness、groundedness、format compliance |

ただし、平均スコアだけで判断すると危険である。RAGでは、少数の高リスク質問、unanswerable question、古い文書、権限付き文書での失敗が重要になる。LangSmith上では、metadataでfilterし、失敗exampleのtraceを開き、retrieval stepとgeneration stepを実際に読む必要がある。評価は「スコア表」ではなく「失敗を再現できるdebugging surface」として使う。

### 6. Online evaluationは本番監視、Offline evaluationは修正検証に向く

LangSmithはoffline evaluationとonline evaluationを分けて説明している。Offline evaluationは、curated dataset上で出荷前に比較・benchmark・regression testを行う用途であり、Online evaluationは本番traffic上でquality patterns、安全性、異常を監視する用途である[1][4]。

RAG運用では、次の循環が現実的である。

1. 開発時に小さなgolden datasetでoffline experimentを回す。
2. 本番投入後、online evaluatorでgroundedness、format、safety、latencyなどを監視する。
3. 低スコアrun、ユーザー低評価run、incident runをdatasetに追加する。
4. 追加したdataset版でprompt、retriever、reranker、chunkingを比較する。
5. 改善版を出し、online evaluationで再発を監視する。

この循環により、[[継続評価と回帰テスト]]で扱うような運用型のRAG評価に近づく。

### 7. LLM-as-judgeは有用だが、評価器そのものを監査する

LangSmithはLLM-as-judgeをRAGでよく使われるevaluatorとして説明している。特に、factual accuracyやtext間のconsistencyを評価するのに有効だとされる[9]。また、LangSmithの概念説明では、LLM-as-judge evaluatorはreference-freeにもreference-basedにも使えるが、scoreのreviewとprompt tuningが必要だと明記されている[4]。

実務上は、LLM-as-judgeを次のように扱う。

| 用途 | 使いやすさ | 注意 |
|---|---|---|
| answer relevance | 高い | 事実正確性とは別 |
| groundedness | 高い | claim分解や根拠対応の誤りに注意 |
| correctness | 中 | reference answerの品質に依存 |
| retrieval relevance | 中 | 人手qrelsがない場合の代理評価になりやすい |
| pairwise preference | 高い | 候補順序バイアスに注意 |

重要用途では、LLM-as-judgeの低スコア例だけでなく、高スコアだが危険な例もサンプリングして人間が見る。[[LLM-as-a-judgeの基礎]]、[[LLM-as-a-judgeの限界]]と合わせて、judge model drift、prompt変更、評価データへの過適合を監査対象にする。

## 信頼できるソースの読み方

このテーマでは、LangSmith公式ドキュメントを一次資料として最優先した。dataset、evaluator、experiment、offline/online evaluation、retriever traceは製品仕様に近く、2026年4月時点の公式docsで確認する必要がある[1][2][4][5][8][9]。

RAG評価の理論的な背景は、RAG原論文とRAGAS論文で補った。RAG原論文はretrievalとgenerationを組み合わせる基本構造、RAGAS論文はRAG評価をretrieval、context、generationの複数側面に分ける根拠として読む[6][7]。Microsoft LearnのRAG evaluator資料は、LangSmith以外の公式クラウド資料として、retrieval relevance、groundedness、response completenessのような観点整理を確認するために使った[10]。

国内記事は、LangSmithでRAG評価を試す実装例と、日本語での用語・操作感を確認する補助資料として扱った。一次資料ではないため、指標定義や機能仕様はLangSmith公式docsへ戻って確認する。

## 日本語ソースで確認した点

日本語では、Qiitaの実践記事で、LangSmithを使ったRAG評価例としてAnswer relevance、Retrieval relevance、Correctness、Groundednessの4指標が紹介され、結果画面で質問、参考chunk、最終出力、評価指標、token数、費用を確認できると説明されていた[11]。これは、LangSmith公式チュートリアルのcorrectness、relevance、groundedness、retrieval relevanceの整理と概ね整合する[3]。

ただし、日本語のLangSmith RAG評価資料は、公式ドキュメントの量に比べると限定的だった。そのため、このノートでは日本語記事を「国内での実装・画面確認例」として補助的に使い、LangSmith固有の仕様と推奨フローは英語公式docsで確認した。

## 限界と未解決問題

- LangSmithのUIやSDKは更新が速い。具体的なボタン名、モデル名、テンプレート名は実装時点の公式docsで再確認する必要がある。
- LangSmith上でscoreが改善しても、本番ユーザー価値が必ず上がるとは限らない。datasetの分布とmetadata設計が弱いと、平均点だけが良くなる。
- LLM-as-judgeは評価promptとjudge modelに依存する。RAGの高リスク用途では、人手レビュー、専門家annotation、固定holdout datasetを併用する。
- Retrieval relevanceをLLM judgeで測る場合、人手qrelsの代替として過信しない。重要な検索評価では、関連文書ラベルを別途整備する。
- Online evaluationはreference outputなしで動くため、correctnessそのものよりも、groundedness、format、安全性、異常検知、低品質候補の発見に向く。

## 次に学ぶべき概念

- LangSmith tracing
- LangSmith dataset versioning
- LangSmith online evaluator
- LangSmith annotation queue
- experiment comparison
- reference-based evaluator
- reference-free evaluator
- pairwise evaluation
- retrieval relevance
- groundedness
- context recall
- dataset split / metadata filtering

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価ダッシュボード設計]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」にある「オフライン評価、オンライン評価、継続監視」配下へ本ノート `[[LangSmithで見るRAG評価]]` を追加する候補。
- 「ツール別」小見出しを作る場合、LangSmith、RAGAS、DeepEval、Microsoft Foundryを並べる候補。
- 「retrieval と generation の分離評価」配下に、実装・観測ツールとして本ノートを置く候補。
- `[[golden datasetの設計]]`、`[[継続評価と回帰テスト]]`、`[[LLM-as-a-judgeの基礎]]` から本ノートへの逆リンクを追加する候補。

## 参考文献

[1] LangChain. "LangSmith Evaluation." LangSmith docs. https://docs.langchain.com/langsmith/evaluation

[2] LangChain. "Log retriever traces." LangSmith docs. https://docs.langchain.com/langsmith/log-retriever-trace

[3] LangChain. "Evaluate a RAG application." LangSmith docs. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[4] LangChain. "Evaluation concepts." LangSmith docs. https://docs.langchain.com/langsmith/evaluation-concepts

[5] LangChain. "Manage evaluators." LangSmith docs. https://docs.langchain.com/langsmith/evaluators

[6] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. (2024). "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[7] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. DOI: https://doi.org/10.48550/arXiv.2005.11401

[8] LangChain. "Manage datasets." LangSmith docs. https://docs.langchain.com/langsmith/manage-datasets

[9] LangChain. "Application-specific evaluation approaches." LangSmith docs. https://docs.langchain.com/langsmith/evaluation-approaches

[10] Microsoft Learn. "Retrieval-Augmented Generation (RAG) evaluators." Microsoft Foundry. https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[11] xxyc. (2025). "LangsmithでRAGの精度を評価する." Qiita. https://qiita.com/xxyc/items/7a1a4f894ac80a2098ba

## 更新ログ

- 2026-04-30: 初版作成。LangSmith公式資料、RAGAS論文、RAG原論文、Microsoft Learn、日本語実践記事を確認して整理。
