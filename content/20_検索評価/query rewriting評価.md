---
title: "query rewriting評価"
description: "ユーザー質問の言い換え、multi-query、HyDE、会話履歴補完がretrieval recallと誤検索に与える影響を、RAG評価の観点から整理する。"
aliases:
  - "query rewriting評価"
  - "クエリ書き換え評価"
  - "query transformation評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/retrieval評価
  - topic/query-rewriting
research_question: "ユーザー質問の言い換え、multi-query、HyDE、会話履歴補完はretrieval recallと誤検索にどう影響し、どう評価すべきか。"
source_policy: "LangChain/LlamaIndex公式ドキュメント、ACL/EMNLP/NeurIPS系の原論文、RAG評価・情報検索評価の既存ノート、日本語の公式RAG解説を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# query rewriting評価

## このノートの問い

ユーザー質問をそのまま検索するのではなく、LLMで言い換える、複数クエリを生成する、HyDEで仮想文書を作る、会話履歴から独立質問に補完する、という query rewriting / query transformation は、RAGの retrieval recall と誤検索をどう変えるのか。評価時には、元質問だけのretriever比較ではなく、書き換え後クエリ、取得集合、rerank後集合、最終回答までを分けて見る必要がある。

## 先に要点

- Query rewriting は、短い・曖昧・会話依存の質問を検索器が扱いやすい表現に変換するための前処理である。LlamaIndexは query transformation を「クエリを別のクエリへ変換するモジュール」と説明し、HyDE、単一ステップ分解、複数ステップ分解を用途として挙げている[4]。
- Multi-query は、1つの質問から複数の検索クエリを生成し、各クエリの取得結果を和集合または融合で使う。LangChainの `MultiQueryRetriever` は、LLMで複数クエリを書き、各クエリで取得した文書の一意な和集合を返す設計である[1]。このため recall は上がりやすいが、無関係文書も混ざりやすい。
- HyDE は、質問から仮想文書または仮想回答を生成し、その埋め込みで検索する。HyDE原論文は、生成文書が現実の文書ではなく誤った詳細を含みうる一方、エンコーダのボトルネックで関連パターンを検索空間へ写す発想を示した[7]。
- HyDE は、曖昧な短問では検索方向を大きく外すことがある。LlamaIndex公式デモは、`What is Bel?` に対してHyDEが宗教上のBelを仮想文書として生成し、Paul Graham文書内のプログラミング言語Belから外れる失敗例を示している[5]。
- 会話履歴補完は、会話中の「それ」「前者」「この制限」のような照応を独立した検索クエリへ直すために有効である。LangChainの `create_history_aware_retriever` は、履歴がなければ入力をそのままretrieverへ渡し、履歴があればLLMで検索クエリを生成してからretrieverへ渡す[3]。
- 評価では、`rewriteなし`、`rewriteあり`、`rewriteあり+rerank`、`rewriteあり+回答生成`を分け、少なくとも Recall@k / context recall と Precision@k / context precision を同時に見る。recallだけを最大化すると、LLMに渡るノイズが増え、回答の faithfulness や引用精度を下げる可能性がある。

## 背景

RAGの検索段階は、ユーザーの自然文とコーパス中の文書表現を照合する。失敗の典型は、ユーザー質問が短すぎる、専門語と一般語がずれる、会話履歴の照応が解決されていない、複合質問が1本のベクトルでは表しにくい、という場合である。query rewriting はこの入力側の問題を補正する。

ただし、書き換えは単純な改善ではない。書き換え後のクエリは、元質問に含まれていない前提、同義語、関連概念、仮説的な答えを追加する。追加情報が正しければ検索対象の語彙・意味空間に近づくが、誤っていれば誤検索の強い誘導になる。したがって、query rewriting評価は「取得できたか」だけでなく「余計なものをどれだけ混ぜたか」「最終回答が根拠を誤用していないか」まで見る必要がある。

## 基本概念

### query rewriting / query transformation

検索前にユーザー質問を変換する処理全般を指す。狭義には「同じ意味の検索クエリへ言い換える」処理だが、RAG実装では次も含めて扱われる。

- 同義語・表記ゆれを含めた言い換え
- 複数観点のmulti-query生成
- 複合質問のsub-question分解
- 会話履歴を使ったstandalone question化
- HyDEのような仮想文書生成

LlamaIndexは、クエリ変換の用途として、埋め込みしやすい形式への変換、答えやすいsubquestionへの変換、複数subquestionへの分解を挙げている[4]。

### multi-query

Multi-query は、1つの質問から複数の検索文を生成して検索範囲を広げる方法である。LangChainの `MultiQueryRetriever` は、LLMが生成した各クエリで文書を取得し、重複を除いた和集合を返す[1]。LlamaIndexの reciprocal rerank fusion の例でも、元クエリに加えて3つの追加クエリを生成し、BM25とベクトル検索の結果を融合する設定が示されている[6]。

評価上は、multi-queryは Recall@k を上げる方向に働くことが多い。理由は、単一クエリで漏れた語彙・観点・サブトピックを別クエリで拾えるためである。一方、取得候補の母集合が広がるため、Precision@k、context precision、reranker前のノイズ率は悪化しやすい。

### HyDE

HyDEは、質問そのものではなく、質問に答える仮想文書をLLMで生成し、その仮想文書を埋め込んで近傍検索する方法である[7]。LangChainのHyDE Retrieverも、質問から仮想回答を生成し、その生成文書を埋め込んで最終的な検索例として使うと説明している[2]。

HyDEの強みは、短く抽象的な質問を、文書らしい語彙・背景・説明を含む長い検索表現へ変換できる点である。Query2docも、LLMで生成したpseudo-documentをクエリに連結することで、BM25で3%から15%の改善を含む検索性能向上を報告しており、LLM生成文書が語彙ギャップと曖昧性の補正に使えることを示している[8]。

弱点は、生成された仮想文書がコーパス外の常識や誤前提を含むことである。LlamaIndex公式デモのHyDE失敗例は、コーパス内文脈を知らない生成が、曖昧語を別ドメインへ寄せてしまう危険を示す[5]。

### 会話履歴補完

会話型RAGでは、最新のユーザー発話だけでは検索意図が閉じていないことが多い。`それの制限は?` のような質問をそのまま検索すると、retrieverは対象物を特定できない。CONQRRは、会話文脈中の質問を単独で検索できる質問に書き換えるモデルで、標準的な検索器を再訓練せずに会話型QAの検索を改善する目的で提案された[9]。

ただし、履歴補完は「履歴をどこまで入れるか」で誤検索が起こる。古い話題、否定された前提、ユーザーの訂正前の語を残すと、検索クエリが現在の質問からずれる。

## 主要論点

### 1. recall改善と誤検索は同じ操作から生じる

Query rewritingがrecallを上げるのは、元質問にない検索手がかりを追加するからである。multi-queryなら別表現・別観点が増え、HyDEなら文書らしい語彙が増え、会話履歴補完なら省略された対象が復元される。

同時に、誤検索もその「追加」から生じる。追加語が正しいとは限らないため、書き換え後クエリは、元質問より検索空間を広げるだけでなく、別の意味へ検索を曲げる。したがって、query rewriting評価では、recall改善を「関連候補が増えた」と「無関係候補も増えた」に分解して読む必要がある。

### 2. multi-queryは候補集合のrecallを上げ、reranker依存を強める

LangChainのmulti-queryは、各クエリの取得結果の一意な和集合を返す[1]。この設計では、単一クエリより候補集合は広がる。LlamaIndexのfusion retriever例も、追加クエリとハイブリッド検索を使って複数ソースの結果を融合する[6]。

評価では、次の3段階を分けるとよい。

- queryごとのRecall@k: どの書き換えが効いたかを見る
- union後のRecall@K: 候補集合として必要根拠が入ったかを見る
- rerank後のPrecision@k / NDCG@k: ノイズを上位から落とせたかを見る

Multi-queryの成否は、単独のretriever性能ではなく、query generator、retriever、dedup、fusion、rerankerの組み合わせで決まる。

### 3. HyDEは曖昧語・短問に強い場合と弱い場合がある

HyDE原論文は、仮想文書を介してゼロショットdense retrievalを改善する方法を示し、複数タスク・複数言語でContriever系の教師なしdense retrieverを上回る結果を報告した[7]。Query2docも、pseudo-documentによるクエリ拡張が疎検索・密検索の両方に効くことを報告している[8]。

しかし、実務評価では、HyDEは「正しい方向に幻覚した場合」に強い、と読むべきである。LlamaIndexのデモは、Paul Graham文書の文脈ではBelがプログラミング言語を指すのに、HyDEが古代神として仮想文書を生成して検索を外す例を示している[5]。この失敗は、HyDEが常にrecallを上げるのではなく、曖昧語に対してドメイン外の意味を強く注入しうることを示す。

### 4. 会話履歴補完は照応解決に効くが、履歴汚染を評価する必要がある

LangChainのhistory-aware retrieverは、履歴がある場合にLLMで検索クエリを生成し、そのクエリをretrieverに渡す[3]。この構造は、会話履歴の照応・省略・話題継続を検索可能な形にする。

評価では、単に回答が良くなったかを見るだけでは足りない。書き換え後クエリが、最新発話の意図を保っているか、古い履歴を混ぜていないか、ユーザーの訂正を反映しているかをログで確認する。会話型では、rewrite品質そのものを人手またはLLM judgeで採点し、retrieval recallとは別の中間指標にする価値がある。

### 5. RAG評価では「検索のrecall」と「回答の根拠性」を混同しない

Query rewritingでRecall@kが上がっても、最終回答が良くなるとは限らない。ノイズが増えると、LLMが誤った文書を引用したり、正しい根拠を見落としたりする。既存ノートの [[retrieval評価の基本|retrieval評価の基本]]、[[context recallの意味|context recallの意味]]、[[context precisionの意味|context precisionの意味]] と組み合わせて、検索段階と生成段階を分けて読む必要がある。

## 評価設計

### 比較条件

同じ評価セットで、少なくとも次を比較する。

- baseline: 元質問をそのまま検索
- rewrite: 1本の言い換えクエリで検索
- multi-query: 複数クエリの和集合またはfusion
- HyDE: 仮想文書埋め込みで検索
- history-aware: 会話履歴からstandalone question化して検索
- rewrite + rerank: 候補拡張後にrerankerで上位を整える

### 見る指標

- Recall@k / context recall: 必要根拠が取得集合に入ったか。
- Precision@k / context precision: 取得集合に無関係文書がどれだけ混ざったか。
- NDCG@k: 強い根拠が上位に来ているか。
- rewrite drift rate: 書き換え後クエリが元質問の意図から外れた割合。
- query countあたりのcost/latency: multi-queryやHyDEで増える推論・検索コスト。
- final faithfulness: 取得文書を使った最終回答が根拠に忠実か。

### ログに残すもの

評価ログには、元質問、会話履歴、生成された各クエリ、HyDE仮想文書、各クエリの取得文書ID、union後文書ID、rerank後順位、最終回答、引用元を残す。これがないと、recallが上がった理由も誤検索が起きた理由も再現しにくい。

### よくある失敗モード

- 過拡張: 関連語を増やしすぎて、主題外の一般文書を大量に拾う。
- 曖昧語の誤解釈: `Bel` のように、コーパス内の意味ではなく一般知識上の別意味へ寄る[5]。
- 会話履歴汚染: すでに終わった話題や訂正前の条件を検索クエリへ残す。
- サブクエリの重複: multi-queryが実質同じクエリを複数生成し、recall改善なしにコストだけ増える。
- 生成仮説の固定化: HyDEやQuery2docの仮想文書が誤った答えを含み、それに似た文書を集める。
- reranker過信: 候補集合が広すぎ、rerankerが上位ノイズを落としきれない。

## 信頼できるソースの読み方

このテーマでは、公式ドキュメントと論文を役割分担して読む。

LangChainとLlamaIndexの公式ドキュメントは、現在の実装が何をしているかを確認する一次資料として読む。特に、multi-queryが和集合を返すこと、history-aware retrieverが履歴有無で経路を変えること、HyDEが仮想回答・仮想文書を埋め込むことは、実装上の評価単位に直結する[1][2][3][4][5][6]。

一方、効果の一般化は論文で確認する。HyDE原論文とQuery2docは、生成テキストを検索表現へ使う根拠を与えるが、どのコーパス・retriever・評価指標で効いたかを読み分ける必要がある[7][8]。CONQRRは会話型検索で、質問単体ではなく会話文脈がretrieval問題を難しくすることを確認するために読む[9]。

## 日本語ソースで確認した点

日本語の強い一次情報は、query rewriting単体では英語公式・論文に比べて少ない。そのため、日本語では主にRAG全体の設計文脈を確認した。

IBMの日本語RAG techniques解説は、Modular RAGの「ユーザークエリの処理」で、クエリの言い換え、曖昧性除去、意味解析を検索前に行い、より適切な文脈を与えると説明している[10]。また、複雑なRAGではクエリ処理、検索、フィルタリング・ランキング、コンテキスト拡張、応答生成をモジュールとして分ける説明になっており、query rewriting評価をretrieval単体ではなくパイプライン部品として見る方針と整合する[10]。

AWS日本語のRAG概要も確認したが、今回の主論点であるquery rewriting、multi-query、HyDE、会話履歴補完の具体評価には踏み込んでいないため、本文の主要根拠には置かなかった。

## 限界と未解決問題

- Query rewritingの効果は、コーパス、埋め込みモデル、BM25/ベクトル/ハイブリッド検索、reranker、top-kに強く依存する。論文結果をそのまま自社RAGへ外挿できない。
- Multi-queryのrecall改善は、評価セットのqrelsが十分に広いかに左右される。qrelsが狭いと、実際には有用な別根拠を誤って「無関係」と数える可能性がある。
- HyDEやQuery2docの仮想文書は、生成モデルの知識・バイアス・温度設定に左右される。ログを残さないと、改善と失敗の原因分析ができない。
- 会話履歴補完では、正しいstandalone questionの人手ラベル作成が重い。retrieval指標だけでは、書き換えが自然か、意図を保っているかを十分に測れない。
- 最終回答の品質は、検索後のcontext packing、プロンプト、引用制御、生成モデルにも左右される。query rewritingの評価では、検索段階の改善と回答段階の改善を分離する必要がある。

## 次に学ぶべき概念

- query expansion
- pseudo-relevance feedback
- document expansion
- HyDE
- Query2doc
- multi-query retrieval
- reciprocal rank fusion
- hybrid search
- conversation query rewriting
- standalone question generation
- rewrite drift
- qrels / pooling
- context precision / context recall
- reranker評価

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に、query rewriting / query transformation / multi-query / HyDE / 会話履歴補完を、retrieval評価の下位テーマとして追加する候補。
- `retrieval評価の基本`、`context recallの意味`、`context precisionの意味` と並ぶ検索前処理評価ノートとして、このノートを追加する候補。
- 将来 `query rewriting評価` 配下に、HyDE評価、multi-query retrieval評価、会話履歴補完評価、rewrite drift評価を分ける候補。

## 参考文献

[1] LangChain. "MultiQueryRetriever." LangChain Reference. https://reference.langchain.com/python/langchain-classic/retrievers/multi_query/MultiQueryRetriever

[2] LangChain. "HyDE Retriever." LangChain Docs. https://docs.langchain.com/oss/javascript/integrations/retrievers/hyde/

[3] LangChain. "create_history_aware_retriever." LangChain API Reference. https://api.python.langchain.com/en/latest/langchain/chains/langchain.chains.history_aware_retriever.create_history_aware_retriever.html

[4] LlamaIndex. "Query Transformations." LlamaIndex Documentation. https://docs.llamaindex.ai/en/v0.10.33/optimizing/advanced_retrieval/query_transformations/

[5] LlamaIndex. "HyDE Query Transform." LlamaIndex Documentation. https://docs.llamaindex.ai/en/stable/examples/query_transformations/HyDEQueryTransformDemo/

[6] LlamaIndex. "Reciprocal Rerank Fusion Retriever." LlamaIndex Documentation. https://docs.llamaindex.ai/en/stable/examples/retrievers/reciprocal_rerank_fusion/

[7] Luyu Gao, Xueguang Ma, Jimmy Lin, Jamie Callan. "Precise Zero-Shot Dense Retrieval without Relevance Labels." ACL 2023. DOI: https://doi.org/10.18653/v1/2023.acl-long.99

[8] Liang Wang, Nan Yang, Furu Wei. "Query2doc: Query Expansion with Large Language Models." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.585

[9] Zeqiu Wu, Yi Luan, Hannah Rashkin, David Reitter, Hannaneh Hajishirzi, Mari Ostendorf, Gaurav Singh Tomar. "CONQRR: Conversational Query Rewriting for Retrieval with Reinforcement Learning." EMNLP 2022 / Google Research. https://research.google/pubs/conqrr-conversational-query-rewriting-for-retrieval-with-reinforcement-learning/ / arXiv DOI: https://doi.org/10.48550/arXiv.2112.08558

[10] IBM. "RAG Technologies." IBM Think 日本語版. https://www.ibm.com/jp-ja/think/topics/rag-techniques

## 更新ログ

- 2026-04-30: 初版作成。LangChain/LlamaIndex公式ドキュメント、HyDE・Query2doc・CONQRR論文、日本語IBM RAG解説を確認し、query rewritingがretrieval recallと誤検索に与える影響を整理した。
