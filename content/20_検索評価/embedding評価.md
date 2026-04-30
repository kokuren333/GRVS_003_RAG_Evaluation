---
title: "embedding評価"
description: "embeddingモデル、ドメイン適合、言語差、クエリと文書の非対称性がretrievalに与える影響を整理する。"
aliases:
  - "embedding評価"
  - "埋め込み評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/retrieval
  - topic/embedding
research_question: "embeddingモデル、ドメイン適合、言語差、クエリと文書の非対称性はretrieval評価にどう影響するか。"
source_policy: "MTEB/BEIR/MIRACL/JMTEBなどのベンチマーク論文・公式資料、dense retrieval原論文、ベクトル検索公式docs、日本語NLPベンチマーク資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# embedding評価

## このノートの問い

embeddingモデルをRAGのretrieverとして選ぶとき、MTEBの平均点だけを見てよいのか。特に、ドメイン適合、言語差、日本語、クエリと文書の非対称性、ベクトル検索とキーワード検索の違いが、retrievalのRecall@k、NDCG@k、MRR、context precision / context recallにどう影響するのかを整理する。

## 先に要点

- embedding評価は「文章ベクトルの一般性能」ではなく、「自分の検索タスクで、必要な根拠チャンクを上位に出せるか」を測る作業である。MTEBは多タスク比較に有用だが、平均点はretrieval、classification、STS、clusteringなどの混合であり、RAG用途ではretrievalサブスコアと自前データでの評価を分けて読む必要がある[5]。
- dense embeddingは語彙不一致に強い一方、未知ドメイン、専門用語、固有名詞、数値、法令条文、型番のような厳密一致が重要な検索ではBM25やhybrid searchが強いことがある。BEIRは、zero-shotではBM25が堅牢なベースラインで、dense retrieverの汎化には課題が残ることを示した[4]。
- クエリと文書はしばしば非対称である。DPRは質問とpassageを別エンコーダで学習するdual-encoderとして設計され、E5系モデルも利用時に `query:` / `passage:` のような入力側の役割を区別する前提を持つ[2][6]。同じテキストを同じ関数で埋め込む「対称類似度」だけでは、検索タスクを取り違えることがある。
- 言語差は平均スコアに埋もれやすい。MIRACLは18言語の単言語retrievalをネイティブ話者の関連判定で構築し、多言語検索では言語・文字体系・資源量の違いがretrieval品質に影響することを評価対象にした[7]。
- 日本語ではJMTEBのような日本語embeddingベンチマークを確認する。JMTEBは日本語データセットを集めたテキスト埋め込み評価であり、分類、STS、検索などを含む。英語MTEBや多言語平均だけでは、日本語RAGでの性能を代替しにくい[9]。
- 実務では、候補モデルをMTEB/JMTEB/BEIRで絞り、自分の質問・文書・チャンク・メタデータ・評価qrelsで `Recall@k -> NDCG@k/MRR -> downstream answer品質` の順に評価するのがよい。関連する基礎指標は [[retrieval評価の基本]] と [[context recallの意味]] を参照。

## 背景

RAGのretrievalでは、文書やチャンクをベクトル化し、クエリベクトルとの近さで候補を返す。SBERTはBERTをsiamese / triplet構造で使い、文ベクトルをcosine similarityで比較できるようにした代表的研究で、BERTを全ペアに通すより大規模類似検索を現実的にした[1]。その後、DPRのようなdual-encoder retrieval、ColBERTのようなlate interaction、E5のような大規模対照学習モデルが発展した[2][3][6]。

ただし、RAGで問題になるのは「似ている文」を見つけることだけではない。質問に答えるための根拠、反例、条件、例外、日付、定義、出典が入ったチャンクを、LLMに渡せる上位k件へ持ってくる必要がある。したがってembedding評価は、[[RAG評価の全体像]] の中ではretrieval段階の評価であり、[[retrievalとgenerationを分けて評価する理由]] と強く関係する。

## 基本概念

**対称類似度と非対称検索**

STSのような文類似度では、文Aと文Bは同種の入力として扱われやすい。一方、検索では短い質問・検索語句・指示文が、長いpassageや文書を探す。DPRは質問エンコーダとpassageエンコーダを使うdual-encoderで、クエリと文書の役割差をモデル構造と学習データに入れている[2]。E5も、多様なテキストペアを対照学習に使い、検索利用時にはquery側とpassage側の接頭辞を分ける設計が知られている[6]。

**single-vectorとmulti-vector**

多くのembedding検索は、1チャンクを1本のベクトルで表すsingle-vector retrievalである。計算と索引が単純で速いが、長いチャンクの中の細かい語句対応を失いやすい。ColBERTはクエリと文書を別々に符号化しつつ、トークン単位のlate interactionで細粒度の照合を残すため、単純なsingle-vectorより表現力を保ちやすい[3]。

**ドメイン適合**

一般ベンチマークで高いモデルでも、医療、法務、金融、社内規程、製品マニュアル、同人誌制作資料のような固有語彙が多い領域では性能が落ちることがある。BEIRは多様なドメイン・タスクでzero-shot retrievalを比較し、特定データセットで良いモデルが一貫して全データセットで強いとは限らないことを示した[4]。

**言語差**

日本語は分かち書きがなく、語形変化や表記ゆれ、漢字・かな・カタカナ・英数字混在、外来語、専門語の略称が検索品質に影響する。MIRACLは日本語を含む多言語retrievalで、同一言語内検索でも言語ごとに資源量・文字体系・注釈品質を考慮する必要があることを示している[7]。

**hybrid search**

ベクトル検索は意味的類似に強く、BM25系のキーワード検索は正確な語句一致に強い。Weaviateの公式docsでは、hybrid searchをvector searchとBM25 searchの結果を融合する方法として説明し、`alpha` によりベクトル寄り・キーワード寄りの重みを調整できるとしている[8]。専門語や固有名詞が多いRAGでは、dense onlyを前提にせずhybridを評価候補に入れる。

## 主要論点

### 1. MTEB平均点は便利だが、RAGの最終判断ではない

MTEBはtext embeddingを8種類のタスク、58データセット、112言語で評価する包括的ベンチマークとして導入された[5]。MTEBにより、STSだけで強いモデルが検索・分類・クラスタリングでも強いとは限らないこと、単一の普遍的embedding手法が全タスクで支配的ではないことが整理された[5]。

RAGで読むべきなのは、まずretrievalタスクのスコアである。さらに、retrievalの中でもWeb QA、科学論文、FAQ、法令、コード、長文ドキュメントでは失敗の形が違う。MTEBの総合平均が高いモデルを採用候補にするのは妥当だが、採用判断は自分の文書集合でのRecall@k、NDCG@k、MRR、そして [[context precisionの意味]] / [[context recallの意味]] で確認する。

### 2. zero-shot dense retrievalは過信しない

BEIRは、複数ドメインのzero-shot retrievalで、BM25が強いベースラインであり、dense retrievalは効率面の利点がある一方で汎化性能に課題が残ることを報告した[4]。これは「embeddingモデルが新しいからBM25より常に良い」という直観を否定する。

RAGでは、次のような場合にdense onlyの評価が危うい。

- 型番、規格番号、法令条文、エラーコード、論文ID、固有名詞が重要。
- 質問文が短く、意味的に広すぎる。
- 文書側に同義語よりも正確な語句一致が必要。
- ドメイン文書が一般Webテキストと大きく異なる。
- チャンクが長すぎ、1ベクトルに複数話題が混ざる。

この場合は、BM25、dense、hybrid、rerankerあり、multi-vector系を並べて評価する。Weaviateのhybrid searchのように、vector検索とBM25を融合し重みを調整できる仕組みは、この比較の実装上の選択肢になる[8]。

### 3. クエリ・文書の非対称性はモデル選定とプロンプト設計に直結する

検索クエリは「何を知りたいか」を表し、文書は「根拠となる情報」を含む。両者は長さ、文体、情報密度、目的が異なる。DPRは質問とpassageを対で学習し、質問エンコーダとpassageエンコーダの内積で関連passageを検索する[2]。E5は大規模テキストペアから対照学習し、retrieval、clustering、classificationなどに転用できるsingle-vector embeddingを狙ったが、検索ではquery/passageの役割を明示する利用法が重要になる[6]。

評価時には、次を固定して比較する。

- query側の前処理: 接頭辞、質問拡張、会話履歴の要約、言語正規化。
- document側の前処理: チャンクサイズ、overlap、見出し付与、メタデータ付与。
- 類似度: cosine、dot product、正規化の有無。
- top-k: retriever候補数、reranker後のLLM投入数。
- 学習・fine-tuning: 汎用モデル、ドメイン適合モデル、教師ありペアの有無。

この条件が揺れると、モデル差ではなくパイプライン差を測ってしまう。

### 4. ドメイン適合は「モデルをfine-tuneするか」だけではない

ドメイン適合には少なくとも4層ある。

1. コーパス設計: 不要文書を混ぜない、版管理する、メタデータを保持する。
2. チャンク設計: 見出し、節、表、脚注、FAQ単位を崩さない。
3. 検索方式: dense、BM25、hybrid、multi-vector、rerankerを選ぶ。
4. モデル適合: in-domainペアでfine-tuningする、hard negativesを入れる。

E5は弱教師あり対照学習と教師ありfine-tuningにより、BEIRやMTEBで強い転移性能を示した[6]。ただし、これは「どのドメインでもfine-tuning不要」という意味ではない。BEIRの知見と合わせると、まず汎用モデルでベースラインを作り、失敗クエリを観察し、必要ならドメイン特化データ、BM25併用、reranker、chunk改善を検討するのが現実的である[4][6]。

### 5. 日本語評価ではJMTEBと日本語タスクを別枠で見る

JMTEBは日本語テキスト埋め込みベンチマークとして公開され、日本語のデータセットを集めてembeddingモデルを評価するための枠組みを提供している[9]。2024年公開時点のSB Intuitionsの記事では、6タスク・16データセットで構成されたと説明され、Hugging FaceのJMTEB dataset cardでは分類、クラスタリング、STS、retrievalなどの日本語データセットが確認できる[9]。

日本語RAGでは、英語MTEBの総合点、多言語MTEB平均、英語BEIRだけでは不足する。日本語での検索語句、表記ゆれ、漢字かな変換、カタカナ語、固有名詞、分野語彙、敬体・常体、質問文の自然さを反映した評価が必要である。JGLUEはembedding専用ではなく日本語NLUベンチマークだが、日本語では翻訳ではなく日本語から構築した評価資源が重要であることを示す参考資料になる[10]。

### 6. 言語差は「多言語対応」と「対象言語で強い」を分ける

多言語embeddingモデルは、対応言語数が多くても、各言語のretrieval性能が同等とは限らない。MIRACLは、18言語の単言語retrievalデータセットを、ネイティブ話者の関連判定で構築し、nDCG@10やRecall@100で評価する枠組みを示した[7]。このようなデータセットは、言語ごとの資源量、文字体系、クエリ自然性、注釈品質を分けて見るために重要である。

日本語文書に対して日本語クエリを検索する場合、英語クエリで日本語文書を探す場合、日本語と英語が混在する社内文書を探す場合では、評価セットを分けるべきである。多言語モデルの平均点だけでなく、対象言語・対象方向ごとの失敗を確認する。

## 信頼できるソースの読み方

- ベンチマーク論文は、タスク構成、データセットの言語、評価指標、zero-shotかfine-tunedか、平均の取り方を確認する。MTEBの総合平均だけでなく、retrievalサブタスクを読む[5]。
- dense retrieval原論文は、モデル構造だけでなく、学習データ、positive/negativeの作り方、query/documentの扱い、評価データのドメインを確認する[2][3][6]。
- 多言語・日本語評価では、翻訳データか、ネイティブ作成・ネイティブ判定かを見る。MIRACLはネイティブ話者による関連判定を強調しており、日本語評価でもこの観点は重要である[7]。
- ベクトルDBや検索エンジンの公式docsは、実装上の挙動を確認する資料として使う。理論的な性能主張ではなく、BM25とvectorの融合方法、重み、tokenization、score fusionの仕様を読む[8]。
- 日本語ブログや企業技術記事は、著者・組織・データ公開・再現コード・更新日を見る。JMTEBはSB Intuitionsの記事だけでなく、Hugging Face datasetとGitHubが公開されている点を確認する[9]。

## 日本語ソースで確認した点

日本語ソースとして、SB Intuitionsの「日本語テキスト埋め込みベンチマークJMTEBの構築」と、Hugging Face上の `sbintuitions/JMTEB` dataset cardを確認した[9]。JMTEBは日本語テキスト埋め込み評価を目的に、複数タスク・複数データセットをまとめたベンチマークであり、日本語embeddingモデル比較ではまず確認すべき資料である。

また、JGLUEのJ-STAGE論文を確認した[10]。JGLUEはembedding retrievalそのもののベンチマークではないが、日本語の一般言語理解評価を、単なる英語ベンチマークの翻訳ではなく日本語資源として構築する必要性を示す。日本語embedding評価でも、英語ベンチマークの翻訳や多言語平均だけではなく、日本語固有の評価データを用意する理由になる。

## 限界と未解決問題

- MTEB、JMTEB、BEIR、MIRACLはいずれも有用だが、実際のRAG文書集合、チャンク設計、質問分布、UIでの利用とは異なる。最終判断には自前評価セットが必要である。
- embeddingモデルの順位は更新が速く、2026年4月30日時点でも新モデルや新ベンチマークが継続的に出ている。この記事では個別モデルの最新ランキングではなく、評価設計の読み方を中心にした。
- 日本語の社内文書、法令、医療、金融、創作資料など、ドメイン別embedding評価はまだ十分に標準化されていない。JMTEBだけで足りない場合は、ドメイン別qrelsを作る必要がある。
- LLM生成品質との因果は単純ではない。Recall@kが上がっても、context precisionが下がればLLMが不要情報に引きずられる可能性がある。retrieval評価とgeneration評価は分けたうえで接続して見る。
- query/document非対称性の扱いはモデルごとに異なる。接頭辞やinstructionの有無を無視すると、本来の性能を測れないことがある。

## 次に学ぶべき概念

- BEIR
- MTEB / MMTEB
- JMTEB
- MIRACL
- Dense Passage Retrieval
- ColBERT / late interaction
- hybrid search
- hard negative mining
- domain adaptation for embeddings
- query rewriting / query expansion
- reranker評価
- chunking評価
- cross-lingual retrieval

## 関連ノート

- [[chunking評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]
- [[合成評価データの危険]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「retrieval と generation の分離評価」または「パイプライン部品別」に `embedding評価` を追加する。
- 指標別候補として、`Recall@k`、`NDCG@k`、`MRR`、`context precision`、`context recall` と `embedding評価` を相互に並べる。
- パイプライン部品別候補として、`retriever`、`embedding model`、`BM25`、`hybrid search`、`reranker`、`chunking` を追加する。
- 失敗モード別候補として、`ドメイン不一致`、`言語差`、`クエリと文書の非対称性`、`固有名詞・数値検索の失敗` を追加する。

## 参考文献

[1] Nils Reimers, Iryna Gurevych. "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks." EMNLP-IJCNLP 2019. https://doi.org/10.18653/v1/D19-1410

[2] Vladimir Karpukhin, Barlas Oguz, Sewon Min, Patrick Lewis, Ledell Wu, Sergey Edunov, Danqi Chen, Wen-tau Yih. "Dense Passage Retrieval for Open-Domain Question Answering." EMNLP 2020. https://doi.org/10.18653/v1/2020.emnlp-main.550

[3] Omar Khattab, Matei Zaharia. "ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT." SIGIR 2020. https://doi.org/10.1145/3397271.3401075

[4] Nandan Thakur, Nils Reimers, Andreas Rucklé, Abhishek Srivastava, Iryna Gurevych. "BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models." arXiv:2104.08663. https://doi.org/10.48550/arXiv.2104.08663

[5] Niklas Muennighoff, Nouamane Tazi, Loïc Magne, Nils Reimers. "MTEB: Massive Text Embedding Benchmark." arXiv:2210.07316. https://doi.org/10.48550/arXiv.2210.07316 ; MTEB official documentation. https://embeddings-benchmark.github.io/mteb/

[6] Liang Wang, Nan Yang, Xiaolong Huang, Binxing Jiao, Linjun Yang, Daxin Jiang, Rangan Majumder, Furu Wei. "Text Embeddings by Weakly-Supervised Contrastive Pre-training." arXiv:2212.03533. https://doi.org/10.48550/arXiv.2212.03533

[7] Xinyu Zhang, Nandan Thakur, Odunayo Ogundepo, Ehsan Kamalloo, David Alfonso-Hermelo, Xiaoguang Li, Qun Liu, Mehdi Rezagholizadeh, Jimmy Lin. "MIRACL: A Multilingual Retrieval Dataset Covering 18 Diverse Languages." Transactions of the Association for Computational Linguistics, 2023. https://doi.org/10.1162/tacl_a_00595

[8] Weaviate Documentation. "Hybrid search." https://docs.weaviate.io/weaviate/search/hybrid ; "Hybrid search concepts." https://docs.weaviate.io/weaviate/concepts/search/hybrid-search

[9] 李聖哲, 大萩雅也, 李凌寒. "日本語テキスト埋め込みベンチマークJMTEBの構築." SB Intuitions TECH BLOG, 2024-05-16. https://www.sbintuitions.co.jp/blog/entry/2024/05/16/130848 ; sbintuitions/JMTEB dataset card. https://huggingface.co/datasets/sbintuitions/JMTEB

[10] 栗原健太郎, 河原大輔, 柴田知秀. "JGLUE: Japanese General Language Understanding Evaluation." 自然言語処理, 30(1), 63-87, 2023. https://doi.org/10.5715/jnlp.30.63

## 更新ログ

- 2026-04-30: 初版作成。MTEB、BEIR、DPR、ColBERT、E5、MIRACL、Weaviate hybrid search、JMTEB、JGLUEを確認し、RAG retrieval向けのembedding評価として整理した。
