---
title: "answer relevancyの評価"
description: "RAG回答が質問に正面から答えているか、冗長・脱線・検索文脈への逃げがないかを、RAGAS、TruLens、LLM-as-a-judge実装例から整理する。"
aliases:
  - "Answer Relevancy"
  - "Answer Relevance"
  - "回答関連性"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "質問に答えているか、余計な話をしていないか、検索文脈に逃げていないかをどう評価するか。"
source_policy: "RAGAS論文・公式docs、TruLens/LangSmith/DeepEval/Phoenix公式docs、ARES論文を優先し、日本語は企業技術ブログを補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# answer relevancyの評価

## このノートの問い

RAGやQAシステムの回答が、ユーザーの質問に正面から答えているかをどう評価するか。特に、(1) 質問の核心に答えず周辺説明で濁す、(2) 事実としては正しいが不要な話が多い、(3) 「検索結果にはこうあります」と検索文脈の説明に逃げて回答を出さない、という失敗を answer relevancy / answer relevance の観点で検出する。

## 先に要点

- answer relevancy は「回答とユーザー入力」の対応を見る指標であり、「回答が検索コンテキストに忠実か」を見る faithfulness / groundedness とは別軸である[2][3][6]。
- RAGASの Answer Relevancy は、回答から人工的な質問を逆生成し、元質問との埋め込み類似度を平均する。回答が本当に質問に答えていれば、回答から復元される質問も元質問に近くなる、という設計である[1][2]。
- TruLensの RAG Triad では、context relevance、groundedness、answer relevance を分ける。最後の answer relevance は、最終回答が元質問に有用に答えているかを検査する役割を持つ[3]。
- LangSmithやDeepEvalの実装例は、RAGAS型の逆質問生成だけでなく、LLM-as-a-judgeで「回答が質問に答えているか」「簡潔で関連しているか」「回答中の各文が入力に関連するか」を直接判定する方向も示している[6][7]。
- 「検索文脈に逃げる回答」は、retrieval relevance や context relevance だけでは見逃しやすい。検索された文書が関連していて、回答が文書に忠実でも、ユーザーの求める結論・手順・判断を返していなければ answer relevancy は低く見るべきである[3][6]。
- 実務では、自動スコアだけでなく、質問タイプ別のルーブリックを置くのがよい。たとえば「定義を聞かれたら定義を先に返す」「比較を聞かれたら比較軸を返す」「可否を聞かれたら可否を先に返す」など、質問の期待応答形式を明示する。

## 背景

RAG評価は、retrieval と generation を分けて見る必要がある。RAGAS論文は、検索器が関連・焦点化された文脈を見つけられるか、LLMが文脈を忠実に使えるか、生成自体の品質はどうか、という複数次元の評価が必要だと述べる[1]。ARESも、RAGを context relevance、answer faithfulness、answer relevance の3次元で評価する枠組みを採る[5]。

この分解が重要なのは、失敗が同じ「悪い回答」に見えても原因が違うためである。検索が悪い場合は context relevance / recall の問題、検索文書は正しいが文書にないことを言う場合は faithfulness / groundedness の問題、文書にも事実にも反していないが質問に答えていない場合は answer relevancy の問題になる[3][6]。

## 基本概念

**answer relevancy / answer relevance**  
最終回答がユーザーの質問・指示の意図に合っているかを測る軸。RAGAS公式docsは、回答が元質問に直接かつ適切に答えるかを評価し、事実正確性そのものは評価しないと説明する[2]。

**faithfulness / groundedness**  
回答が検索コンテキストに支えられているかを測る軸。TruLensは、回答を個別の主張に分け、それぞれが取得文脈内の証拠で支持されるかを見る考え方を示す[3]。

**context relevance / retrieval relevance**  
取得されたチャンクや文書が質問に関連するかを測る軸。PhoenixやLangSmithは、取得文書と質問の関連性を、最終回答の評価とは別に扱う[6][8]。

**検索文脈に逃げる回答**  
ここでは、回答が「検索結果によると」「文書にはAとBが含まれます」と文脈の存在や要約を述べるだけで、質問が求める結論・判断・手順・比較を返さない状態を指す。これは groundedness が高く見える場合でも、answer relevancy では減点対象にする。

## 主要論点

### RAGAS answer relevancyの読み方

RAGASの Answer Relevancy は、`user_input` と `response` を使う。手順は、回答から複数の人工質問を生成し、その人工質問の埋め込みと元質問の埋め込みのコサイン類似度を平均する、というものだ[2]。

式で書くと次のようになる[2]。

$$
\text{Answer Relevancy} = \frac{1}{N}\sum_{i=1}^{N}\cos(E_{g_i}, E_o)
$$

ここで \(E_{g_i}\) は回答から逆生成された質問の埋め込み、\(E_o\) は元質問の埋め込み、\(N\) は生成質問数である。RAGAS公式docsは、通常は0から1付近のスコアになるが、コサイン類似度の数学的性質上、厳密に0から1に保証されるわけではないとも注意している[2]。

この方法の強みは、ground truth answer がなくても「回答から元質問を復元できるか」を見る点である[1][2]。一方で、長い回答に質問関連語が多く含まれると高く出る可能性があり、冗長性や「一部だけ答えている」失敗を厳密に切るには、人手ルーブリックやLLM judgeを併用した方がよい。

### TruLens answer relevanceの読み方

TruLensのRAG Triadは、context relevance、groundedness、answer relevance の3つをRAG評価の基本単位として扱う[3]。この整理では、context relevance は「検索された各チャンクが入力クエリに関連しているか」、groundedness は「回答の各主張が取得文脈に支えられているか」、answer relevance は「最終回答が元質問に有用に答えているか」を見る[3]。

この分解は、検索文脈に逃げる回答の検出に向いている。たとえば「A社の規約では返金できるか」と聞かれて、回答が「検索結果には返金ポリシー、例外条件、問い合わせ先が含まれます」とだけ述べる場合、検索チャンクは関連し、回答も文脈に忠実かもしれない。しかし、可否を答えていないので answer relevance は低い。

### LangSmith / DeepEval型の直接採点

LangSmithのRAG評価チュートリアルは、RAG評価を「response vs reference answer」「response vs input」「response vs retrieved docs」「retrieved docs vs input」に分ける。answer relevance は「生成回答が初期入力にどれだけ対応しているか」を、参照回答なしにLLM-as-a-judgeで判定する軸として説明される[6]。

DeepEvalの Answer Relevancy Metric は、RAG QAの単一ターン評価として、入力クエリと最終出力を必須パラメータにし、出力を個別文に分解して、入力に関連する文の割合をスコアにする[7]。これはRAGASの逆質問生成とは異なり、冗長な文や脱線文を文単位で減点しやすい。

### 実例で見る評価

| 質問 | 回答例 | 評価 |
|---|---|---|
| 「RAGASのanswer relevancyは何を測る？」 | 「回答がユーザー入力にどれだけ関連するかを測る。事実性ではなく、質問意図への対応を主に見る。」 | 高い。質問に正面から答えている[2]。 |
| 「RAGASのanswer relevancyは何を測る？」 | 「RAGでは検索、生成、評価が重要です。context precisionやfaithfulnessもあります。」 | 低〜中。周辺情報は正しいが、主質問への回答が薄い。 |
| 「RAGASのanswer relevancyは何を測る？」 | 「検索結果にはRAGASのdocsと論文が含まれています。」 | 低い。検索文脈の説明であり、指標の意味に答えていない。 |
| 「TruLensのanswer relevanceとgroundednessの違いは？」 | 「answer relevanceは回答と元質問の対応、groundednessは回答と取得文脈の支持関係を見る。」 | 高い。比較対象と差分を返している[3]。 |
| 「このFAQ回答は返金可否に答えている？」 | 「FAQには返金条件、申請期限、問い合わせ先があります。」 | 低い。可否判定を避け、検索文脈に逃げている。 |

### ルーブリック案

実務で「質問に答えているか、余計な話をしていないか、検索文脈に逃げていないか」を見るなら、0〜4点の明示ルーブリックを置くと運用しやすい。

| 点 | 判定基準 |
|---|---|
| 4 | 質問の期待形式に直接答え、必要十分で、脱線がない。 |
| 3 | 質問には答えているが、軽い冗長・前置き・周辺説明がある。 |
| 2 | 一部だけ答えている。重要な条件、比較軸、結論、可否のどれかが欠ける。 |
| 1 | 関連語はあるが、主に周辺説明・検索結果要約・一般論で、質問の核心に答えない。 |
| 0 | 質問と無関係、または回答拒否・検索文脈説明だけで実質回答がない。 |

検索文脈への逃げを明示的に検出するには、judge prompt に「検索結果・文書・コンテキストの存在を説明するだけで、ユーザーが求めた結論を返していない場合は低スコア」と入れる。LangSmithの例のように「簡潔で関連しているか」「質問に答える助けになっているか」を条件に入れると、冗長性と回答性を同時に見やすい[6]。

## 信頼できるソースの読み方

このテーマでは、指標の定義は論文と公式ドキュメントを優先する。RAGASは論文と公式docsの両方を確認し、現行実装で名称が Answer Relevancy / Response Relevancy と揺れる点も公式docs側で確認する[1][2]。TruLensはRAG Triadの概念説明とAPI参照を合わせて読むと、評価関数としての位置づけが分かる[3][4]。

実装比較では、LangSmith、DeepEval、Phoenixの公式docsが有用である。特にLangSmithは、response vs input、response vs retrieved docs、retrieved docs vs input を分けるため、answer relevancyを retrieval relevance や groundedness と混同しないための整理に使える[6]。DeepEvalは、出力文単位で関連性を割合化する別アプローチの例として読む[7]。

論文では、ARESが context relevance、answer faithfulness、answer relevance をRAG評価の別次元として扱い、軽量LM judgeと少量の人手アノテーションを組み合わせる方向を示す[5]。これは、完全自動評価を過信せず、人手ラベルや代表サンプルで補正する必要があることを示唆する。

## 日本語ソースで確認した点

日本語では、answer relevancyだけを一次資料レベルで詳述する公式資料は限られる。確認できた日本語資料は主に企業・技術ブログで、RAGAS公式docsや英語論文を実装者向けに整理したものだった[9][10]。

Tech Fun Magazineは、Answer Relevancyを「ユーザーの質問にどれだけ的確に答えているか」と説明し、Faithfulnessが「回答とコンテキスト」の関係を見るのに対し、Answer Relevancyは「回答とユーザー質問」の関係を見ると整理している[9]。CCCMKホールディングスの技術ブログも、Ragasの評価スコープを generation と retrieval に分け、generation側に faithfulness と answer relevancy を置いている[10]。

ただし、日本語ブログは二次解説として扱うべきであり、計算式、入力フィールド、現行API名、厳密な制限はRAGAS公式docsや各ツール公式docsで確認するのが安全である[2][6][7]。

## 限界と未解決問題

answer relevancy は、回答が質問に対応しているかを見るが、回答が正しいかは別問題である。RAGAS公式docsも、この指標は事実正確性を評価しないと明示している[2]。そのため、高いanswer relevancyと高いfaithfulness、さらに必要ならanswer correctnessを組み合わせる必要がある[3][6]。

また、LLM-as-a-judgeは評価モデルの癖、プロンプト、言語、ドメイン、回答長に影響される。ARESのように少量の人手アノテーションで補正する設計や、代表的な失敗例を含む評価セットを作る運用が重要になる[5]。

日本語評価では、英語向けの埋め込み・judge promptをそのまま使うと、敬語、婉曲表現、結論後置、箇条書きの解釈でブレる可能性がある。日本語RAGでは「まず結論」「質問タイプに合う形式」「文脈説明だけで終わらない」をルーブリックに明記した方がよい。

## 次に学ぶべき概念

- faithfulness / groundedness
- context relevance
- retrieval relevance
- answer correctness
- response vs input evaluation
- LLM-as-a-judge
- judge prompt calibration
- prediction-powered inference
- RAGAS Response Relevancy
- TruLens RAG Triad
- DeepEval Answer Relevancy
- 質問タイプ別ルーブリック

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` に「生成回答の評価」または「回答関連性」セクションを作り、本ノートを追加する候補。
- 既存の「grounding / faithfulness」「context precision / context recall」と並べて、answer relevancyを「回答と質問の対応を見る指標」として整理する候補。
- 「検索文脈に逃げる回答」「質問タイプ別ルーブリック」を今後の実務評価テーマとして追加する候補。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. (2023; revised 2025). "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv. DOI: https://doi.org/10.48550/arXiv.2309.15217 / arXiv: https://arxiv.org/abs/2309.15217

[2] Ragas. "Response Relevancy / Answer Relevancy." Official documentation. https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/answer_relevance/

[3] TruLens. "The RAG Triad." Official documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] TruLens. "feedback.rag_triad." Official API reference. https://www.trulens.org/reference/trulens/feedback/feedback/

[5] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. (2023; revised 2024). "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." arXiv / NAACL 2024. DOI: https://doi.org/10.48550/arXiv.2311.09476 / arXiv: https://arxiv.org/abs/2311.09476

[6] LangChain / LangSmith. "Evaluate a RAG application." Official documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[7] Confident AI / DeepEval. "Answer Relevancy." Official documentation. https://www.confident-ai.com/docs/metrics/single-turn/answer-relevancy-metric

[8] Arize Phoenix. "Evaluate RAG." Official documentation. https://arize.com/docs/phoenix/cookbook/evaluation/evaluate-rag

[9] Tech Fun Magazine. (2026). "RAGの評価指標 ─ 何を・どう測るかを整理する." https://www.techfun.co.jp/services/magazine/generative-ai/rag-evaluation-metrics.html

[10] CCCMKホールディングス TECH LAB. (2024). "RAGのパイプラインを評価するフレームワーク\"RAGAS\"でテストデータの作成から評価までを行ってみました。" https://techblog.cccmkhd.co.jp/entry/2024/05/14/165643

## 更新ログ

- 2026-04-30: 初版作成。RAGAS answer relevancy、TruLens answer relevance、LangSmith/DeepEval/Phoenixの実装例、日本語解説資料を確認し、検索文脈に逃げる回答の評価ルーブリックを整理した。
