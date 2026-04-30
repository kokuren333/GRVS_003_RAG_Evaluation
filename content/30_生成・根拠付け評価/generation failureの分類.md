---
title: "generation failureの分類"
description: "RAGの生成段階で起きるコンテキスト無視、根拠外推論、過剰要約、否定反転、単位・数値誤読、引用ミスを、RAGAS・TruLens・LLM評価論文の評価軸に対応づけて整理する。"
aliases:
  - "generation failure"
  - "RAG生成失敗"
  - "生成段階の失敗分類"
tags:
  - vault/RAG評価
  - 種蒔き/リサーチノート
research_question: "RAGの生成段階で起きるコンテキスト無視、根拠外推論、過剰要約、否定の反転、単位や数値の誤読、引用ミスをどう分類し、どの評価指標で検出するべきか。"
source_policy: "RAGAS公式docs・EACL論文、TruLens公式docs、RAG/LLM hallucination・factual consistency・citation verificationの査読論文またはarXiv論文を優先し、日本語では政府系の生成AIガイドライン・白書でハルシネーションと確認責任の扱いを確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# generation failureの分類

## このノートの問い

RAGの生成段階で起きる失敗、特にコンテキスト無視、根拠外推論、過剰要約、否定の反転、単位や数値の誤読、引用ミスを、どの粒度で分類すれば評価・原因分析・改善に使いやすいかを整理する。RAGAS、TruLens、LLM評価論文では、生成失敗は単なる「誤答」ではなく、faithfulness / groundedness、answer relevance、context use、citation precision / recall、factual consistency など複数の軸に分けて扱われる[1][2][3]。

## 先に要点

- generation failure は「答えが間違っている」だけでなく、「与えられた文脈に忠実でない」「質問に答えていない」「必要情報を落としている」「引用や根拠づけが崩れている」に分けると、RAGのどこを直すべきかが見えやすい[1][2][3]。
- コンテキスト無視と根拠外推論は、RAGASの faithfulness や TruLens の groundedness で主に検出する。どちらも回答内の主張が retrieved context / source material に支持されるかを見る評価である[1][3]。
- 過剰要約は、faithfulness だけでは検出しにくい。文脈にないことを足していなくても、重要条件・例外・範囲を落とすことがあるため、answer completeness、context recall、task-specific rubric を併用する必要がある[1][4]。
- 否定の反転、単位・数値の誤読は、factual consistency 評価では古典的に重要なエラー型であり、FactCC 系の評価データでは否定・数値・日付・固有表現の摂動が検出課題として使われる[5]。
- 引用ミスは、回答本文の正しさとは別軸で評価する。生成検索の検証可能性研究は、引用が主張を支持するか、必要な主張に引用が付いているかを citation precision / citation recall として分ける[6]。
- 日本語資料では、生成AIの出力には事実と異なる内容が含まれうるため、利用者側の確認・検証が必要だというリスク整理が確認できる。ただし、RAGASやTruLensの細かな failure taxonomy は英語の公式docs・論文を主軸に読む必要がある[9][10]。

## 背景

RAG評価では retrieval failure と generation failure を分ける必要がある。検索段階が失敗して必要情報が文脈に入っていない場合と、文脈には答えがあるのに生成モデルが読み違える場合では、改善対象が違うからである。前者は chunking、embedding、reranking、metadata filter、top-k などを見直す。後者はプロンプト、回答形式、根拠制約、引用制約、モデル選択、abstention ルールを見直す。

RAGASの設計はこの分解に近い。context precision / context recall は retrieval 側、faithfulness / answer relevancy などは generation 側の品質を見るために使われる[1][2]。TruLensの RAG Triad も、context relevance、groundedness、answer relevance を分け、検索された文脈が質問に関係するか、回答が文脈に支えられるか、回答が質問に答えているかを別々に見る[3]。

## 基本概念

**Generation failure**

このノートでは generation failure を「必要な文脈がプロンプトに与えられている、または与えられたと仮定して評価する場面で、生成された回答が質問・根拠・引用・数値条件・表現条件を満たさない失敗」と定義する。検索結果が悪くて答えられない場合は retrieval failure だが、検索結果が悪い状況でモデルが無理に断定すれば generation failure も同時に起きる。

**Faithfulness / Groundedness**

Faithfulness は、回答内の主張が与えられた context によって支持されるかを見る。RAGASでは回答を主張に分解し、各主張が retrieved context から推論可能かを判定する[1]。TruLensの groundedness も、回答の各 statement に対して source material 内の supporting evidence を探す考え方を採る[3]。

**Answer relevance**

Answer relevance は、回答が質問に直接答えているかを見る軸である。文脈に忠実でも、質問の要求から外れた説明、周辺情報だけの回答、問いの条件を無視した回答は failure になる[3]。

**Factual consistency**

Factual consistency は、生成文が入力文書や信頼できる参照事実と矛盾しないかを見る。要約評価の文脈では、固有表現、日付、数値、否定、関係などの破綻が典型的な検出対象になる[5]。

**Citation quality**

Citation quality は、引用された文献・文書・段落が回答中の主張を本当に支えているかを見る。回答が事実として正しく見えても、引用が後付けだったり、別の主張を支える文献に紐づいていたりすれば citation failure である[6]。

## 主要論点

### 1. 分類表

| 失敗型 | 典型例 | 主な評価軸 | 主な検出方法 | 改善方向 |
|---|---|---|---|---|
| コンテキスト無視 | 文脈に答えがあるのに、一般知識や事前学習知識で答える | groundedness / faithfulness | claimごとに context support を判定 | 根拠制約、引用必須化、プロンプトで「文脈外は答えない」を明示 |
| 根拠外推論 | 文脈の一部から、書かれていない因果・意図・将来予測を断定する | groundedness / factual consistency | unsupported claim の抽出 | 推論可能範囲の制限、断定語の抑制 |
| 過剰要約 | 条件、例外、少数派ケース、範囲限定を落として短くしすぎる | completeness / context recall / task rubric | 必須論点チェックリスト | 回答スキーマ、必須項目、coverage rubric |
| 否定の反転 | 「推奨しない」を「推奨する」と書く | factual consistency / NLI | contradiction 判定、否定語・モダリティ検査 | 否定・例外を明示抽出してから回答 |
| 単位・数値の誤読 | 5 mgを5 g、30日を30か月、割合と件数を混同 | factual consistency / numeric consistency | 数値・単位ペアの抽出照合 | 数値テーブル化、単位保持、計算検査 |
| 引用ミス | 主張Aに、主張Bしか支えない引用を付ける | citation precision / citation recall | claim-citation-source の三者照合 | 引用単位を段落・文単位に細かくする |
| 質問条件の無視 | 「日本語ソースも確認して」とあるのに英語論文だけで答える | answer relevance / instruction following | 要件チェック | 出力前チェックリスト |
| 文脈間の競合処理失敗 | 古い文書と新しい文書を混ぜ、版の違いを無視する | source priority / temporal consistency | 文書日付・版・優先順位の監査 | source policy と版管理 |

### 2. コンテキスト無視と根拠外推論は近いが同じではない

コンテキスト無視は、回答が retrieval context に十分依存していない失敗である。たとえば、文脈には「2025年版では廃止」とあるのに、モデルが一般知識で「現在も有効」と答える場合である。これは faithfulness / groundedness の低下として観察しやすい[1][3]。

根拠外推論は、文脈を一応使っているが、文脈から許されない結論を足す失敗である。たとえば「A社はB機能を試験中」とだけ書かれているのに、「A社は来年B機能を正式提供する」と断定する場合である。これは文脈に部分的に接地して見えるため、単純な keyword overlap や表面的な relevance では見逃しやすい。

### 3. 過剰要約は「忠実だが不十分」になりうる

過剰要約は、根拠外の内容を足さない点では faithful に見えることがある。しかし、重要な条件や例外を落とすと、実用上は誤解を生む。たとえば「未成年には原則禁止。ただし保護者同意がある場合は例外」とある文脈を「未成年には禁止」とだけ要約すれば、文脈外の虚偽は足していないが、意思決定には不十分である。

このため、過剰要約は faithfulness だけでなく、context recall、response completeness、task-specific rubric で見るべきである。RAGASやTruLensの軸でいえば、faithfulness は「余計なことを言っていないか」に強く、completeness は「必要なことを落としていないか」に近い[1][3][4]。

### 4. 否定・数値・単位は、claim単位より細かい検査が必要になる

否定の反転や数値誤読は、文章全体の意味が似ていても致命的なエラーになる。FactCCは、要約の factual consistency を検出するために、入力文から不整合な文を作る変換を使い、固有表現・数値・日付・否定などの変化を扱う[5]。この発想はRAG回答にもそのまま有用である。

RAG評価で「単位や数値の誤読」を明示的に検出したい場合は、回答と文脈を atomic claim に分けるだけでは足りないことがある。数値、単位、比較語、期間、母集団、条件節を構造化して照合する必要がある。たとえば「100 mg/kg/day」と「100 mg/day」は文字列として近くても、意味は大きく異なる。

### 5. 引用ミスは本文の正誤から独立して評価する

引用ミスには少なくとも3種類ある。第一に、存在する文献を引用しているが、その文献が当該主張を支えていないケース。第二に、回答中の重要主張に引用が付いていないケース。第三に、引用は正しいが、回答生成時にはその文献を実際に使っておらず、後付けで引用したように見えるケースである。

生成検索エンジンの検証可能性研究では、必要な文に引用が付いているか、引用が文を支持しているかを分けて評価する。これは citation recall と citation precision の区別に近い[6]。RAGの回答本文が factual に見えても、引用単位が粗い、出典の該当箇所が違う、複数引用のどれがどの主張を支えるか不明であれば、監査可能性は低い。

### 6. Hallucination taxonomy と RAG評価語彙を対応させる

LLM hallucination の調査論文では、入力や文脈と矛盾する intrinsic hallucination と、入力から支持されない extrinsic hallucination のような区別が使われる[7]。RAGのgeneration failureに引き直すと、文脈と矛盾する回答は contradiction、文脈にない情報を足す回答は unsupported / ungrounded claim として扱うと整理しやすい。

RAGTruthのようなRAG向け hallucination corpus も、retrieved content に対して unsupported または contradictory な主張を注釈する方向で設計されている[8]。したがって、RAGの失敗分類では「真偽」だけでなく、「retrieved context に支持されるか」「retrieved context と矛盾するか」「retrieved context にはないが外部世界では正しい可能性があるか」を分ける必要がある。

## 信頼できるソースの読み方

このテーマでは、ツール公式docs、評価論文、hallucination / factual consistency の論文、日本語の公的資料を役割分担して読むのがよい。

- RAGAS公式docsは、実装上の入力項目、faithfulness の計算イメージ、metrics の名前を確認する一次資料として使う[1]。
- RAGAS論文は、RAG評価を retrieval と generation の複数軸に分ける設計思想を確認する資料として使う[2]。
- TruLens公式docsは、RAG Triad と groundedness の実務的な分解を確認する資料として使う[3]。
- FactCC、hallucination survey、RAGTruth、citation verification 論文は、RAGASやTruLensだけでは細かく名前が付かない失敗型、特に否定・数値・引用・unsupported claim を分類するために使う[5][6][7][8]。
- 日本語の政府系資料は、生成AI出力には誤情報が含まれうるため人間の確認が必要、という利用時のリスク認識を確認するために使う[9][10]。ただし、RAG固有の指標名や分類は英語資料のほうが詳しい。

## 日本語ソースで確認した点

デジタル庁の行政利用向けガイドブックは、生成AIの回答に誤りや不正確な内容が含まれうること、業務利用では出力を鵜呑みにせず確認する必要があることを示す公的資料として参照できる[9]。これは本ノートでいう generation failure を、単なるモデル性能の問題ではなく、運用時の確認・監査対象として扱う理由になる。

総務省の情報通信白書も、生成AIの利活用とリスクを扱う日本語の公的資料として参照できる[10]。ただし、日本語公的資料は「ハルシネーション」「誤情報」「確認責任」の一般的説明が中心で、RAGASの faithfulness や TruLensの groundedness のような評価指標の細部は、公式docs・英語論文に戻って確認する必要がある。

## 限界と未解決問題

- LLM-as-a-judge による failure 判定は、judge model、プロンプト、言語、ドメインによって揺れる。特に日本語では、否定、助詞、数量表現、敬体・常体、専門用語の省略で判定が不安定になりうる。
- faithfulness が高くても、retrieved context 自体が古い・誤っている場合、回答は実世界では間違う。この場合は generation failure だけでなく、source quality / corpus governance の問題として扱う。
- 過剰要約や重要条件の脱落は、自動指標だけでは検出しにくい。高リスク領域では、必須論点リストや人手レビューを併用する必要がある。
- 引用ミスの評価では、引用単位を文書全体、段落、文、表のセル、脚注のどこまで細かく見るかでスコアが変わる。
- 「根拠外推論」と「妥当な推論」の境界はドメイン依存である。法務・医療・社内規程では狭く、一般的な解説記事ではやや広く許容されることがある。

## 次に学ぶべき概念

- faithfulness / groundedness
- answer relevance
- response completeness
- context precision
- context recall
- factual consistency
- atomic claim / atomic fact
- NLI-based evaluation
- numeric consistency
- citation precision
- citation recall
- attribution faithfulness
- unsupported claim
- contradiction
- abstention / answerability
- LLM-as-a-judge calibration

## 関連ノート

- [[retrieval failureの分類]]
- [[faithfulnessと正解性の違い]]
- [[faithfulness指標の読み方]]
- [[generation評価の基本]]
- [[unsupported claimの検出]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「hallucination と unsupported claim」または「source attribution と引用の信頼性」の下に、本ノート `generation failureの分類` を追加する候補。
- 指標別MOCを作る場合は、faithfulness / groundedness、answer relevance、completeness、citation quality、numeric consistency の親項目を作り、本ノートを failure taxonomy の入口として置く候補。
- 失敗モード別MOCを作る場合は、コンテキスト無視、根拠外推論、過剰要約、否定反転、数値・単位誤読、引用ミスを小見出しにする候補。

## 参考文献

[1] Ragas. "Faithfulness." Ragas Documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/

[2] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. 2024. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024: System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[3] TruLens. "The RAG Triad." TruLens Documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] Microsoft Learn. "Retrieval-Augmented Generation (RAG) evaluators." Microsoft Foundry documentation. https://learn.microsoft.com/en-us/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[5] Wojciech Kryscinski, Bryan McCann, Caiming Xiong, Richard Socher. 2020. "Evaluating the Factual Consistency of Abstractive Text Summarization." EMNLP 2020. DOI: https://doi.org/10.18653/v1/2020.emnlp-main.750

[6] Nelson F. Liu, Tianyi Zhang, Percy Liang. 2023. "Evaluating Verifiability in Generative Search Engines." Findings of EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.467

[7] Ziwei Ji et al. 2023. "Survey of Hallucination in Natural Language Generation." ACM Computing Surveys. DOI: https://doi.org/10.1145/3571730

[8] Cheng Niu et al. 2024. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." arXiv. DOI: https://doi.org/10.48550/arXiv.2401.00396

[9] デジタル庁. "行政の進化と革新のための生成AIの調達・利活用に係るガイドブック." 公式資料. https://www.digital.go.jp/news/3579c42d-b11c-4756-b66e-3d3e35175623

[10] 総務省. "令和6年版 情報通信白書." 公式資料. https://www.soumu.go.jp/johotsusintokei/whitepaper/r06.html

## 更新ログ

- 2026-04-30: 初稿作成。RAGAS、TruLens、FactCC、生成検索の引用評価、hallucination survey、RAGTruth、日本語公的資料を確認し、generation failure の分類表を整理した。
