---
title: "reranking評価"
description: "cross-encoder reranker、LLM reranker、hybrid searchがRAGのcontext precisionをどう改善し、どのコストを増やすかを整理する。"
aliases:
  - "reranking評価"
  - "リランキング評価"
  - "reranker評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/検索評価
  - topic/reranking
research_question: "cross-encoder reranker、LLM reranker、hybrid searchによるcontext precision改善とコストをどう評価するか。"
source_policy: "情報検索の基礎論文、reranking論文、Ragas/Cohere/Jinaの公式資料を優先し、日本語ソースは公式日本語ページを中心に補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# reranking評価

## このノートの問い

RAGで取得したチャンクを生成モデルに渡す前に、cross-encoder reranker、LLM reranker、hybrid searchを入れると、context precisionはどのように改善しうるのか。その代わりに、レイテンシ、推論費用、運用複雑性、評価データ作成コストはどこで増えるのかを整理する。

## 先に要点

- rerankingは「取れた候補の中で、答えに役立つチャンクを上位に寄せる」処理なので、主に[[context precisionの意味]]を改善する。欠けた根拠を後から作る処理ではないため、候補集合の[[context recallの意味]]が低い場合は、先に検索範囲、chunking、hybrid search、query expansionを見直す必要がある[1][2]。
- cross-encoder rerankerは、クエリと文書を同時に入力して相互作用を見るため、bi-encoderのベクトル類似度より精密な関連度判定をしやすい。ただし候補文書ごとに推論するので、`top_k`、チャンク長、モデルサイズにほぼ比例してレイテンシと費用が増える[2][3][7]。
- LLM rerankerは、listwiseに複数候補を比較でき、ゼロショットでも強い場合がある。一方で、プロンプト長、順序バイアス、出力形式の安定性、API費用、再現性が評価上の主要コストになる[4][5]。
- hybrid searchは、BM25の語彙一致とdense retrievalの意味的近さを組み合わせるため、固有名詞、型番、法令名、専門語と、言い換えの両方を拾いやすい。RRFのようなrank fusionはシンプルだが、重複排除、スコア正規化、候補数設計が評価対象になる[6][8][9]。
- 実務評価では、retriever候補生成を `Recall@50/100`、reranker後を `context precision@k`、`NDCG@k`、最終応答を faithfulness / answer correctness で分けて見る。1つの総合スコアだけでrerankerの価値を判断しない[1][3]。

## 背景

RAGの失敗は、検索で必要な根拠が取れていない場合と、根拠は取れているが上位やcontext window内に良い順番で入っていない場合に分けられる。rerankingが効きやすいのは後者である。Ragasのcontext precisionは、関連チャンクがretrieved contextsの上位に置かれている程度をprecision@kの平均に近い形で見る指標なので、rerankerの直接的な効果を観察しやすい[1]。

一方、BEIRのような検索評価ベンチマークでは、BM25は依然として強いベースラインであり、rerankingやlate-interaction系は平均性能が高いが計算コストも高いと報告されている[3]。したがって、reranking評価は「精度が上がるか」だけではなく、「候補生成の安価な改善で済むのか」「上位何件だけ再評価すれば十分か」「生成モデルへ渡すトークン削減でreranker費用を相殺できるか」を同時に見る必要がある。

## 基本概念

### context precision

Ragasの説明では、context precisionは関連チャンクが取得コンテキストの上位に配置されているかを評価する指標である[1]。RAGでは、上位数件だけをLLMに渡す、またはcontext windowに入る順序が重要になるため、単なる候補集合の関連率よりも、順位つきのprecisionが重要になる。

簡略化すると、関連性ラベル \(v_k \in \{0,1\}\) を持つ順位 \(k\) について、関連チャンクが現れた順位のPrecision@kを平均する指標として読める。

$$
\text{Context Precision@K}
= \frac{\sum_{k=1}^{K} \text{Precision@k} \cdot v_k}
{\sum_{k=1}^{K} v_k}
$$

### cross-encoder reranker

cross-encoderは、`[query, document]` のペアを同じTransformer入力に入れて関連度を出す。Nogueira and ChoのBERT re-rankingは、MS MARCO passage retrievalで当時の最高性能を大きく更新した代表例であり、二段階検索の「候補生成は速く、最終順位は精密に」という設計の根拠になる[2]。

### LLM reranker

LLM rerankerは、候補文書をプロンプトに並べて、関連順のIDリストを返させるlistwise方式や、候補ごとに関連度を採点するpointwise方式を含む。RankGPTの研究では、適切に指示したChatGPT/GPT-4が複数のIRベンチマークで競争的な再ランキング性能を示し、さらに蒸留で小型モデルにランキング能力を移す可能性も示された[4]。RankZephyrは、オープンなLLMによるlistwise zero-shot rerankingの再現性を重視した研究である[5]。

### hybrid search

hybrid searchは、BM25などのlexical retrievalとdense vector retrievalを併用する設計である。BM25は確率的関連性フレームワークに基づく古典的で強い語彙一致モデルであり、固有名詞やコード、条文番号のような完全一致信号に強い[8]。複数検索結果の統合には、各システムでの順位の逆数を足すReciprocal Rank Fusion (RRF) がよく使われる[9]。

## 主要論点

### 1. context precision改善は「候補集合」と「並べ替え」を分けて測る

reranker後のcontext precisionが低い場合、原因は2つある。第一に、候補集合に正しいチャンクが入っていない。第二に、入っているがrerankerが上位に上げられていない。前者はrerankerの問題ではなく、[[retrieval評価の基本]]でいうRecall@kの問題である。したがって評価ログには、少なくとも「初期検索top 50/100に正解チャンクがあるか」と「rerank後top 5/10に正解チャンクが上がったか」を分けて残す。

### 2. cross-encoderは堅実だが、候補数とチャンク長が費用を決める

cross-encoderはクエリと文書の細かな対応を見られるため、ベクトル検索だけでは順位が荒れるタスクで効果が出やすい[2]。ただし、候補100件をrerankするなら100ペア推論が必要になる。CohereのRerank資料でも、Rerankは既存検索結果を意味的関連度で並べ替える用途とされ、v4/v3.5系では文書数やチャンク数の上限、クエリと文書を合わせたコンテキスト制限が実運用上の制約になる[7]。

実務では、`initial_top_k=50`、`rerank_top_n=5-10` のように候補数を固定し、context precision改善、生成トークン削減、p95レイテンシ、1クエリ当たり費用を同じ表で見る。rerankerを入れてもLLMに渡すチャンク数を減らさないなら、生成費用削減の効果は出にくい。

### 3. LLM rerankerは強いが、評価では再現性と運用制御を別枠で見る

LLM rerankerは、候補間の相対比較や複雑な検索意図の解釈に強みがある。RankGPTは、生成LLMを直接re-ranking agentとして使う可能性を示した[4]。一方、LLM rerankerは候補をプロンプトに入れるため、候補数が増えると入力トークンが急増する。候補順序への感度、JSON/IDリスト出力の失敗、同一入力での揺れ、モデル更新によるスコア変化も評価対象になる。

LLM rerankerを本番に入れる判断では、品質スコアだけでなく、固定seedやtemperature、プロンプト、候補提示順のシャッフル検査、失敗時フォールバックを評価仕様に含める。小型の専用rerankerへ蒸留する設計は、LLM rerankerを「教師」または高精度検証器として使う場合に検討価値がある[4][5]。

### 4. hybrid searchはreranker前のrecallを支える

hybrid searchは、dense retrievalが苦手な完全一致信号をBM25で補い、BM25が苦手な言い換えや意味的近さをdense retrievalで補う設計である[8]。RRFは、スコア尺度の違う検索器を順位ベースで統合できるため扱いやすい[9]。この段階で正解候補が増えると、後段rerankerがcontext precisionを改善できる余地も増える。

注意点は、hybrid searchだけでcontext precisionが上がるとは限らないことだ。BM25とdenseの両方から候補を広げると、recallは上がるがノイズも増えうる。評価では、hybrid前後のRecall@k、重複率、候補集合サイズ、rerank後のcontext precisionをセットで見る。

### 5. 公式API rerankerは「精度」だけでなく制限・課金単位を読む

CohereはRerankを検索結果の意味的関連度順への並べ替えとして説明し、Rerank 4.0/3.5などのモデル、構造化データ対応、文書数・チャンク化・スコア解釈のベストプラクティスを公開している[7]。またCohereの価格ページでは、Rerankのsearch unitは「1クエリにつき最大100文書」を基準とし、長い文書は複数チャンクに分かれると説明されている[10]。

Jinaの日本語公式ページは、Reranker APIが初期検索結果をより細粒度に並べ替え、Jina Reranker v2/v3やm0などの多言語モデル、レート制限、トークンベースの利用制限、プライベート展開を案内している[6]。日本語RAGで使う場合は、公式ページが日本語対応を掲げていても、自社コーパスの日本語・英語混在、表、コード、固有名詞で必ず小さな評価セットを作る。

## 信頼できるソースの読み方

- 検索評価の概念は、Ragas公式資料、BEIR、BM25、RRFのような一次資料・基礎論文で確認する。ベンダーブログの「精度が何%改善」は、データセット、候補数、ベースライン、評価指標が揃っている場合だけ比較材料にする[1][3][8][9]。
- cross-encoderは、モデルカードやAPI仕様だけでなく、二段階検索の研究論文を読む。精度改善が「候補生成から見た改善」なのか「rerank後の上位k改善」なのかを分ける[2][3]。
- LLM rerankerは、論文の評価セット、候補提示順、プロンプト、出力制約、再現性を確認する。closed modelの結果はモデル更新で変わる可能性があるため、運用評価では固定テストセットを残す[4][5]。
- Cohere/Jinaのような公式資料は、モデル名、最大文書数、コンテキスト長、チャンク化、レート制限、課金単位、データ取り扱いを読む。精度より先に、運用制約が自分のRAGパイプラインに合うかを確認する[6][7][10]。

## 日本語ソースで確認した点

日本語ソースとしては、Cohereの日本語RerankページとJina AIの日本語Rerankerページを確認した。Cohere日本語ページでは、RerankがRAGパイプラインへ関連性の高い文書だけを渡し、トークン使用量やレイテンシを抑える用途として説明されていた[7]。Jina日本語ページでは、BM25やTF-IDF、ベクトルモデルによる初期検索の後に再ランキングを行い、検索品質を改善する流れ、Jina Reranker v2/v3/m0の多言語対応、APIのRPM/TPM制限が説明されていた[6]。

日本語の解説ブログも見つかるが、モデル比較や改善率の主張は更新日と引用元への依存が大きい。このノートでは、主張の根拠には公式日本語ページまたは英語の一次資料を優先し、一般ブログは用語確認の補助に留めた。

## 限界と未解決問題

- context precisionが上がっても、最終回答のfaithfulnessが必ず上がるとは限らない。LLMが上位根拠を無視したり、複数根拠を誤って統合したりするためである。
- 評価用qrelsやreference contextsの作り方で結論が変わる。特にchunk単位の正解ラベルは、チャンク分割の変更だけで再作成が必要になる。
- rerankerの閾値を使って低スコア文書を落とす場合、閾値はモデル間・クエリ分布間で移植しにくい。Cohereもスコアの絶対値を単純比較せず、代表クエリで閾値を決める手順を推奨している[7]。
- LLM rerankerはモデル更新、プロンプト変更、候補順序の影響を受ける。評価ログにプロンプト、モデル名、候補順序、温度、出力修復の有無を残さないと、後で再現しにくい。
- API rerankerの費用は、単純なリクエスト数だけでなく、文書数、チャンク化、トークン長、レート制限、プライベート展開の要件で変わる[6][10]。

## 次に学ぶべき概念

- query-document relevance judgment
- qrelsとreference contextsの作り方
- NDCG@kとMAP
- Reciprocal Rank Fusion
- BM25とdense retrievalの失敗パターン
- cross-encoderとbi-encoderの違い
- listwise reranking
- score calibrationとthreshold tuning
- context packing
- reranker蒸留
- latency budget / cost budget

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[オフライン評価とオンライン評価]]
- [[合成評価データの危険]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「context precision と context recall」または「retrieval と generation の分離評価」配下に、このノート `reranking評価` を追加する候補。
- `retrieval評価の基本`、`context precisionの意味`、`context recallの意味` と相互参照する候補。
- 将来 `hybrid search評価`、`LLM rerankerのプロンプト設計`、`reranker費用見積もり` を作る場合は、検索パイプライン改善の小MOCを作る候補。

## 参考文献

[1] Ragas. "Context Precision." Ragas Documentation. https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/context_precision/

[2] Rodrigo Nogueira, Kyunghyun Cho. "Passage Re-ranking with BERT." arXiv:1901.04085, 2019. DOI: https://doi.org/10.48550/arXiv.1901.04085

[3] Nandan Thakur, Nils Reimers, Andreas Rücklé, Abhishek Srivastava, Iryna Gurevych. "BEIR: A Heterogenous Benchmark for Zero-shot Evaluation of Information Retrieval Models." NeurIPS 2021 Datasets and Benchmarks. DOI: https://doi.org/10.48550/arXiv.2104.08663

[4] Weiwei Sun, Lingyong Yan, Xinyu Ma, Shuaiqiang Wang, Pengjie Ren, Zhumin Chen, Dawei Yin, Zhaochun Ren. "Is ChatGPT Good at Search? Investigating Large Language Models as Re-Ranking Agents." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.923

[5] Ronak Pradeep, Sahel Sharifymoghaddam, Jimmy Lin. "RankZephyr: Effective and Robust Zero-Shot Listwise Reranking is a Breeze!" arXiv:2312.02724, 2023. DOI: https://doi.org/10.48550/arXiv.2312.02724

[6] Jina AI. "リオーダラー API / Reranker." Official Japanese product page. https://jina.ai/ja/reranker/

[7] Cohere. "Best Practices for using Rerank." Official documentation. https://docs.cohere.com/docs/reranking-best-practices ; Cohere. "Rerank | エンタープライズ検索と取得を強化." Official Japanese page. https://cohere.com/ja/rerank

[8] Stephen Robertson, Hugo Zaragoza. "The Probabilistic Relevance Framework: BM25 and Beyond." Foundations and Trends in Information Retrieval, 3(4), 333-389, 2009. DOI: https://doi.org/10.1561/1500000019

[9] Gordon V. Cormack, Charles L. A. Clarke, Stefan Büttcher. "Reciprocal rank fusion outperforms condorcet and individual rank learning methods." SIGIR 2009, 758-759. DOI: https://doi.org/10.1145/1571941.1572114

[10] Cohere. "Pricing." Official pricing page. https://cohere.com/pricing

## 更新ログ

- 2026-04-30: 初版作成。cross-encoder reranker、LLM reranker、hybrid searchによるcontext precision改善とコストを、検索評価論文およびCohere/Jina/Ragas公式資料に基づいて整理した。
