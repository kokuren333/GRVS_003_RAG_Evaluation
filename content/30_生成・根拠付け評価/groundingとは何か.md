---
title: "groundingとは何か"
description: "RAG評価におけるgroundingを、回答が提供文脈に支えられている状態として定義し、faithfulnessやfactual correctnessとの違いを整理する。"
aliases:
  - "grounding"
  - "groundedness"
  - "グラウンディング"
  - "根拠付け"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "回答が提供された文脈に支えられている状態をどう定義し、factual correctnessやfaithfulnessとどう区別するか。"
source_policy: "TruLens、RAGAS、NIST、ACL/NeurIPS論文、Microsoft Learnの公式・一次資料を優先し、日本語ではNIST公式日本語訳とMicrosoft Learn日本語版を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# groundingとは何か

## このノートの問い

RAG評価でいう grounding / groundedness とは何か。特に「回答が提供された文脈に支えられている状態」をどう定義し、factual correctness や faithfulness とどこで区別すべきかを整理する。

## 先に要点

- RAG評価での grounding は、回答中の各主張が、検索・提示された context / source によって支持されている状態を指す、と定義するのが実務上もっとも明確である[1][2][3]。
- groundedness は「その回答が現実世界で真か」を直接保証しない。文脈が間違っていれば、回答は grounded でも factual correctness は低くなりうる[1][4]。
- RAGAS の faithfulness は、生成回答の主張が retrieved context から推論できる割合として定式化され、groundedness とかなり近いが、RAGAS上は「回答と取得文脈の整合性」を測る具体的メトリクス名として扱うのがよい[3][5]。
- factual correctness は、通常、回答を reference / ground truth と比較して事実一致を測る。つまり参照先は「取得文脈」ではなく「正解・基準回答」であり、groundingとは評価対象の軸が異なる[4]。
- NIST資料は、groundedness単体のRAG指標を標準化しているというより、生成AIのリスク管理、測定、信頼性確保の枠組みとして読むべきである。RAGのgrounding評価は、そのMEASURE / MANAGEの中に置かれる検証活動と見なせる[6][7][8]。

## 背景

RAGは、LLMの内部パラメータだけに頼らず、外部コーパスから関連文書を取得して生成に使う設計である。Lewis et al. のRAG論文は、parametric memory と non-parametric memory を組み合わせ、知識集約型タスクでより具体的・事実的な生成を狙う枠組みを示した[10]。ただし、検索結果を与えても、モデルが文脈にない内容を混ぜたり、関連しない文脈をもっともらしく使ったりする問題は残る[1][5]。

このため、RAG評価では「検索がよいか」「回答が質問に答えているか」だけでなく、「回答が与えられた文脈に根拠づけられているか」を別軸で見る必要がある。TruLensはこの考え方を RAG Triad として、context relevance、groundedness、answer relevance の3評価に分ける[1]。RAGASも、faithfulness、answer relevance、context relevance などを分け、正解データなしでもRAGパイプラインを評価する枠組みを提示している[5]。

## 基本概念

**grounding / groundedness**

このノートでは、groundingを「回答中の非自明な主張が、評価対象として与えられた文脈・取得文書・接地ソースから支持、引用、または合理的に推論できる状態」と定義する。TruLensのgroundednessは、回答を個別のclaimに分け、それぞれについてretrieved context内のsupporting evidenceを探す評価として説明されている[1]。TruLensのAPI資料でも、source material が statement の各文を支持するかをLLMで測り、0.0から1.0のgroundedness scoreに正規化する関数が示されている[2]。

**faithfulness**

faithfulness は「生成回答が与えられた文脈に忠実か」を測る概念で、RAGASでは response と retrieved context の factual consistency を測るメトリクスとして定義される[3]。RAGASの計算は、回答内のclaimを抽出し、各claimがretrieved contextから推論できるかを判定し、支持されたclaim数を全claim数で割る形で説明される[3]。

$$
\text{Faithfulness} =
\frac{\text{retrieved context に支持される回答内 claim 数}}
{\text{回答内 claim 総数}}
$$

**factual correctness**

factual correctness は「回答が正解・基準事実と合っているか」を見る。RAGASの FactualCorrectness は、generated response と reference をclaimに分解し、NLIで事実的な重なりを評価し、precision、recall、F1で表す[4]。したがって、factual correctness は「外部文脈に基づいているか」ではなく、「基準回答・ground truth と一致するか」を問う。

**hallucination / unsupported claim**

RAG評価の文脈では、hallucinationを「文脈・根拠・基準事実に支えられない生成」として扱うことが多い。ただし、grounding評価で検出されるのは主に unsupported claim であり、「現実世界で偽であるclaim」すべてではない。文脈が不完全なら、真実だが文脈外のclaimもungroundedになりうる。

## 主要論点

### grounding と factual correctness の違い

groundingは「提供された文脈に支えられているか」を問う。factual correctnessは「正解・基準事実と一致しているか」を問う[3][4]。この違いは、次の4象限で考えると分かりやすい。

| 状態 | groundedness | factual correctness | 例 |
|---|---:|---:|---|
| 文脈も正しく、回答も文脈に基づく | 高 | 高 | 正しい社内規程を引用して正しく回答する |
| 文脈は誤りだが、回答は文脈どおり | 高 | 低 | 古い料金表に基づいて古い価格を答える |
| 文脈にないが、回答は偶然正しい | 低 | 高 | 検索文書にない最新CEO名をモデル記憶で答える |
| 文脈にもなく、事実とも違う | 低 | 低 | 根拠なく架空の制度を答える |

したがって、groundednessを上げるだけでは「正しいRAG」は完成しない。retrieval corpusの正確性、更新性、権威性も別途評価する必要がある[6][7]。

### grounding と faithfulness の違い

RAG評価の実務では、groundedness と faithfulness はかなり重なる。RAGAS論文は、faithfulnessを「回答がretrieved contextにgroundedか」という問いとして扱い、RAGAS公式ドキュメントも、response内のclaimがretrieved contextにsupported / inferredされるかで計算する[3][5]。一方、TruLensでは groundedness という語を使い、RAG Triad の一辺として「retrieved contextが回答claimを支持するか」を評価する[1][2]。

区別して使うなら、groundingは広い設計原理、groundednessはその状態またはスコア、faithfulnessはRAGASなど特定評価系で定義された文脈忠実性メトリクス、と整理すると混乱が少ない。

### grounding と answer relevance の違い

groundedな回答でも、質問に答えていないことがある。たとえば、質問が「返品期限はいつか」なのに、文脈にある「配送方法」だけを正確に説明した回答は、groundedではあるが answer relevance は低い。TruLensのRAG Triadが context relevance、groundedness、answer relevance を分けるのは、この失敗モードを分解するためである[1]。

### grounding と context relevance の違い

context relevance は、検索された文脈が質問に関係しているかを問う。groundedness は、最終回答がその文脈に支えられているかを問う[1][5]。検索文脈が関係していても、モデルが文脈外の内容を混ぜればgroundednessは低くなる。逆に、検索文脈が質問に少しずれていても、回答がそのずれた文脈だけを正確に要約していればgroundednessは高く、answer relevanceは低くなりうる。

### NIST資料の読みどころ

NIST AI RMF 1.0は、AIシステムのリスクをGOVERN、MAP、MEASURE、MANAGEの機能で管理する任意利用の枠組みである[7]。生成AIプロファイル NIST AI 600-1 は、生成AI固有のリスクを扱うAI RMFの補助資料であり、組織が生成AIリスクを特定し、測定し、管理する行動に落とし込むための資料である[6]。したがって、groundednessはNISTが単独で定義するRAGスコアというより、生成AIの妥当性・信頼性・説明可能性・リスク管理の中で測定すべき一要素と見るべきである[6][7][8]。

## 信頼できるソースの読み方

このテーマでは、論文、評価ライブラリ公式ドキュメント、標準・公的資料を役割分担して読む。

- TruLens公式ドキュメントは、RAG実装の観測・評価ツールとしての groundedness の実務定義を確認する一次資料である[1][2]。
- RAGAS公式ドキュメントは、faithfulness と factual correctness の入力列、計算式、スコア解釈を確認する一次資料である[3][4]。
- RAGAS ACL論文は、RAG評価をfaithfulness、answer relevance、context relevanceに分ける研究上の根拠を確認する資料である[5]。
- NIST AI RMF / 生成AIプロファイルは、groundednessをリスク管理と測定の中に位置づけるための公的資料である[6][7][8]。
- Microsoft Learn日本語版は、日本語での「接地」「グラウンデッドネス」用語と、実装上の評価出力例を確認する補助的な公式資料である[9]。

## 日本語ソースで確認した点

NIST AI RMF 1.0には公式日本語訳があり、日本語でもAIリスク管理を「測定」「管理」などの機能に分けて扱う枠組みを確認できる[8]。ただし、この日本語訳はAI RMF本体の翻訳であり、RAG groundednessメトリクスの専門的定義を直接与えるものではない。

Microsoft Learn日本語版のRAG evaluator資料では、GroundednessEvaluatorについて、生成応答が特定のcontextや接地ソースとどの程度一致し、外部の内容を作り出していないかを測るものとして説明している[9]。これは本ノートの「回答が提供された文脈に支えられている状態」という定義と整合する。

日本語の一般解説記事にも Answer Groundedness の説明はあるが、今回は公式資料で足りるため、本文の主要根拠には使わなかった。

## 限界と未解決問題

- LLM-as-a-judgeでgroundednessを測る場合、claim分解、NLI判定、採点プロンプトの揺れがスコアに影響する[2][5]。
- 「文脈から推論できる」の範囲は曖昧である。厳密な引用一致、含意、常識補完、計算結果の導出をどこまで許すかでスコアが変わる。
- 回答が正しい拒否や「文脈からは分からない」といった abstention を含む場合、評価系によってgroundedと扱うかが異なる。TruLensの一部関数では abstention の扱いに関する設定が示されている[2]。
- groundednessはcorpus品質を評価しない。古い社内文書や誤ったFAQに忠実な回答は、高groundednessでも危険である。
- 日本語RAGでは、claim分解、敬語、主語省略、照応、省略表現が英語より評価を難しくする可能性がある。RAGASには言語設定やプロンプト適応の余地があるが、日本語での妥当性確認は別途必要である[3][4]。

## 次に学ぶべき概念

- faithfulness
- factual correctness
- answer relevance
- context relevance
- context precision
- context recall
- answerability
- abstention / refusal
- unsupported claim
- attribution / citation quality
- LLM-as-a-judge
- NLIによるclaim verification
- RAG evaluation dataset design

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `grounding と faithfulness` の項目に本ノートを追加する。
- `hallucination と unsupported claim` の項目から、本ノートを基礎概念として参照する。
- 今後、faithfulness、factual correctness、context relevance の個別ノートを作成したら、評価指標別の小見出しをMOCに追加する。

## 参考文献

[1] TruLens. "The RAG Triad." 公式ドキュメント. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[2] TruLens. "trulens.feedback: groundedness_measure_with_cot_reasons." API Reference. https://www.trulens.org/reference/trulens/feedback/

[3] Ragas. "Faithfulness." 公式ドキュメント. https://docs.ragas.io/en/v0.3.9/concepts/metrics/available_metrics/faithfulness/

[4] Ragas. "Factual Correctness." 公式ドキュメント. https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/factual_correctness/

[5] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. 2024. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024: System Demonstrations, 150-158. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16 / ACL Anthology: https://aclanthology.org/2024.eacl-demo.16/

[6] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. 2024. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1. DOI: https://doi.org/10.6028/NIST.AI.600-1

[7] Elham Tabassi. 2023. "Artificial Intelligence Risk Management Framework (AI RMF 1.0)." NIST AI 100-1. DOI: https://doi.org/10.6028/NIST.AI.100-1

[8] Elham Tabassi. 2024. "AI Risk Management Framework - Japanese translation." NIST AI 100-1 jpn. DOI: https://doi.org/10.6028/NIST.AI.100-1.jpn

[9] Microsoft Learn. "生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター - Microsoft Foundry." https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[10] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. 2020. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. 公式URL: https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

## 更新ログ

- 2026-04-30: 初版作成。TruLens groundedness、RAGAS faithfulness / factual correctness、NIST AI RMF / 生成AIプロファイル、日本語公式資料を確認。
