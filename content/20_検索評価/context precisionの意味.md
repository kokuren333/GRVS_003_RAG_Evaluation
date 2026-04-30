---
title: "context precisionの意味"
description: "RAG評価におけるcontext precisionを、Ragas、DeepEval、情報検索のPrecision@K・Average Precision・nDCGとの関係から整理する。"
aliases:
  - "context precision"
  - "contextual precision"
  - "コンテキスト精度"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - RAG
  - 評価指標
  - 情報検索
research_question: "検索されたコンテキストが質問に対してどれだけ関連文書を上位に置けているかを、Ragas context precision、DeepEval contextual precision、IR指標との関係でどう理解すればよいか。"
source_policy: "RAG評価ツールの公式ドキュメント、RAGAS論文、情報検索評価の標準的教材・TREC/NTCIR公式資料を優先し、日本語ソースはNTCIR公式資料を中心に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# context precisionの意味

## このノートの問い

RAG評価でいう **context precision** は、「検索されたコンテキスト集合のうち何割が関連しているか」だけでなく、「関連するコンテキストが検索結果の上位に置かれているか」を見る指標として使われることが多い。このノートでは、Ragas の context precision、DeepEval の contextual precision、古典的な情報検索（IR）の Precision@K、Average Precision、nDCG との関係を整理する。

## 先に要点

- Ragas の context precision は、検索器が関連チャンクを非関連チャンクより上位に置けているかを評価する指標で、各順位 \(k\) の precision@k を関連チャンクだけで平均する Average Precision 型の式で説明されている[1]。
- DeepEval の contextual precision も、LLM-as-a-judge で各 retrieved context node の関連性を判定し、関連ノードが上位にあるほど高くなる累積 precision 型の式を使う[2]。
- IRの用語でいうと、context precision は単純な Precision@K よりも **Average Precision (AP)** に近い。Precision@K は上位K件に関連文書が何件あるかだけを見るが、APは関連文書が現れた順位ごとの precision を平均するため、同じ関連文書数でも上位に寄っているほど高くなる[4][5]。
- context precision は「検索された候補の並びの良さ」を見る指標であり、「必要な情報を漏れなく検索できたか」は context recall や Recall@K で別に見る必要がある[4][6]。
- RAG評価ツールでは、関連性ラベルを人手ではなく LLM judge、参照回答、生成回答、参照コンテキスト、ID一致などから作ることがある。そのため、スコアは検索器だけでなく、評価用プロンプト、参照データ、チャンク粒度、LLM judge の安定性にも依存する[1][2][3]。

## 背景

RAGでは、回答生成の前に検索器が文書・チャンク・ノードを取り出し、それをLLMへコンテキストとして渡す。検索器が不適切な情報を上位に出すと、LLMは不要な文脈にトークンを使い、根拠の弱い回答や幻覚を起こしやすくなる。RAGAS論文も、RAG評価では「検索器が関連し焦点の合ったコンテキストを識別できるか」「LLMがそのコンテキストを忠実に使えるか」「生成品質はどうか」を分けて見る必要があると述べている[3]。

このうち context precision は、主に検索器・リランキング・コンテキスト組み立ての評価に使う。質問に対して本当に役立つチャンクが上位に並んでいるなら高く、役立つチャンクが後ろに押し下げられているなら低くなる。

## 基本概念

### Precision@K

古典的な情報検索では、precision は「検索された文書のうち関連文書である割合」、recall は「関連文書全体のうち検索された割合」と定義される[4][5]。

\[
\mathrm{Precision@K} = \frac{\text{上位K件に含まれる関連文書数}}{K}
\]

Precision@K は「上位K件のノイズの少なさ」を見るには分かりやすい。しかし、上位5件に関連文書が3件ある場合、順位が 1,2,3 位でも 3,4,5 位でも Precision@5 は同じ 0.6 になる。つまり、順位の細かな良し悪しを十分には反映しない。

### Average Precision

Average Precision は、関連文書が出現した順位だけで precision@k を計算し、それを平均する[4][5]。

\[
\mathrm{AP@K} =
\frac{\sum_{k=1}^{K} \mathrm{Precision@k} \cdot rel_k}
{\sum_{k=1}^{K} rel_k}
\]

ここで \(rel_k\) は、順位 \(k\) の文書が関連していれば 1、そうでなければ 0 とする。Ragas と DeepEval が説明する context precision / contextual precision は、この AP 型の考え方に近い[1][2]。

### nDCG

nDCG は、関連・非関連の2値だけでなく、「高適合」「部分適合」のような段階的関連性を扱うランキング指標である。Manning らの情報検索教材では、nDCG は非2値の関連性を扱うために設計され、上位 \(k\) 件に対して評価されると説明されている[4]。RAGで「完全に答えの根拠になる」「一部だけ役立つ」「背景情報にすぎない」といった段階を付けたい場合は、context precision より nDCG 型の評価が合うことがある。

## 主要論点

### 1. Ragas context precision は「関連チャンクの上位配置」を測る

Ragas公式ドキュメントは、context precision を「検索されたコンテキスト内で、関連チャンクが上位に置かれている程度」を評価する指標として説明している[1]。式は、各順位の precision@k に関連性指標 \(v_k\) を掛け、上位K件中の関連アイテム数で割る形で示されている[1]。

したがって、Ragas context precision の直感は次のように読める。

- 1位が関連、2位が非関連なら高い。
- 1位が非関連、2位が関連なら、関連チャンク数が同じでも低い。
- 上位に不要チャンクが混ざるほど、後続の関連チャンクの precision@k が下がる。

Ragasには複数の変種がある。参照回答がある場合は `ContextPrecision` が各 retrieved context と reference を比較する。参照回答がない場合は、生成された response と retrieved contexts を比較する `ContextUtilization` や、legacy API の `LLMContextPrecisionWithoutReference` が使われる。参照コンテキストがある場合は非LLM類似度やID一致を使う選択肢もある[1]。

注意点として、Ragasの `IDBasedContextPrecision` は、検索された context ID が reference context ID に含まれる割合として説明されており、上位順位を反映するAP型の context precision とは性質が異なる[1]。IDで厳密に照合できるベンチマークでは有用だが、「関連文書をどれだけ上に置いたか」を見るなら順位を考慮する別指標も併用する必要がある。

### 2. DeepEval contextual precision もAP型だが、LLM judge依存が明示されている

DeepEval / Confident AI の公式ドキュメントでは、contextual precision は single-turn RAG metric であり、LLM-as-a-judge を使って retriever が retrieved context を query に対してどれだけよく順位付けしたかを評価すると説明されている[2]。必須入力は `input`、`expected_output`、順位順の `retrieval_context` である[2]。

DeepEvalの式も、各順位 \(k\) までの関連ノード数を \(k\) で割った値に、その順位の関連性 \(r_k\) を掛け、関連ノード数で正規化する形である[2]。これは「関連ノードが出た時点の precision を平均する」というAP型の読み方で理解できる。

実務上の違いは、DeepEvalが評価器としてのLLMやしきい値、評価テンプレートを明示的に設定対象にしている点である[2]。つまり、DeepEval contextual precision は検索器のスコアであると同時に、「LLM judge が expected_output に照らしてその context node を役立つと見なしたか」のスコアでもある。

### 3. context precision と context recall は別物

context precision が高くても、必要情報を取りこぼしている可能性は残る。たとえば、質問に答えるには3つの根拠文書が必要なのに、上位2件だけが関連していて3件目が検索されていない場合、上位にノイズが少ないので precision は高く見える。しかし、答えに必要な根拠の網羅性は低い。

IRのprecisionとrecallは、関連文書の「提示したものの正確さ」と「全体から拾えた割合」を別々に測る指標であり、用途によって重視度が変わる[4][5]。NTCIRの日本語解説でも、検索有効性は precision と recall で評価され、recall にはデータベース中の全関連文書数が必要であるため、標準的テストコレクションが重要だと説明されている[6]。

RAG評価でも同じで、context precision は「渡したコンテキストの質・順序」、context recall は「答えに必要な根拠を拾えているか」を見る。どちらか一方だけで検索器を評価すると、上位はきれいだが根拠が足りない、または根拠は多いがノイズも多い、という失敗を見落とす。

### 4. チャンク粒度と関連性判定がスコアを大きく動かす

context precision の単位は、文書全体ではなく、RAGパイプラインが `retrieved_contexts` として渡すチャンク・ノードであることが多い。チャンクが大きすぎると、1つのチャンク内に関連部分と無関係部分が混在し、関連性判定が曖昧になる。チャンクが小さすぎると、単独では答えに役立つか判断しづらくなり、必要な複数チャンクの組み合わせを評価しにくくなる。

さらに、人手の適合判定でも揺れは避けられない。Manning らは、関連性判定は人間による時間のかかる作業であり、大規模コレクションでは通常 pooling によって一部文書だけを判定すると説明している[4]。LLM-as-a-judge を使う場合も同様に、判定基準、プロンプト、モデル、参照回答の品質によってスコアが揺れる。

## 信頼できるソースの読み方

- Ragas や DeepEval のようなツール固有の意味は、まず公式ドキュメントを読む。名前が似ていても、入力列、参照データ、式、LLM judge の使い方が違うためである[1][2]。
- RAG評価全体の位置づけは、RAGAS論文のような一次論文で確認する。RAGASは、検索・利用・生成の複数側面を分けて評価する枠組みとして提案されている[3]。
- 指標の数理的な意味は、IRの標準教材・TREC資料で確認する。Precision@K、AP/MAP、nDCGはRAG以前から検索評価で使われてきた指標であり、context precisionを理解する土台になる[4][5]。
- 日本語検索や日本語資料を扱う場合は、NTCIRのような日本語・多言語情報検索評価の公式資料を確認する。日本語では語分割、混在言語、適合判定データの作り方が評価に影響する[6][7]。

## 日本語ソースで確認した点

NTCIR Project の日本語ページでは、情報検索用テストコレクションは、文書集合、検索要求、各検索要求に適合する正解文書リストから構成され、複数の検索手法の比較や評価の信頼性向上に使われると説明されている[6]。また、検索有効性は precision と recall によって評価され、precision は検索された文書中のレレバントな文書数の割合、recall はデータベース中の全レレバント文書のうち検索された割合とされている[6]。

NTCIR-2 の日本語タスク説明では、適合性判定者が検索結果文書の適合性を判定し、その正解文書リストに基づいて、平均精度、11点補間精度、上位5・10・15・20・30・100文献時点の精度、R精度などを算出すると説明されている[7]。これは、RAGのcontext precisionを読む際にも、単なる「精度」ではなく、順位付き検索結果に対する評価として理解すべきことを補強する。

## 限界と未解決問題

- context precision は、上位に置かれたチャンクが「質問に関連するか」を見るが、LLMが実際にその根拠を正しく使ったかは faithfulness / groundedness 側の問題である。
- AP型のcontext precisionは2値関連性を前提にしやすい。部分的に役立つチャンクや、複数チャンクが組み合わさって初めて役立つケースでは、nDCGやペア単位・回答根拠単位の評価が必要になる。
- LLM judgeで関連性を判定する場合、評価モデルが質問・参照回答・候補チャンクのどの情報を重視するかによってスコアが変わる。評価プロンプトと少量の人手監査を固定しないと、時系列比較が不安定になる。
- RAGでは、検索順位だけでなく、重複チャンク、近すぎるチャンク、引用可能性、コンテキストウィンドウ内の配置、メタデータの信頼性も回答品質に影響する。context precisionだけではこれらを十分に表せない。

## 次に学ぶべき概念

- context recall
- faithfulness / groundedness
- answer relevancy
- Precision@K
- Average Precision / MAP
- nDCG
- MRR
- relevance judgment
- pooling
- LLM-as-a-judge
- chunking strategy
- reranking

## 関連ノート

- [[context insufficiencyの検出]]
- [[context recallの意味]]
- [[context relevanceとanswer relevance]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「context precision と context recall」配下に、このノート `context precisionの意味` を追加する候補。
- 「retrieval と generation の分離評価」配下にも、検索器評価の基本ノートとして追加する候補。
- 将来 `context recallの意味`、`faithfulnessとgroundednessの違い`、`RAG評価におけるLLM-as-a-judge` が作成されたら、RAG評価指標の基礎クラスタとしてまとめる候補。

## 参考文献

[1] Ragas. "Context Precision." Ragas documentation. https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/context_precision/

[2] Confident AI / DeepEval. "Contextual Precision." Confident AI Docs. https://www.confident-ai.com/docs/metrics/single-turn/contextual-precision-metric

[3] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217. DOI: https://doi.org/10.48550/arXiv.2309.15217

[4] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schuetze. *Introduction to Information Retrieval*. Cambridge University Press, 2008. Official online edition, Chapter 8. https://nlp.stanford.edu/IR-book/html/htmledition/evaluation-in-information-retrieval-1.html

[5] NIST TREC. "Common Evaluation Measures." TREC Proceedings appendix. https://trec.nist.gov/pubs/trec20/appendices/measures.pdf

[6] NTCIR Project. "テストコレクションって何？" National Institute of Informatics. https://research.nii.ac.jp/ntcir/outline/whatis-ja.html

[7] NTCIR Project. "NACSIS-Test Collection Task Description." National Institute of Informatics. https://research.nii.ac.jp/ntcir/ntcir-ws2/task-ja.html

## 更新ログ

- 2026-04-30: 初版作成。Ragas、DeepEval、RAGAS論文、IR標準教材、TREC、NTCIR資料を確認し、context precisionをAP型のランキング指標として整理した。
