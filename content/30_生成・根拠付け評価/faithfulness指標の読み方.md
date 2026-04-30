---
title: "faithfulness指標の読み方"
description: "RAG回答中の主張が検索コンテキストに支持されているかを測るfaithfulness指標の定義、読み方、限界を整理する。"
aliases:
  - "faithfulness"
  - "忠実性指標"
  - "RAG faithfulness"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "RAG評価でいうfaithfulnessは何を測り、どこまで信頼してよい指標なのか。"
source_policy: "RAGAS公式docsとRAGAS論文を一次資料として最重視し、FaithEval、RAGTruth、FActScore、verifiability論文、RAG評価サーベイで周辺概念を確認し、日本語資料はIBM日本語記事と国内実務解説で用語・運用上の受け止めを補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# faithfulness指標の読み方

## このノートの問い

RAG評価でいう `faithfulness` は、回答中の主張が検索コンテキストに支持されているかを測る指標である。では、このスコアは「正しい回答」を意味するのか、それとも「与えられたコンテキストに忠実な回答」を意味するだけなのか。RAGAS公式docs、RAGAS論文、FaithEvalなどを手がかりに、読み方と限界を整理する。

## 先に要点

- RAGASのfaithfulnessは、回答の各claimがretrieved contextから支持・推論できるかを判定し、支持されたclaimの割合として0から1で表す指標である[1]。
- この指標は「世界知識として正しいか」ではなく、「与えられた検索コンテキストに根拠づいているか」を見る。したがって、検索コンテキスト自体が古い、誤っている、矛盾している場合、高faithfulnessでもユーザーにとって正しい回答とは限らない[2][3]。
- RAGAS論文では、RAG評価を「検索が関連文脈を取れているか」「LLMが文脈を忠実に使えているか」「生成品質はどうか」という複数次元の問題として扱い、ground truthなしでも評価できるreference-freeな枠組みを提示している[2]。
- FaithEvalは、unanswerable、inconsistent、counterfactual contextという厳しい状況を作り、モデルがコンテキストに忠実でいられるかを評価する。大きなモデルでもfaithfulnessが自動的に改善するとは限らない点を示している[3]。
- 実務ではfaithfulness単独で合否を決めず、context recall、context precision、answer relevancy、最終的なanswer correctness、人手監査を組み合わせる必要がある[7][9][10]。

## 背景

RAGは、外部文書を検索してLLMに渡すことで、モデル内部知識だけに頼る回答よりもハルシネーションを減らす狙いを持つ。しかし、検索結果を渡してもLLMがその内容にない主張を足したり、検索結果と矛盾する主張を混ぜたりすることは残る[6]。そのためRAG評価では、検索段階と生成段階を分けて測る必要がある。

RAGASはこの問題に対し、RAGパイプラインを複数の評価軸に分解する。RAGAS論文の要点は、RAG評価には「retrievalが有用な文脈を取ったか」と「generationが文脈を忠実に利用したか」という別々の観点があり、それらをground truthなしでも評価できるようにする点にある[2]。

日本語資料でも、RAG評価は検索コンポーネントと生成コンポーネントの相互依存があるため単一指標では捉えにくい、という整理が確認できる[9]。国内実務解説でも、faithfulnessは生成段階のハルシネーション検知に対応するが、context precisionやcontext recallと併せて見るべき指標として扱われている[10]。

## 基本概念

### faithfulnessの定義

RAGAS公式docsでは、faithfulnessは `response` が `retrieved context` と事実上一貫しているかを測る指標で、すべてのclaimがretrieved contextで支持されるならfaithfulと見なす[1]。計算は次の形に整理できる。

$$
\text{Faithfulness} =
\frac{\text{検索コンテキストで支持される回答内claim数}}
{\text{回答内claim総数}}
$$

たとえば回答に3つの主張があり、そのうち2つだけが検索コンテキストから支持できるなら、faithfulnessはおおむね $2/3$ になる。重要なのは、分母が「回答中のclaim」であり、質問に答えるために本来必要だったclaim全体ではない点である[1]。

### claimとは何か

claimは、回答文に含まれる検証可能な主張の単位である。RAGASでは、まず回答をclaimへ分解し、次に各claimがretrieved contextから推論可能かを判定する[1]。この考え方は、長文生成をatomic factsへ分解して、信頼できる知識源に支持される割合を測るFActScoreとも近い[4]。ただしFActScoreは長文の factual precision を測る設計であり、RAGAS faithfulnessはRAGのretrieved contextへの忠実性を測る点が異なる。

### faithfulnessとcorrectnessの違い

faithfulnessは「コンテキストに忠実か」であり、「現実に正しいか」そのものではない。たとえば検索コンテキストに「月はマシュマロでできている」と書かれていて、回答がそれに従えば、コンテキストへのfaithfulnessは高くなりうる。しかし現実世界の正しさは別問題である。FaithEvalがcounterfactual contextを評価対象にしたのは、この区別がRAG実務で重要だからである[3]。

### faithfulnessとcitation verificationの違い

faithfulnessは、回答全体またはclaim単位で「与えられた文脈に支持されるか」を見る。一方、生成検索エンジンのverifiability研究では、各文に付いた引用がその文を支持するか、また必要な文すべてに引用があるかをcitation precision / citation recallとして見る[5]。引用つきRAGを評価する場合、faithfulnessが高くても「どの引用がどのclaimを支えるか」が不明なら、監査可能性は十分とは言えない[5]。

## 主要論点

### 1. 高faithfulnessは「検索結果に沿っている」ことを示す

faithfulnessが高い場合、回答は少なくとも与えられたretrieved contextから支持されるclaimで構成されている可能性が高い[1]。これは、回答が検索文書にない内容を勝手に足していないかを見るうえで有用である。RAGAS論文も、RAGの生成側評価では、LLMが取得文脈をfaithfulに活用しているかを独立した評価軸として扱っている[2]。

### 2. 高faithfulnessは「十分な回答」や「正しい回答」を保証しない

faithfulnessの分母は回答中のclaimなので、重要情報を欠いた短い回答でも、その少数のclaimがコンテキストに支持されていれば高スコアになりうる。検索が必要情報を取りこぼした場合は、context recall側で見る必要がある[10]。また、retrieved context自体に誤りや矛盾がある場合、faithfulnessは「その誤った文脈に従っている」ことを高く評価しうる[3]。

### 3. 低faithfulnessはunsupported claimの混入を疑うシグナル

低faithfulnessは、回答に検索コンテキストから支持できないclaimが混じっている可能性を示す。RAGTruthは、RAGを使ってもLLMがretrieved contentsに対してunsupportedまたはcontradictoryなclaimを出しうるため、RAG環境専用のハルシネーションコーパスが必要だと述べている[6]。したがって低faithfulnessは、プロンプト、生成モデル、引用制約、検索ノイズ、コンテキスト長の扱いを点検する入口になる。

### 4. 判定器も評価対象である

RAGAS faithfulnessはLLM-as-a-judge型の判定を使うことが多い。RAGAS公式docsは、通常のLLM判定に加えて、HHEM-2.1-Openをclaim照合の第2段階に使えるとしている[1]。HHEM-2.1-Openのモデルカードでも、premiseとhypothesisのペアに対して、hypothesisがpremiseに支持される程度を0から1で返すと説明されている[8]。ただし、判定器にも言語、ドメイン、長文、数値、否定、表の解釈、曖昧な推論で誤判定がありうるため、重要用途ではサンプル人手監査を入れるべきである[9][10]。

### 5. FaithEvalが示す「難しいfaithfulness」

FaithEvalは、コンテキストが答えを含まないunanswerable、複数文書が矛盾するinconsistent、常識と反するcounterfactualという3種類の状況を作る[3]。これは通常の「正しい文書を渡して、回答がそれに沿うか」より厳しい。RAG実務でも、検索は常にきれいな根拠集合を返すわけではないため、faithfulness評価は「矛盾時に保留できるか」「コンテキストに答えがないとき不明と言えるか」まで拡張して読む必要がある[3]。

## 信頼できるソースの読み方

このテーマでは、一次資料としてRAGAS公式docsとRAGAS論文を最重視する。公式docsは現行実装の入力、式、API、HHEM連携を確認する資料であり、RAGAS論文は指標設計の思想とreference-free評価の位置づけを確認する資料である[1][2]。

周辺研究としては、FaithEval、RAGTruth、FActScore、生成検索エンジンのverifiability研究を使う。FaithEvalは「コンテキスト忠実性そのものが難しい」ことを示すベンチマーク、RAGTruthはRAG応答中のunsupported / contradictory hallucinationを細かく注釈したコーパス、FActScoreはclaimをatomic factsに分解して支持割合を見る先行的発想、verifiability研究は引用とclaim支持関係の監査可能性を扱う資料として読む[3][4][5][6]。

サーベイ論文は、個別指標をRAG評価全体の地図に置くために使う。RAG評価サーベイは、retrievalとgenerationの評価、relevance、accuracy、faithfulnessなどの複数軸を比較するため、faithfulnessだけで全体品質を語る危険を避ける助けになる[7]。

## 日本語ソースで確認した点

日本語で確認できる信頼寄りの資料として、IBMのRAG評価記事は、RAG評価には検索・生成・システム全体の複数観点が必要であり、reference-based / reference-freeな評価がありうることを説明している[9]。これは、faithfulnessを単独の最終品質指標としてではなく、生成コンポーネントの一指標として読む整理と整合する。

国内実務解説では、faithfulnessを「生成段階でハルシネーションが出るか」を見る指標として位置づけ、context precision、context recall、answer relevancyと組み合わせて原因を切り分ける説明が見られる[10]。ただし国内記事は二次解説が中心で、RAGASの細部やFaithEvalの実験結果は英語の公式docs・論文で確認する必要がある。

## 限界と未解決問題

- claim分解の粒度がスコアを左右する。1文に複数の主張が含まれる場合、細かく分けるほど部分的な誤りを検出しやすいが、判定コストと曖昧さも増える[4]。
- コンテキストから「直接書かれている」場合と「合理的に推論できる」場合の境界が曖昧で、LLM判定器によって採点が変わりうる[1][8]。
- faithfulnessは検索文脈への忠実性なので、retrieved contextが誤情報、古い情報、敵対的文書、矛盾文書を含む場合、正しさの保証にならない[3][6]。
- 回答が必要情報を省略している場合、faithfulnessだけでは欠落を罰しにくい。context recall、answer correctness、task successを別に測る必要がある[7][10]。
- 日本語RAGでは、claim分解、含意判定、敬語・省略・照応・専門用語の扱いで英語ベンチマークと同じ性能が出るとは限らない。日本語評価セットと人手監査が必要である[9]。

## 次に学ぶべき概念

- context precision
- context recall
- answer relevancy
- answer correctness
- groundedness
- attribution / citation precision
- LLM-as-a-judge
- RAGTruth
- FaithEval
- FActScore

## 関連ノート

- [[faithfulnessと正解性の違い]]
- [[generation failureの分類]]
- [[retrieval failureの分類]]
- [[unsupported claimの検出]]
- [[LlamaIndexのRAG評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「grounding と faithfulness」または「hallucination と unsupported claim」配下に、本ノート「faithfulness指標の読み方」を追加候補として扱う。
- 指標別MOCを作る場合は、faithfulness、context precision、context recall、answer relevancy、answer correctnessを同じ階層に置く。
- 失敗モード別MOCを作る場合は、unsupported claim、contradictory context、unanswerable context、counterfactual contextを関連項目にする。

## 参考文献

[1] Ragas. "Faithfulness." Ragas Documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/

[2] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217, v2 revised 2025. https://doi.org/10.48550/arXiv.2309.15217

[3] Yifei Ming, Senthil Purushwalkam, Shrey Pandit, Zixuan Ke, Xuan-Phi Nguyen, Caiming Xiong, Shafiq Joty. "FaithEval: Can Your Language Model Stay Faithful to Context, Even If 'The Moon is Made of Marshmallows'." arXiv:2410.03727, ICLR 2025 conference version. https://doi.org/10.48550/arXiv.2410.03727

[4] Sewon Min, Kalpesh Krishna, Xinxi Lyu, Mike Lewis, Wen-tau Yih, Pang Wei Koh, Mohit Iyyer, Luke Zettlemoyer, Hannaneh Hajishirzi. "FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation." arXiv:2305.14251. https://doi.org/10.48550/arXiv.2305.14251

[5] Nelson Liu, Tianyi Zhang, Percy Liang. "Evaluating Verifiability in Generative Search Engines." Findings of ACL: EMNLP 2023. https://doi.org/10.18653/v1/2023.findings-emnlp.467

[6] Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, Kashun Shum, Randy Zhong, Juntong Song, Tong Zhang. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." arXiv:2401.00396. https://doi.org/10.48550/arXiv.2401.00396

[7] Hao Yu, Aoran Gan, Kai Zhang, Shiwei Tong, Qi Liu, Zhaofeng Liu. "Evaluation of Retrieval-Augmented Generation: A Survey." arXiv:2405.07437. https://doi.org/10.48550/arXiv.2405.07437

[8] Miaoran Li, Rogger Luo, Ofer Mendelevitch. "HHEM-2.1-Open." Hugging Face model card. https://doi.org/10.57967/hf/3240

[9] IBM. "RAGの結果評価：メトリクスとベスト・プラクティス." IBM Think. https://www.ibm.com/jp-ja/think/architectures/rag-cookbook/result-evaluation

[10] 株式会社renue. "RAG評価とは？RAGAS・DeepEval・Faithfulnessメトリクスの実装ガイド【2026年版】." https://renue.co.jp/posts/rag-evaluation-ragas-deepeval-faithfulness-metrics-guide-2026

## 更新ログ

- 2026-04-30: 初版作成。RAGAS公式docs、RAGAS論文、FaithEval、RAGTruth、FActScore、verifiability研究、日本語資料を確認して整理。
