---
title: "Ragasで見るRAG評価"
description: "Ragasのfaithfulness、context precision、context recall、answer relevancy、testset generationを、RAG評価の失敗原因切り分けにどう使うか整理する。"
aliases:
  - "Ragasで見るRAG評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/Ragas
  - topic/RAG評価
research_question: "Ragasの主要メトリクスとtestset generationは、RAGの検索・生成・根拠付けのどの失敗を見分けるために使うべきか。"
source_policy: "Ragas公式docs v0.4.1とRAGAS論文を一次資料として優先し、日本語資料はIBMとAWSの公式日本語ページでRAG評価の運用観点を補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Ragasで見るRAG評価

## このノートの問い

Ragasの `faithfulness`、`context precision`、`context recall`、`answer relevancy`、`testset generation` は、それぞれRAGのどの部分を見る道具なのか。特に「検索が悪いのか」「検索結果はあるが回答が根拠に忠実でないのか」「質問に答えていないのか」「評価データが足りないのか」を切り分ける観点で整理する。

## 先に要点

- RagasはRAGを単一スコアで評価する道具ではなく、retrieval、context利用、response品質を分けて見るための評価フレームワークとして読むのがよい。RAGAS論文も、RAG評価では「関連し焦点化された文脈を検索できたか」「LLMが文脈を忠実に使えたか」「生成品質はどうか」という複数次元を見る必要があると述べている[7]。
- `faithfulness` は「回答中の主張が取得コンテキストから支持されるか」を見る。正解性そのものではなく、与えられた根拠への忠実さである[1]。
- `context precision` は「関連チャンクが検索結果の上位に置かれているか」を見る。リランカー、top-k、チャンク設計、検索ノイズの評価に向く[2]。
- `context recall` は「参照回答に必要な情報を検索できているか」を見る。検索漏れ、メタデータフィルタ、クエリ変換、コーパス不足の検出に向く[3]。
- `answer relevancy` は「回答がユーザー入力の意図に直接・適切に答えているか」を見る。事実正確性や根拠忠実性とは別軸で、脱線、部分回答、不要な説明を罰する[4]。
- `testset generation` は、評価を始めるための合成データ生成には有用だが、そのまま本番評価の真実として扱うべきではない。Ragasはsingle-hop/multi-hop、specific/abstract、knowledge graph、scenario/personaなどで多様な質問を作る設計を示すが、重要ケースは人手レビューと業務基準で固定する必要がある[5][6]。

## 背景

RAGは外部コーパスから関連文書を取り出し、LLMにコンテキストとして渡して回答させる設計である。RAGAS論文は、RAGシステムをretrieval moduleとLLM-based generation moduleからなるものとして扱い、RAG評価では検索・文脈利用・生成品質を分けて評価する必要があると整理している[7]。

この分解が重要なのは、同じ「悪い回答」でも原因が異なるからである。必要な文書を検索できていなければ `context recall` の問題、文書は取れているがノイズが多ければ `context precision` の問題、文書はあるのに根拠にないことを言えば `faithfulness` の問題、根拠に沿っていても質問の意図に答えていなければ `answer relevancy` の問題になる。

IBMの日本語RAG評価資料も、RAGパイプラインは検索コンポーネントと生成コンポーネントの両方を体系的・一貫的に評価すべきだと説明している[8]。AWS Bedrockの日本語資料でも、RAG評価は取得評価とエンドツーエンドの検索・生成評価を分け、忠実度、正確さ、完全性などを選べる評価として説明されている[9]。

## 基本概念

**faithfulness**

Ragas公式docsでは、faithfulnessは `response` が `retrieved context` と事実上一貫しているかを0から1で測る指標である。回答内の主張を抽出し、それぞれが取得コンテキストから推論できるかを判定し、支持された主張数を回答中の総主張数で割る[1]。

$$
\text{Faithfulness}
= \frac{\text{取得コンテキストで支持される回答中の主張数}}
{\text{回答中の主張総数}}
$$

**context precision**

Context precisionは、取得されたコンテキスト内で関連チャンクが非関連チャンクより上位に置かれているかを見る指標である。Ragas公式docsでは、各順位 \(k\) の precision@k と関連性指標 \(v_k\) を使う、平均適合率に近い考え方として説明されている[2]。

**context recall**

Context recallは、関連文書または必要な情報がどれだけ検索されたかを見る指標である。Ragas公式docsでは、参照回答を主張に分解し、その主張が取得コンテキストに帰属できるかで計算するLLM-based方式と、`reference_contexts` やIDを使う非LLM方式が示されている[3]。

$$
\text{Context Recall}
= \frac{\text{取得コンテキストで支持される参照回答中の主張数}}
{\text{参照回答中の主張総数}}
$$

**answer relevancy / response relevancy**

Ragas v0.4.1のページ名はResponse Relevancyだが、本文ではAnswer Relevancyとして説明されている。これは回答がユーザー入力にどれだけ関連しているかを見る指標で、事実正確性は評価しない。回答から人工的な質問を生成し、それらと元のユーザー入力の埋め込み類似度を平均する[4]。

$$
\text{Answer Relevancy}
= \frac{1}{N}\sum_{i=1}^{N}\cos(E_{g_i}, E_o)
$$

**testset generation**

Ragasのtestset generationは、ドキュメント集合からknowledge graphを作り、single-hop/multi-hop、specific/abstract、query length、query style、personaなどのシナリオを組み合わせて質問と参照回答を生成する考え方である[5]。非英語テストセット生成のhow-toも用意されており、日本語RAG評価では生成言語・評価プロンプト・埋め込みモデルの適合を確認する必要がある[6]。

## 主要論点

### 1. faithfulnessは「正しいか」ではなく「与えた根拠に忠実か」

`faithfulness` が高い回答は、取得されたコンテキストから支持される主張で構成されている。しかし、取得コンテキスト自体が古い、誤っている、または不完全であれば、faithfulnessが高くてもユーザーにとって正しい回答とは限らない[1]。そのため、faithfulnessは [[faithfulness指標の読み方]] や [[faithfulnessと正解性の違い]] で扱うように、answer correctnessや人間レビューと分けて読む必要がある。

使い所は、回答に unsupported claim が混じるか、プロンプトが「根拠にない補完」を誘発していないか、引用付き回答が本当に根拠に沿っているかを見る場面である。低faithfulnessなら、生成プロンプト、引用制約、根拠抜粋の粒度、モデルの温度、回答形式を疑う。

### 2. context precisionは「上位検索結果のノイズ」を見る

`context precision` は、検索結果の中に関連チャンクがあるかだけでなく、それが上位に来ているかを重視する[2]。RAGではLLMに渡せるコンテキスト長に制約があり、上位に無関係チャンクが混ざると、回答生成がノイズに引っ張られやすい。

使い所は、BM25・ベクトル検索・ハイブリッド検索・リランカー・チャンクサイズ・top-kを比較するときである。context precisionが低いなら、検索クエリ、embedding、metadata filter、reranker、chunkingを疑う。関連ノートとして [[context precisionの意味]]、[[hybrid search評価]]、[[reranking評価]]、[[chunking評価]] がある。

### 3. context recallは「必要情報の取り漏れ」を見る

`context recall` は、参照回答に必要な情報が取得コンテキストに含まれているかを見る[3]。高precisionでも、必要な根拠が1つでも漏れていれば、multi-hop質問や例外条件の回答では失敗する。

使い所は、質問に答えるための必須根拠が複数あるケース、制度・規約・医療・法務のように例外条件が重要なケース、multi-hop RAG、日付・単位・数値条件を含むケースである。context recallが低いなら、query rewriting、検索対象コーパス、メタデータ、文書分割、top-k、フィルタ条件を疑う。関連ノートとして [[context recallの意味]]、[[multi-hop RAG評価]]、[[query rewriting評価]]、[[retrieval failureの分類]] がある。

### 4. answer relevancyは「質問に答えているか」を見る

`answer relevancy` は、回答がユーザー入力の意図に沿っているかを見る。Ragas公式docsは、この指標は事実正確性を評価せず、不完全な回答や不要な詳細を含む回答を罰すると説明している[4]。

使い所は、回答が周辺説明に逃げる、検索結果の要約だけを返して結論を出さない、Yes/No質問にYes/Noで答えない、比較質問に比較軸を返さない、といった失敗の検出である。低answer relevancyなら、system prompt、回答フォーマット、質問分類、会話履歴の扱い、検索結果を説明するだけのプロンプトになっていないかを疑う。関連ノートとして [[answer relevancyの評価]]、[[context relevanceとanswer relevance]]、[[generation failureの分類]] がある。

### 5. testset generationは「評価ケースの種まき」であり、最終判定ではない

Ragasのtestset generationは、ドキュメントをknowledge graph化し、クエリタイプやシナリオを組み合わせてテストセットを作るため、評価初期のカバレッジを広げるのに向く[5]。非英語設定のhow-toがある点も、日本語RAGの初期評価では助けになる[6]。

ただし、合成テストセットは業務上の重要度、禁止回答、法務・医療・人事などのドメイン制約、実ユーザーの曖昧な質問を自動で十分に代表するとは限らない。RAGAS論文も、Ragasを「ground truth human annotationsなしでも評価サイクルを速める」方向で提示しているが、これは人間評価が不要という意味ではない[7]。本番評価では [[評価データセットの作り方]]、[[golden datasetの設計]]、[[合成評価データの危険]] と接続し、合成ケースを人手レビュー済みのgolden datasetへ昇格させる工程が必要である。

### 6. 4指標を組み合わせると失敗原因を切り分けやすい

| 観測 | 典型的な原因 | 次に見るもの |
|---|---|---|
| context recall低、context precision高 | 上位はきれいだが必要情報が足りない | top-k、query rewriting、コーパス範囲、メタデータ |
| context recall高、context precision低 | 必要情報はあるがノイズが多い | reranking、chunking、hybrid search、フィルタ |
| context系は高いがfaithfulness低 | 生成が根拠にない主張を足している | prompt、引用制約、回答テンプレート、温度 |
| faithfulness高、answer relevancy低 | 根拠には沿うが質問に答えていない | 質問意図分類、回答形式、タスク成功基準 |
| すべて高いが人間評価が低い | 指標が業務要件を捉えていない | rubric、禁止主張、正解性、ユーザー満足、人間評価 |

この読み方は [[retrievalとgenerationを分けて評価する理由]] と [[RAG評価の全体像]] の実務版である。Ragasの値は原因候補を狭めるための診断信号であり、リリース判定そのものではない。

## 信頼できるソースの読み方

このテーマでは、最優先ソースはRagas公式docsとRAGAS論文である。公式docsは現行API、入力フィールド、計算式、legacy APIの扱いを確認する資料として使う[1][2][3][4][5][6]。RAGAS論文は、Ragasの設計思想、reference-free評価の位置づけ、RAG評価を複数次元に分ける理由を確認する資料として使う[7]。

日本語資料は、Ragas個別メトリクスの厳密な定義を確認する一次資料としては弱い。一方、IBMとAWSの公式日本語資料は、RAG評価を検索評価と生成評価に分ける運用観点、faithfulness/忠実度やコンテキスト関連性を実務指標として扱う流れを確認する補助資料として使える[8][9]。

## 日本語ソースで確認した点

日本語の公式・企業資料では、Ragasそのものの細部定義よりも「RAG評価は検索と生成を分ける」「忠実性、正確性、完全性、コンテキスト関連性などを併用する」という運用整理が中心だった。IBM日本語資料は、RAGソリューションを検索コンポーネントと生成コンポーネントの両方で評価する必要を述べ、RAGトライアドとしてコンテキスト関連性、基盤性、回答関連性を説明している[8]。AWS日本語資料は、Bedrockで取得評価とエンドツーエンドRAG評価を扱い、忠実度、正確さ、完全性などの品質メトリクスを選べると説明している[9]。

したがって、日本語ソースは本ノートでは「実務での用語対応と評価運用の確認」に使い、Ragasの計算式やAPI名は英語公式docsを優先した。

## 限界と未解決問題

- LLM-as-a-judge型の指標は、評価モデル、プロンプト、言語、ドメイン、回答長に依存する。Ragasのスコアは絶対値よりも、同一条件での比較・回帰テストに向く。
- faithfulnessは取得コンテキストへの忠実さであり、現実世界の正しさを保証しない。古い文書や誤文書に忠実な回答も高スコアになりうる。
- context recallは参照回答または参照コンテキストが必要になる。評価データの参照回答が不完全なら、検索漏れの検出も不完全になる。
- answer relevancyは質問意図への対応を見るが、業務タスク成功、法的安全性、ユーザー満足を直接測るものではない。
- testset generationは評価ケースを増やすが、生成された質問・参照回答・根拠が正しいとは限らない。重要ケースは人間レビュー済みgolden datasetにする必要がある。

## 次に学ぶべき概念

- LLM-as-a-judgeの校正
- RAG評価用golden dataset
- context precisionとnDCG/MRR
- context recallとquery rewriting
- faithfulnessとanswer correctnessの違い
- source attribution評価
- 合成テストセットの人手レビュー
- 日本語RAG評価の評価プロンプト設計

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「RAG評価ツール」または「LLM-as-a-judge / 自動評価」系の項目に本ノートを追加候補。
- 既存の `faithfulness`、`context precision`、`context recall`、`answer relevancy`、`評価データセット` の各ノートを束ねる入口ノートとして配置候補。
- 保存先は現状どおり `90_未分類・インボックス/`。後続整理で「RAG評価ツール」または「評価フレームワーク」配下が作られた場合に移動候補。

## 参考文献

[1] Ragas. "Faithfulness." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/concepts/metrics/available_metrics/faithfulness/

[2] Ragas. "Context Precision." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/concepts/metrics/available_metrics/context_precision/

[3] Ragas. "Context Recall." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/concepts/metrics/available_metrics/context_recall/

[4] Ragas. "Response Relevancy / Answer Relevancy." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/concepts/metrics/available_metrics/answer_relevance/

[5] Ragas. "Testset Generation for RAG." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/concepts/test_data_generation/rag/

[6] Ragas. "Non-English Testset Generation." Ragas documentation v0.4.1. https://docs.ragas.io/en/v0.4.1/howtos/customizations/testgenerator/_language_adaptation/

[7] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217v2, 2025. https://doi.org/10.48550/arXiv.2309.15217

[8] IBM. "RAGの結果評価：メトリクスとベスト・プラクティス." IBM RAG Cookbook. https://www.ibm.com/jp-ja/think/architectures/rag-cookbook/result-evaluation

[9] Amazon Web Services. "Amazon Bedrock の評価." AWS. https://aws.amazon.com/jp/bedrock/evaluations/

## 更新ログ

- 2026-04-30: 初版作成。Ragas公式docs v0.4.1、RAGAS論文、日本語のIBM/AWS公式資料を確認し、既存ノートへの内部リンク候補とMOC更新候補を整理。
