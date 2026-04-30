---
title: "chunking評価"
description: "RAGのチャンクサイズ、overlap、見出し保持、表・脚注・ページ境界の扱いが検索品質とfaithfulnessに与える影響を整理する。"
aliases:
  - "chunking評価"
  - "RAG chunking評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/chunking
research_question: "チャンクサイズ、overlap、見出し保持、表や脚注、ページ境界は検索品質とfaithfulnessにどう影響するか。"
source_policy: "LlamaIndex/LangChain/Unstructured/Azure/Amazon Bedrockの公式ドキュメントを実装面の一次資料として優先し、RAGAS/ARESなどRAG評価論文で評価軸を確認した。日本語ソースはAWS公式日本語ドキュメントとMicrosoft Learn日本語ページを確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# chunking評価

## このノートの問い

RAGのchunkingは、単に長い文書を短く切る前処理ではなく、retrievalで「何が1検索単位として見えるか」と、generationで「どの根拠をまとめて読めるか」を決める設計である。このノートでは、チャンクサイズ、overlap、見出し保持、表・脚注・ページ境界が、[[retrieval評価の基本]]、[[context precisionの意味]]、[[context recallの意味]]、[[faithfulness指標の読み方]]にどう影響するかを整理する。

## 先に要点

- 小さすぎるチャンクは埋め込みの焦点を絞りやすいが、定義、条件、例外、脚注、表注が別チャンクに分かれるとcontext recallとfaithfulnessが落ちる。大きすぎるチャンクは周辺文脈を保持しやすいが、複数トピックが混ざり、context precisionとランキング品質を下げやすい[1][2][8]。
- overlapは境界で切れた文・手順・条件を救うための保険である。LlamaIndexは異なるoverlap設定を比較する評価例を示し、LangChainもoverlapを「分割で失われる情報を緩和する」パラメータとして扱う[2][4]。ただし過剰なoverlapは重複チャンクを増やし、同じ根拠ばかりがtop-kを占めるため、precisionや多様な根拠のrecallを悪化させる。
- Markdown/HTML/PDFなど構造を持つ文書では、見出し、章節、ページ、表をメタデータまたは本文prefixとして残すほうが、クエリと根拠の対応を取りやすい。LangChain、Azure AI Search、Unstructuredはいずれも構造認識型の分割を提供している[1][5][6]。
- 表は行・列見出しを失うと意味が壊れる。UnstructuredはTableを他の要素と結合せず、巨大表はTableChunkに分ける仕様を持つ[6]。表を通常テキストに平坦化する場合も、列名、単位、注記、caption、ページ番号を保持しないとfaithfulness評価で「根拠はあるが読めない」状態になりやすい。
- ページ境界は引用・監査には有益だが、意味の境界とは限らない。AWS Bedrockはページやセクションなど論理境界を尊重する場合がある一方、ページ番号メタデータを引用やフィルタに使うにはチャンキング設定が関係することを説明している[7]。
- chunking評価は、chunk設定だけを見ず、retrieval指標、RAGAS/ARES型のfaithfulness・context relevance、引用粒度、人手の失敗分析を組み合わせる必要がある[8][9]。

## 背景

RAGでは、文書をチャンク化して埋め込み、検索結果としてLLMへ渡す。RAGAS論文は、RAG評価を「検索器が関連し焦点の合ったcontextを取れるか」「LLMがそのcontextを忠実に利用できるか」「生成品質はどうか」に分けている[8]。したがってchunking評価は、検索の良し悪しだけでなく、生成された回答が取得contextに支えられるかまで見る必要がある。

チャンクは評価データの単位にもなる。gold evidenceを文書単位で付けるか、チャンク単位で付けるか、claim単位で付けるかにより、Recall@k、Precision@k、NDCG、context precision/recall、faithfulnessの値は変わる。たとえば「該当PDFがtop-kに入った」だけでは、LLMに渡されたチャンクが必要な表行や脚注を含んだかは分からない。

## 基本概念

**チャンクサイズ**

1チャンクに含める文字数・トークン数。LangChainは文字数・トークン数・構造ベースのsplitterを用意し、トークン制限に合わせる場合は対象モデルと同じtokenizerで数えることを勧めている[1]。LlamaIndexの`SentenceSplitter`はデフォルトでtoken chunk sizeとtoken overlapを持ち、文・段落をなるべく保つ設計になっている[3]。

**overlap**

連続チャンクの末尾と先頭を重複させる量。境界で切れた文脈を補うが、重複が増えるほどインデックス量、検索結果の冗長性、context window消費が増える。Unstructuredは`overlap_all`について、通常の意味単位にもoverlapを入れるとノイズを増やし得るため注意が必要だと説明している[6]。

**見出し保持**

見出しを本文に残す、または`header_1`、`header_2`のようなメタデータに保持すること。LangChainのMarkdown header splitterはヘッダーメタデータ保持を扱い、Azure AI SearchのDocument Layout skillもMarkdown構造から見出しフィールドを作る例を示している[1][5]。

**表・脚注・ページ境界**

表、脚注、ページ番号は、通常の連続文章とは異なる参照構造を持つ。表はセルだけでは意味が足りず、列名、行見出し、単位、caption、注記が必要になる。脚注は本文claimの条件や例外を支えることがある。ページ境界は引用・監査には重要だが、意味的まとまりを分断することもある。

## 主要論点

### 1. サイズは「答えの最小根拠単位」から決める

チャンクサイズの実務的な基準は、平均文字数ではなく、質問に答えるために必要な根拠が何語・何段落・何表行で完結するかで決めるべきである。FAQなら1問答、仕様書なら見出し配下の定義と例外、契約・規程なら条項と但し書き、論文ならclaimと実験条件が最小単位になる。

小さいチャンクは検索クエリとのsemantic matchを鋭くしやすいが、根拠の周辺条件を取り逃がす。大きいチャンクは周辺条件を含めやすいが、埋め込みが複数トピックを平均化し、関連性の低いチャンクもtop-kに入りやすくなる。これは[[context precisionの意味]]と[[context recallの意味]]のトレードオフとして読むと分かりやすい。

### 2. overlapは境界事故を減らすが、評価では重複ペナルティを見る

LangChainのRecursiveCharacterTextSplitterは、段落、文、単語の順にできるだけ意味単位を保って分割し、`chunk_overlap`を境界情報の損失緩和に使う[2]。LlamaIndexのTransforms Evaluation例も、SentenceSplitterのoverlapを0、200、600などに変えて性能を見る構成を示している[4]。

ただし、overlapで同じ文が複数チャンクに入ると、top-kが似たチャンクで埋まり、別の必要根拠が押し出される。評価では次を分けて見る。

| 失敗 | 典型的な症状 | 見る指標 |
|---|---|---|
 overlap不足 | 文末の条件、例外、注記が欠ける | context recall、faithfulness、人手claim監査 |
 overlap過多 | 類似チャンクばかり返る | context precision、NDCG、多様なgold evidence recall |
 サイズ過小 | 答えが断片化する | answer correctness、faithfulness、citation recall |
 サイズ過大 | 関係ない文脈が混ざる | context precision、noise sensitivity、LLMの逸脱率 |

### 3. 見出し保持は検索品質だけでなくfaithfulnessにも効く

見出しは本文のスコープを決める。たとえば「対象外」「例外」「2025年改定後」「表3」などの見出しが落ちると、本文だけは正しくても、回答が適用条件を誤る。LangChainはMarkdownを見出し単位で分け、ヘッダーをメタデータとして保持するsplitterを提供している[1]。Azure AI SearchもDocument Layout skillで見出しを検出し、`header_1`から`header_3`のような検索フィールドに投影する例を示している[5]。

評価では、見出しを本文prefixに入れる版、metadata filterだけに入れる版、見出しを捨てる版を比較する。本文prefixは埋め込みに効きやすいが、全チャンクに長い見出しを入れるとノイズになる。metadata保持はフィルタや引用には強いが、ベクトル類似度には直接効かない実装もある。

### 4. 表と脚注は「本文と同じsplitter」で扱うと壊れやすい

表は、セル単体では意味を持たないことが多い。Unstructuredは、Table要素を他の要素と結合せず、サイズ超過時はTableChunkとして分割する仕様を示している[6]。これは、表を通常段落に混ぜると、列見出し・単位・行見出しとの対応が壊れるためである。

脚注も同様に、本文の近くにあるが本文とは異なる参照構造を持つ。脚注を完全に捨てるとrecallが落ち、脚注だけを独立チャンクにすると本文との対応が分からずprecisionが落ちる。実務では、脚注番号を本文claimに残し、脚注本文を同一チャンクまたは隣接メタデータとして保持する設計を評価対象にする。

### 5. ページ境界は引用には強いが、意味境界ではない

ページ番号は監査、引用、ユーザー確認に有用である。AWS Bedrockの日本語ドキュメントは、固定サイズ、デフォルト、階層、セマンティックチャンキングを説明し、ページ番号メタデータや引用表示がチャンキング設定と関係することを述べている[7]。Azure Document Layout skillも`locationMetadata`としてページ番号やbounding polygonを扱う[5]。

一方で、ページ境界はDTP上の境界であり、意味的な境界ではない。ページ末で表が分断されたり、節が次ページに続いたりする。評価では、ページ境界を厳守する設定と、章節・段落を優先して複数ページをまたぐ設定を比べる。引用監査が重要な用途ではページ保持を優先し、回答品質が重要な用途では意味単位を優先して、ページ番号をメタデータに残すほうがよい場合がある。

### 6. chunking評価はA/Bテスト可能なパイプラインにする

評価セットは、同じ文書集合、同じembedding model、同じretriever、同じreranker、同じgeneratorで、chunking設定だけを変える。LlamaIndexのTransforms Evaluation例は、変換パイプラインの差分を固定して評価する考え方の参考になる[4]。

最低限、次を記録する。

| 項目 | 記録する内容 |
|---|---|
 chunk設定 | splitter、サイズ、overlap、separator、tokenizer、見出し処理 |
 構造処理 | Markdown/HTML/PDF layout、表処理、脚注処理、ページ番号 |
 検索指標 | Recall@k、Precision@k、MRR、NDCG、hit rate |
 RAG指標 | context precision、context recall、faithfulness、answer relevance |
 運用指標 | index size、重複率、latency、embedding cost、context token数 |
 失敗分析 | 欠落根拠、重複根拠、表崩れ、脚注欠落、引用粒度の不足 |

RAGASはRAG評価をreference-freeに進める指標群を示し、ARESはcontext relevance、answer faithfulness、answer relevanceを評価軸として扱う[8][9]。chunking評価でも、この3軸に分けると「検索は良いが生成が根拠に忠実でない」「検索は広いがノイズが多い」「根拠はあるが表の意味が壊れている」を切り分けやすい。

## 信頼できるソースの読み方

このテーマでは、査読論文だけでなく、実装フレームワークの公式ドキュメントが重要な一次資料になる。LlamaIndexとLangChainは、実際のsplitter仕様、overlap、metadata保持の挙動を確認する資料として読む。Azure AI Search、Unstructured、Amazon Bedrockは、PDF、表、ページ、レイアウト、チャンキング戦略の実装上の制約を確認する資料として読む。

論文は、chunkingそのものの最適値を与える資料としてではなく、評価軸を決める資料として読む。RAGASとARESは、retrieval、context relevance、faithfulness、answer relevanceを分ける根拠として使う[8][9]。

## 日本語ソースで確認した点

AWS公式日本語ドキュメントで、Amazon Bedrockナレッジベースが固定サイズ、デフォルト、階層的、セマンティックチャンキングを扱い、固定サイズではトークン数と重複率を設定できること、ページやセクションなどの論理境界を尊重する場合があること、ページ番号メタデータや引用表示がチャンキング設定と関係することを確認した[7]。

Microsoft Learnの日本語ページでは、Azure AI Searchがドキュメント構造に基づくチャンク化と画像の言語化を扱う流れを確認した。ただし、詳細なDocument Layout skillの仕様は英語版公式ページのほうが参照しやすいため、本ノートでは英語版を主引用にした[5]。

## 限界と未解決問題

- 「最適なチャンクサイズ」は文書種別、質問分布、embedding model、reranker、top-k、prompt、LLMのcontext windowで変わるため、一般値として固定できない。
- RAGAS/ARES型のLLM judge評価は便利だが、表、脚注、数値、ページ参照、法的条文などでは誤判定が起きやすい。重要用途では人手監査を混ぜる必要がある。
- 表の評価は、表全体を取れたか、該当行を取れたか、列見出しと単位を保持できたかを分けないと、単一のrecallでは失敗が見えにくい。
- ページ境界を守るべきか、意味境界を守るべきかは、回答品質と引用監査のどちらを優先するかで変わる。
- 脚注・注釈・別紙・図表captionをどのようにchunkへ結合するかは、文書レイアウト抽出器の性能に強く依存する。

## 次に学ぶべき概念

- parent-child chunking
- hierarchical retrieval
- semantic chunking
- contextual chunking
- metadata filtering
- reranker評価
- context packing
- citation precision / citation recall
- table retrieval評価
- PDF layout extraction
- multimodal RAG評価

## 関連ノート

- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]
- [[合成評価データの危険]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「chunking評価」「構造認識chunking」「表・脚注・ページ境界」を追加する候補。
- 「パイプライン部品別」の候補として、chunking、retriever、reranker、context packing、generatorを並べる。
- 「失敗モード別」の候補として、根拠分断、表崩れ、脚注欠落、重複チャンク過多、ページ境界分断を追加する。

## 参考文献

[1] LangChain. "Text splitters." LangChain official documentation. https://docs.langchain.com/oss/python/integrations/splitters/index

[2] LangChain. "Splitting recursively." LangChain official documentation. https://docs.langchain.com/oss/python/integrations/splitters/recursive_text_splitter

[3] LlamaIndex. "Sentence splitter." LlamaIndex official documentation. https://docs.llamaindex.ai/en/stable/api_reference/node_parsers/sentence_splitter/

[4] LlamaIndex. "Transforms Evaluation." LlamaIndex official documentation. https://docs.llamaindex.ai/en/stable/examples/transforms/TransformsEval/

[5] Microsoft Learn. "Chunk and vectorize by document layout or structure." Azure AI Search documentation. https://learn.microsoft.com/en-us/azure/search/search-how-to-semantic-chunking

[6] Unstructured. "Chunking." Unstructured official documentation. https://docs.unstructured.io/platform/chunking

[7] Amazon Web Services. "ナレッジベースのコンテンツのチャンキングの仕組み - Amazon Bedrock." AWS official documentation. https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/kb-chunking.html

[8] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024: System Demonstrations. https://doi.org/10.18653/v1/2024.eacl-demo.16

[9] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." Proceedings of NAACL 2024. https://doi.org/10.18653/v1/2024.naacl-long.20

## 更新ログ

- 2026-04-30: 初版作成。LlamaIndex/LangChain公式docs、Azure AI Search、Unstructured、Amazon Bedrock日本語docs、RAGAS/ARESを確認し、chunking設定と検索品質・faithfulnessの関係を整理した。
