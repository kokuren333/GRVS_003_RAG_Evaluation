---
title: "retrieval評価の基本"
description: "Recall@k、Precision@k、MRR、NDCG、hit rateなどの古典的情報検索指標をRAGの検索段階評価に使うための基礎整理。"
aliases:
  - "retrieval評価の基本"
  - "RAG retrieval評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/検索評価
research_question: "Recall@k、Precision@k、MRR、NDCG、hit rateなど古典的情報検索指標をRAGにどう使うか。"
source_policy: "IR教科書、NIST/TREC、査読論文、Microsoft公式ドキュメントを優先し、日本語確認はMicrosoft Learn日本語版と日本語圏で使われる訳語の確認に限定した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# retrieval評価の基本

## このノートの問い

RAGのretrieval段階を評価するとき、Recall@k、Precision@k、MRR、NDCG、hit rateをどのように使い分ければよいか。特に、古典的な情報検索評価が前提にする「クエリ、検索結果、適合判定（qrels）」を、RAGの「質問、取得チャンク、回答生成」にどう接続すべきかを整理する。

## 先に要点

- RAGでは、retrieval評価とgeneration評価を分けて見る。検索が悪いと、コーパス固有知識を必要とする回答ではLLMが満足な回答を返しにくいので、Microsoft Foundryもretrievalをプロセス評価として扱っている[4][5]。
- Recall@kは「必要な根拠が上位k件に入ったか」を見る指標で、RAGでは最初に置くべき基礎指標である。質問に答えるための必須根拠が1つでも欠けると回答不能になるタスクでは、Precision@kよりRecall@kを優先する。
- Precision@kは「渡したコンテキストの無駄・ノイズ」を見る。context window、引用根拠、再ランキング後の上位数件の品質を調整するときに効くが、関連文書が少ないクエリでは値の解釈が不安定になりやすい[1]。
- Hit rate@k（success@k）は「上位k件に少なくとも1つ正解があるか」を見る。1根拠で答えられるFAQ型RAGでは有用だが、複数根拠統合が必要な質問では甘い。
- MRRは「最初の正解がどれだけ上位にあるか」を見る。TRECのQA評価でも回答リストに対してmean reciprocal rankが使われた[3]。RAGでは「最初に使える根拠をどれだけ早く出すか」の指標として便利だが、2個目以降の根拠を無視する。
- NDCG@kは段階的な関連度を使い、強い根拠を上位に置けているかを測る。NDCGは非二値の関連度判断を扱うために設計された累積利得系指標であり、RAGの「完全に答える根拠」「部分的に役立つ根拠」「周辺情報」を区別したいときに向く[1][2]。
- MicrosoftのDocument Retrieval evaluatorは、ground truthのquery relevance labelがある場合にNDCG、XDCG、Fidelity、Max Relevance、Holesなどを計算し、Retrieval evaluatorはground truthがない場合にLLM judgeで取得コンテキストの関連性を見る、という二段構えになっている[4][5]。

## 背景

古典的な情報検索評価は、テストコレクション、情報要求、検索結果、適合判定を用意し、検索システムの有効性を測る枠組みとして発展した。IR教科書では、PrecisionとRecallを最も基本的な有効性指標とし、ランキング検索では上位k件の集合や順位を考慮したMAP、Precision@k、NDCGなどへ拡張する[1]。

RAGでは検索結果そのものが最終成果物ではなく、LLMに渡す根拠コンテキストになる。したがって、retrieval評価は「ユーザーに直接よい検索結果を見せられるか」だけでなく、「LLMが正しく、根拠に基づいて、十分に答えるための材料を渡せたか」を測る工程評価になる[4][5]。RAG原論文も、パラメトリック記憶だけでは知識の更新や出典提示に限界があるため、外部の非パラメトリック記憶をretrieverで参照する構成を示した[6]。

## 基本概念

### 評価単位

RAG retrieval評価の最小単位は、通常は1つの評価クエリである。各クエリについて、検索器が返した上位k件のチャンクまたは文書IDと、正解側の関連文書・関連チャンク・関連度ラベルを比較する。

このとき、RAG用のqrelsは「質問に関連する文書」ではなく、「回答に必要な根拠を含むチャンク」を意識して作る必要がある。文書単位で正しくても、実際にLLMへ渡したチャンクが答えに必要な箇所を含まないなら、RAGのretrievalとしては失敗に近い。

### Precision@k

上位k件のうち関連している件数の割合。

$$
\mathrm{Precision@k} = \frac{|\mathrm{Rel} \cap \mathrm{TopK}|}{k}
$$

RAGでは、LLMに渡したコンテキストのノイズ率を見る指標として使う。Precision@kが低いと、不要なチャンクがcontext windowを消費し、引用の混乱や回答の脱線を起こしやすい。ただし、関連チャンクがそもそも少ない質問ではPrecision@kの上限が低くなるため、クエリ集合全体の比較では注意が必要である[1]。

### Recall@k

正解側の関連根拠のうち、上位k件に入った割合。

$$
\mathrm{Recall@k} = \frac{|\mathrm{Rel} \cap \mathrm{TopK}|}{|\mathrm{Rel}|}
$$

RAGでは、必要な根拠を拾えているかを見る主指標になる。特に、仕様回答、医療・法務・社内規程のように「根拠の取りこぼし」が危険な用途では、Recall@kを先に満たし、その後にPrecision@kやNDCG@kでノイズと順位を詰める。

### Hit rate@k / Success@k

上位k件に1件以上の関連根拠があれば1、なければ0とし、クエリ平均を取る。

$$
\mathrm{Hit@k}(q)=
\begin{cases}
1 & |\mathrm{Rel}_q \cap \mathrm{TopK}_q| > 0 \\
0 & \mathrm{otherwise}
\end{cases}
$$

FAQや単一根拠QAでは分かりやすいが、「AとBを比較せよ」「規程の例外条件も含めよ」のような複数根拠タスクでは、1件だけ当たっても不十分である。RAGでhit rateを使う場合は、「少なくとも1つの使える根拠があれば回答可能」というタスク仮定を明示する。

### MRR

最初に出現した関連結果の順位の逆数をクエリ平均したもの。

$$
\mathrm{MRR} = \frac{1}{|Q|}\sum_{q \in Q}\frac{1}{\mathrm{rank}_q}
$$

TRECの質問応答トラックは、文書リストではなく回答を返すシステムの評価としてmean reciprocal rankを用いた[3]。RAG retrievalでは、最初の有用チャンクが上位に出るほど、短いcontextやreranker後の先頭利用で有利になる。ただし、MRRは最初の1件しか見ないため、複数根拠の網羅性評価には向かない。

### NDCG@k

関連度を0/1ではなく段階値として扱い、上位に高関連度を置くほど高く評価する。DCGを理想順位のIDCGで正規化する。

$$
\mathrm{DCG@k} = \sum_{i=1}^{k}\frac{2^{rel_i}-1}{\log_2(i+1)}
$$

$$
\mathrm{NDCG@k} = \frac{\mathrm{DCG@k}}{\mathrm{IDCG@k}}
$$

NDCGは、段階的な関連度判断に基づいて累積利得を計算し、理想順位に対する相対性能を見るための指標として提案された[2]。RAGでは、たとえば「3 = 回答に必須」「2 = 部分的根拠」「1 = 背景説明」「0 = 無関係」のようなラベルを作ると、単なるhitより実態に近い。

## 主要論点

### 1. RAGでは「検索成功」と「回答成功」を分ける

retrieval評価は、生成結果の良し悪しを直接測るものではない。Microsoft Learnも、Document RetrievalとRetrievalをプロセス評価、Groundedness、Relevance、Response Completenessをシステム評価として分けている[4][5]。この分離は、失敗原因を「必要根拠が取れていない」「根拠はあるがLLMが使えていない」「回答は正しいが引用が不適切」などに切り分けるために重要である。

### 2. qrelsの粒度が評価結果を決める

古典IRでは文書単位の適合判定が多いが、RAGではchunking、metadata filter、reranking、context packingが入る。評価対象を文書IDにするのか、チャンクIDにするのか、文単位根拠にするのかでRecall@kもNDCG@kも変わる。MicrosoftのDocument Retrieval evaluatorも、`retrieval_ground_truth`にドキュメントごとの人手ラベルを置き、`retrieved_documents`と比較する形式を取る[4][5]。

実務では、最初はチャンクID単位で評価し、重要ドメインでは「チャンク内に回答根拠が本当に含まれるか」を別途人手確認するのがよい。チャンクが大きすぎるとhit rateは上がりやすいが、LLMに渡す情報密度は下がる。

### 3. kはプロダクト制約から決める

Precision@10やNDCG@10のような固定kは、検索UIでは1ページ目の見え方に対応する。RAGでは、kは「LLMへ実際に渡すチャンク数」「rerankerに渡す候補数」「context windowに入る最大量」に対応させるべきである。IR教科書も、Web検索のような用途では最初のページや数ページが重要になるため、固定上位件数のPrecision@kが使われると説明している[1]。

したがって、`Recall@5`だけを報告しても、実運用が上位3チャンクしか渡さないなら過大評価になる。retriever候補の評価は`Recall@50`、reranker後は`NDCG@10`、LLM投入直前は`Recall@k`と`Precision@k`を分けると、改善箇所が見えやすい。

### 4. NDCGはRAGの「部分的に役立つ根拠」を扱いやすい

RAGでは、完全な答えを含むチャンクだけでなく、背景知識、定義、制約条件、反例が回答品質に効くことがある。二値ラベルではこれを表現しにくい。NDCGは段階的関連度を扱うため、「必須根拠が先頭にあるか」「補助根拠が上位に続くか」を評価しやすい[2]。

ただし、段階ラベルは評価者間の揺れが大きくなりやすい。ラベル定義、例、判定手順を固定し、Holes（未判定文書）が多い場合はスコアの信頼性を下げて読む。MicrosoftのDocument Retrieval evaluatorも、Holesとholes_ratioを検索ラベルの健全性として返す[4][5]。

### 5. LLM judge型retrieval評価はqrels不足を補うが代替ではない

MicrosoftのRetrieval evaluatorは、ground truthがない場合に、queryとcontextを入力してLLM judgeで取得コンテキストの関連性を1から5のスケールで評価する[4][5]。これは評価データ作成前の探索や、ログから候補を粗く見る用途には便利である。

一方、LLM judgeは検索システムの相対比較でバイアスや不安定性を持ち得る。RAGASも、RAG評価ではretrieval、利用、generationの複数次元を見る必要があり、ground truthなし評価は評価サイクルを速める手段として位置づけている[7]。重要な閾値判断やリリース判定では、人手qrelsに基づくRecall@k、NDCG@k、MRRなどと併用する。

## 信頼できるソースの読み方

- IRの定義と指標の性質は、Manning, Raghavan, Schützeの『Introduction to Information Retrieval』を基準に読む。Precision、Recall、MAP、Precision@k、NDCGの古典的説明がまとまっており、数式と制約が確認できる[1]。
- NDCGの設計意図は、Järvelin and Kekäläinenの原論文を優先する。二値ではない関連度と順位割引の考え方を確認するための一次文献である[2]。
- MRRは、TREC QAのように「正しい回答が何位に出たか」が重要な評価から読む。RAGの単一根拠QAに近いが、複数根拠の評価には足りない点も同時に確認する[3]。
- Microsoft FoundryのRAG evaluatorsは、最新の実務ツールとして読む。Document Retrievalはqrelsあり、RetrievalはqrelsなしのLLM judgeという整理が、RAG評価設計の実装イメージを与える[4][5]。
- RAGとRAGASの論文は、古典IR指標だけではRAG全体を測れないことを確認するために読む。retrievalがよくてもfaithfulnessやanswer relevanceが失敗する可能性がある[6][7]。

## 日本語ソースで確認した点

日本語の信頼ソースとして、Microsoft Learn日本語版のRAGエバリュエーター資料を確認した。日本語版でも、ドキュメントの取得をプロセス評価、グラウンデッドネス・関連性・応答の完全性をシステム評価として分け、Document RetrievalがFidelity、NDCG、XDCG、Max Relevance、Holesを返すこと、RetrievalがLLMジャッジで取得コンテキストの関連性を見ることが説明されている[5]。

日本語圏では、Precisionは「適合率」、Recallは「再現率」、relevanceは「関連性」または「適合性」と訳されることが多い。ただしMicrosoft Learn日本語版には機械翻訳由来の不自然な訳語も混じるため、実務ノートでは英語指標名を併記した方が誤解が少ない。

## 限界と未解決問題

- qrels作成コストが高い。RAGでは質問、根拠チャンク、期待回答の三者をそろえる必要があり、単純な検索評価よりアノテーション設計が重い。
- 関連度と回答可能性は一致しない。関連文書でも、チャンク境界のせいで回答根拠が欠けることがある。
- 取得チャンクの冗長性を古典指標だけでは測りにくい。上位5件がすべて同じ内容ならRecall@kやPrecision@kは高くても、複数観点の回答には弱い。
- RAGの最終品質は、retrievalだけでなく、プロンプト、context packing、引用生成、LLMの推論能力、拒否方針に左右される。retrieval指標を改善しても、必ず回答品質が同じ比率で改善するとは限らない。
- LLM judge型評価は便利だが、評価モデル、プロンプト、入力順序、言語によって揺れる。重要な意思決定では人手ラベルと統計的比較を残すべきである。

## 次に学ぶべき概念

- qrels（query relevance judgments）
- pooling法
- MAP（Mean Average Precision）
- bpref
- ERR（Expected Reciprocal Rank）
- RBP（Rank-Biased Precision）
- context precision / context recall
- faithfulness / groundedness
- reranker評価
- chunking評価
- 回答生成評価とretrieval評価のエラー分解

## 関連ノート

- [[retrievalとgenerationを分けて評価する理由]]
- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]

## MOC更新候補

- `retrieval と generation の分離評価` の配下に本ノート「retrieval評価の基本」を追加する。
- `指標別` の候補として、Recall@k、Precision@k、MRR、NDCG、hit rate、MAP、context precision、context recallを並べる。
- `パイプライン部品別` の候補として、retriever、reranker、chunking、context packing、generatorを分ける。
- `失敗モード別` の候補として、根拠未取得、順位不良、ノイズ過多、根拠不足、未判定Holes、生成時の根拠不使用を置く。

## 参考文献

[1] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schütze. *Introduction to Information Retrieval*, Chapter 8: Evaluation in information retrieval. Cambridge University Press, 2008. https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html

[2] Kalervo Järvelin, Jaana Kekäläinen. "Cumulated gain-based evaluation of IR techniques." *ACM Transactions on Information Systems*, 20(4), 422-446, 2002. https://doi.org/10.1145/582415.582418

[3] Ellen M. Voorhees, Dawn M. Tice. "The TREC-8 Question Answering Track Evaluation." NIST, 2000. https://www.nist.gov/publications/trec-8-question-answering-track-evaluation

[4] Microsoft Learn. "Retrieval-Augmented Generation (RAG) Evaluators for Generative AI - Microsoft Foundry." Last updated 2026-04-04. https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators

[5] Microsoft Learn. "Retrieval-Augmented 生成 (RAG) エバリュエーター - Microsoft Foundry." Last updated 2026-04-04. https://learn.microsoft.com/ja-jp/azure/foundry/concepts/evaluation-evaluators/rag-evaluators

[6] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." *NeurIPS 2020*. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[7] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." *Proceedings of EACL 2024: System Demonstrations*, 2024. https://doi.org/10.18653/v1/2024.eacl-demo.16

[8] NIST. `trec_eval`: Evaluation software used in the Text Retrieval Conference. https://github.com/usnistgov/trec_eval

## 更新ログ

- 2026-04-30: 初版作成。IR教科書、NDCG原論文、NIST/TREC、Microsoft Learnの日英RAG evaluators、RAG/RAGAS論文を確認し、RAG retrieval評価向けに整理した。
