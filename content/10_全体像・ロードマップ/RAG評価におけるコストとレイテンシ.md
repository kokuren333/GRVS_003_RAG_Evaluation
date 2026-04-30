---
title: "RAG評価におけるコストとレイテンシ"
description: "LLM judge、reranking、長文コンテキスト、オンライン監視を入れたRAG評価で、品質だけでなく費用と遅延をどう測るかを整理する。"
aliases:
  - "RAG評価におけるコストとレイテンシ"
  - "RAG評価のコスト"
  - "RAG評価のレイテンシ"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG
  - topic/評価
  - topic/可観測性
research_question: "LLM judge、reranking、長文コンテキスト、オンライン監視を含むRAG評価では、品質改善と引き換えに増えるコストとレイテンシをどう測るべきか。"
source_policy: "RAG評価ツール、可観測性仕様、reranker API、API価格、RAG運用ガイドの公式資料を優先し、LLM judgeと長文コンテキストの限界は代表論文で補った。日本語ソースはDatabricks、IBM Instana、OpenTelemetry日本語版など公式・準公式資料を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価におけるコストとレイテンシ

## このノートの問い

RAG評価では、faithfulness、answer relevancy、context precisionのような品質指標だけを追うと、実運用で重要な「1回答あたりいくらか」「ユーザーは何秒待つか」「オンライン監視そのものがどれだけ負荷を増やすか」が見えにくい。特に[[LLM-as-a-judgeの基礎]]、[[reranking評価]]、長文コンテキスト投入、オンライン評価・監視は、品質を測るための仕組みでありながら、追加のLLM呼び出し、追加の推論、追加ログ保存、追加トレース処理を発生させる。

このノートでは、RAG評価におけるコストとレイテンシを「本番回答パス」「オフライン評価パス」「オンライン監視パス」に分け、何を測れば設計判断に使えるかを整理する。

## 先に要点

- RAG評価の費用は、生成LLMの入出力トークンだけではなく、retrieval、embedding、reranking、LLM judge、トレース保存、オンライン評価のサンプリング率まで含めて「1ユーザー要求あたり」または「1評価ケースあたり」で見る必要がある[1][2][3]。
- レイテンシは平均だけでなく、p50、p95、p99、time to first token、time to last token、各spanの所要時間に分解する。OpenTelemetryのGenAIセマンティック規約は、トークン使用量、操作時間、time to first token、time per output tokenを計測対象として定義している[2]。
- LLM judgeは人間評価を完全に置き換えるものではないが、RAGASやPhoenix、LangSmithのような評価・観測ツールでは、RAGの応答品質を大量に評価するための実務的な部品になっている[3][4][5]。ただしjudge呼び出しは評価コストと評価時間を増やす。
- rerankingはcontext precisionや最終回答品質を改善しうるが、query-document pairまたは候補文書群への追加推論になる。初期取得件数、文書長、top_n、モデル、外部APIか自前推論かを固定して測らないと、品質改善と遅延増の比較ができない[6][7]。
- 長文コンテキストは「rerankerを省いて全部入れる」ための万能解ではない。長くなるほど入力トークン費用が増え、関連情報の位置によって性能が落ちることも報告されているため、費用、レイテンシ、品質を同時に測る必要がある[8]。
- オンライン監視は全量LLM judgeではなく、ルールベース検査、ユーザーフィードバック、低コスト指標、サンプリングLLM judgeを組み合わせる。品質監視のコストが本番提供コストを食いすぎる場合は、監視設計そのものが失敗している。

## 背景

RAGの評価は、retrievalとgenerationを分けて測る必要がある。検索が失敗しているのか、取得文書は正しいが生成が根拠を使えていないのか、回答は正しいが引用が誤っているのかで、直すべき場所が違うためである。RAGASは、faithfulness、answer relevancy、context precision、context recallなど、RAGの部品ごとの評価指標を用意している[3]。PhoenixやLangSmithも、RAGパイプラインをtraceとして取り、検索・生成・評価を結びつけて観測する設計を採る[4][5]。

しかし評価指標を増やすほど、評価自体が重くなる。LLM judgeを3種類走らせれば、少なくとも3回分のjudge入力トークン、出力トークン、API待ち時間、失敗時のリトライが増える。rerankerを入れれば、生成LLMに渡す文脈は減るかもしれないが、rerankerの推論時間と課金単位が増える。長文コンテキストにすれば、rerankerを省ける可能性はあるが、入力トークンとモデル処理時間が増える。したがってRAG評価では「品質スコア」だけでなく「品質1ポイント改善あたりの費用・遅延」を見る必要がある。

## 基本概念

**本番回答パス**

ユーザー要求を受けてから回答を返すまでの処理経路。典型的には、query rewriting、embedding、retrieval、reranking、prompt assembly、generation、citation formattingを含む。ユーザーが直接待つので、ここではp95/p99レイテンシ、タイムアウト率、ストリーミング開始までの時間が重要になる。

**オフライン評価パス**

固定データセットやgolden datasetに対して、候補RAG設定を比較する処理経路。LLM judge、RAGAS、Phoenix Evals、LangSmith Experimentsのような評価はここに置きやすい。ユーザーは待たないが、評価ケース数に比例して費用が増える。

**オンライン監視パス**

本番トラフィックからtrace、token usage、latency、user feedback、サンプル評価を収集する処理経路。全量評価するのか、失敗疑いだけ評価するのか、ランダムサンプリングするのかで費用が大きく変わる。DatabricksのRAG評価・モニタリング資料も、評価とモニタリングを、品質・コスト・レイテンシ要件を満たしているか確認する活動として位置づけている[9]。

**費用の基本式**

LLM API型の費用は、概念的には次のように分解できる。

$$
\text{Cost}_{llm}
= \frac{T_{in}}{10^6}P_{in}
+ \frac{T_{cached}}{10^6}P_{cached}
+ \frac{T_{out}}{10^6}P_{out}
$$

ここで \(T_{in}\) は入力トークン、\(T_{cached}\) はキャッシュ入力トークン、\(T_{out}\) は出力トークン、\(P\) は各100万トークン単価である。OpenAIの価格表も、入力、キャッシュ入力、出力の単価を分けて提示している[1]。IBM Instana日本語資料も、生成AIのコストを入力トークンと出力トークンの価格から計算する考え方を示している[10]。

RAG全体では、これにretrieval、reranking、storage、trace保存、評価ジョブを足す。

$$
\text{Cost}_{request}
= C_{embed}
+ C_{retrieve}
+ C_{rerank}
+ C_{generate}
+ C_{judge}
+ C_{observe}
$$

重要なのは、`C_judge`が本番ユーザーへの回答コストではなく、評価・監視のためのコストとして別に増える点である。

## 主要論点

### 1. LLM judgeは「評価ケースあたりの追加LLM呼び出し」として測る

[[LLM-as-a-judgeの基礎]]で扱うように、LLM judgeは自然言語出力の品質をrubricで採点するための有力な方法である。MT-Benchの研究では、強いLLM judgeが人間選好と高い一致を示す一方、位置バイアス、verbosity bias、自己強化バイアスなどの限界も報告された[11]。したがってLLM judgeは、安価な真理判定器ではなく、校正すべき評価モデルとして扱う。

コスト測定では、少なくとも次をログに残す。

| 測るもの | 理由 |
|---|---|
| judge_model | モデル単価と速度が違う |
| judge_prompt_tokens | 長いrubric、長いcontext、長い回答ほど高くなる |
| judge_output_tokens | explanationを長く出す設計ほど高くなる |
| judge_call_count_per_case | faithfulness、relevance、correctnessなどを分けると増える |
| judge_retry_count | レート制限、JSON parse失敗、タイムアウトで増える |
| judge_latency_ms | オフライン評価の総実行時間とオンライン監視の遅延要因になる |
| human_audit_rate | judgeの妥当性確認に必要な人手コストを見積もる |

RAGASのdocsは、LLM based metricsが1回以上のLLM callを使ってスコアに到達しうることを明示している[3]。Phoenixも、LLM-as-a-judge evaluatorをtraceやdatasetに対して実行し、評価実行をOpenTelemetry traceとして記録できる[4]。つまり実運用では「評価指標を増やす」ことは「追加の推論ワークロードを増やす」ことでもある。

実務上は、すべての評価を同じjudgeで全量実行しない。CIでは少数の安定ケース、夜間バッチでは広いbenchmark、本番監視ではサンプリングとルールベース検査を組み合わせる。judgeの説明文を保存すると監査性は上がるが、出力トークン費用と保存量も増えるため、保存対象を高リスク・失敗疑いケースに絞る判断もありうる。

### 2. rerankingは「生成トークン削減」と「追加推論時間」を同じ表で見る

[[reranking評価]]の中心は、retrieverが広く候補を取り、rerankerが生成LLMに渡す上位文書を絞る設計である。CohereのRerank docsは、queryとdocumentsを渡して関連度順に並べ替えるAPIとして説明しており、レスポンスには課金単位に関わるbilled unitsも含まれる[6]。Pinecone docsも、二段階検索で初期検索結果をreranking modelに渡し、より正確な順位にする方法として説明している[7]。

測定では、reranker単体の品質ではなく、次の差分を見る。

| 比較軸 | rerankerなし | rerankerあり |
|---|---:|---:|
| initial_top_k | 例: 10 | 例: 50 |
| generator_top_k | 例: 10 | 例: 5 |
| context_tokens_to_generator | 多い | 減る可能性 |
| rerank_latency_ms | 0 | 増える |
| generation_latency_ms | 多い文脈で増える | 減る可能性 |
| total_latency_ms_p95 | 合計で判断 | 合計で判断 |
| cost_per_request | 生成費のみ | rerank費 + 生成費 |
| context precision@k | 基準 | 改善を見る |
| answer correctness / faithfulness | 基準 | 改善を見る |

rerankingの価値は、`C_rerank`と`L_rerank`を足しても、生成LLMに渡す文脈が減り、品質が上がり、総費用または総遅延が許容範囲に収まる場合に大きい。逆に、rerankerが高価で遅く、生成トークン削減も品質改善も小さいなら、初期retrieval、chunking、hybrid searchを先に直すべきである。

### 3. 長文コンテキストは入力費用と利用性能を同時に測る

長文コンテキスト対応モデルを使えば、多数の取得文書をそのまま入れられる。しかし、これは費用と品質の両面で評価が必要である。入力トークンが増えるほどAPI費用が増え、一般にはprompt処理時間も増える。さらに、Liuらの"Lost in the Middle"は、関連情報が入力の先頭や末尾にある場合より、中央にある場合に性能が落ちやすいことを示した[8]。

RAG評価では、長文コンテキスト戦略を次のように測る。

| 測定項目 | 見たいこと |
|---|---|
| input_context_tokens | 長文化による費用増 |
| retrieved_doc_count | 文書を増やしすぎていないか |
| relevant_doc_position | 必要文書が先頭、中央、末尾のどこにあるか |
| answer correctness by position | lost-in-the-middle型の劣化があるか |
| time_to_first_token | ユーザーが最初の反応を得るまでの時間 |
| time_to_last_token | 全文回答完了までの時間 |
| citation accuracy | 文書が多いほど引用対応が崩れていないか |

長文コンテキストの評価では、「全部入れたら正しくなるか」ではなく、「同じ品質を、rerankingや要約やcontext compressionより安く・速く達成できるか」を見る。関連文書を中央、先頭、末尾に置く合成ケースをgolden datasetに含めると、長文利用性能の劣化を検出しやすい。

### 4. オンライン監視はtrace粒度とサンプリング率が費用を決める

本番監視では、全リクエストに対して詳細trace、全文入出力、retrieved context、judge結果、説明文を保存すると、保存コスト、プライバシーリスク、評価コストが急増する。OpenTelemetryのGenAIセマンティック規約は、`gen_ai.client.token.usage`、`gen_ai.client.operation.duration`、`gen_ai.server.request.duration`、`gen_ai.server.time_to_first_token`などを定義している[2]。まずはこのような構造化メトリクスを取り、全文ログは必要な範囲に絞るのが現実的である。

LangSmithはtrace、dashboards、alerts、production trafficへのevaluationを扱うプラットフォームとして説明されており、cost、latency、error rateなどの指標を観測対象にできる[5]。Phoenixも、RAG pipelineのtraceを取り、retrieval documentsやLLM spanを評価に結びつける例を示している[4]。この種のツールを使う場合でも、監視設計では次を明示する。

| 方針 | 例 |
|---|---|
| 全量で取る | latency、token usage、error type、model、route、tenant |
| サンプリングで取る | 入出力本文、retrieved context全文、judge explanation |
| 条件付きで取る | 低評価、タイムアウト、コスト上振れ、拒否失敗、高リスクカテゴリ |
| 集約で見る | p95/p99 latency、1日あたり費用、モデル別費用、ルート別失敗率 |

オンラインLLM judgeは、ユーザー応答の同期パスに入れるとレイテンシを悪化させる。安全性など同期判定が必要なものは軽量ガードや分類器で先に処理し、詳細judgeは非同期評価に回す設計が多くのRAGアプリケーションで扱いやすい。

### 5. 評価結果は「品質・費用・遅延」の三点セットで残す

RAG設定の比較表は、品質指標だけでは足りない。最低限、次のような表で残す。

| config | answer correctness | faithfulness | context precision@5 | cost/request | p95 latency | 備考 |
|---|---:|---:|---:|---:|---:|---|
| baseline top_k=5 | 0.78 | 0.82 | 0.61 | $x | 2.1s | 安いが検索漏れ |
| top_k=20 + rerank top_5 | 0.84 | 0.88 | 0.74 | $x+ | 2.7s | 品質改善、遅延増 |
| long context top_k=20 | 0.82 | 0.85 | 0.60 | $x++ | 4.8s | 入力費用と遅延が大きい |
| sampled judge monitoring | - | - | - | 日次$y | 非同期 | 本番監視用 |

この表の目的は、唯一の最良設定を決めることではなく、SLOと予算に照らして選べるようにすることである。たとえば、社内FAQならp95 3秒以内を優先し、法務・医療・金融に近い用途なら数秒遅くても根拠性と監査ログを優先する、といった判断になる。

## 信頼できるソースの読み方

このテーマでは、評価ツールのdocs、API docs、可観測性仕様、価格表、代表論文を分けて読む。

- 評価指標の定義は、RAGAS、Phoenix、LangSmithなどの公式docsを優先する。ツールdocsは実装に近いが、ベンダーごとの前提があるため、指標の意味とAPI挙動を切り分けて読む[3][4][5]。
- コストは、必ず使用時点の公式価格表で確認する。モデル単価、キャッシュ単価、rerank課金単位、storage、tool call料金は変わりうるため、ノート本文では固定価格より計算式とログ項目を重視する[1][6][7]。
- レイテンシと監視は、OpenTelemetryのような仕様と、LangSmith/Phoenix/Instanaのような運用ツール資料を併読する。仕様は命名と粒度、ツールdocsはダッシュボードやtrace活用の実装感を教えてくれる[2][4][5][10]。
- LLM judgeと長文コンテキストの限界は、ベンダー資料だけでなく論文で確認する。LLM judgeにはバイアスがあり、長文コンテキストには位置依存の劣化があるため、評価設計にそのリスクを入れる[8][11]。

## 日本語ソースで確認した点

日本語資料では、DatabricksのRAG評価・モニタリング概要が、RAGアプリケーションを品質、コスト、レイテンシ要件に対して評価・監視するという実運用寄りの整理を示していた[9]。IBM Instanaの日本語資料は、LLM監視ダッシュボードで入力コスト、出力コスト、合計コスト、レイテンシなどを見る実務的な観点を示しており、トークンベースの費用計算を確認できた[10]。

OpenTelemetry日本語版は一般的なメトリクス概念の説明として、実行時の測定値、ヒストグラム、集約、可用性・パフォーマンス指標の考え方を確認する助けになった。ただしGenAI固有のセマンティック規約は英語版のほうが詳細で更新も追いやすいため、本文の主要根拠は英語版GenAI metricsを優先した[2]。

日本語のRAG評価解説記事も確認したが、LLM-as-a-judgeやRAG指標の概説が中心で、コスト・レイテンシの測定設計は公式docsほど具体的ではなかった。そのため、主張の根拠には公式・一次資料を優先し、日本語記事は用語確認の補助に留める。

## 限界と未解決問題

- API価格、モデル名、課金単位、rate limitは頻繁に変わる。実運用ではこのノートの式に、最新の公式価格表から取得した値を入れる必要がある[1]。
- LLM judgeのスコアは、judge model、prompt、rubric、temperature、出力形式、評価対象モデルとの関係に依存する。人間評価との定期的な校正なしに、絶対値として扱うのは危険である[11]。
- rerankerの費用対効果は、コーパス、言語、chunking、初期retrieverのrecall、query分布に大きく依存する。ベンダーdocsの一般説明だけでは、自分のRAGで速く安くなるとは言えない[6][7]。
- 長文コンテキストの評価は、モデル更新で挙動が変わる。関連情報の位置、文書数、ノイズ量を固定した回帰テストが必要である[8]。
- オンライン監視では、全文ログ保存とプライバシー・機密情報保護の衝突がある。コストだけでなく、PIIマスキング、保存期間、アクセス制御も評価設計に含める必要がある。

## 次に学ぶべき概念

- LLM observability
- OpenTelemetry GenAI semantic conventions
- time to first token
- p95 / p99 latency
- token accounting
- evaluation sampling
- cost per successful answer
- reranker search unit
- context compression
- lost-in-the-middle
- judge calibration
- online evalとoffline evalの分離

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価ダッシュボード設計]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「コスト・レイテンシ・SLO」を追加する候補。
- 「ツール別」または「運用フェーズ別」の整理に、本ノートを `[[RAG評価におけるコストとレイテンシ]]` として追加する候補。
- `[[継続評価と回帰テスト]]`、`[[reranking評価]]`、`[[LLM-as-a-judgeの基礎]]` から本ノートへの相互リンクを検討する候補。

## 参考文献

[1] OpenAI. "Pricing." OpenAI API Documentation. https://platform.openai.com/docs/pricing/

[2] OpenTelemetry. "Semantic conventions for generative AI metrics." OpenTelemetry Documentation. https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/

[3] Ragas. "List of available metrics." Ragas Documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/

[4] Arize Phoenix. "Evaluation." Phoenix Documentation. https://arize.com/docs/phoenix/evaluation/llm-evals/evaluator-traces

[5] LangSmith. "Get started with LangSmith." LangSmith Documentation. https://docs.smith.langchain.com/

[6] Cohere. "An Overview of Cohere's Rerank Model." Cohere Documentation. https://docs.cohere.com/docs/reranking

[7] Pinecone. "Rerank results." Pinecone Documentation. https://docs.pinecone.io/guides/search/rerank-results

[8] Liu, Nelson F., Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, and Percy Liang. "Lost in the Middle: How Language Models Use Long Contexts." Transactions of the Association for Computational Linguistics 12 (2024): 157-173. DOI: https://doi.org/10.1162/tacl_a_00638

[9] Databricks. "RAGアプリケーションの評価とモニタリングの概要." Databricks Documentation. https://docs.databricks.com/gcp/ja/generative-ai/tutorials/ai-cookbook/fundamentals-evaluation-monitoring-rag

[10] IBM. "AIアプリケーションの運用コストの監視." IBM Instana Observability Documentation. https://www.ibm.com/docs/ja/instana-observability/1.0.315?topic=features-cost-calculation

[11] Zheng, Lianmin, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv:2306.05685. DOI: https://doi.org/10.48550/arXiv.2306.05685

## 更新ログ

- 2026-04-30: 初版作成。LLM judge、reranking、長文コンテキスト、オンライン監視のコスト・レイテンシ測定軸を整理した。
