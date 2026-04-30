---
title: "日本語RAG評価の注意点"
description: "日本語の形態素、同義語、敬語、略語、表記揺れ、英日混在、全角半角がretrieval評価に与える影響を整理する。"
aliases:
  - "日本語RAG評価の注意点"
  - "日本語RAG retrieval評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/retrieval評価
  - topic/日本語NLP
research_question: "日本語の形態素、同義語、敬語、略語、表記揺れ、英日混在、全角半角はRAGのretrieval評価にどう影響するか。"
source_policy: "日本語情報検索・埋め込み評価の一次論文、MTEB/JMTEB/MIRACL/JGLUE、Unicode正規化仕様、Lucene/Elasticsearch/Sudachi公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 日本語RAG評価の注意点

## このノートの問い

日本語RAGのretrieval評価では、英語RAGと同じRecall@kやNDCG@kを使っても、前処理・分かち書き・正規化・同義語展開・英日混在の扱いで結果が大きく変わる。ここでは、形態素、同義語、敬語、略語、表記揺れ、英日混在、全角半角が検索・embedding評価に与える影響を整理し、日本語検索、MTEB日本語、embedding評価をどう読むべきかをまとめる。

## 先に要点

- 日本語RAGのretrieval評価は、モデル性能だけでなく、文字正規化、形態素解析、辞書、chunking、query rewriting、hybrid search、rerankingの評価になりやすい。特に日本語は空白区切りではないため、tokenizerの分割単位がBM25系検索のRecall@kとNDCG@kを直接左右する[2][3][4]。
- 全角半角、互換文字、濁点結合、英数字の大文字小文字は、検索前に方針を固定しておく。Unicode NFKCは全角半角などの差を畳み込めるが、互換文字の意味差も消しうるため、検索用正規化と表示・引用用原文は分けて保存するのがよい[1]。
- dense embeddingは同義語・言い換えに強い一方、製品番号、法令番号、薬剤名、日付、単位、固有名詞の完全一致には弱いことがある。日本語RAGではdense-onlyではなくBM25系・hybrid search・rerankerを比較対象に入れるべきである[8]。
- JMTEBは日本語embeddingモデルを分類、クラスタリング、STS、retrieval、rerankingなどで評価する実用的な基準になる。ただし、2026-04-30時点の公開カードでは「5タスク・28データセット」とされ、特定業務RAGの品質をそのまま保証するものではない[6]。
- MTEBやMIRACLの平均点だけで「日本語RAGに強い」と判断しない。対象コーパスの文体、敬語、略語、表記揺れ、英日混在、専門用語、メタデータ検索の比重を含む、自前のqrelsと失敗例セットで再評価する必要がある[5][7][8]。

## 背景

RAGのretrievalは「質問に答えるための根拠候補をLLMに渡す」工程であり、通常の検索ランキングと似ているが、評価対象はユーザーに見える検索結果ではなく、生成に使われるコンテキストである。したがって、評価は [[retrieval評価の基本]]、[[context recallの意味]]、[[context precisionの意味]] と接続して考える必要がある。

日本語では、検索対象の単位を「文字」「形態素」「サブワード」「文」「chunk」のどこに置くかが難しい。たとえば「選挙管理委員会」を1語として扱うか、「選挙/管理/委員/会」に分けるかで、キーワード検索の一致範囲は変わる。SudachiはA/B/Cの複数分割単位を提供し、短単位から固有表現に近い長い単位まで切り替えられる[4]。Lucene kuromojiも日本語tokenizerのsearch modeで複合語の追加分割を扱う[3]。この差は、同じコーパス・同じクエリでも検索結果を変える。

embedding retrievalでは分かち書きの影響はBM25ほど露骨ではないが、学習時tokenizer、正規化方針、query/passsage prefix、文体差、専門語の語彙カバー率が効く。MTEBは多タスクembedding評価の基準を提供したが、平均点は分類・STS・retrievalなどの混合であり、RAGの検索根拠取得だけを表す値ではない[5]。日本語向けにはJMTEBを確認しつつ、実運用の文書で [[embedding評価]] を行うのが現実的である[6]。

## 基本概念

**形態素解析と分割粒度**  
日本語検索では、文を検索可能な単位に分割する。短く分けると部分一致のRecallは上がりやすいが、ノイズも増える。長く分けると固有表現や専門語を保ちやすいが、表記違いや部分一致を逃しやすい。SudachiのA/B/Cモードやkuromojiのsearch modeは、この粒度調整が実装上の主要論点になる[3][4]。

**文字正規化**  
NFC/NFDは正準等価、NFKC/NFKDは互換等価を扱う。NFKCは全角英数字、半角カナ、互換文字を検索上そろえるのに有用だが、ローマ数字、丸数字、単位記号などの差を消すことがある[1]。評価時は「正規化あり」「正規化なし」を混ぜず、index作成時とquery時で同じ正規化を使う。

**同義語・略語・表記揺れ**  
「生成AI」「生成系AI」「GenAI」、「RAG」「検索拡張生成」、「埋め込み」「embedding」のような言い換えはdense retrievalが拾いやすい。一方、「ISO 27001」「ISO/IEC 27001」「ISMS」や薬剤名・制度名の略称は、単純な意味近傍だけでは誤取得も起きる。評価データには同義語positiveだけでなく、似ているが別物のhard negativeを入れる。

**敬語・文体差**  
ユーザー質問は「教えてください」「〜とは何ですか」のような敬語・会話体になりやすいが、社内文書や論文は常体・見出し語・名詞句で書かれる。query rewritingや質問拡張が有効なこともあるが、評価ではrewrite前後を分けて記録する。これは [[query rewriting評価]] と直結する。

**英日混在**  
日本語RAGでは「context recall」「文脈再現率」「コンテキストリコール」のように英語、カタカナ、訳語が混ざる。embeddingモデルが英日混在に強くても、BM25は表記が一致しないと落ちやすい。したがって、日本語・英語・カタカナ訳語を含むquery variantを評価セットに入れる。

## 主要論点

### 1. 日本語retrieval評価では、前処理差をモデル差として読まない

同じembeddingモデルでも、全角半角正規化、長音・中黒・記号の扱い、形態素辞書、ユーザー辞書、chunk境界で評価値は変わる。Elasticsearchのkuromoji analyzerはCJK幅正規化、kuromoji tokenizer、基本形化、品詞フィルタ、ja_stop、stemmer、lowercaseなどの分析チェーンを持つ[2]。つまり「日本語BM25」と言っても、実際にはanalyzer構成が評価対象に含まれる。

評価表には少なくとも次を残す。

| 項目 | 記録する内容 |
|---|---|
| 文字正規化 | NFC/NFKC、全角半角、大小文字、記号、長音、濁点結合 |
| tokenizer | kuromoji、Sudachi、MeCab、文字n-gram、サブワードなど |
| 辞書 | システム辞書、ユーザー辞書、同義語辞書、専門語辞書 |
| 検索方式 | BM25、dense、hybrid、rerankerあり/なし |
| chunk | chunkサイズ、overlap、見出し付与、メタデータ |
| metric | Recall@k、NDCG@k、MRR、context precision/recall |

### 2. 全角半角と互換文字は「正規化すれば解決」ではない

全角英数字や半角カナは、日本語文書ではOCR、PDF抽出、古い社内文書、フォーム入力で頻出する。Unicode UAX #15は、NFKCが全角・半角カタカナなどの互換差を畳み込める一方、互換形式を保持しないため、意味上必要な区別も失われうると説明している[1]。

RAGでは、検索用フィールドをNFKC相当に寄せ、引用・表示用には原文を保持する設計が扱いやすい。評価データにも「AI」「ＡＩ」「ｴｰｱｲ」、「2024年」「２０２４年」、「ｶﾞｲﾄﾞﾗｲﾝ」「ガイドライン」のようなvariantを入れる。正規化ありでRecallが上がるか、正規化により別概念を混同するかを分けて見る。

### 3. 形態素と複合語は、RecallとPrecisionのトレードオフを作る

日本語の複合名詞は長く、RAGの専門文書では「個人情報保護委員会」「検索拡張生成評価」「医療情報システム安全管理ガイドライン」のような語が多い。短単位分割は部分一致を増やすが、「評価」「安全」「管理」のような一般語に引っ張られる。長単位分割は固有表現のPrecisionを保つが、ユーザーが一部語だけで質問したときに取りこぼす。

Sudachiは複数分割単位を提供し、例として「選挙管理委員会」をAでは細かく、Bでは中間、Cでは長く扱う[4]。評価では、短単位・長単位・文字n-gram・dense・hybridを比較し、失敗クエリを「分割過多」「分割不足」「辞書未登録」「表記揺れ」「同義語不足」に分類すると改善点が見える。

### 4. 同義語展開はpositiveだけでなくhard negativeを増やす

同義語辞書やquery expansionはRecallを上げるが、RAGでは誤った根拠が入ると生成のfaithfulnessを下げる。たとえば「評価」と「監査」、「安全性」と「セキュリティ」、「根拠」と「引用」は近いが、評価観点によっては別物である。日本語の専門領域では、略称が複数の意味を持つことも多い。

したがって、同義語評価では「拾えるべき言い換え」と「拾ってはいけない類似語」を両方作る。dense embeddingの類似度だけでなく、BM25やhybrid searchで固有語を支える設計も比較する。これは [[hybrid search評価]] と [[reranking評価]] の論点になる。

### 5. 敬語と会話体は、query rewritingの評価対象にする

RAG利用者の質問は「〜について教えて」「〜しても大丈夫ですか」「違いは何ですか」のように冗長になりやすい。検索に必要な語は名詞句で、敬語や依頼表現はノイズになることがある。一方、丁寧表現の中に「したほうがよい」「してはいけない」のような意図が含まれる場合もある。

評価では、同じ情報要求に対して、会話体クエリ、名詞句クエリ、rewrite後クエリを並べる。rewriteでRecall@kが上がっても、意図を狭めすぎて必要根拠を落とす場合があるため、retrieval指標と回答評価を分けて見る。

### 6. MTEB/JMTEBは出発点であり、RAG固有の合否判定ではない

MTEBは、embeddingを分類、クラスタリング、STS、retrieval、rerankingなど多様なタスクで評価する枠組みで、英語中心の小さなSTS評価だけではembeddingの汎用性を測れないという問題意識から作られた[5]。JMTEBは日本語embeddingモデルを評価するため、分類、クラスタリング、STS、retrieval、rerankingを含む日本語ベンチマークとして公開されている[6]。

ただし、RAGで重要なのは「業務質問に必要な根拠chunkが、LLMに渡る上位k件に入るか」である。JMTEBのretrievalやrerankingは参考になるが、自社文書、PDF抽出、見出し構造、専門略語、メタデータ、権限フィルタ、鮮度要件を代替しない。日本語RAG評価では、JMTEBで候補モデルを絞り、最終判断は自前のqrelsで行う。

### 7. 多言語ベンチマークでは「日本語だけの劣化」を見る

MIRACLは18言語の単言語retrievalデータセットで、Wikipediaを対象にネイティブ話者の関連判定を含む[7]。この種の多言語ベンチマークは、日本語だけが苦手なのか、retrieval全体が弱いのかを切り分けるのに役立つ。

一方で、MIRACLの日本語はWikipediaベースであり、社内規程、医療、法律、製品サポート、同人誌制作資料のようなドメイン文書とは文体も語彙も異なる。多言語平均、MIRACL日本語、JMTEB、自前RAG qrelsを階層的に見るのがよい。

## 信頼できるソースの読み方

- Unicode仕様は、全角半角・互換文字・結合文字を語るときの一次資料として読む。実装判断では、NFKCの利点だけでなく「区別を消す」副作用も確認する[1]。
- Elasticsearch、Lucene、Sudachiの公式資料は、日本語検索の実装差を確認するための資料である。論文上の性能主張ではなく、tokenizer/analyzerの挙動、辞書、正規化、分割モードを見る[2][3][4]。
- MTEB、BEIR、MIRACLは、embedding/retrieval評価の国際的な基準を読む資料である。平均点ではなく、タスク構成、言語、ドメイン、評価指標、zero-shotかfine-tunedかを見る[5][7][8]。
- JMTEBとJGLUEは、日本語評価資源として読む。JMTEBはembedding評価、JGLUEは日本語NLUベンチマークであり、どちらも「英語データの翻訳だけでは日本語評価にならない」ことを考える材料になる[6][9]。

## 日本語ソースで確認した点

日本語ソースとして、JMTEBのHugging Face dataset card、SB IntuitionsのJMTEB構築記事、JGLUEのJ-STAGE論文、Sudachiの日本語READMEを確認した。JMTEBは日本語embedding評価として、2026-04-30時点で5タスク・28データセットを掲げており、retrieval/rerankingを含む[6]。JGLUEは日本語NLUベンチマークを翻訳ではなく日本語から構築する必要性を示しており、日本語評価資源を独立に作る意義を補強する[9]。Sudachiは日本語形態素解析器として、テキスト分割、品詞付与、正規化処理、複数分割単位、同義語辞書との連携を特徴としている[4]。

ただし、日本語RAG評価そのものを網羅する標準ベンチマークはまだ限られる。したがって、日本語ソースは「実装・評価資源・言語処理上の注意点」の確認に使い、RAG評価設計はMTEB/BEIR/MIRACLと自前qrelsで補う。

## 限界と未解決問題

- 日本語RAG評価では、公開ベンチマークの対象文書と実運用コーパスの差が大きい。JMTEBやMIRACLのスコアが高くても、PDF抽出の乱れ、社内略語、古い表記、権限フィルタ、更新履歴には別途弱い可能性がある。
- 表記揺れ正規化は万能ではない。全角半角や大小文字をそろえるとRecallは上がるが、型番、規格番号、薬剤名、条番号、版番号では過正規化が誤検索を生む。
- 同義語辞書は保守コストが高い。生成AI領域の用語は変化が速く、略語・訳語・カタカナ語の対応が継続的に変わる。
- 敬語・会話体のquery rewritingは、検索性能を上げる一方で、ユーザー意図を落とすことがある。rewrite前後のログと評価を分ける必要がある。
- embeddingモデルのランキングは更新が速い。このノートは特定モデルの最新順位ではなく、評価時に何を見るべきかを中心にした。

## 次に学ぶべき概念

- 日本語形態素解析
- SudachiのA/B/C分割モード
- kuromoji analyzer
- Unicode NFC/NFKC正規化
- 同義語辞書とquery expansion
- hard negative mining
- JMTEB
- MTEB / MMTEB
- MIRACL
- BEIR
- hybrid search
- reranking
- query rewriting
- qrels設計
- PDF抽出品質とOCRノイズ

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の主要テーマに「日本語RAG評価」「日本語検索前処理」「JMTEBと日本語embedding評価」を追加する候補。
- `retrieval評価` 系のまとまりに、本ノート `日本語RAG評価の注意点` を追加する候補。
- `embedding評価` 系のまとまりに、JMTEB、MTEB、MIRACL、自前qrelsの使い分けを追加する候補。
- 失敗モード別に「表記揺れ」「正規化過多」「形態素分割不足」「同義語過展開」「英日混在」を追加する候補。

## 参考文献

[1] Unicode Consortium. "Unicode Standard Annex #15: Unicode Normalization Forms." Latest version. https://unicode.org/reports/tr15/

[2] Elastic. "kuromoji analyzer." Elasticsearch Reference. https://www.elastic.co/docs/reference/elasticsearch/plugins/analysis-kuromoji-analyzer

[3] Apache Lucene. "JapaneseTokenizer." Lucene kuromoji API. https://lucene.apache.org/core/10_2_0/analysis/kuromoji/org/apache/lucene/analysis/ja/JapaneseTokenizer.html

[4] Works Applications. "Sudachi: A Japanese Tokenizer for Business." GitHub README. https://github.com/WorksApplications/Sudachi

[5] Niklas Muennighoff, Nouamane Tazi, Loic Magne, Nils Reimers. "MTEB: Massive Text Embedding Benchmark." EACL 2023. https://doi.org/10.18653/v1/2023.eacl-main.148 ; MTEB official documentation. https://embeddings-benchmark.github.io/mteb/

[6] Shengzhe Li, Masaya Ohagi, Ryokan Ri. "JMTEB: Japanese Massive Text Embedding Benchmark." Hugging Face dataset card, 2024-. https://huggingface.co/datasets/sbintuitions/JMTEB ; SB Intuitions TECH BLOG. "日本語テキスト埋め込みベンチマークJMTEBの構築." 2024-05-16. https://www.sbintuitions.co.jp/blog/entry/2024/05/16/130848

[7] Xinyu Zhang, Nandan Thakur, Odunayo Ogundepo, Ehsan Kamalloo, David Alfonso-Hermelo, Xiaoguang Li, Qun Liu, Mehdi Rezagholizadeh, Jimmy Lin. "MIRACL: A Multilingual Retrieval Dataset Covering 18 Diverse Languages." Transactions of the Association for Computational Linguistics, 2023. https://doi.org/10.1162/tacl_a_00595

[8] Nandan Thakur, Nils Reimers, Andreas Rucklé, Abhishek Srivastava, Iryna Gurevych. "BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models." arXiv:2104.08663. https://doi.org/10.48550/arXiv.2104.08663

[9] 栗原健太郎, 河原大輔, 柴田知秀. "JGLUE: Japanese General Language Understanding Evaluation." 自然言語処理, 30(1), 63-87, 2023. https://doi.org/10.5715/jnlp.30.63

## 更新ログ

- 2026-04-30: 初版作成。Unicode正規化、kuromoji/Lucene、Sudachi、MTEB、JMTEB、MIRACL、BEIR、JGLUEを確認し、日本語RAG retrieval評価の注意点として整理した。
