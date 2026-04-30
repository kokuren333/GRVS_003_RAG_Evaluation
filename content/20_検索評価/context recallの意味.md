---
title: "context recallの意味"
description: "RAG評価におけるcontext recallを、Ragas Context Recall、DeepEval Contextual Recall、参照回答あり評価の観点から整理する。"
aliases:
  - "context recall"
  - "Context Recall"
  - "Contextual Recall"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - 分野/RAG評価
research_question: "回答に必要な情報が検索コンテキストに含まれていたかを、context recallとしてどう評価するか。"
source_policy: "RagasとDeepEvalの公式ドキュメントを最優先し、RAGAS論文、RAG原論文、情報検索の標準的教科書、日本語の技術解説で補助確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# context recallの意味

## このノートの問い

RAG評価でいう **context recall** とは何か。特に、回答に必要な情報が検索コンテキストに含まれていたかをどう測るのか、Ragas の Context Recall、DeepEval の Contextual Recall、参照回答あり評価の関係を整理する。

## 先に要点

- context recall は、RAGの検索結果が「正しい回答を作るために必要な情報」をどれだけ取りこぼさず含んでいるかを見る検索側の網羅性指標である。[1][2]
- Ragas の LLM-based Context Recall は、参照回答 `reference` を主張に分解し、その主張が `retrieved_contexts` で支持される割合として計算する。[1]
- DeepEval の Contextual Recall も、`expected_output` の distinct statements を抽出し、それらが `retrieval_context` によって裏付けられる割合として計算する。[2]
- したがって、この指標は「生成された実回答が良かったか」ではなく、「検索コンテキストだけを見たとき、参照回答に必要な材料が揃っていたか」を見る。生成回答の根拠性は faithfulness、回答の正しさは answer correctness などで別に見る。[2][3]
- 参照回答または参照コンテキストがない場合、context recall は原理的に測りにくい。Ragas公式は、recall は何かと比較して「見逃し」を数える指標なので reference が必要だと説明している。[1]
- スコアが低いときの典型的な解釈は、チャンク分割、検索クエリ、埋め込みモデル、BM25/ベクトル/ハイブリッド検索、メタデータフィルタ、リランキング、top-k設定のどこかで、必要情報を含むチャンクを取り逃している可能性である。[1][7]

## 背景

RAGは、生成モデルのパラメトリックな知識だけに頼らず、外部コーパスから取得した文書を回答生成に使う設計である。[5] RAGAS論文は、RAG評価では少なくとも「検索器が関連した焦点の合った文脈を見つけたか」「LLMがその文脈を忠実に使ったか」「生成結果の品質がよいか」という複数の側面を分けて見る必要があると述べている。[4]

このうち context recall は、主に検索器の取りこぼしを調べるための指標である。情報検索の古典的な recall は「関連文書のうち取得できた文書の割合」であり、precision が取得結果の純度を見るのに対して、recall は関連情報をどれだけ漏らさなかったかを見る。[6] RAGの context recall はこの発想を、文書単位だけでなく「参照回答に必要な主張・事実が検索コンテキストに含まれるか」に移したものと理解できる。[1][2]

## 基本概念

### Ragas Context Recall

Ragas公式ドキュメントでは、Context Recall は「関連文書または情報片がどれだけ検索できたか」を測る指標で、重要な結果を見逃さないことに焦点がある。[1] LLM-based Context Recall は `user_input`、`reference`、`retrieved_contexts` を使い、`reference` を `reference_contexts` の代理として扱う。[1]

Ragas の代表的な式は次の形である。[1]

$$
\text{Context Recall}
= \frac{\text{検索コンテキストで支持される参照回答内の主張数}}{\text{参照回答内の主張総数}}
$$

つまり、参照回答が「A、B、C、D」と4つの必要主張を含み、検索コンテキストが A、B、C を支持するが D を含まないなら、context recall は $3/4=0.75$ になる。

Ragasには、参照コンテキストがある場合に `retrieved_contexts` と `reference_contexts` を比較する Non-LLM Context Recall や、文書IDで比較する ID-based Context Recall もある。[1] これは、評価データに「本来取るべきチャンク」や文書IDが明示されている場合に、LLM判定より単純で再現しやすい評価にできる。

### DeepEval Contextual Recall

DeepEval公式ドキュメントでは、Contextual Recall は RAG retriever を評価する single-turn metric で、retriever が期待回答に近い回答を作るために十分な関連コンテキストを出せたかを LLM-as-a-judge で判定する。[2]

必要な入力は `input`、`expected_output`、`retrieval_context` である。[2] 計算の考え方は Ragas とほぼ同じで、`expected_output` から distinct statements を抽出し、それらのうち `retrieval_context` に支持されるものの割合をスコアにする。[2]

$$
\text{Contextual Recall}
= \frac{\text{Attributable Statements の数}}{\text{Statements の総数}}
$$

DeepEvalの用語では `expected_output` が Ragas の `reference` に近く、`retrieval_context` が Ragas の `retrieved_contexts` に近い。どちらも「期待される回答の内容が検索コンテキストに含まれていたか」を見る参照回答ありの検索評価である。[1][2]

### 参照回答あり評価としての位置づけ

context recall は、参照回答または参照コンテキストを基準に「必要だった情報が検索コンテキストにあるか」を評価する。したがって、`actual_output`、つまりRAGが実際に生成した回答は、少なくとも典型的な recall 計算には必須ではない。[1][2]

この点が faithfulness と違う。faithfulness は、生成回答の主張が検索コンテキストに根拠づけられているかを見る指標であり、回答がコンテキストにないことを言っていないかを調べる。[2][3] context recall は逆向きに、期待回答に必要な情報が検索コンテキスト側に揃っていたかを調べる。

## 主要論点

### 1. 「回答に必要な情報が検索コンテキストに含まれていたか」を見る

ユーザーの問いに対して、理想的な回答が次の3主張から成るとする。

1. context recall は検索コンテキストの網羅性指標である。
2. Ragasでは reference の主張を retrieved_contexts が支持する割合で測る。
3. DeepEvalでは expected_output の statements を retrieval_context が支持する割合で測る。

検索コンテキストが1と2だけを含み、3を含まないなら、検索側は DeepEval の説明に必要な材料を取り逃している。この場合、生成モデルがたまたま知識で3を補って正しい回答を出しても、RAGとしての検索コンテキストは不十分であり、context recall は低く評価されるべきである。[1][2]

### 2. context precision とは違う

context recall は「必要情報を漏らしていないか」を見る。一方、context precision や contextual precision は、取得したコンテキストがどれだけ有用・関連しているか、または関連チャンクが上位にあるかを見る。[1][2]

極端に top-k を大きくすれば必要情報を含む確率は上がり、context recall は上がることがある。しかし、無関係なチャンクも増えるため、precision、コスト、LLMの注意配分、回答品質が悪化する可能性がある。したがって context recall は単独で最適化するより、context precision、faithfulness、answer relevancy/correctness と合わせて見る必要がある。[3][6][7]

### 3. 「参照回答」が評価の品質を左右する

RagasとDeepEvalのLLMベースの recall は、参照回答を主張や statements に分解する。そのため、参照回答が曖昧、冗長、不完全、または評価対象のコーパス外の知識を含む場合、検索器が本来取得すべきでない情報まで「取り逃し」と判定されるおそれがある。[1][2]

実務では、参照回答を作るときに次を明示するとよい。

- その回答が必ず含むべき事実
- 省略してよい補足情報
- コーパスから根拠を取るべき範囲
- 同義表現を許すか
- 複数チャンクを組み合わせて初めて支持できる主張をどう扱うか

### 4. LLM-as-a-judge のばらつきに注意する

DeepEvalは、LLM-as-a-judge では評価対象に合った judging technique を選ぶ必要があり、組み込みのQAG-style metricsは一般的な評価パターンに対して強いデフォルトを提供すると説明している。[3] ただし、LLM判定はプロンプト、評価モデル、主張分解、ドメイン知識に影響される。重要な評価では、少数の人手ラベルと照合し、判定理由を確認し、閾値を固定して回帰テストに使うのが安全である。[3]

### 5. 低スコア時の改善先

context recall が低い場合、「LLMが悪い」より前に、検索で必要情報を取れていない可能性を疑う。主な改善先は次の通り。

- チャンクサイズとオーバーラップ
- 見出し・表・箇条書きの取り込み方法
- クエリ書き換え、HyDE、multi-query retrieval
- 埋め込みモデル、BM25、ハイブリッド検索
- メタデータフィルタ
- top-k とリランキング
- 参照回答と評価コーパスの対応確認

## 信頼できるソースの読み方

このテーマでは、公式ドキュメントを一次情報として優先する。RagasやDeepEvalは実装・API・用語が更新されるため、古いブログ記事より公式ドキュメントの現在版を基準にするのが安全である。[1][2]

RAG評価の設計思想は、RAGAS論文で「検索」「文脈利用」「生成品質」を分けて評価する必要があるという問題設定を確認する。[4] RAGそのものの背景は、Lewis et al. のRAG論文で、外部の非パラメトリックメモリを検索して生成に使う設計として確認できる。[5]

recallという言葉の基礎は、情報検索の標準的教科書である Manning, Raghavan, Schutze の説明を参照する。そこでは recall は「関連文書のうち取得された文書の割合」と定義されており、RAGの context recall もこの「取りこぼしを見る」考え方を引き継いでいる。[6]

日本語記事は、実務上の言い換えや導入例の確認に使う。ただし、RagasやDeepEvalの正確な入力項目・式は公式ドキュメントで確認する。

## 日本語ソースで確認した点

日本語では、Tech Fun Magazine のRAG評価指標解説が、Context Recallを「理想的な回答に必要な情報が、取得したコンテキストにどれだけ含まれていたか」と説明し、参照回答が必要である点と、式を「正解に含まれる主張のうちコンテキストで裏付けられる数 / 正解に含まれる主張の総数」と整理している。[7] これは Ragas 公式ドキュメントの説明と整合する。[1]

SmartHR Tech Blog は、RAGASの評価指標一覧として、`question`、`contexts`、`answer`、`ground_truth` のような評価データ項目と複数メトリクスを概観している。[8] ただし、個別メトリクスの厳密な定義は公式ドキュメントを優先して読むべきである。

## 限界と未解決問題

- LLMベースの主張分解は評価モデルに依存する。同じ参照回答でも、何個の statement に分けるかで分母が変わりうる。[1][2]
- 参照回答が正しくない場合、context recall は正しくない参照に対する網羅性を測ってしまう。
- 検索コンテキストが複数チャンクの組み合わせで初めて主張を支持する場合、LLM判定は便利だが、判定の再現性確認が必要になる。
- 高い context recall は、回答が正しいことを保証しない。検索材料が揃っていても、生成モデルが無視したり、誤って統合したり、根拠のない主張を追加したりするためである。[2][4]
- ドメイン固有の評価では、一般LLM judge が専門文書の含意や法的・医学的制約を誤判定する可能性がある。高リスク領域では人手評価または専門家レビューが必要になる。

## 次に学ぶべき概念

- context precision
- contextual precision
- faithfulness
- answer correctness
- answer relevancy
- reference answer / expected output
- reference contexts
- LLM-as-a-judge
- QAG-style metrics
- Recall@k / Precision@k
- reranking

## 関連ノート

- [[context insufficiencyの検出]]
- [[context precisionの意味]]
- [[context relevanceとanswer relevance]]

## MOC更新候補

- [[MOC｜RAG評価|00_MOC/MOC｜RAG評価]] の「主要テーマ」に、このノートを「context precision と context recall」または「retrieval と generation の分離評価」の下位項目として追加候補。
- 将来 `context precisionの意味`、`faithfulnessの意味`、`Ragas評価指標の全体像` が作成されたら、RAG評価メトリクス群としてまとめる候補。
- 保存先は現時点では `90_未分類・インボックス/` のまま。バッチ整理時に「評価指標」「検索評価」「Ragas/DeepEval」などの分類を検討する。

## 参考文献

[1] Ragas. "Context Recall." Ragas Documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/

[2] Confident AI. "Contextual Recall." Confident AI Docs. https://www.confident-ai.com/docs/metrics/single-turn/contextual-recall-metric

[3] DeepEval / Confident AI. "LLM-as-a-Judge Evaluation with DeepEval." https://deepeval.com/guides/guides-llm-as-a-judge

[4] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024 System Demonstrations, 150-158. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[5] Patrick Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. Official proceedings: https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html / arXiv DOI: https://doi.org/10.48550/arXiv.2005.11401

[6] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schutze. "Introduction to Information Retrieval: Evaluation of unranked retrieval sets." Cambridge University Press, 2008. https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-of-unranked-retrieval-sets-1.html

[7] Tech Fun Magazine R&Dチーム. "RAGの評価指標 - 何を・どう測るかを整理する." Tech Fun Magazine. https://www.techfun.co.jp/services/magazine/generative-ai/rag-evaluation-metrics.html

[8] SmartHR Tech Blog. "LLMの精度ってどう測るの？評価指標を調べてみた." https://tech.smarthr.jp/entry/2025/08/05/192115

## 更新ログ

- 2026-04-30: 初版作成。Ragas Context Recall、DeepEval Contextual Recall、参照回答あり評価としての位置づけを整理。
