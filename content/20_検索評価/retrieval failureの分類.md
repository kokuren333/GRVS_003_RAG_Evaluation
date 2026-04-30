---
title: "retrieval failureの分類"
description: "RAGのretrieval failureを、検索漏れ、ランキング失敗、チャンク分割失敗、クエリ変換失敗、フィルタ誤り、権限漏れに分け、IR指標、LangSmith tracing、ベクトルDB公式資料の観点で診断する。"
aliases:
  - "retrieval failureの分類"
  - "RAG retrieval failure taxonomy"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - RAG
  - retrieval
  - 評価
research_question: "検索漏れ、ランキング失敗、チャンク分割失敗、クエリ変換失敗、フィルタ誤り、権限漏れをどう分類し、どの指標とトレースで切り分けるべきか。"
source_policy: "IR評価はManningらの教科書とNIST/TREC資料、RAG評価はRAGAS論文とLangSmith公式docs、実装上の失敗はLangChain text splitter公式docsとPinecone/Qdrant/AWS S3 Vectors公式docsを優先した。日本語ソースはAWS公式日本語資料で確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# retrieval failureの分類

## このノートの問い

RAGの回答が悪いとき、それは「検索が失敗した」のか、「検索結果は良いが生成が失敗した」のかを分けて見る必要がある。このノートでは retrieval 側の失敗を、検索漏れ、ランキング失敗、チャンク分割失敗、クエリ変換失敗、フィルタ誤り、権限漏れに分類し、IR指標、LangSmith tracing、ベクトルDB公式資料を使って切り分ける方法を整理する。

## 先に要点

- retrieval failureは「必要な情報が候補集合に入らない失敗」と「候補にはあるが上位・文脈・権限制約の扱いで使えない失敗」に分けると診断しやすい。古典的IRでは、前者は主にRecall@k、後者はPrecision@k、MRR、AP/MAP、nDCGで見る[1][2]。
- 検索漏れは、正解文書または正解チャンクがtop-kに存在しない失敗である。RAGではcontext recallの低さとして現れやすいが、gold chunkの粒度が誤っている場合は指標自体も疑う必要がある[3]。
- ランキング失敗は、正解候補は取得されているが順位が低すぎる失敗である。Recall@largeは高いのにRecall@small、MRR、nDCG@k、context precisionが低いなら、reranker、hybrid search、score threshold、embeddingモデルを疑う[1][2]。
- チャンク分割失敗は、必要な根拠がチャンク境界で切れる、チャンクが大きすぎてノイズを含む、または小さすぎて単独では意味を失う失敗である。LangChain公式docsも、chunk size、overlap、区切り文字、構造ベース分割が検索性能に関わることを示している[6]。
- クエリ変換失敗は、ユーザー質問から検索用queryを作る段階で、意図、固有名詞、制約、否定条件、時制、言語が落ちる失敗である。LangSmithでは元入力、変換後query、retriever呼び出し、返却文書を同一trace内のrunとして記録し、差分を見るのが実務的である[4][5]。
- フィルタ誤りは、metadata filter、namespace、tenant、日付、カテゴリ、言語、公開状態などの条件が広すぎるまたは狭すぎる失敗である。Pinecone、Qdrant、AWS S3 Vectorsの公式docsはいずれも、ベクトル類似度検索にmetadata/payload filterを組み合わせられることを明示している[7][8][9]。
- 権限漏れは単なる検索品質問題ではなく、アクセス制御の失敗である。許可されない文書が検索結果に混入する「漏えい」と、許可済み文書を落とす「過剰制限」を分け、security regression testとして扱う。

## 背景

RAGは、外部コーパスから文書を検索し、その文書を生成モデルの文脈に渡す構成である。RAGAS論文は、RAG評価では「retrievalが関連文脈を見つけたか」「LLMが文脈を忠実に使ったか」「生成品質が良いか」を分けて評価する必要があると整理している[3]。この分解をしないと、低品質な回答に対して、embeddingを変えるべきか、chunkingを直すべきか、promptを直すべきか、権限フィルタを直すべきかが分からない。

retrieval failureは、最終回答だけを読んでも見えにくい。必要な根拠がtop-20にはあるがtop-5にない、query rewriteで否定条件だけ落ちた、metadata filterで部署文書だけ消えた、チャンク境界で根拠の前提と結論が分断された、という失敗は、生成された文章だけでは同じ「答えられていない」に見える。したがって、retrieval pipelineの各段階をtraceとして残し、指標と具体例の両方で見る必要がある。

## 基本概念

**検索漏れ**

質問に答えるための正解文書、正解チャンク、または必要な根拠命題が検索結果に入らない失敗。IR指標ではRecall@k、RAG指標ではcontext recallに近い[1][3]。

**ランキング失敗**

正解候補は取得されているが、順位が低く、LLMに渡すtop-kに入らない、またはノイズの後ろに埋もれる失敗。MRR、AP/MAP、nDCG@k、context precisionで見やすい[1][2]。

**チャンク分割失敗**

文書を検索単位に分けるときの失敗。小さすぎるチャンクは文脈を失い、大きすぎるチャンクはノイズを含みやすい。overlap不足、Markdown/HTML/コード構造の無視、日本語の区切り文字不足も原因になる[6]。

**クエリ変換失敗**

ユーザー入力から検索queryを生成・拡張・分解する段階の失敗。multi-query、HyDE、query rewrite、翻訳、正規化、表記ゆれ吸収のどこかで、検索意図が変わる。

**フィルタ誤り**

metadata filter、payload filter、namespace、tenant、公開状態、日付範囲、言語、文書種別などの構造条件が誤る失敗。ベクトル類似度は合っていても、フィルタが狭すぎれば検索漏れになり、広すぎればノイズや権限漏れになる[7][8][9]。

**権限漏れ**

本来ユーザーに見せてはいけない文書がretrieved contextsに入る失敗。ランキングやprecisionの問題ではなく、機密性・認可境界の問題として扱う。逆に、許可済み文書を権限フィルタが落とす場合は、検索漏れの一種だが原因はアクセス制御設定にある。

## 主要論点

### 1. 失敗分類は「段階」と「観測症状」を分ける

実装段階で分類すると、ingestion、chunking、embedding、query transform、vector search、filtering、reranking、permission enforcement、context assemblyに分かれる。観測症状で分類すると、検索漏れ、低順位、ノイズ混入、根拠断片化、制約喪失、過剰フィルタ、権限漏れに分かれる。

同じ症状でも原因は複数ありうる。たとえばRecall@5が低い場合、embeddingが弱いことも、chunkが細かすぎることも、query rewriteで制約が消えたことも、metadata filterが狭すぎることもある。したがって、指標だけで原因を決めず、trace上で「入力、変換後query、filter、namespace、top-k、score、document_id、chunk_id、権限判定」を確認する。

### 2. IR指標で見るべき症状

| 失敗型 | 典型症状 | 主な指標 |
|---|---|---|
| 検索漏れ | 正解文書がtop-kにない | Recall@k、context recall |
| ランキング失敗 | 正解文書はあるが順位が低い | MRR、AP/MAP、nDCG@k、Precision@k |
| ノイズ混入 | 無関係文書が上位に多い | Precision@k、context precision、nDCG@k |
| チャンク分割失敗 | 正解命題が複数chunkに分断される | chunk-level recall、document-level recallとの差 |
| クエリ変換失敗 | rewrite後queryで正解が消える | rewrite前後のRecall@k差分 |
| フィルタ誤り | filterなしでは出るがfilterありで消える | filtered/unfiltered Recall@k差分 |
| 権限漏れ | 許可外document_idが返る | unauthorized hit rate、policy violation count |

PrecisionとRecallは、検索結果の正確さと網羅性を分けて見る基本指標である[1]。TREC系の評価でも、P@k、recall、MAP、MRR、nDCGなどが検索runの評価に使われる[2]。RAGでも、生成前のretrieval評価はこの考え方を引き継ぐとよい。ただしRAGでは「文書」よりも「回答に必要な根拠命題」や「LLMに渡るチャンク」が重要になるため、document-level、chunk-level、claim-levelを分けて記録する。

### 3. LangSmith tracingで切り分ける単位

LangSmithのobservability概念では、1回の処理をtraceとして記録し、その中のLLM呼び出し、retrieval呼び出し、prompt formattingなどをrunとして扱う[5]。RAG評価チュートリアルも、correctness、relevance、groundedness、retrieval relevanceのように、回答とretrieved docsの関係を分けて評価する構成を示している[4]。

retrieval failure診断では、少なくとも次をtrace metadataまたはrun outputとして残す。

- 元のユーザー入力
- query rewrite後の検索query
- embedding model名とversion
- collection、index、namespace、tenant
- metadata filter / payload filterの式
- top_k、score threshold、reranker設定
- 返却されたdocument_id、chunk_id、score、rank、metadata
- permission checkの入力と結果
- LLMへ渡した最終contextの順序と切り詰め結果

これにより、たとえば「filterなしなら正解がrank 2に出るが、department=legalのfilterで消える」「rewrite前queryでは出るがrewrite後queryでは出ない」「retrieverは返したがcontext window切り詰めで落ちた」といった切り分けができる。

### 4. ベクトルDBのfilterは品質機能でも安全機能でもある

Pinecone公式docsは、検索時にmetadata filterを使って、条件に一致するrecordに検索範囲を絞れることを示している[7]。Qdrant公式docsも、payloadやpoint idに条件を設定し、AND/OR/NOTなどの句を組み合わせられると説明している[8]。AWS S3 Vectorsの日本語docsも、類似度条件とmetadata条件の両方に一致するベクトルを検索でき、フィルタリング可能なmetadataと不可能なmetadataを区別している[9]。

このことは、filterが単なる後処理ではないことを意味する。RAGではfilterが正しいと、部署、製品、日付、言語、文書種別、契約範囲、公開状態を反映できる。一方でfilterが誤ると、次の2種類の失敗になる。

- 狭すぎるfilter: 必要な文書を落とし、検索漏れ・context recall低下を起こす。
- 広すぎるfilter: 無関係文書や権限外文書を混入させ、precision低下・権限漏れを起こす。

特に権限は「retrieverの後でLLMが使わなければよい」と考えてはいけない。許可外文書がcontextに入った時点で、prompt、trace、評価ログ、モデル出力に漏れる可能性がある。権限filterは検索前または検索時に強制し、traceにも「なぜ許可されたか」を残すべきである。

### 5. チャンク分割失敗はIR指標だけでは見落とされやすい

LangChainのtext splitter docsは、大きな文書を個別に検索でき、モデルのcontext windowに収まる小さなchunkへ分けるものとしてtext splitterを説明している[6]。また、RecursiveCharacterTextSplitterは段落、文、語のような大きな単位をなるべく保つ方針であり、chunk overlapは境界で情報が失われるのを緩和するために使われる[6]。

チャンク分割失敗は、document-level Recall@kだけを見ると見えないことがある。正しい文書は検索できているが、必要な表、定義、例外条件、脚注、前提文が別chunkに分かれ、LLMに渡らない場合があるからである。この場合は、document-level recallは高いが、claim-level context recallやfaithfulnessが低くなる。

診断では、正解文書が検索されたかだけでなく、次を見る。

- 根拠命題が単一chunk内で読めるか
- 前提と結論が同じcontext windowに入るか
- overlapで境界情報が救えているか
- Markdown見出し、表、箇条書き、コードブロックを壊していないか
- 日本語文書で句点・読点・全角記号などを区切りとして扱っているか

### 6. 権限漏れは評価セットに明示的に入れる

権限漏れは、一般のPrecision@kでは十分に測れない。無関係文書が上位に出ることと、見てはいけない文書が上位に出ることは、リスクが違う。したがって、RAG評価セットには次のようなnegative caseを入れる。

- ユーザーAには許可、ユーザーBには不許可の文書を含む質問
- tenantをまたぐ同名文書
- 公開版と社内版が同じタイトルを持つ文書
- 退職者、期限切れ契約、廃止プロジェクトなど、metadata更新が遅れやすい文書
- filterなしでは正解だが、権限上は返してはいけない文書

この評価では、通常のRecall@kだけでなく、unauthorized hit rate、forbidden context count、policy decision mismatchを記録する。許可外文書が1件でもcontextに入るなら、検索品質改善ではなくアクセス制御バグとして扱う。

## 信頼できるソースの読み方

IR指標の定義は、RAG固有のブログではなく、Manningらの情報検索教科書やNIST/TREC資料で確認するのがよい[1][2]。RAGの文脈では、RAGAS論文やLangSmith公式docsのように、retrievalとgenerationを分けて評価する資料を使う[3][4]。

実装上のfilter、namespace、payload、metadataの意味は、利用中のベクトルDB公式docsを優先する。Pinecone、Qdrant、AWS S3 Vectorsはいずれもfilter機能を公式に説明しているが、演算子、型、filter可能なmetadata、index設計、実行順序、性能特性は製品ごとに違う[7][8][9]。抽象的な「ベクトルDBではfilterできる」という理解だけでは不十分である。

LangSmithについては、第三者ブログではなく公式のevaluation docsとobservability conceptsを読む。trace、run、metadata、feedback、datasetの概念を理解しないと、最終回答スコアだけを眺める評価になりやすい[4][5]。

## 日本語ソースで確認した点

日本語の一次資料として、AWS公式日本語docsを確認した。S3 Vectorsのメタデータフィルタリング資料では、メタデータフィルターにより、類似度条件と特定のmetadata条件の両方に一致するベクトルを検索できること、またフィルタリング可能なmetadataと不可能なmetadataを区別することが説明されている[9]。これは、RAGにおける「フィルタ誤り」と「権限制約の実装」を考える根拠になる。

また、Amazon BedrockのRAG評価に関する日本語発表では、検索とエンドツーエンド生成を評価対象として分け、検索ではコンテキストの関連性や対象範囲、生成では正確性、完全性、忠実性などを見ると説明されている[10]。これは、retrieval failureをgeneration failureと分けるべきという本ノートの整理と整合する。

## 限界と未解決問題

- 正解チャンクを誰がどう作るかで、Recall@kやcontext recallは大きく変わる。gold datasetの粒度が粗いと、チャンク分割失敗を過小評価する。
- LLM-as-a-judgeでretrieval relevanceを判定する場合、評価モデルのバイアス、プロンプト、言語、専門領域の知識不足が結果に影響する。
- ベクトルDBのfilterは製品ごとに実行方式が違うため、同じfilter式でも速度、recall、近似検索との相互作用が変わる。
- 権限漏れはオフライン評価だけでは不十分で、実運用の認可システム、ログ保持、監査、データ削除、trace閲覧権限まで含めて設計する必要がある。
- RAGでは最終context assemblyでの切り詰めも重要である。retrieverが正解を返しても、promptに入る前に落ちるなら、観測上は検索漏れに見える。

## 次に学ぶべき概念

- qrels
- Recall@k / Precision@k
- Mean Reciprocal Rank
- Mean Average Precision / MAP
- nDCG
- context precision
- context recall
- retrieval relevance
- query rewriting
- hybrid search
- reranking
- metadata filtering
- access control / ABAC / RBAC
- LangSmith trace / run / dataset
- chunking strategy

## 関連ノート

- [[generation failureの分類]]
- [[faithfulnessと正解性の違い]]
- [[faithfulness指標の読み方]]
- [[retrieval評価の基本]]
- [[unsupported claimの検出]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に、retrieval failure / error taxonomy を追加する候補。
- 「retrieval と generation の分離評価」の下位項目として、このノート `retrieval failureの分類` を追加する候補。
- 「context precision と context recall」の近くに、検索漏れ、ランキング失敗、フィルタ誤り、権限漏れをまとめる小見出しを作る候補。

## 参考文献

[1] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schutze. *Introduction to Information Retrieval*, Chapter 8: Evaluation in information retrieval. Cambridge University Press, 2008. https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html

[2] NIST TREC. "Common Evaluation Measures." TREC Proceedings appendix. https://trec.nist.gov/pubs/trec20/appendices/measures.pdf

[3] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[4] LangChain. "Evaluate a RAG application." LangSmith documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[5] LangChain. "Observability concepts." LangSmith documentation. https://docs.langchain.com/langsmith/observability-concepts

[6] LangChain. "Text splitters." LangChain documentation. https://docs.langchain.com/oss/python/integrations/splitters/index

[7] Pinecone. "Filter by metadata." Pinecone Docs. https://docs.pinecone.io/guides/search/filter-by-metadata

[8] Qdrant. "Filtering." Qdrant Documentation. https://qdrant.tech/documentation/concepts/filtering/

[9] Amazon Web Services. 「メタデータフィルタリング」Amazon S3 Vectors ユーザーガイド. https://docs.aws.amazon.com/ja_jp/AmazonS3/latest/userguide/s3-vectors-metadata-filtering.html

[10] Amazon Web Services. 「Amazon Bedrock で RAG 評価のサポートを開始（一般提供）」2025-03-20. https://aws.amazon.com/jp/about-aws/whats-new/2025/03/amazon-bedrock-rag-evaluation-generally-available/

## 更新ログ

- 2026-04-30: 初版作成。IR指標、LangSmith tracing、ベクトルDB filter公式資料、日本語AWS資料を確認し、retrieval failureを分類した。
