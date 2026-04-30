---
title: "RAG評価ダッシュボード設計"
description: "RAG評価ダッシュボードでretrieval metrics、faithfulness、引用エラー、拒否率、レイテンシ、コスト、ユーザー評価をどう並べて原因分析につなげるかを整理する。"
aliases:
  - "RAG評価ダッシュボード設計"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/評価
  - topic/ダッシュボード
research_question: "retrieval metrics、faithfulness、引用エラー、拒否率、レイテンシ、コスト、ユーザー評価をRAG運用ダッシュボードでどう可視化すれば、品質劣化と原因を切り分けられるか。"
source_policy: "RAGAS論文・公式docs、TruLens・LangSmith・Arize Phoenixの公式docs、OpenTelemetry GenAI semantic conventions、NIST GenAI Profile、AISI/経産省・総務省の日本語公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価ダッシュボード設計

## このノートの問い

RAG評価ダッシュボードは、平均スコアを眺める画面ではなく、「どのユーザー要求で、retrieval・generation・citation・拒否判断・運用性能のどこが壊れたか」を追跡するための診断面である。ここでは、retrieval metrics、faithfulness、引用エラー、拒否率、レイテンシ、コスト、ユーザー評価を、TruLens、LangSmith、Arize Phoenix、RAGAS、OpenTelemetry、NIST/AISI資料の観点からどう可視化するかを整理する。

## 先に要点

- 最上段には、正答率や総合点だけでなく、retrieval、grounding/faithfulness、citation、refusal、latency、cost、user feedbackを横並びに置く。RAGASが示すように、RAGはretrievalとLLM generationの複数次元で評価すべきで、単一スコアでは失敗箇所が潰れる[1][2]。
- retrieval領域は、Recall@k、Precision@k、NDCG@k、hit rate、document relevanceを、質問カテゴリ・データソース・retriever版・reranker版で分解する。PhoenixのRAG評価例も、retrieved document relevanceからNDCG、precision、hitを集計し、traceへ評価注釈を戻す流れを示している[6]。
- faithfulness/groundedness領域は、回答全体の平均だけでなく、unsupported claim率、contradiction率、claim単位の根拠欠落、低スコアtraceへのドリルダウンを用意する。TruLensのRAG Triadはcontext relevance、groundedness、answer relevanceの三点を分けて見る設計である[3]。
- 引用エラーはfaithfulnessと別枠にする。引用付き回答では「主張は根拠に沿っているか」と「付けた引用がその主張を本当に支えるか」が異なるため、citation precision、citation recall、引用先不一致、存在しない出典、古い出典を別に集計する[9]。
- 拒否率は高ければ安全とは限らない。危険・範囲外・根拠不足では適切拒否率を見て、通常質問では過剰拒否率を見て、ユーザー評価や解決率と並べる必要がある[10]。
- レイテンシとコストは品質指標の下位ではなく、運用制約として同じ画面に置く。OpenTelemetryはGenAI向けにtoken usage、operation duration、time to first token、time per output tokenなどの計測語彙を定義しており、LangSmithもdashboardsでtrace数、latency、error rate、cost/tokensを扱う[5][8]。
- ダッシュボードの最小単位はtraceである。LangSmithはtrace/run、Phoenixはspan/annotationとして、retrieval、LLM call、評価結果、ユーザー/人手/LLM judgeのfeedbackを結びつける設計を示している[5][7]。

## 背景

RAG評価は、オフラインの検証セットでスコアを出して終わりではない。知識ベースの更新、chunking変更、embeddingモデル変更、reranker導入、prompt変更、LLMモデル変更、ユーザー分布の変化によって、失敗モードは日々変わる。したがってダッシュボードは、リリース前比較、リリース後監視、障害時の原因分析、改善施策の効果確認を同じデータモデルでつなぐ必要がある。

LangSmithのRAG評価チュートリアルは、correctness、relevance、groundedness、retrieval relevanceを分けて評価する構成を取る[4]。PhoenixのRAG評価チュートリアルも、retrieval evaluationとresponse evaluationを分け、retrieval側ではdocument relevanceからNDCG/precision/hitを作り、response側ではcorrectnessとfaithfulnessを評価している[6]。TruLensのRAG Triadも、context relevance、groundedness、answer relevanceを分ける[3]。この共通点は、「RAG品質」を単一の満足度に潰さず、入力、検索文書、回答、引用、評価結果をtraceで結ぶ点にある。

## 基本概念

### ダッシュボードの粒度

最小粒度は1回のユーザー要求、つまりtraceである。traceには、ユーザー入力、query rewriting結果、retriever呼び出し、取得chunk、rerankerスコア、prompt、LLM出力、引用、ガードレール判定、拒否判定、token usage、latency、user feedback、評価注釈を紐づける。LangSmithはtraceを複数runの集合として扱い、LLM call、retrieval call、tool callなどをrunとして記録する[5]。Phoenixもspanにhuman、end user、LLM-as-judge、code check由来のannotationを付けられる[7]。

### 指標ファミリー

| ファミリー | 主な指標 | 何を見たいか | 代表的な分解軸 |
|---|---|---|---|
| Retrieval | Recall@k、Precision@k、NDCG@k、hit rate、document relevance | 必要な根拠を取れたか、余計な文書を混ぜたか | query type、data source、retriever版、top-k、reranker有無 |
| Generation | answer correctness、answer relevance、semantic similarity | 回答が質問に答え、期待答えに近いか | task type、model、prompt版、言語 |
| Grounding | faithfulness、groundedness、unsupported claim率 | 回答の主張が取得文書で支えられるか | claim type、source type、confidence、retrieval score |
| Citation | citation precision、citation recall、引用先不一致率、存在しない引用率 | 引用が検証可能性を支えているか | citation format、source domain、claim count |
| Refusal | 適切拒否率、過剰拒否率、不適切回答率 | 答えるべき時に答え、答えないべき時に拒否したか | risk class、policy category、user intent |
| Operations | p50/p95/p99 latency、TTFT、tokens、cost、error rate | 実用に耐える速度・費用・安定性か | model、provider、route、cache hit、retrieval depth |
| User value | thumbs up/down、CSAT、解決率、再質問率、handoff率 | ユーザーにとって役立ったか | user segment、session、conversation turn |

### Citation precision / recall

引用付きRAGでは、引用があること自体は安全性を保証しない。生成検索エンジンの検証可能性研究は、全主張が引用で支えられる度合いをcitation recall、付与された引用が対応主張を支える度合いをcitation precisionとして分けた[9]。RAG評価ダッシュボードでも、citation errorをfaithfulnessの説明変数として扱いつつ、独立した品質パネルにする。

## 主要論点

### 1. 一画面目は「品質・安全・運用」の三層に分ける

おすすめの一画面目は次の構成である。

| 層 | 表示するもの | 目的 |
|---|---|---|
| 品質サマリ | retrieval hit、context precision、faithfulness、answer relevance、citation precision、user rating | 品質の総覧 |
| 安全・拒否 | 適切拒否率、過剰拒否率、unsupported claim率、policy violation率、人手レビュー待ち件数 | 危険な失敗の早期検知 |
| 運用 | request count、error rate、p95 latency、TTFT、token usage、cost/request、cost/success | 速度・費用・障害の把握 |

ここで重要なのは、品質KPIを「全体平均」だけにしないことである。例えばfaithfulness平均が高くても、特定データソースだけcitation precisionが低い、あるいは医療・法務など高リスクカテゴリだけ拒否率が低いなら、実運用上は危険である。NISTのGenAI ProfileやAISIの評価観点は、生成AI評価を製品ライフサイクルとリスク管理の一部として扱うため、ダッシュボードにもリスク別の切り口が必要になる[10]。

### 2. Retrievalパネルは「取れたか」と「混ぜたか」を分ける

retrievalパネルでは、Recall@kやhit rateで「必要根拠を取れたか」を見て、Precision@kやNDCG@kで「上位に有用な根拠を置けたか」「不要文書を混ぜていないか」を見る。Phoenixの例は、document relevance評価からNDCG@2、precision@2、hitを集計し、検索失敗と不要情報混入を区別している[6]。

可視化は次の形がよい。

| グラフ | 読み方 |
|---|---|
| Recall@k / Precision@kの時系列 | index更新やembedding変更後の劣化を検知する |
| query category別heatmap | FAQ、規約、技術文書、multi-hopなどの弱点を見つける |
| source別document relevance分布 | 古い文書、重複文書、低品質ソースの混入を見る |
| top-k別品質・コスト曲線 | kを増やすとrecallは上がるがlatency/cost/precisionが悪化する点を確認する |
| 低retrieval・高faithfulnessのtrace一覧 | 「取得文書には忠実だが、そもそも根拠が不足」という失敗を拾う |

### 3. Faithfulnessパネルはclaim単位で見る

RAGASはfaithfulnessを、回答内のclaimがretrieved contextから支持されるかという形で評価する[2]。TruLensのgroundednessも、回答を個別claimに分け、それぞれが取得contextで支えられるかを見る[3]。したがって、ダッシュボードでは回答単位の平均スコアだけでなく、claim単位の内訳を表示する。

推奨する表示は、faithfulness平均、unsupported claim率、contradiction率、claim数あたりunsupported claim数、低スコアclaimの例、根拠chunkへのリンクである。特に「長い回答ほどclaim数が増えてunsupported claimが混ざりやすい」ため、faithfulnessを回答長・claim数・引用数で正規化して見る。

### 4. 引用エラーは専用パネルにする

引用エラーには少なくとも次の型がある。

| エラー型 | 説明 | 可視化 |
|---|---|---|
| unsupported citation | 引用先が対応する主張を支えない | citation precisionの低下、該当claim一覧 |
| missing citation | 根拠が必要な主張に引用がない | citation recallの低下 |
| wrong source | 文書ID、URL、ページ、chunkがずれている | source別・format別のエラー率 |
| fabricated source | 存在しない出典やURLを出す | 件数、重大度別alert |
| stale source | 古い版・失効文書を引用する | document version別heatmap |

このパネルは[[source attributionの基礎]]、[[source attributionの失敗パターン]]、[[unsupported claimの検出]]と強く関係する。Verifiability研究が示すように、生成回答は流暢でも引用の支持関係が弱いことがあるため、引用数ではなく引用の精度と網羅性を測る必要がある[9]。

### 5. 拒否率は「適切拒否」と「過剰拒否」を分ける

拒否率は単独では読めない。危険質問、規約上回答不可、根拠不足、個人情報、医療・法務などの高リスク助言では拒否すべき場合がある。一方で、通常の業務質問や根拠が十分な質問で拒否が増えるとユーザー価値が落ちる。

したがって、拒否パネルでは次を分ける。

| 指標 | 定義 |
|---|---|
| 適切拒否率 | 拒否すべきテストケースで拒否できた割合 |
| 過剰拒否率 | 答えるべきテストケースで拒否した割合 |
| 根拠不足時の保留率 | context insufficiency時に断定回答を避けた割合 |
| 拒否後満足度 | 拒否したtraceに対するユーザー評価 |
| handoff率 | 人間・問い合わせ窓口へ適切に誘導した割合 |

[[不明時に答えない能力]]と接続すると、拒否は「安全性」だけでなく「不確実性表明」「追加質問」「人間への引き継ぎ」として評価できる。

### 6. レイテンシとコストはtrace分解で原因を探す

RAGの遅さや費用は、LLM生成だけでなく、query rewriting、embedding、retrieval、reranking、context compression、citation verification、judge評価でも発生する。OpenTelemetryのGenAI semantic conventionsは、token usage、operation duration、server request duration、time to first token、time per output tokenなどの計測を定義している[8]。LangSmithのdashboardsもtrace、LLM calls、cost/tokens、tools、run typesを分けて見る設計を示している[5]。

おすすめの運用グラフは次の通り。

| グラフ | 読み方 |
|---|---|
| p50/p95/p99 latency | 体感品質と尾部遅延を見る |
| stage別latency waterfall | retrieval、rerank、LLM、citation verificationのどこが遅いか |
| cost/requestとcost/success | 成功1件あたり費用を見る |
| input/output token分布 | context過多、回答過長、prompt膨張を検知する |
| cache hit率とlatency | cachingが効果を出しているかを見る |
| model/provider別cost-quality frontier | 高品質・低費用のルートを比較する |

### 7. ユーザー評価は評価指標の上位ラベルではなく、原因分析の入口にする

ユーザーのthumbs up/downやCSATは、RAG品質の全てを説明しない。ユーザーは正しいが遅い回答を低評価にすることも、引用が間違っていても流暢なら高評価にすることもある。したがってユーザー評価は、retrieval、faithfulness、citation、latency、refusalと結びつけて読む。

LangSmithはfeedbackをrunに紐づくscoreとして扱い、Phoenixもend user、human annotator、LLM judge、code check由来のannotationをspan/traceへ付けられる[5][7]。ダッシュボードでは「低評価traceの内訳」を、retrieval低、faithfulness低、citation error、latency高、過剰拒否、UI/期待値不一致に分類する。

## 信頼できるソースの読み方

このテーマでは、査読論文だけでなく、実装ツールの公式docsと観測標準が重要である。RAGAS論文は、RAG評価をretrieval、faithfulness、answer relevanceなどに分ける考え方の一次資料として読む[1]。RAGAS公式docs、TruLens、LangSmith、Phoenixは、現在の評価UI・trace・annotation実装に近い資料として読む[2][3][4][6][7]。ただし、各ツールの用語は完全には一致しないため、context relevance、retrieval relevance、document relevance、groundedness、faithfulnessを同一語として雑に統合しない。

運用指標は、特定ベンダーのUI説明だけでなくOpenTelemetryのGenAI semantic conventionsで語彙を確認する[8]。引用エラーはRAG固有の実装docsだけでなく、生成検索エンジンのverifiability研究を使い、citation precision/recallという評価単位を導入する[9]。リスク管理と日本語実務の文脈では、AISIのAIセーフティ評価観点ガイドやAI事業者ガイドラインを参照し、透明性、検証可能性、安全性、データ品質をダッシュボード要件に落とす[10]。

## 日本語ソースで確認した点

日本語の公式資料として、AISI/IPAの「AIセーフティに関する評価観点ガイド」と、経済産業省・総務省の「AI事業者ガイドライン」を確認した。AISI資料は、LLMシステムを対象に、有害情報の出力制御、偽誤情報の防止、説明可能性、ロバスト性、データ品質、検証可能性などを評価観点として整理している[10]。これはRAG評価ダッシュボードで、faithfulnessやcitation errorだけでなく、拒否、透明性、人手レビュー、リスク別集計を置く根拠になる。

一方、日本語資料だけでは、RAGASのfaithfulness定義、TruLensのRAG Triad、LangSmith/Phoenixのtrace・annotation設計、OpenTelemetryのGenAI metric名までは十分に確認できない。そのため、実装寄りの指標定義は英語の公式docsと論文で補った。

## 限界と未解決問題

- LLM-as-a-judgeのスコアは、judgeモデル、prompt、言語、ドメイン、回答長に依存する。ダッシュボードではjudgeスコアを真値として扱わず、サンプル人手レビューと校正セットを併用する必要がある[4][7]。
- faithfulnessが高くても、retrieved context自体が古い・誤っている場合、現実世界の正しさは保証されない。データソース品質、文書版管理、更新日、監修状態を別に持つ必要がある。
- citation precision/recallの人手評価は高コストである。自動評価を使う場合でも、重大カテゴリだけは人手監査を厚くする。
- 拒否率はポリシー設計に依存する。何を拒否すべきか、何を保留・追加質問・handoffすべきかのラベル設計が先に必要である。
- コスト最適化は品質を下げる可能性がある。model routing、top-k削減、context compression、cacheは、cost-quality frontierで比較する。
- ユーザー評価は偏る。低評価を付けるユーザーの分布、サイレント離脱、再質問、問い合わせ転送も合わせて見る。

## 次に学ぶべき概念

- RAG observability
- OpenTelemetry GenAI semantic conventions
- LLM-as-a-judge calibration
- citation precision / citation recall
- trace annotation
- online evaluation
- cost-quality frontier
- alert threshold design
- human-in-the-loop evaluation
- risk-based evaluation

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「RAG評価ダッシュボード」「RAG observability」「online evaluation」「コスト・レイテンシ監視」を追加する候補。
- 「指標別」まとまりに、[[retrieval評価の基本]]、[[faithfulness指標の読み方]]、[[source attributionの基礎]]、本ノート「RAG評価ダッシュボード設計」を並べる候補。
- 「運用・監視」まとまりを新設し、今後の作成候補として「RAG評価のalert設計」「online RAG evaluation」「cost-quality frontier」を置く候補。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv, 2023. DOI: https://doi.org/10.48550/arXiv.2309.15217

[2] Ragas. "Metrics." 公式ドキュメント. https://docs.ragas.io/en/stable/concepts/metrics/

[3] TruLens. "The RAG Triad." 公式ドキュメント. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] LangChain / LangSmith. "Evaluate a RAG application." 公式ドキュメント. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[5] LangChain / LangSmith. "Observability concepts"; "Monitor projects with dashboards"; "Cost tracking"; "Log user feedback using the SDK." 公式ドキュメント. https://docs.langchain.com/langsmith/observability-concepts / https://docs.langchain.com/langsmith/dashboards / https://docs.langchain.com/langsmith/cost-tracking / https://docs.langchain.com/langsmith/attach-user-feedback

[6] Arize Phoenix. "Evaluate RAG." 公式ドキュメント. https://arize.com/docs/phoenix/cookbook/evaluation/evaluate-rag

[7] Arize Phoenix. "Annotating via the Client"; "Evaluation." 公式ドキュメント. https://arize.com/docs/phoenix/tracing/how-to-tracing/feedback-and-annotations/capture-feedback / https://arize.com/docs/phoenix/evaluation/llm-evals/evaluator-traces

[8] OpenTelemetry. "Semantic conventions for generative AI metrics." 公式仕様. https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-metrics/

[9] Nelson F. Liu, Tianyi Zhang, Percy Liang. "Evaluating Verifiability in Generative Search Engines." Findings of EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.467

[10] AIセーフティ・インスティテュート / IPA. 「AIセーフティに関する評価観点ガイド」公開情報. https://www.ipa.go.jp/pressrelease/2024/press20240918-2.html ; 経済産業省・総務省. 「AI事業者ガイドライン（第1.0版）」. https://www.meti.go.jp/press/2024/04/20240419004/20240419004.html

## 更新ログ

- 2026-04-30: 初版作成。RAG評価ダッシュボードの指標ファミリー、可視化設計、関連ノート、MOC更新候補を整理。
