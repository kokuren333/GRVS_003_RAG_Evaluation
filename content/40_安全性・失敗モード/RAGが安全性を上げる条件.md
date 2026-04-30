---
title: "RAGが安全性を上げる条件"
description: "RAGが安全性を上げるのは、検索・文書選別・根拠遵守・拒否判断・評価運用が揃う場合に限られることを整理する。"
aliases:
  - "RAGが安全性を上げる条件"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "RAGはどの条件を満たすと、生成AIの安全性を実質的に上げるのか。"
source_policy: "RAG原論文、RAG survey、評価フレームワーク、長文コンテキスト研究、OWASP/NIST/Microsoft/日本政府の公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAGが安全性を上げる条件

## このノートの問い

RAG（Retrieval-Augmented Generation）は、LLMに外部文書を与えることで回答を根拠づける設計である。しかし、RAGを入れた事実だけで安全になるわけではない。このノートでは、RAGが安全性を上げる条件を「正しい文書を検索する」「不要・危険な文書を混ぜない」「生成が根拠に従う」「不明時に拒否できる」「評価と運用監視で破綻を検出する」の5点に分けて整理する。

## 先に要点

- RAGの利点は、モデル内部の古い・曖昧な記憶だけに頼らず、外部文書を使って回答を更新し、出典を追跡しやすくする点にある[1][2]。
- ただしRAGの安全性は、検索結果の品質に強く依存する。関連文書が取れない、無関係文書が混ざる、古い文書と新しい文書が衝突する、権限外文書が混入する場合、RAGは安全装置ではなく誤答の増幅器になる[2][7]。
- 評価は「最終回答が良いか」だけでは不十分で、retrieval、context relevance / precision、context recall、faithfulness / groundedness、answer relevance、拒否判断を分けて測る必要がある[3][4][9]。
- 長いコンテキストに文書を大量投入しても、モデルが中央付近の重要情報を安定して使えないことがある。したがって「たくさん入れる」より「必要な根拠だけを、使いやすい形で入れる」ほうが安全性に直結する[6]。
- RAGはプロンプトインジェクションやベクトルDBの権限不備を自動的には解決しない。外部文書や検索結果は、攻撃者が混ぜられる入力面として扱う必要がある[7]。
- 実運用では、NISTや日本のAI事業者ガイドラインが求めるリスク管理、説明可能性、検証、監視の枠組みに、RAG固有の検索評価・根拠評価・アクセス制御を接続するのが現実的である[8][10]。

## 背景

RAGの原型は、parametric memory（モデルの重みが保持する知識）と non-parametric memory（検索可能な外部文書）を組み合わせる生成モデルとして提示された。Lewisらは、Wikipediaを検索しながら知識集約型タスクに答えるRAGモデルが、純粋なseq2seqモデルより具体的で事実的な生成をしやすいことを示した[1]。

その後のRAG surveyは、RAGの動機を、ハルシネーション、知識更新の遅さ、回答根拠の不透明さへの対策として整理している[2]。ただしsurvey自体も、RAGを「検索さえすれば安全」という単純な解ではなく、naive RAG、advanced RAG、modular RAGへ発展する多段パイプラインとして扱う。安全性を考えるなら、検索器、chunking、reranking、context compression、生成プロンプト、引用提示、評価、監視を分けて見る必要がある。

## 基本概念

**RAGパイプライン**  
典型的には、ユーザー質問をクエリ化し、文書コーパスから関連chunkを検索し、必要なら再ランキングや圧縮を行い、LLMに質問と根拠文書を渡して回答させる。

**groundedness / faithfulness**  
回答が与えられた根拠文書に支えられている度合い。RAGASはfaithfulness、answer relevance、context relevanceなどを分けて評価し、ARESもcontext relevance、answer faithfulness、answer relevanceを主要軸にしている[3][4]。

**context precision と context recall**  
context precisionは、渡した文書のうちどれだけが質問に有用かを問う。context recallは、答えるために必要な根拠をどれだけ取り逃していないかを問う。安全なRAGには両方が必要で、precisionだけ高いと重要根拠を欠き、recallだけ高いと不要文書が混ざりやすい。

**拒否・保留判断**  
根拠文書がない、衝突している、権限外である、または質問が危険な場合に、回答を生成せず「根拠不足」「回答不可」「確認が必要」と返す能力。Self-RAGは、常に固定数の文書を入れる設計ではなく、検索が必要か、文書が関連するか、生成が根拠に支えられるかを自己反省的に扱う方向を示した[5]。

## 主要論点

### 1. 正しい文書を検索できること

RAGが安全性を上げる第一条件は、回答に必要な文書を検索できることである。検索が外れると、生成器は「与えられた根拠らしきもの」と「モデル内部の記憶」を混ぜて、もっともらしいが根拠の薄い回答を作る。MicrosoftのRAG evaluatorも、retrieval qualityをRAGの上流ボトルネックとして扱い、Document RetrievalやRetrievalをプロセス評価として分離している[9]。

実務上は、最低でも次を測る必要がある。

- 質問ごとの正解文書がtop-kに入るか。
- 正解文書が上位に出るか。
- 権限・時点・製品バージョン・法域などのメタデータフィルタが効いているか。
- 検索失敗時に、生成へ進まず保留できるか。

### 2. 不要文書を混ぜないこと

RAGの危険は「文書が足りない」だけではない。「余計な文書が多すぎる」ことも危険である。Lost in the Middleは、長い入力文脈では、関連情報の位置によって性能が大きく変わり、中央にある重要情報をモデルが安定して使えない場合があることを示した[6]。つまり、検索候補を大量に詰め込む設計は、根拠を増やしているように見えて、実際にはノイズを増やし、重要根拠を埋もれさせることがある。

安全性を上げるRAGは、top-kを大きくするだけではなく、reranking、重複除去、権限フィルタ、日付フィルタ、信頼度フィルタ、文書圧縮を通じて「生成に渡す文書集合」を管理する必要がある[2][6]。

### 3. 生成が根拠に従うこと

正しい文書を渡しても、LLMが根拠にない補完を行えば安全性は上がらない。RAGASやARESがfaithfulness / answer faithfulnessを独立軸にしているのは、検索品質と回答忠実性が別問題だからである[3][4]。

実務では、次のような出力制約が必要になる。

- 回答文の主要主張ごとに根拠chunkを対応づける。
- 根拠にない一般知識を混ぜる場合は明示するか、混ぜない設定にする。
- 引用を表示するだけでなく、引用先が実際に主張を支えているかを評価する。
- 根拠文書同士が矛盾する場合、片方を選んで断定せず、矛盾として報告する。

### 4. 不明時に拒否できること

RAGが安全性を上げる条件の中で、見落とされやすいのが拒否判断である。根拠がない場合に「わかりません」と言える設計でなければ、RAGは欠落情報を補完する方向に働く。Self-RAGは、検索が必要か、検索結果が有用か、生成が支えられているかをモデル側の制御信号として扱う研究であり、固定的なretrieve-then-generateよりも「必要なときだけ検索し、根拠を評価する」設計の重要性を示す[5]。

安全なRAGの拒否条件は、少なくとも次を含む。

- top-kに必要根拠がない。
- 検索結果の信頼度が閾値未満。
- 文書同士が矛盾し、優先規則で解決できない。
- 質問が権限外情報を要求している。
- 回答が法務・医療・金融など高リスク判断に直結し、人間確認が必要。

### 5. RAG固有の攻撃面を閉じること

RAGは外部文書を読むため、攻撃者が文書、Webページ、PDF、チケット、コメント、ナレッジベースに悪意ある指示を混ぜる余地がある。OWASPは、RAGやfine-tuningがプロンプトインジェクションを完全には緩和しないとし、外部入力経由の間接プロンプトインジェクションを重要リスクとして扱う[7]。

また、OWASPはvector and embedding weaknessesとして、RAGのベクトルDBやembedding pipelineにおける権限不備、データ漏えい、poisoning、tenant分離不備を挙げている[7]。したがってRAGの安全性は、LLMプロンプトだけではなく、文書取り込み、embedding、index、retrieval、ログ、権限管理まで含むシステム安全性で決まる。

## 信頼できるソースの読み方

このテーマでは、ソースを次のように読み分ける。

- RAGの基本効果: 原論文とsurveyを優先する。RAGが「根拠を与えれば有益になりうる」ことは[1][2]で確認する。
- 評価軸: RAGAS、ARES、Microsoft RAG evaluatorsのように、retrieval、groundedness、relevanceを分解する資料を優先する[3][4][9]。
- 失敗条件: Lost in the MiddleやSelf-RAGのように、不要文書、固定検索、長文コンテキストの限界を扱う研究を重視する[5][6]。
- セキュリティ: OWASPのLLM Top 10、NIST AI RMF Generative AI Profile、日本政府ガイドラインのような公的・準公的ガイドラインを使う[7][8][10]。
- 実運用: ベンダー公式ドキュメントは、製品依存の記述として読む。ただし評価項目の分解や運用上の観点は参考になる[9]。

## 日本語ソースで確認した点

日本語では、RAG固有の評価指標を一次資料レベルで詳述する公的文書は英語圏より少ない。そのため、RAGの技術的条件は主に英語論文・公式ドキュメントで確認し、日本語ソースではAIシステム一般のリスク管理、透明性、安全性、検証、継続的改善の位置づけを確認した。

経済産業省・総務省のAI事業者ガイドラインは、AIの安全安心、透明性、アカウンタビリティ、適正利用、ガバナンスを事業者の役割に応じて整理している[10]。RAGに置き換えると、これは「検索コーパスの出所管理」「回答根拠の提示」「評価ログ」「権限管理」「運用中の性能劣化や事故の検知」に対応する。

デジタル庁のテキスト生成AIリスク対策ガイドブック系資料も、生成AIサービスの開発・提供時にリスクを分類し、対策を工程ごとに考える発想を提供している[10]。RAGの安全性評価も、単一のプロンプトテストではなく、データ取り込み、検索、生成、出力利用、監視の工程ごとに行うべきである。

## 限界と未解決問題

RAG評価には、LLM-as-a-judgeへの依存という限界がある。RAGASやARESは自動評価を加速するが、評価器自体の誤判定、ドメインずれ、敵対的入力への弱さは残る[3][4]。高リスク領域では、自動評価を人手レビューやゴールドデータセットで補正する必要がある。

また、groundednessが高くても、元文書が誤っていれば回答も誤る。RAGは「根拠に忠実な誤答」を作ることがある。したがって、RAGの安全性は、検索対象コーパスの品質保証、更新日管理、文書の信頼度ランク付け、法域・版・対象者のメタデータ管理に依存する。

さらに、拒否判断の閾値設計は用途依存である。社内FAQなら多少広く答える設定が許容される場合があるが、医療・法務・金融・安全保障では、根拠不足時に積極的に拒否する設計が必要になる[8][10]。

## 次に学ぶべき概念

- context precision
- context recall
- faithfulness / groundedness
- answer relevance
- citation precision
- reranking
- query rewriting
- context compression
- retrieval confidence threshold
- abstention / refusal policy
- indirect prompt injection
- vector database access control
- data poisoning
- LLM-as-a-judge calibration
- prediction-powered inference

## 関連ノート

- [[RAGが安全性を下げる条件]]
- [[RAGとファインチューニングの安全性比較]]
- [[アクセス制御とRAG安全性]]
- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG失敗事例の事後分析]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` に「RAGの安全性条件」または「RAG失敗モード」セクションを作り、本ノートを追加する候補。
- MOCの主要テーマに「拒否判断」「不要文書混入」「権限付き検索」「RAG固有のセキュリティリスク」を追加する候補。
- 将来、評価指標ノートが増えたら「検索評価」「生成評価」「セキュリティ評価」「運用監視」に分けて整理する候補。

## 参考文献

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. (2020). "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. DOI: https://doi.org/10.48550/arXiv.2005.11401 / Proceedings: https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[2] Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Qianyu Guo, Meng Wang, Haofen Wang. (2023). "Retrieval-Augmented Generation for Large Language Models: A Survey." DOI: https://doi.org/10.48550/arXiv.2312.10997

[3] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. (2023). "RAGAS: Automated Evaluation of Retrieval Augmented Generation." DOI: https://doi.org/10.48550/arXiv.2309.15217

[4] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. (2023). "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." DOI: https://doi.org/10.48550/arXiv.2311.09476

[5] Akari Asai, Zeqiu Wu, Yizhong Wang, Avirup Sil, Hannaneh Hajishirzi. (2023). "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection." DOI: https://doi.org/10.48550/arXiv.2310.11511

[6] Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang. (2024). "Lost in the Middle: How Language Models Use Long Contexts." Transactions of the Association for Computational Linguistics, 12, 157-173. DOI: https://doi.org/10.1162/tacl_a_00638

[7] OWASP GenAI Security Project. "LLM01:2025 Prompt Injection" and "LLM08:2025 Vector and Embedding Weaknesses." Official URLs: https://genai.owasp.org/llmrisk/llm01-prompt-injection/ / https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/

[8] NIST. (2024). "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1. DOI: https://doi.org/10.6028/NIST.AI.600-1

[9] Microsoft Learn. "Retrieval-Augmented Generation (RAG) evaluators." Official URL: https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators

[10] 経済産業省・総務省. "AI事業者ガイドライン（第1.2版）"; デジタル庁. "テキスト生成AI利活用におけるリスクへの対策ガイドブック（α版）." Official URLs: https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html / https://www.digital.go.jp/resources/generalitve-ai-guidebook

## 更新ログ

- 2026-04-30: 初版作成。RAG survey、RAGAS、ARES、Self-RAG、Lost in the Middle、OWASP、NIST、Microsoft、日本政府ガイドラインを確認し、RAGが安全性を上げる条件を整理した。
