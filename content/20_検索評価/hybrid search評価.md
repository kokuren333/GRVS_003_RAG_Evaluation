---
title: "hybrid search評価"
description: "BM25とベクトル検索を組み合わせるhybrid searchが、RAGの安全性、固有名詞・型番・法律条文・医療用語の検索品質に与える効果を整理する。"
aliases:
  - "hybrid search評価"
  - "ハイブリッド検索評価"
  - "BM25とベクトル検索の評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/retrieval評価
  - topic/hybrid-search
research_question: "BM25とベクトル検索の組み合わせは、RAGの安全性と高リスク領域の検索品質にどう効くのか。"
source_policy: "Elasticsearch、OpenSearch、Azure AI Search、AWSの公式資料を優先し、BM25・dense retrieval・BEIR・RRFの基礎文献で補強する。日本語ソースは公式日本語ドキュメントと公式翻訳に近い資料を中心に扱い、個社ブログは補助に留める。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# hybrid search評価

## このノートの問い

BM25などの語彙検索と、埋め込みによるベクトル検索を組み合わせる hybrid search は、RAGの安全性を本当に上げるのか。特に、固有名詞、製品型番、法律条文、医療用語のように「文字列そのもの」が重要なクエリで、ベクトル検索単独より何が改善し、何は改善しないのかを整理する。

## 先に要点

- hybrid search は、語彙検索の「完全一致・希少語・識別子に強い」性質と、ベクトル検索の「言い換え・意味的近さに強い」性質を合わせる検索設計である。OpenSearchはキーワード検索とセマンティック検索の組み合わせとして説明し、Elasticsearchもフルテキスト検索とAI検索を組み合わせる方式として説明している[1][2]。
- 安全性への主な効果は、生成モデルに渡す根拠コンテキストの取りこぼしと取り違えを減らすことにある。これは [[context recallの意味]] と [[context precisionの意味]] の両方に関わる。
- 固有名詞、型番、法律条文、医療用語では、ベクトル検索だけだと「意味的に近いが別物」の文書を拾いやすい。BM25側で表記、コード、条番号、薬剤名、疾患名などを拾えるようにすると、危険な近似一致を抑えやすい[3][4]。
- ただし hybrid search は安全装置そのものではない。古い文書、誤文書、権限外文書、プロンプトインジェクション文書を検索してしまえば、RAGはもっともらしい根拠付き誤答を作る。評価では検索品質、引用支持、回答のfaithfulnessを分けて見る必要がある。これは [[RAGが安全性を上げる条件]] と [[RAGが安全性を下げる条件]] に接続する。
- 実装上は、スコアを直接足すより、正規化・重み付け・RRFなどの融合方式を明示し、ドメイン別の評価セットで測る必要がある。OpenSearchは正規化プロセッサやrank-based fusionを、ElasticsearchとAzure AI SearchはRRFを公式に説明している[1][2][5]。

## 背景

RAGの失敗は、生成モデルだけで起きるわけではない。検索段階で必要な根拠が取れていない、似ているが別の根拠を取っている、またはノイズが多すぎる場合、生成段階はその欠陥を自然な文章に整形してしまう。したがって hybrid search の評価は「検索結果が一般に良くなるか」だけでなく、「危険な誤根拠を減らすか」「必要な根拠を取りこぼさないか」という安全性の観点で見る必要がある。

BM25は、Luceneにも実装されている代表的な語彙検索スコアで、語の出現頻度、文書頻度、文書長正規化を使って文字列一致の強さを評価する[6]。一方、dense vector retrieval はクエリと文書を埋め込み空間に写像し、意味的に近い文書を検索する。DPRはオープンドメインQAで dense retrieval がBM25を上回り得ることを示したが、BEIRのような異質なタスク横断評価ではBM25が依然として強いゼロショット基準線であり、dense retrievalの汎化には課題が残ることも示されている[7][8]。

このため、実務上は「BM25かベクトル検索か」の二択ではなく、両者をどう組み合わせるかが重要になる。

## 基本概念

**BM25 / 語彙検索**  
クエリに含まれる語が文書中にどれだけ特徴的に現れるかを見る。固有名詞、型番、エラーコード、法律条文番号、薬剤名のように、表記が一致すること自体が意味を持つ対象に強い[6]。反面、言い換え、略称、表記ゆれ、自然文の意図理解には弱い。

**ベクトル検索 / セマンティック検索**  
テキストを埋め込みベクトルに変換し、意味的に近い文書を探す。Elasticはdense vectorを「意味的に近い内容を近いベクトル空間に写す」ものとして説明し、OpenSearchやAWSも、自然言語クエリの意味や文脈を扱う検索として説明している[3][9]。反面、似た概念、似た病名、似た製品名、似た条文趣旨を「近い」と判断し、厳密には別物の文書を上位に出すことがある。

**Hybrid search**  
語彙検索とベクトル検索の結果を1つのランキングに融合する方法である。OpenSearchでは `hybrid` query と検索パイプラインにより、スコアを正規化して組み合わせる。Elasticsearchでは `standard` retriever と `knn` retrieverをRRFで組み合わせる例が公式に示されている[1][2]。

**RRF（Reciprocal Rank Fusion）**  
複数の検索結果リストを順位ベースで融合する方法で、Azure AI Searchは hybrid query でBM25系フルテキスト検索とベクトル検索を並列実行し、RRFで統合すると説明している[5]。RRFは生スコアのスケール差に直接依存しにくいため、BM25スコアとベクトル類似度のように性質の違うスコアを混ぜるときに使いやすい。

## 主要論点

### 1. 安全性に効くのは「根拠候補の品質」である

hybrid search は、回答生成の安全性を直接保証するものではない。効果が出るのは、LLMに渡す根拠候補の品質が上がる場合である。具体的には、必要な根拠を拾う recall と、不要・誤誘導の根拠を減らす precision の両方を改善できるとき、[[groundingとは何か]] や faithfulness の評価にも良い影響が出る。

ベクトル検索だけでは、質問の意味に近い文書は取れるが、文字列上の制約を無視しやすい。BM25だけでは、表記が合う文書は取れるが、ユーザーの自然文の言い換えや上位概念を拾いにくい。hybrid searchはこの2つの失敗を相互に補う設計である[1][2][4]。

### 2. 固有名詞・型番では「似たもの」より「そのもの」が重要

Azure AI Searchの公式説明は、製品コード、人名、専門用語、日付のようなシナリオではキーワード検索が良く機能する場合があると述べている[4]。これはRAG安全性に直結する。たとえば「A100」と「A10」、「iPhone 15」と「iPhone 15 Pro」、「薬剤A」と薬剤A配合剤は、意味的には近くても、回答としては別物である。

この種のクエリでは、ベクトル検索の上位結果が「概念的に近い別製品」を返すと、LLMはそれを根拠として自然な誤答を作りやすい。BM25側で識別子、SKU、型番、エラーコード、正式名称、略称を拾い、必要なら `term` query、フィールドブースト、同義語辞書、正規化済みフィールドを併用することが安全性に効く。

### 3. 法律条文では条番号・改正日・法域が安全性の中心になる

法律文書では「同じ趣旨の別条文」では足りないことが多い。条番号、項、号、施行日、改正履歴、法域、告示・通達の階層が回答の正否を左右する。ベクトル検索は「似た規定」を拾うには有用だが、条番号や改正時点を落とすと危険である。

したがって法律RAGでは、BM25や構造化フィルタを強く使うべき場面が多い。例として、クエリに「第○条」「第○項」「令和○年改正」「施行規則」などが含まれる場合、hybridの語彙側を強める、条文IDを別フィールドで完全一致させる、最新版フラグや施行日でフィルタする、といった設計が必要になる。

### 4. 医療用語では類似語・略語・表記ゆれを分けて扱う

医療では、疾患名、薬剤名、検査名、略語、用量、禁忌、保険適用、診療ガイドラインの版が重要である。ベクトル検索は患者向け表現や症状の言い換えから関連文書を拾うのに役立つ。一方で、似た疾患、似た薬剤名、略語の多義性を混同すると危険である。

hybrid search の利点は、自然文の訴えや言い換えをベクトル側で拾いつつ、正式病名、薬剤名、検査項目、用量単位、診療ガイドライン名、発行年をBM25側で固定できる点にある。ただし医療領域では検索改善だけでは不十分で、出典の権威、発行日、適用対象、地域差、医療者レビューを別に評価する必要がある。

### 5. 融合方式は評価対象であり、固定の正解ではない

OpenSearchは、hybrid searchでスコアを正規化し、算術平均・幾何平均・調和平均などで組み合わせる設計を説明している[1][10]。ElasticsearchはRRF retrieverで lexical search と dense vector search を組み合わせる例を示し、Azure AI SearchもRRFを使ってBM25系結果とベクトル結果を統合すると説明している[2][5]。

重要なのは、融合方式自体を評価対象にすることである。BM25重みを上げれば固有名詞や条番号は安定しやすいが、自然文の言い換え recall は落ちるかもしれない。ベクトル重みを上げれば意味的な拾い漏れは減るが、型番や条文の取り違えが増えるかもしれない。OpenSearchの最適化記事も、最適な設定はコーパス、ユーザー行動、アプリケーション領域に強く依存し、万能設定はないと述べている[10]。

### 6. 評価指標は検索・根拠・回答を分ける

hybrid search評価では、少なくとも次を分ける。

| 評価対象 | 例 | 安全性との関係 |
|---|---|---|
| retrieval recall | 必要な根拠文書・条文・型番ページがTop-kに入るか | 取りこぼしによる誤答を減らす |
| retrieval precision / context precision | 上位文書が質問に本当に関係するか | ノイズ根拠による誤誘導を減らす |
| identifier exactness | 固有名詞、型番、条番号、薬剤名が一致するか | 近似一致事故を減らす |
| freshness / authority | 最新版・公式文書・ガイドラインか | 古い根拠や非公式根拠を減らす |
| citation support | 回答の各主張が検索根拠に支えられるか | [[unsupported claimの検出]] に接続 |
| answer faithfulness | 回答が根拠を歪めていないか | 検索後の生成事故を検出 |

特に安全性評価では、NDCG@kやRecall@kだけでは足りない。「似ているが危険な負例」を評価セットに入れる必要がある。例として、似た型番、旧版法令、別国の規制、類似薬剤、同名別組織、略語の別義をnegativeとして設計する。

## 信頼できるソースの読み方

このテーマでは、一次ソースの優先順位を次のように置く。

1. **検索エンジン公式ドキュメント**: Elasticsearch、OpenSearch、Azure AI Search、AWSの公式資料は、実装可能なAPI、融合方式、制約を確認する主資料になる[1][2][3][5][9]。
2. **IR・NLPの査読論文と標準的ベンチマーク**: DPRやBEIRは、dense retrievalの強みと限界、BM25基準線の強さを理解する根拠になる[7][8]。
3. **実装ライブラリ公式資料**: LuceneのBM25Similarityは、ElasticsearchやOpenSearchの土台に近い語彙検索挙動を確認する補助資料になる[6]。
4. **ベンダーブログ・技術ブログ**: ベンチマークや実装パターンの説明に有用だが、製品の宣伝や特定条件の結果を一般化しすぎないように読む[10]。

## 日本語ソースで確認した点

日本語では、AWS公式のAmazon OpenSearch Serviceドキュメントで、OpenSearch Serverlessにおけるニューラル検索とハイブリッド検索の構成、BM25がデフォルトのキーワードベーススコアであること、ハイブリッドクエリがキーワード検索とセマンティック検索を組み合わせることを確認した[9]。また、Elastic日本語ページで、Elasticsearchのhybrid searchがBM25Fのような語彙スコアリングと `dense_vector` / `semantic_text` によるセマンティック検索を組み合わせる説明を確認した[3]。

OpenSearch関連の日本語翻訳記事も確認したが、本文の根拠としてはOpenSearch公式ドキュメントと公式ブログを優先した。日本語翻訳は、min-max正規化、L2正規化、RRF、重み付けの用語確認には有用だが、引用の主軸にはしない。

## 限界と未解決問題

- hybrid search の効果はコーパス依存である。BEIRが示すように、BM25、dense retrieval、rerankingの優劣はタスクやドメインで変わる[8]。
- 「安全性が上がる」と言えるのは、危険な失敗例を含む評価セットで、取りこぼし・取り違え・unsupported claim・誤引用が減ることを確認した場合に限る。
- ベクトル検索のembeddingモデルが、医療・法律・日本語・社内略語に弱い場合、hybrid化しても意味検索側がノイズ源になる。
- BM25側も万能ではない。日本語形態素解析、正規化、同義語辞書、表記ゆれ、全角半角、大小文字、OCR誤り、PDF抽出品質が悪いと、完全一致が成立しない。
- RRFやスコア正規化は融合の問題を緩和するが、誤った文書を上位に出す検索器を無害化するものではない。
- 医療・法律のような高リスク領域では、検索結果の権威性、最新版性、地域適用性、人間レビュー、利用者への不確実性表示が必要である。

## 次に学ぶべき概念

- Reciprocal Rank Fusion（RRF）
- BM25Fとフィールドブースト
- dense retrieval と sparse retrieval
- hybrid searchの重み最適化
- hard negative mining
- entity-aware retrieval
- citation support evaluation
- 医療・法律RAGの権威ソース設計
- 日本語形態素解析と同義語辞書
- reranker評価

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「hybrid search評価」「BM25とベクトル検索の組み合わせ」「固有名詞・型番・条文・医療用語のretrieval安全性」を追加候補として残す。
- 指標別のまとまりに、[[retrieval評価の基本]]、[[context recallの意味]]、[[context precisionの意味]] と本ノートを並べる候補。
- 安全性のまとまりに、[[RAGが安全性を上げる条件]]、[[RAGが安全性を下げる条件]]、[[unsupported claimの検出]] と本ノートを接続する候補。

## 参考文献

[1] OpenSearch Project. "Hybrid search." OpenSearch Documentation. https://docs.opensearch.org/latest/vector-search/ai-search/hybrid-search/index/

[2] Elastic. "RRF retriever." Elasticsearch Reference. https://www.elastic.co/docs/reference/elasticsearch/rest-apis/retrievers/rrf-retriever

[3] Elastic. "Elasticsearchによるハイブリッド検索." https://www.elastic.co/jp/elasticsearch/hybrid-search

[4] Microsoft. "Hybrid search using vectors and full text in Azure AI Search." Microsoft Learn. https://learn.microsoft.com/en-us/azure/search/hybrid-search-overview

[5] Microsoft. "Relevance scoring in hybrid search using Reciprocal Rank Fusion (RRF)." Microsoft Learn. https://learn.microsoft.com/en-us/azure/search/hybrid-search-ranking

[6] Apache Lucene. "BM25Similarity." Lucene Core API. https://lucene.apache.org/core/9_8_0/core/org/apache/lucene/search/similarities/BM25Similarity.html

[7] Karpukhin, V., Oguz, B., Min, S., Lewis, P., Wu, L., Edunov, S., Chen, D., & Yih, W. (2020). "Dense Passage Retrieval for Open-Domain Question Answering." EMNLP 2020. https://doi.org/10.18653/v1/2020.emnlp-main.550

[8] Thakur, N., Reimers, N., Ruckle, A., Srivastava, A., & Gurevych, I. (2021). "BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models." arXiv. https://doi.org/10.48550/arXiv.2104.08663

[9] Amazon Web Services. "OpenSearch Serverless でニューラル検索とハイブリッド検索を設定する." Amazon OpenSearch Service Developer Guide. https://docs.aws.amazon.com/ja_jp/opensearch-service/latest/developerguide/serverless-configure-neural-search.html

[10] OpenSearch Project. "Optimizing hybrid search in OpenSearch." https://opensearch.org/blog/hybrid-search-optimization/

## 更新ログ

- 2026-04-30: 初版作成。Elasticsearch/OpenSearch/Azure/AWS公式資料とBM25・DPR・BEIRの基礎文献を確認し、RAG安全性、固有名詞、型番、法律条文、医療用語でのhybrid search評価観点を整理した。
