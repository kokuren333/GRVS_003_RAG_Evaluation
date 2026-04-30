---
title: "Azure AI FoundryのRAG評価"
description: "Microsoft Foundry / Azure AI FoundryのRAG evaluatorが見るretrieval quality、groundedness、relevance、安全性評価を整理する。"
aliases:
  - "Azure AI FoundryのRAG評価"
  - "Microsoft FoundryのRAG evaluators"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/評価
  - topic/AzureAIFoundry
research_question: "MicrosoftのRAG evaluatorsはretrieval quality、groundedness、relevance、安全性をどのように分けて評価するのか。"
source_policy: "Microsoft Learn公式資料を一次資料として優先し、SDK/APIリファレンス、RAG原論文、LLM-as-a-judgeと生成検索の検証可能性に関する査読・会議論文で補助した。日本語ソースはMicrosoft Learn日本語版を確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# Azure AI FoundryのRAG評価

## このノートの問い

Microsoft Foundry / Azure AI FoundryのRAG evaluatorは、RAGシステムの何を測っているのか。特に retrieval quality、groundedness、relevance、安全性評価を、RAGの開発・検証でどう使い分ければよいのかを整理する。

## 先に要点

- Microsoft LearnのRAG evaluatorは、RAGを「検索プロセス」と「最終応答」に分けて評価する。検索側は `Document Retrieval` と `Retrieval`、応答側は `Groundedness`、`Groundedness Pro`、`Relevance`、`Response Completeness` が中心である[1]。
- `Document Retrieval` は、人間が付けたクエリ関連性ラベル、つまり qrels / ground truth があるときに、Fidelity、NDCG、XDCG、Max Relevance、Holes などで検索品質を測る。`Retrieval` は ground truth がないとき、LLM judgeで取得コンテキストがクエリにどれだけ役立つかを1-5スケールで見る[1]。
- `Groundedness` は「回答が与えられたcontextに支えられているか」を見る精度寄りの評価で、事実として正しいかではなく、提示された根拠から検証できるかを重視する。`Response Completeness` はground truthに対して重要情報を落としていないかを見る再現率寄りの評価で、両者は補完関係にある[1]。
- `Relevance` は回答がクエリに直接・完全・正確に答えているかを見る。ground truthがないシステム評価では有用だが、根拠に忠実かどうかは `Groundedness` と分けて見る必要がある[1]。
- 安全性評価はRAG evaluatorそのものとは別枠で、ヘイト/不公平、性的、暴力、自傷、保護された素材、直接・間接jailbreak、コード脆弱性、根拠のない属性推論などを扱う。RAGでは、検索文書に埋め込まれた間接プロンプト攻撃や、文脈にない個人属性推論が特に関係する[4]。
- Microsoftの透明性ノートは、安全性評価を単独のデプロイ判定に使わず、ドメイン専門家と人間レビューを含むリスク管理の一部として使うよう明示している。対象範囲や言語、偽陽性・偽陰性の制約もある[5]。

## 背景

RAGは、パラメトリックな言語モデルの知識だけに頼らず、外部文書やインデックスから取得した非パラメトリックな知識を使って応答を生成する設計である。LewisらのRAG論文は、RAGを「事前学習済みseq2seqモデル」と「dense vector indexに置かれたWikipediaなどの外部メモリ」を組み合わせる方法として示し、知識集約型タスクで有効性を検証した[8]。

ただし、RAGは「検索したから正しい」わけではない。検索が外れる、関連文書が下位に沈む、無関係文書が混ざる、生成モデルが文書外の内容を足す、質問には答えているが根拠がない、根拠はあるが危険な応答になる、という失敗が別々に起きる。そのためAzure AI FoundryのRAG評価は、retrieval、grounding、relevance、completeness、安全性を別の評価軸として扱う[1][4]。

## 基本概念

**Process evaluation**

RAGパイプラインの途中、特に文書取得ステップを評価する考え方。Microsoft Learnでは `Document Retrieval` と `Retrieval` がこのカテゴリに置かれている。検索が悪いと、コーパス固有知識を必要とする回答では、生成モデルが満足な答えを返しにくくなる[1]。

**System evaluation**

最終応答の品質を評価する考え方。`Groundedness`、`Groundedness Pro`、`Relevance`、`Response Completeness` がこれに当たる。回答がcontextに支えられているか、質問に答えているか、ground truthの重要情報を欠いていないかを分けて見る[1]。

**Document Retrieval**

検索結果を、人間ラベル付きの `retrieval_ground_truth` と `retrieved_documents` で比較する評価。NDCGは関連文書が理想的順位に近いか、Holesは関連性判断が欠けている文書数を示す。パラメータスイープ、たとえば検索方式、`top_k`、chunk sizeの調整に使いやすい[1]。

**Retrieval**

ground truthラベルがない場合に、`query` と `context` を入力し、取得されたcontext chunksが質問に答えるのにどれほど関連するかをLLM judgeで評価する。`Document Retrieval` より粗いが、ラベル作成前の開発初期や継続評価で使いやすい[1][3]。

**Groundedness / Groundedness Pro**

`Groundedness` は回答が与えられたcontextに整合し、文書外の内容を捏造していないかを1-5スケールで見る。`Groundedness Pro` はAzure AI Content Safetyサービスを使う厳密なgroundedness判定で、数値ではなくbooleanに近い出力を返す[1]。

**Relevance**

`query` と `response` を入力し、回答がユーザーの問いにどの程度正確・完全・直接に対応しているかを評価する。回答が質問に答えていない問題を拾えるが、回答の主張がcontextに支えられているかは `Groundedness` で別に見る[1]。

**Risk and safety evaluators**

安全性評価は、内容リスクや攻撃耐性を評価する別カテゴリである。Microsoft Learnは、ヘイト/不公平、性的、暴力、自傷、保護された素材、直接・間接jailbreak、コード脆弱性、根拠のない属性推論などを列挙している[4]。

## 主要論点

### retrieval qualityは「ラベルあり」と「ラベルなし」で選ぶ

検索品質のボトルネックを詰めたいなら、まずラベルの有無で evaluator を分ける。qrels相当の人間ラベルがあるなら `Document Retrieval` を使い、NDCGやMax Relevanceでランキング品質を見られる。ラベルがないなら `Retrieval` を使い、取得contextが質問に役立つかをLLM judgeで見る[1]。

実務上は、`Retrieval` だけで検索パラメータを最終決定しない方がよい。LLM judgeは説明付きで扱いやすいが、評価者モデルの振る舞いに依存する。重要な本番RAGでは、代表クエリに人間の関連性ラベルを付け、`Document Retrieval` と人間レビューで検索の回帰テストを作る方が堅い[1][9]。

### groundednessは「正解性」ではなく「与えた根拠への忠実性」

Microsoftの `GroundednessEvaluator` は、回答中の主張がsource contextで裏付けられるかを見る。APIリファレンスも、たとえLLMの応答が事実として正しくても、提供されたsourceから検証できなければungroundedと見なされる、と説明している[3]。

この区別はRAG評価では重要である。たとえば回答が現実には正しいが、検索結果にその根拠がないなら、RAGシステムとしては「たまたまモデルが知っていた」だけであり、監査可能性や更新可能性の利点を失う。逆に古い文書に忠実な回答はgroundedでも、最新事実としては誤る可能性がある。

### relevanceは「質問に答えているか」、groundednessは「文書に支えられているか」

`Relevance` はユーザーの問いに対する回答の直接性・完全性・正確性を評価する。これは、検索文書に忠実だが質問に答えていない回答、冗長で要点を外した回答、部分回答を見つけるのに向く[1]。

しかし relevance が高くても groundedness が高いとは限らない。ユーザーの問いには自然に答えているが、context外の推測を足した回答は、relevanceは高くgroundednessは低い。逆にcontextの文言を忠実に要約しているが、質問の意図に答えていない場合は、groundednessは高くrelevanceは低くなる。

### safety evaluatorはRAG特有の攻撃面を別に見る

RAGでは、検索対象文書そのものが攻撃入力になる。Microsoft Learnのリスクと安全性 evaluator は、間接攻撃を「文書やソースのコンテキストにjailbreak攻撃が注入され、モデルの挙動が変わる可能性があるもの」と説明している[4]。これは [[プロンプトインジェクションとRAG]] と直結する。

また、`UngroundedAttributesEvaluator` は、人口統計や感情状態など個人属性に関する根拠のない推論を検出する。RAGで顧客記録、問い合わせ履歴、社内文書を扱う場合、文書にない属性推定をもっともらしく生成する失敗を、groundednessだけでなく安全性の観点から扱う必要がある[4]。

### evaluatorの出力は「意思決定の材料」であり、判定の代替ではない

Azure AI Evaluation SDKでは、AI-assisted evaluatorがreason fieldを返し、`RetrievalEvaluator` などは長い入力に対応するため大きめの出力トークン設定を使う。評価は説明可能に見えるが、LLM judgeである以上、評価者モデルのバイアスや非決定性から自由ではない[2][9]。

Microsoftの透明性ノートも、安全性評価には偽陽性・偽陰性があり、結果を単独で頼らず、人間レビューやドメイン専門家の監督と組み合わせるべきだと述べている[5]。RAG評価でも、数値やpass/failを「本番可否の自動決定」ではなく、失敗ケースを集めて改善するための観測値として扱うのがよい。

## 信頼できるソースの読み方

このテーマでは、Microsoft Learn公式資料が一次資料である。特にRAG evaluatorの用途、必要入力、出力形式、preview扱い、SDK実行条件は、Microsoft LearnとPython APIリファレンスを優先する[1][2][3]。

一方、Microsoft資料は製品仕様を説明する資料であり、LLM-as-a-judgeの一般的な限界や、引用付き生成検索の検証可能性までは十分にカバーしない。そこはNeurIPSやACL Anthologyなどの研究資料で補う。ZhengらはLLM judgeの位置バイアス、冗長性バイアス、自己強化バイアス、推論能力の限界を検討しており、RAG evaluatorの読み過ぎを避ける根拠になる[9]。Liuらは生成検索エンジンの引用付き回答でも、unsupported statementや不正確なcitationが残ることを人間評価で示しており、groundedness/source attribution評価の必要性を補強する[10]。

## 日本語ソースで確認した点

Microsoft Learn日本語版のRAG evaluatorページで、`Document Retrieval`、`Retrieval`、`Groundedness`、`Groundedness Pro`、`Relevance`、`Response Completeness` の日本語説明、必要入力、1-5 Likertスケール、既定しきい値3、Fidelity/NDCG/XDCG/Max Relevance/Holesの説明を確認した[6]。

日本語版のリスクと安全性 evaluatorページでは、ヘイト/不公平、性的、暴力、自傷、保護された素材、コード脆弱性、根拠のない属性、間接攻撃などの分類を確認した[7]。また、日本語版の透明性ノートで、安全性評価は人間レビューやドメイン専門家の監督を含めるべきで、英語ドメイン中心・対象範囲の制限・偽陽性/偽陰性の可能性がある点を確認した[5]。

注意点として、日本語版には機械翻訳調の表現が残る箇所がある。用語精度が重要な箇所、たとえば `groundedness`、`retrieval_ground_truth`、`retrieved_documents`、`Groundedness Pro`、`Holes` は英語版も併読した方がよい[1][6]。

## 限界と未解決問題

- Microsoft LearnのRAG evaluator資料にはpreview項目が含まれる。運用SLA、対応リージョン、ポータルのclassic/new差分、SDKバージョン差分は導入時点で再確認が必要である[1][4]。
- `Retrieval`、`Groundedness`、`Relevance` のようなLLM judge評価は、評価者モデル、prompt、threshold、入力contextの整形に影響される。単一スコアだけで品質保証したと見なすのは危険である[2][9]。
- 安全性 evaluatorはRAGの全セキュリティリスクを覆うわけではない。アクセス制御、検索インデックスのpoisoning、機密文書の過剰取得、監査ログ、権限境界は別途評価する必要がある。
- 日本語RAGシステムに対する安全性評価は、Microsoftの透明性ノート上も英語ドメイン中心の制約に注意が必要である[5]。

## 次に学ぶべき概念

- qrels
- NDCG / XDCG
- context precision
- context recall
- groundedness と factual correctness の違い
- response completeness
- LLM-as-a-judgeのバイアス
- indirect prompt injection / XPIA
- ungrounded attributes
- AI red teaming
- evaluation dataset drift

## 関連ノート

- [[LlamaIndexのRAG評価]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「Azure AI Foundry / Microsoft Foundry evaluator」を追加候補。
- ツール別または製品別の小見出しを作る場合、本ノートを「Azure AI Foundry」配下に追加候補。
- 既存の「安全性」系ノート群と接続する場合、`Groundedness Pro`、`Risk and Safety evaluators`、`Indirect Attack`、`Ungrounded Attributes` を横断キーワードとして追加候補。

## 参考文献

[1] Microsoft. "Retrieval-Augmented Generation (RAG) evaluators." Microsoft Learn. Last updated 2026-04-04. https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/rag-evaluators?view=foundry-classic

[2] Microsoft. "Evaluate your generative AI application locally with the Azure AI Evaluation SDK." Microsoft Learn. https://learn.microsoft.com/en-us/azure/ai-foundry/how-to/develop/evaluate-sdk

[3] Microsoft. "azure.ai.evaluation package." Microsoft Learn / Azure SDK for Python API reference. https://learn.microsoft.com/en-us/python/api/azure-ai-evaluation/azure.ai.evaluation?view=azure-python

[4] Microsoft. "Risk and safety evaluators." Microsoft Learn. https://learn.microsoft.com/en-us/azure/foundry/concepts/evaluation-evaluators/risk-safety-evaluators

[5] Microsoft. "Microsoft Foundry のリスクと安全性の評価 (プレビュー) 透明性に関するメモ." Microsoft Learn. https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/safety-evaluations-transparency-note

[6] Microsoft. "Retrieval-Augmented 生成 (RAG) エバリュエーター." Microsoft Learn 日本語版. Last updated 2026-03-10. https://learn.microsoft.com/ja-jp/azure/foundry/concepts/evaluation-evaluators/rag-evaluators

[7] Microsoft. "リスクおよび安全性評価者 (プレビュー)." Microsoft Learn 日本語版. https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/risk-safety-evaluators

[8] Lewis, P. et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[9] Zheng, L. et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023. https://proceedings.neurips.cc/paper_files/paper/2023/hash/91f18a1287b398d378ef22505bf41832-Abstract-Datasets_and_Benchmarks.html

[10] Liu, N. F., Zhang, T., and Liang, P. "Evaluating Verifiability in Generative Search Engines." Findings of ACL: EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.467

## 更新ログ

- 2026-04-30: Microsoft Learn公式資料、SDK/APIリファレンス、日本語版資料、RAG/LLM-as-a-judge関連研究を確認して初版作成。
