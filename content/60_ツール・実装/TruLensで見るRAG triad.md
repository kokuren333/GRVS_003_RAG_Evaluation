---
title: "TruLensで見るRAG triad"
description: "TruLens公式docsに基づき、RAG triadのcontext relevance、groundedness、answer relevanceと、フィードバック関数・セレクタ・トレースの使い方を整理する。"
aliases:
  - "TruLens RAG triad"
  - "RAG triad"
  - "RAGトライアド"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "TruLensのcontext relevance、groundedness、answer relevance、フィードバック関数、トレースはRAG評価でどう使うのか。"
source_policy: "TruLens公式docsとAPI referenceを一次資料にし、RAG元論文、Microsoft Learn日本語版、国内のTruLens解説を補助資料として確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# TruLensで見るRAG triad

## このノートの問い

TruLensのRAG triadでいう context relevance、groundedness、answer relevance は、それぞれRAGパイプラインのどの失敗を見ているのか。さらに、TruLensのフィードバック関数、セレクタ、トレースを使うとき、どのデータをどの評価関数へ渡すべきなのかを整理する。

## 先に要点

TruLensのRAG triadは、RAGを「質問」「検索・取得されたcontext」「最終回答」の三角形として見て、質問とcontext、contextと回答、質問と回答の3辺を別々に評価する考え方である[1]。

context relevanceは、取得された各chunkが入力queryに関係しているかを見る。これは主にretrieval側の失敗、つまり無関係な文書をLLMへ渡してしまう問題を検出する[1]。

groundednessは、回答中の主張が取得contextに支えられているかを見る。TruLens公式docsでは、回答を個別claimに分け、retrieved context内にsupporting evidenceがあるかを探す評価として説明されている[1]。

answer relevanceは、最終回答が元の質問に有用に答えているかを見る。contextに忠実でも、質問の意図から外れていればこの辺で落ちる[1]。

TruLensでは、評価ロジックはFeedbackまたはmetricとして定義し、`.on_input()`、`.on_output()`、`.on_context()`、`.on(...)` などのセレクタで、記録されたapp recordやspan属性から評価対象を選ぶ[2][3]。

トレースは単なる可視化ログではなく、retrieval、reranking、generation、tool callなど内部componentを評価対象にするための前提である。TruLensのinstrumentationはOpenTelemetry互換で、入力、出力、内部処理、performance metricsを追跡できる[4]。

## 背景

RAGは、LLMのパラメータ内知識だけに頼らず、外部の非パラメトリックな知識源を検索して生成に使う設計である。LewisらのRAG論文は、知識集約型タスクにおいて、事前学習済みモデルの知識アクセスや更新、provenanceが課題であることを背景に、検索と生成を組み合わせる方式を示した[8]。

ただし、RAGにすればハルシネーションが消えるわけではない。検索が不十分なら必要な根拠が入らず、検索がノイズを含めば回答に混入し、生成段階でcontext外の事実を足すこともある。TruLensのRAG triadは、この失敗を「retrievalの質」「contextへの忠実性」「質問への応答性」に分解して観察するための実務的な枠組みである[1]。

## 基本概念

### Context relevance

context relevanceは、queryとretrieved contextの関係を見る。TruLens公式docsは、RAGの最初のステップであるretrievalを検証するため、各context chunkがinput queryに関連しているかを確認する必要があると説明する[1]。無関係なcontextは、LLMがもっともらしいが根拠の薄い回答を作る材料になりうる。

典型的な使い方は、入力queryを `.on_input()` で取り、context selectorで取得chunkを取り、chunkごとのスコアを平均する形である。API referenceでは `context_relevance_with_cot_reasons(question, context, ...)` が、質問に対するcontextの関連性をchat completion modelで判定し、理由も返す関数として示されている[2]。

### Groundedness

groundednessは、retrieved contextとfinal answerの関係を見る。TruLens公式docsでは、LLMは与えられた事実から逸脱し、誇張や正しそうな拡張をすることがあるため、回答を個別claimへ分け、それぞれについてretrieved context内のsupporting evidenceを探すと説明されている[1]。

実装上は、source/contextとstatement/answerを評価関数へ渡す。`groundedness_measure_with_cot_reasons` 系の関数は、source materialがstatementをsupportするかを0.0から1.0のスコアと理由で返す評価として読める[2]。回答不能時の扱いまで含めたい場合は、`groundedness_measure_with_cot_reasons_consider_answerability` のようにquestionも渡すvariantがある[2]。

### Answer relevance

answer relevanceは、queryとfinal answerの関係を見る。TruLens公式docsは、最終回答が元のuser inputに関連しているかを評価すると説明している[1]。これは事実性そのものではなく、質問への応答性の評価である。

API referenceでは `relevance_with_cot_reasons(prompt, response, ...)` が、responseのpromptへの関連性をchat completion modelで判定し、chain-of-thought styleの理由を返す関数として示されている[2]。RAGでは通常、`.on_input()` と `.on_output()`、またはshortcutの `.on_input_output()` で使う。

## 主要論点

### 1. triadは「正解性」ではなく失敗箇所の切り分けである

3つのスコアが高い場合、TruLens公式docsは「知識ベースの限界内でhallucination free」と言える、という強い説明をしている[1]。ただし、これは「corpusが正確であるなら」という条件付きの主張として読むべきである。古い文書、誤った社内FAQ、権限違反で見えてはいけない文書がcontextに入れば、groundednessが高くても現実世界で正しい回答とは限らない。

したがって、RAG triadは最終的な正解性判定ではなく、少なくとも次のように原因を分解する診断表として使うのが実務的である。

| 観察される状態 | 読み方 |
|---|---|
| context relevanceが低い | 検索query、embedding、chunking、reranking、filteringを疑う |
| groundednessが低い | prompt、引用制約、回答生成、context圧縮、tool result利用を疑う |
| answer relevanceが低い | 質問解釈、回答方針、過剰な要約、別トピックへの逸脱を疑う |
| 3つとも高いが人間評価で低い | corpus品質、最新性、タスク仕様、ground truthとの不一致を疑う |

### 2. Feedback functionは「評価関数」と「入力選択」を分けて考える

TruLensの重要点は、評価関数そのものよりも、何を評価関数へ渡すかである。Feedback selectors guideは、feedback selectionを「applicationのどのcomponentを評価するか決める過程」と説明し、複雑なLLM appではplanning、retrieval、tool selection、synthesisなど各componentがエラー源になりうるとする[3]。

そのため、同じ `relevance_with_cot_reasons` でも、`.on_input_output()` ならanswer relevanceに近く、`.on_input().on(context)` ならcontext relevanceに近い評価になる。関数名だけで評価対象を判断せず、selectorとaggregateを含めて読む必要がある。

典型構成は次のように整理できる。

```python
import numpy as np
from trulens.core import Feedback

f_answer_relevance = (
    Feedback(provider.relevance_with_cot_reasons, name="Answer Relevance")
    .on_input_output()
)

f_context_relevance = (
    Feedback(provider.context_relevance_with_cot_reasons, name="Context Relevance")
    .on_input()
    .on(context)
    .aggregate(np.mean)
)

f_groundedness = (
    Feedback(provider.groundedness_measure_with_cot_reasons, name="Groundedness")
    .on(context.collect())
    .on_output()
)
```

この例では、answer relevanceはrecordのmain input/output、context relevanceはinputと各context chunk、groundednessはcontext全体とoutputを使う。TruLensのselector referenceも、record input、record output、contextを選ぶselectorを提供し、contextについてはlist全体を一度に渡すか、各要素を個別評価して集約するかを `collect_list` で分ける説明をしている[5]。

### 3. traceはRAG triadを内部componentへ接続するために使う

TruLensのinstrumentation overviewは、TruLensをRAGやagentを含むLLM applicationのinstrument/evaluate用frameworkとし、OpenTelemetry互換で他のobservability systemと相互運用できると説明する[4]。さらに、instrumentationで取得した属性がfeedback functionの評価対象として利用可能になり、retrieved contextsをinstrumentすれば、それらをrelevanceやgroundedness評価に使えると説明している[4]。

つまり、traceの実務的な意味は次の3つである。

- どのqueryからどのretrieval callが起き、どのcontextが返ったかを残す。
- そのcontextが、最終answerやtool resultにどう使われたかを後から見る。
- feedback selectorで、record全体ではなく特定のspan属性やcontextだけを評価対象にできる。

Trace selectorのAPI referenceには、trace eventsをcompressed JSONへ変換してtoken使用量を減らしつつ重要情報を残す `to_compressed_json` も示されている[5]。agentic RAGでは、回答だけでなくtool selection、tool calling、plan adherenceなどtrace全体を評価するmetricも使えるが、通常のRAG triadではまずquery、context、answerの3点が正しく記録されているかを確認するのが先である。

### 4. 保存先とdashboardは評価運用の一部である

TruLensは評価結果を記録し、leaderboardやdashboardで比較する用途を想定している。logging guideによれば、既定ではcurrent working directoryの `default.sqlite` に全dataが記録され、SQLiteのほかSQLAlchemy互換databaseを使える[6]。実験を比較する場合は、app name、app version、prompt version、chunking設定、embedding modelなどのmetadataを揃えておかないと、triad scoreの差が何に由来するか読みにくい。

## 信頼できるソースの読み方

このテーマでは、TruLensの用語とAPIはTruLens公式docsを最優先する。特にRAG triadの定義、feedback関数名、selector、instrumentation、loggingは実装依存であり、blog記事より公式referenceを優先する[1][2][3][4][5][6][7]。

RAGという設計思想の背景には、LewisらのRAG論文を置く。ただし、同論文はTruLensの評価APIを定義するものではないため、RAG triadの出典としてではなく、検索拡張生成というアーキテクチャの背景説明に使う[8]。

Microsoft LearnのRAG evaluator資料は、TruLensとは別製品だが、日本語でretrieval、groundedness、relevanceを分けて説明しており、用語の読み替えと日本語表現の補助に有用である[9]。国内のTruLens用語解説は、公式docsの代替ではなく、日本語読者向けの概念確認として限定的に使う[10]。

## 日本語ソースで確認した点

Microsoft Learn日本語版では、RAG evaluatorが「取得結果の関連性」「接地ドキュメントに関する生成応答の一貫性」「クエリに対する最終応答の関連性」という3側面を扱うと説明している[9]。これはTruLensのcontext relevance、groundedness、answer relevanceとほぼ同じ切り分けとして読める。

同資料では、Groundednessは生成応答が特定contextにどの程度合っており、context外の内容を作らないかを測るものとして説明される[9]。また、Relevanceはqueryに対する応答の精度、完全性、直接的関連性を見るとされており、answer relevanceを「事実性」ではなく「質問への適合」と読む補助になる[9]。

日本語のTruLens用語解説では、TruLensをLLMアプリの評価・フィードバック収集・監視を行うオープンソースツールとし、RAGトライアドを「コンテキスト関連性」「根拠性」「回答関連性」と訳している[10]。ただし、実装詳細や最新API名は公式docsで確認する必要がある。

## 限界と未解決問題

LLM-as-a-judge型のfeedback functionは、judge model、prompt、temperature、criteria、few-shot examplesに依存する。TruLens API referenceでも、`criteria`、`additional_instructions`、`examples`、`min_score_val`、`max_score_val`、`temperature` などの引数が評価の設定として示されている[2]。そのため、スコアは絶対値としてより、同一条件下の比較や失敗例の抽出に使う方が安定する。

groundednessはcorpusの正しさを保証しない。誤ったcontextに忠実な回答はgroundedではあるが、正しいとは限らない。逆に、contextが不足していてもモデルの事前知識で正しい回答が出る場合、answer relevanceは高くてもgroundednessは低くなる。

context relevanceはrecall不足を直接保証しない。取得されたchunkがすべて関連していても、必要なchunkが欠けていれば回答は不完全になる。この不足はcontext recall、golden dataset、人間レビュー、document retrieval metricsなどで別に見る必要がある。

traceは便利だが、記録対象を設計しないと評価に使えない。retrieverの戻り値、reranker後の順位、context compression後の本文、最終promptなど、どの段階をspan属性として残すかを事前に決める必要がある。

## 次に学ぶべき概念

- LLM-as-a-Judge
- feedback selector
- OpenTelemetry trace
- span attribute
- context precision
- context recall
- groundednessとfaithfulness
- answer relevanceとanswer correctness
- RAG評価用golden dataset
- trace compression
- app version / prompt version管理

## 関連ノート

- [[RAG失敗事例の事後分析]]
- [[プロンプトインジェクションとRAG]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAGが安全性を上げる条件]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の主要テーマに「TruLens RAG triad」「RAG評価ツール」「traceを使ったRAG評価」を追加候補として残す。
- 「grounding と faithfulness」または「LLM-as-a-judge の妥当性と限界」の近くに、本ノート `TruLensで見るRAG triad` を追加候補として置く。
- ツール別MOCを作る場合は、TruLens、RAGAS、DeepEval、Azure AI Foundry evaluatorを比較する節の起点にする。

## 参考文献

[1] TruLens. "The RAG Triad." TruLens documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[2] TruLens. "trulens.feedback." TruLens API reference. https://www.trulens.org/reference/trulens/feedback/

[3] TruLens. "Feedback Selectors." TruLens documentation. https://www.trulens.org/component_guides/evaluation/feedback_selectors/

[4] TruLens. "Instrumentation Overview." TruLens documentation. https://www.trulens.org/component_guides/instrumentation/

[5] TruLens. "trulens.core.feedback.selector." TruLens API reference. https://www.trulens.org/reference/trulens/core/feedback/selector/

[6] TruLens. "Where to Log." TruLens documentation. https://www.trulens.org/component_guides/logging/where_to_log/

[7] TruLens. "trulens.feedback.feedback: rag_triad." TruLens API reference. https://www.trulens.org/reference/trulens/feedback/feedback/

[8] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020 / arXiv:2005.11401. https://doi.org/10.48550/arXiv.2005.11401

[9] Microsoft Learn. "生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター - Microsoft Foundry." https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[10] AI Reboot. "TruLensとは？わかりやすく解説." https://ai-reboot.io/glossary/trulens

## 更新ログ

- 2026-04-30: 初稿作成。TruLens公式docs/API reference、RAG元論文、Microsoft Learn日本語版、国内TruLens解説を確認し、RAG triad、feedback function、selector、trace利用を整理した。
