---
title: "context relevanceとanswer relevance"
description: "TruLensのRAG triadにおけるcontext relevance、groundedness、answer relevanceを整理し、RAGAS系指標との対応関係とズレを比較する。"
aliases:
  - "Context RelevanceとAnswer Relevance"
  - "RAG triad"
  - "TruLens RAG triad"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "TruLensのRAG triadにおけるcontext relevance、groundedness、answer relevanceは何を測り、RAGAS指標とはどう対応するのか。"
source_policy: "TruLens公式docs、RAGAS公式docs、ACL/NeurIPS/arXiv論文を優先し、日本語ソースは用語整理と実務的説明の補助として扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# context relevanceとanswer relevance

## このノートの問い

TruLensのRAG triadでいう `context relevance`、`groundedness`、`answer relevance` は、それぞれRAGのどの失敗を検出する指標なのか。さらに、RAGASの `answer relevancy`、`faithfulness`、`context precision` / `context recall`、および近年追加・整理されている `Context Relevance` / `Response Groundedness` 系指標とは、どこまで対応し、どこでズレるのか。

## 先に要点

TruLensのRAG triadは、RAGを「質問 -> 取得文脈 -> 回答」という三角形として見て、取得文脈が質問に合っているか、回答が取得文脈に支えられているか、回答が質問に答えているかを分けて評価する枠組みである[1]。

`context relevance` は検索・取得段階の評価で、各チャンクまたは取得文脈がユーザー入力に関係しているかを見る。ここが低いと、生成器が無関係な文脈を材料にしてもっともらしい誤答を作る危険がある[1]。

`groundedness` は回答と取得文脈の関係を見る。TruLensでは、回答を文または主張に分け、それぞれがソース文脈に支持されるかをLLM judgeで確認する実装が説明されている[2]。

`answer relevance` は回答とユーザー質問の関係を見る。文脈に忠実でも、質問に答えていない回答はここで落ちる。TruLensでは入力と出力の関連性、RAGASでは回答から逆生成した質問と元質問の埋め込み類似度として測る実装が代表的である[1][4]。

RAGAS論文は、RAG評価を「関連して焦点の合った文脈を取得できるか」「LLMがその文脈を忠実に使えるか」「生成品質はよいか」という複数次元に分け、ground truthなしでも評価できる指標群を提案した[3]。この分解はTruLensのtriadとかなり近いが、RAGAS実装では文脈側を `context precision`、`context recall`、NVIDIA系の `Context Relevance` など複数指標に分けて扱う点に注意が必要である[6]。

## 背景

RAGは、パラメトリックな言語モデルだけに知識を頼るのではなく、外部コーパスから文書を検索し、その取得結果を条件として回答を生成する構成である。LewisらのRAG論文は、知識集約型NLPタスクで、生成モデルに非パラメトリックメモリを組み合わせる意義を示した[8]。

ただし、RAGは「検索したから正しい」わけではない。少なくとも次の失敗が分離して起こる。

- 検索が悪い: 質問に必要な文脈を取れていない、またはノイズが混じる。
- 生成が悪い: 取得文脈に書かれていない主張を回答に混ぜる。
- 応答設計が悪い: 文脈には忠実だが、ユーザーの問いに対して不完全・冗長・的外れである。

TruLensのRAG triadは、この3種類の失敗を分けて見るための実務的な評価地図として読める[1]。ARESも、RAG評価を `context relevance`、`answer faithfulness`、`answer relevance` の次元で扱う自動評価フレームワークとして提案されており、この3分割がTruLens固有の用語に閉じないことを示している[7]。

## 基本概念

### Context relevance

`context relevance` は、「取得された文脈がユーザー入力に関係しているか」を測る。TruLens公式docsでは、RAGの最初のステップはretrievalであり、各context chunkが入力queryに関連していることを確認する必要があると説明している[1]。

実務上は、チャンクごとの評価にするか、取得文脈全体の評価にするかで解釈が変わる。チャンクごとに見る場合は「ノイズチャンクの混入」を見つけやすい。取得文脈全体で見る場合は「回答に必要な情報セットが揃っているか」に近づく。

### Groundedness

`groundedness` は、「回答の各主張が取得文脈に支えられているか」を測る。TruLensのRAG triad説明では、回答を個別のclaimに分け、それぞれについて取得文脈内の支持証拠を探すとされる[1]。TruLensのfeedback API説明でも、statementを文に分割し、trivialな文を除外し、LLM providerで各文がsource materialに支持されるかを測る流れが示されている[2]。

RAGASの `faithfulness` はこれに非常に近い。RAGAS公式docsでは、回答のclaimを特定し、それぞれがretrieved contextから推論できるかを確認し、支持されたclaim数を全claim数で割る形で説明している[5]。

### Answer relevance

`answer relevance` は、「最終回答がユーザーの質問に答えているか」を測る。TruLensでは回答と元入力の関連性として扱われる[1]。RAGASの `Answer Relevancy` は、回答から人工的な質問を複数生成し、それらと元のユーザー入力の埋め込みコサイン類似度を平均する[4]。

RAGASの式は次のように読める[4]。

$$
\text{Answer Relevancy} = \frac{1}{N} \sum_{i=1}^{N} \cos(E_{g_i}, E_o)
$$

ここで、$E_{g_i}$ は回答から生成された第 $i$ の質問の埋め込み、$E_o$ は元のユーザー入力の埋め込みである。重要なのは、この指標は事実性そのものを見ない点である。事実として正しくても問いに答えていなければ低くなり、問いには答えていても文脈にない捏造を含む場合は別途faithfulness/groundednessで落とす必要がある[4][5]。

## 主要論点

### TruLens RAG triadとRAGASの対応

| TruLens RAG triad | 主に見る関係 | 代表的なRAGAS対応 | 近いが同一ではない点 |
|---|---|---|---|
| Context Relevance | 質問 ↔ 取得文脈 | Context Precision、Context Recall、NVIDIA系 Context Relevance | TruLensは「各chunkがqueryに関連するか」を強調する。RAGASは順位、参照回答、取得漏れなど複数指標に分解する。 |
| Groundedness | 取得文脈 ↔ 回答 | Faithfulness、NVIDIA系 Response Groundedness | どちらも回答主張が文脈に支持されるかを見る。RAGAS Faithfulnessはclaim比率として説明され、Response Groundednessは0/1/2 judgeを正規化する実装が説明される[5][6]。 |
| Answer Relevance | 質問 ↔ 回答 | Answer Relevancy / Response Relevancy | TruLensはLLM judgeによる入力出力関連性評価、RAGASは逆質問生成と埋め込み類似度が中心。事実性は直接見ない[4]。 |

### Context relevanceとcontext precision/recallのズレ

RAGASの現在のdocsでは、NVIDIA metricsとしての `Context Relevance` は、retrieved contextsがuser inputに関係するかを2つの独立したLLM-as-a-Judge promptで0/1/2評価し、0から1に正規化して平均する指標として説明されている[6]。これはTruLensの `context relevance` と名前も目的も近い。

一方で、RAGASの標準的なRAG指標としては `context precision` と `context recall` も重要である。公式docsは、`context precision` を「取得文脈のうち関連するものがどれだけ上位にあるか」、`context recall` を「必要情報をどれだけ取得できたか」に近いものとして整理している[6]。日本語解説でも、Context Precisionは関連コンテキストが上位に集中しているか、Context Recallは理想回答に必要な情報が取得文脈に含まれているかを見る指標として説明されている[9]。

したがって、TruLensの `context relevance` をRAGASに対応させるときは、単純に1指標へ置換するより、次のように分けると誤解が少ない。

- 「質問に無関係なチャンクが混ざっていないか」: Context Relevance / Context Precision
- 「関連チャンクが上位に来ているか」: Context Precision
- 「必要な根拠を取り漏らしていないか」: Context Recall
- 「ノイズに回答が引っ張られないか」: Noise Sensitivityなどの追加指標

### Groundednessとfaithfulnessの対応

TruLensの `groundedness` とRAGASの `faithfulness` は、RAG triad内で最も対応が明確である。どちらも「回答が取得文脈から支持されるか」を見る[1][5]。

ただし、実装上の差はある。TruLensのfeedback APIは、sourceとstatementを入力し、statementを文単位に分けて支持を評価する説明になっている[2]。RAGASのFaithfulnessは、回答中のclaimを抽出し、各claimがretrieved contextから推論できるかを判定し、支持率としてスコア化する[5]。NVIDIA/RAGAS系の `Response Groundedness` は、claimごとの詳細説明よりも、0/1/2のjudge評価を正規化する軽量な運用指標として説明される[6]。

### Answer relevanceは「正しさ」ではない

`answer relevance` は、回答が質問意図に沿っているかを測るが、根拠の正しさを保証しない。RAGAS公式docsも、Answer Relevancyは事実正確性を評価せず、不完全または不要な詳細を含む回答を減点する指標だと説明している[4]。

このため、answer relevanceだけが高い回答は危険である。たとえば「制度Aの申請期限はいつか」という問いに、回答が期限を明快に述べていればanswer relevanceは高くなりうる。しかし、その期限が取得文脈に存在しないならgroundedness/faithfulnessは低くすべきである。

逆に、groundednessだけが高い回答も不十分である。文脈内の正しい文章を引用していても、質問に必要な結論を出していない、または別トピックの説明をしているならanswer relevanceは低くなる。

## 信頼できるソースの読み方

このテーマでは、一次的に信頼すべきソースは公式docsと査読済みまたは主要会議掲載の論文である。TruLensの用語定義はTruLens公式docsを優先し、RAGASの指標仕様はRAGAS公式docsとACL Anthology掲載論文を優先する[1][3][4][5][6]。

論文利用例としては、RAGAS論文がRAG評価の次元を明示し、ARES論文がcontext relevance、answer faithfulness、answer relevanceを評価軸として採用している点を確認した[3][7]。RAGの背景説明には、RAGという構成自体を定式化したLewisらのNeurIPS論文を使う[8]。

注意点は、docsのバージョン差である。RAGASは時期によって `answer relevance`、`answer relevancy`、`response relevancy` などの呼び名が混在し、Context Relevanceも標準RAG metricsとNVIDIA metricsで位置づけが異なる。実装に落とすときは、論文上の概念名ではなく、使うRAGASバージョンのmetric class、入力スキーマ、必要なLLM/embedding、参照回答の有無を確認する必要がある[4][6]。

## 日本語ソースで確認した点

日本語の信頼できる一次資料は、少なくとも今回の範囲では英語公式docsほど強くない。したがって、日本語ソースは定義の根拠ではなく、日本語での用語説明・実務上の読み替え確認に使った。

Tech Fun Magazineの記事では、Answer Relevancyを「回答がユーザーの質問にどれだけ的確に答えているか」、Faithfulnessを「回答がコンテキストに基づいているか」と整理し、Context Precision/Recallの違いも日本語で説明している[9]。Zennの記事では、RAGAS論文にあるFaithfulness、Answer Relevance、Context Relevanceと、ツール実装で追加・分化したContext Precision/Recallなどの指標の関係が実装目線で整理されている[10]。

これらは公式仕様の代替ではないが、日本語読者向けに「context relevanceは検索側、groundedness/faithfulnessは根拠側、answer relevanceは質問への応答側」と説明する補助資料として有用である。

## 限界と未解決問題

第一に、LLM-as-a-Judgeは評価器自体がモデル依存であり、モデル、プロンプト、温度、スコア規準によって値が揺れる。TruLensやRAGASのスコアは、単独の絶対値よりも、同じ設定での比較、失敗例の抽出、回帰検知に向いている。

第二に、`context relevance` は「関連しているが回答に十分ではない」ケースを取り逃がすことがある。関連チャンクが含まれていても、必要な条件・例外・最新情報が欠けていれば、正しい回答にはならない。この穴はcontext recall、golden dataset、人手レビューで補う必要がある。

第三に、`answer relevance` は問いへの適合度を見るだけで、根拠の有無や事実性を見ない。実運用では、answer relevance、groundedness/faithfulness、context relevance/precision/recallを同時に見て、どの辺で壊れているかを切り分けるべきである。

第四に、日本語RAGでは、チャンク分割、表記ゆれ、敬語・省略、法令・社内規程などの文体差が評価に影響する。英語docsの指標をそのまま使うだけでなく、日本語データで評価プロンプトと失敗例を点検する必要がある。

## 次に学ぶべき概念

- LLM-as-a-Judge
- Faithfulness
- Groundedness
- Context Precision
- Context Recall
- Noise Sensitivity
- Response Relevancy
- Answer Correctness
- RAG評価用golden dataset
- Prediction-powered inference

## 関連ノート

- [[context insufficiencyの検出]]
- [[context precisionの意味]]
- [[context recallの意味]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に、TruLens RAG triad、RAGAS、answer relevance / response relevancy、groundedness / faithfulnessを追加候補として残す。
- 指標別カテゴリを作る場合、本ノートは「RAG評価フレームワーク」または「評価指標の対応表」に置く候補。
- 今後、`RAGASのFaithfulness`、`Context PrecisionとContext Recall`、`LLM-as-a-Judgeの妥当性と限界` が作成されたら相互リンク候補。

## 参考文献

[1] TruLens. "The RAG Triad." TruLens documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[2] TruLens. "trulens.feedback." TruLens API reference. https://www.trulens.org/reference/trulens/feedback/

[3] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024 System Demonstrations, 150-158. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[4] Ragas. "Response Relevancy / Answer Relevancy." Ragas documentation. https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/answer_relevance/

[5] Ragas. "Faithfulness." Ragas documentation. https://docs.ragas.io/en/v0.3.3/concepts/metrics/available_metrics/faithfulness/

[6] Ragas. "Nvidia Metrics: Context Relevance, Response Groundedness." Ragas documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/nvidia_metrics/

[7] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." arXiv:2311.09476. DOI: https://doi.org/10.48550/arXiv.2311.09476

[8] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuettler, Mike Lewis, Wen-tau Yih, Tim Rocktaeschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[9] Tech Fun Magazine. "RAGの評価指標 - 何を・どう測るかを整理する." https://www.techfun.co.jp/services/magazine/generative-ai/rag-evaluation-metrics.html

[10] mizunny. "RAGAS: 9つの指標と評価方法をコードを見ながらざっくり解説する." Zenn. https://zenn.dev/mizunny/articles/cf11a1ab1a5e3a

## 更新ログ

- 2026-04-30: 初版作成。TruLens RAG triad、RAGAS公式docs、RAGAS/ARES論文、日本語解説ソースを確認し、指標対応表を整理。
