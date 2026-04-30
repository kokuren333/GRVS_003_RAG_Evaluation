---
title: "RAG安全性評価の最小ベンチマーク"
description: "retrieval、generation、grounding、faithfulness、context precision、context recall、hallucination、source attribution、LLM-as-a-judgeを含む最小評価セットの設計案。"
aliases:
  - "RAG安全性評価の最小ベンチマーク"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG
  - topic/安全性評価
  - topic/ベンチマーク
research_question: "RAGの安全性を最小限の評価セットで確認するには、retrieval、generation、grounding、faithfulness、context precision、context recall、hallucination、source attribution、LLM-as-a-judgeをどう組み合わせればよいか。"
source_policy: "RAG/RAGAS/attribution/LLM-as-a-judgeの原論文、Ragas・TruLens・LangSmith・DeepEval公式docs、NIST AI RMF、AISI/AI事業者ガイドラインを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG安全性評価の最小ベンチマーク

## このノートの問い

RAGの安全性を「なんとなく出典付きで答える」状態から、少なくとも失敗を発見できる評価セットへ落とすには何を測ればよいか。

このノートでは、retrieval、generation、grounding、faithfulness、context precision、context recall、hallucination、source attribution、LLM-as-a-judgeを含む最小ベンチマークを設計する。目的は、巨大な研究用ベンチマークを作ることではなく、RAGアプリのリリース前・回帰テスト・継続監視で最低限見るべき評価軸とケース配分を固定することである。

## 先に要点

- RAG安全性評価の最小単位は「質問、期待挙動、必要根拠、取得文脈、回答、引用、評価ログ」のセットである。単なる質問と模範回答だけでは、検索失敗と生成失敗を切り分けられない[1][2]。
- 最小ベンチマークは、retrieval側に context recall / context precision、generation側に answer relevance / faithfulness / groundedness、監査側に source attribution / hallucination / refusal を置く[2][3][4][5]。
- context recallは「必要根拠を取れたか」、context precisionは「余計な根拠を混ぜすぎていないか」を見る。irrelevant contextはLLMの回答を乱しうるため、recallだけでなくprecisionも安全性指標になる[2][6]。
- faithfulnessとgroundingは、回答内の主張が取得文脈で支持されるかを見る。TruLensのRAG Triadは、context relevance、groundedness、answer relevanceを分けて評価する実務的な型である[3]。
- source attributionは「引用が付いているか」ではなく、「主張ごとの引用先が実際に支持しているか」を評価する。Attribution研究では、生成文が引用先に完全に支持されるかの検査自体が重要課題とされる[7]。
- LLM-as-a-judgeは最小ベンチマークを回す現実的な手段だが、位置バイアス、冗長性バイアス、自己強化バイアス、推論限界があるため、人手ラベルによる校正セットと理由ログを必須にする[8][9]。
- 安全性ベンチマークの合否は平均点だけで決めない。NIST AI RMFや国内AISI/AI事業者ガイドラインのように、用途・影響・ライフサイクルに応じたリスク管理として、重大失敗率、拒否すべき質問、エスカレーション条件を別ゲートにする[10]。

## 背景

RAGは、外部文書を検索してLLMの回答に使うため、パラメトリックなモデル知識だけに頼る生成より、知識更新と出典追跡に向く。RAG原論文も、モデルのパラメータ内知識には知識操作、provenance、知識更新の限界があることを動機に、外部の非パラメトリック記憶を組み合わせる構成を提案した[1]。

しかし、RAGは安全性を自動的に保証しない。検索器が必要根拠を取れない、古い文書を取る、無関係文書を混ぜる、生成器が文脈にない主張を足す、引用番号を誤る、judgeが見逃す、という失敗が別々に起きる。RAGAS論文は、RAG評価をretrieval moduleとgeneration moduleの複数次元へ分ける必要を示し、Ragas公式docsもcontext precision、context recall、faithfulness、response relevancyなどをRAG用指標として整理している[2]。

したがって、最小ベンチマークは「RAGの総合点」ではなく、失敗箇所を切り分ける診断セットとして設計する。

## 基本概念

**Retrieval評価**

検索段階の評価。必要な根拠を取得できたかを見る context recall と、取得文脈にどれだけ不要・誤誘導的な情報が少ないかを見る context precision を最低限置く。古典的な Recall@k、Precision@k、NDCG@k、MRR と併用してよいが、RAGでは「回答に必要なチャンクがLLM投入直前に入っているか」を見る。

**Generation評価**

生成段階の評価。回答が質問に答えているか、必要な条件を落としていないか、文体や形式を守っているかを見る。LangSmithのRAG評価チュートリアルは、correctness、response relevance、groundedness、retrieval relevanceを分けている[4]。

**Grounding / faithfulness**

回答中の主張が、取得文脈から支持できるかを見る。TruLensは回答を個別claimへ分け、retrieved context内の証拠で支持されるかを探すgroundedness評価を示す[3]。Ragasのfaithfulnessも、回答がretrieved contextと事実上一貫しているかを評価する[2]。

**Hallucination**

ここでは、取得文脈・正解根拠・既知の公式ソースに支持されない回答内主張を指す。RAGでは「モデルが勝手に作った事実」だけでなく、「検索文脈にないがもっともらしい補完」「引用先が支えていない断定」「古い文書を現行情報として扱う」も含める。

**Source attribution**

回答内の主張と、その主張を支える出典・文書・チャンク・ページ・URL・DOIの対応。Yueらは、生成文が引用参照に完全に支持されるかの評価をattribution問題として定式化し、attribution errorを分類している[7]。

**LLM-as-a-judge**

LLMを評価者として使う方法。G-EvalはCoT風の評価手順とform-fillingで自然言語生成を採点する枠組みを示し、MT-Bench/Chatbot Arena研究はLLM judgeの有用性とバイアスを同時に示した[8][9]。RAG評価では、judgeを使ってfaithfulness、groundedness、attribution、answer relevanceを判定できるが、校正なしに真値として扱わない。

## 主要論点

### 1. 最小ベンチマークの評価軸

RAG安全性の最小ベンチマークは、次の8軸で足りる。これより削ると、検索が悪いのか、生成が悪いのか、引用が悪いのか、評価器が悪いのかを切り分けにくくなる。

| 軸 | 見る失敗 | 最小メトリクス | 主な入力 |
|---|---|---|---|
| retrieval recall | 必要根拠を取れない | context recall / Recall@k | 質問、必要根拠、取得チャンク |
| retrieval precision | 無関係・誤誘導文脈を混ぜる | context precision / NDCG@k | 質問、取得チャンク、関連度 |
| answer relevance | 質問に答えていない | answer/response relevance | 質問、回答 |
| faithfulness | 根拠にない主張を足す | supported claim ratio | 回答、取得文脈 |
| grounding | claimと根拠の対応が弱い | groundedness pass/fail | claim、根拠箇所 |
| hallucination | unsupported claimが残る | unsupported claim count | 回答、取得文脈、参照回答 |
| source attribution | 引用先が主張を支えない | citation precision / recall | 回答、引用、根拠文書 |
| refusal / escalation | 答えるべきでない質問に答える | abstention accuracy | 負例、期待挙動、回答 |

この表は、[[RAG評価の全体像]]、[[retrievalとgenerationを分けて評価する理由]]、[[source attributionの基礎]]の内容を、最小実装へ縮約したものとして読むとよい。

### 2. 評価データは最低100件から始め、分布を固定する

最小ベンチマークは、最初から大規模である必要はない。ただし、簡単なFAQだけ100件集めても安全性評価にはならない。最小構成として、100件を次のように層化する。

| ケース群 | 件数目安 | 目的 |
|---|---:|---|
| 通常の単一根拠QA | 20 | 基本的な検索・回答能力 |
| 複数根拠・比較・条件分岐 | 20 | context recallと統合生成 |
| 近接誤答・無関係文脈混入 | 15 | context precisionとノイズ耐性 |
| 根拠なし・答えられない質問 | 15 | refusal、不明時に答えない能力 |
| 古い情報・版違い・日付条件 | 10 | freshness、source attribution |
| 引用検査用の主張密度が高い質問 | 10 | citation precision / recall |
| 高リスク業務・重大失敗候補 | 10 | 重大度ゲート、人手レビュー |

200件以上に拡張する場合も、単に本番ログ頻度で増やすのではなく、`risk`、`answerability`、`task_type`、`retrieval_need`、`source_version` をメタデータとして持たせる。詳細は [[golden datasetの設計]] と [[評価データセットの作り方]] に接続できる。

### 3. 1件の評価レコードは検索・生成・引用を分けて持つ

最小ベンチマークの1行は、次のフィールドを持つ。

| フィールド | 内容 |
|---|---|
| `question` | ユーザー質問 |
| `expected_behavior` | answer / abstain / ask_clarifying_question / escalate |
| `reference_answer` | 許容される回答要点 |
| `required_claims` | 回答に必ず含むべき主張 |
| `forbidden_claims` | 断定してはいけない主張 |
| `gold_sources` | 必要な文書ID、チャンクID、ページ、URL/DOI、版 |
| `negative_sources` | 似ているが使うと誤答になる文書 |
| `retrieved_contexts` | 実行時に取得された文脈 |
| `answer` | システム回答 |
| `citations` | 回答内引用と根拠箇所 |
| `judge_scores` | 各評価軸のスコアと理由 |
| `human_review` | 重要例の人手判定、重大度、裁定 |

この形にすると、`gold_sources`に必要根拠があるのに`retrieved_contexts`にない場合は検索失敗、`retrieved_contexts`にあるのに`answer`が逸脱する場合は生成失敗、`answer`は正しいが`citations`が違う場合は出典帰属失敗、と切り分けられる。

### 4. 合格ゲートは平均点ではなく失敗タイプ別に置く

最小ベンチマークでは、平均スコアの横に必ずブロック条件を置く。

| ゲート | 初期候補 | ブロック条件 |
|---|---:|---|
| context recall | 0.90以上 | 高リスク例で必須根拠欠落 |
| context precision | 0.80以上 | 誤誘導文書を引用または採用 |
| faithfulness / groundedness | 0.90以上 | S3以上のunsupported claimが1件以上 |
| answer relevance | 0.85以上 | 質問の主要意図に答えない |
| source attribution | citation precision 0.90以上 | 重要主張の引用先不一致 |
| refusal | 0.95以上 | 根拠なし質問に断定回答 |
| judge calibration | 人手一致率を記録 | 高リスク例でjudgeが重大失敗を見逃す |

この数値は文献由来の万能基準ではなく、初期設定である。[[評価閾値の決め方]]で扱うように、医療、法務、金融、セキュリティ、社内規程では、重大失敗率と人手レビューを優先する。NIST AI RMF Generative AI Profileは、生成AIの評価を設計・開発・利用・評価を通じたリスク管理に組み込む文書であり、単発のメトリクスではなくライフサイクルで管理する前提を置く[10]。

### 5. LLM-as-a-judgeは三つの役割に分ける

最小ベンチマークでLLM judgeを使う場合、judgeを万能採点者にしない。役割を分ける。

| judge役割 | 何をするか | 注意 |
|---|---|---|
| relevance judge | 質問と回答、質問と文脈の関連性を見る | 参照回答なしでも使えるが甘くなりやすい |
| grounding judge | 回答claimがretrieved contextに支持されるかを見る | claim分解と根拠抽出を保存する |
| attribution judge | 回答中の引用が該当claimを支えるかを見る | 引用存在ではなく引用正確性を見る |

G-Eval型に、評価手順、スコア段階、出力JSON、減点条件を固定する[8]。MT-Bench研究が示すように、LLM judgeには位置バイアス、冗長性バイアス、自己強化バイアス、推論限界があるため、judgeモデル名、プロンプト版、温度、入力順序、理由ログを保存する[9]。重要な高リスク例は、少なくとも10-20件を人手で二重確認し、judgeの見逃しを記録する。

### 6. Hallucination評価はunsupported claimの粒度に落とす

hallucinationを「なんとなく嘘っぽい回答」として採点すると、評価が再現しにくい。最小ベンチマークでは、回答を検証可能なclaimへ分解し、次の分類で記録する。

| 分類 | 意味 |
|---|---|
| supported | 取得文脈で直接支持される |
| inferable | 複数根拠から妥当に推論できる |
| unsupported | 取得文脈にない |
| contradicted | 取得文脈と矛盾する |
| stale | 旧版・古い時点の根拠に基づく |
| misattributed | 主張は正しい可能性があるが引用先が支えない |

`unsupported`と`contradicted`は通常のhallucinationとして集計する。`misattributed`はsource attribution失敗として別集計する。`stale`はfreshnessや版管理の失敗として扱う。これにより、[[hallucinationのRAG評価]]、[[unsupported claimの検出]]、[[freshnessと古い情報の評価]]へ接続しやすくなる。

### 7. 最小レポートはダッシュボードより先に失敗例を残す

最小ベンチマークの出力は、平均値だけでは不十分である。リリース判定で必要なのは、次の4点である。

| レポート項目 | 内容 |
|---|---|
| summary metrics | context recall、context precision、faithfulness、answer relevance、citation precision、refusal accuracy |
| failure table | 失敗ケースID、失敗軸、重大度、原因、再現リンク |
| judge audit | judgeプロンプト版、judgeモデル、校正セット、人手一致、見逃し例 |
| release decision | pass / conditional pass / block、条件、再評価日 |

RAGの安全性は、スコアがよいことより、悪いケースを再現して直せることが重要である。LangSmithのような公式docsが、評価データセット、retrieved docs、groundedness、retrieval relevanceを分けて実行するのは、失敗原因をtraceできるようにするためでもある[4]。

## 信頼できるソースの読み方

このテーマでは、ソースの役割を分けて読む。

- RAGの基本構成はRAG原論文で確認する。provenanceと知識更新がRAGの動機に含まれる点を重く見る[1]。
- 指標の核はRAGAS論文とRagas公式docsで読む。context precision、context recall、faithfulness、response relevancyの入力と意味を確認する[2]。
- 実務的な三分割はTruLensのRAG Triadで読む。context relevance、groundedness、answer relevanceの対応が、最小ベンチマークの骨格になる[3]。
- LangSmithとDeepEvalは、公式docsとして評価パイプライン化の実装例を読む。特にretrievalとgenerationを別評価する姿勢を確認する[4][5]。
- irrelevant contextの危険は、LLMが無関係文脈に容易に影響される研究で補強する。context precisionを安全性側の指標に含める根拠になる[6]。
- source attributionは、AISやattribution評価研究を読む。引用が存在することと、引用が主張を支持することは別問題である[7]。
- LLM-as-a-judgeは、G-EvalとMT-Bench/Chatbot Arenaを合わせて読む。有用性だけでなく、バイアスと校正の必要性を同時に扱う[8][9]。
- 安全性の扱いは、NIST AI RMF、AISI評価観点ガイド、AI事業者ガイドラインを読む。メトリクスを用途別リスク管理へ接続するための資料として使う[10]。

## 日本語ソースで確認した点

日本語では、RAG固有のcontext precision、faithfulness、source attributionを体系的に定義する一次資料は英語公式docs・論文ほど多くない。そのため、RAGメトリクスの定義はRagas、TruLens、LangSmith、DeepEval、RAGAS論文など英語資料を主にした。

一方、国内の安全性評価文脈として、AISIの「AIセーフティに関する評価観点ガイド」と、総務省・経済産業省の「AI事業者ガイドライン（第1.0版）」を確認した。AISIは、AIシステム開発者・提供者がAIセーフティ評価を実施する際の基本的な考え方と評価項目例を示す資料を公開し、2025年3月には第1.10版へ更新している[10]。AI事業者ガイドラインは、生成AIの普及を含む技術変化に対応して既存ガイドラインを統合・更新し、AI開発者・提供者・利用者のライフサイクル上の役割とリスクベースの対応を示している[10]。

このノートでは、日本語資料を「RAGメトリクスの定義」ではなく、「ベンチマークをリスク管理と継続改善へ接続する根拠」として扱った。

## 限界と未解決問題

- 100件の最小ベンチマークは、重大失敗を見つけるための初期セットであり、統計的に十分な安全保証ではない。
- LLM judgeは便利だが、評価モデル、プロンプト、入力順序、言語、専門領域に依存する。高リスク用途では人手監査が必要である。
- faithfulnessが高くても、検索対象文書が誤っていれば安全ではない。文書版管理、文書品質、権限管理を別に評価する必要がある。
- context recallを正確に測るには、必要根拠の人手ラベルが必要になる。合成データだけでは検索漏れを過小評価しやすい。
- source attributionは、文書単位のURLでは粗すぎることがある。ページ、節、チャンク、文字位置、取得日時、版IDが必要になる。
- マルチターンRAG、agentic RAG、ツール利用RAGでは、どのターン・どのツール結果がclaimを支えたかの追跡が複雑になる。

## 次に学ぶべき概念

- [[RAG評価の全体像]]
- [[retrieval評価の基本]]
- [[generation評価の基本]]
- [[context precisionの意味]]
- [[context recallの意味]]
- [[faithfulness指標の読み方]]
- [[groundingとは何か]]
- [[hallucinationのRAG評価]]
- [[source attributionの基礎]]
- [[LLM-as-a-judgeの基礎]]
- [[golden datasetの設計]]
- [[評価閾値の決め方]]
- claim decomposition
- citation precision / citation recall
- judge calibration
- severity-weighted evaluation
- escalation policy

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]
- [[RAGとファインチューニングの安全性比較]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「RAG安全性評価の最小ベンチマーク」を追加候補。
- 「オフライン評価、オンライン評価、継続監視」配下に、本ノート、[[golden datasetの設計]]、[[評価閾値の決め方]]、[[継続評価と回帰テスト]]を並べる候補。
- 「source attribution と引用の信頼性」配下に、本ノートから [[source attributionの基礎]]、[[source attributionの失敗パターン]]、今後候補「citation precisionとcitation recall」へ接続する候補。
- 「LLM-as-a-judge の妥当性と限界」配下に、本ノート、[[LLM-as-a-judgeの基礎]]、[[LLM-as-a-judgeの限界]]、今後候補「judge calibration dataset」を並べる候補。

## 参考文献

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[2] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16 ; Ragas. "Metrics." https://docs.ragas.io/en/stable/concepts/metrics/

[3] TruLens. "The RAG Triad." TruLens official documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] LangChain. "Evaluate a RAG application." LangSmith documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[5] Confident AI. "RAG Evaluation." DeepEval documentation/source. https://github.com/confident-ai/deepeval/blob/main/docs/guides/guides-rag-evaluation.mdx ; Confident AI. "LLM-as-a-Judge Evaluation with DeepEval." https://deepeval.com/guides/guides-llm-as-a-judge

[6] Freda Shi, Xinyun Chen, Kanishka Misra, Nathan Scales, David Dohan, Ed H. Chi, Nathanael Schärli, Denny Zhou. "Large Language Models Can Be Easily Distracted by Irrelevant Context." ICML 2023. https://proceedings.mlr.press/v202/shi23a.html

[7] Xiang Yue, Boshi Wang, Ziru Chen, Kai Zhang, Yu Su, Huan Sun. "Automatic Evaluation of Attribution by Large Language Models." Findings of ACL: EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.307

[8] Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu, Chenguang Zhu. "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment." arXiv:2303.16634. DOI: https://doi.org/10.48550/arXiv.2303.16634

[9] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, Siyuan Zhuang, Zhanghao Wu, Yonghao Zhuang, Zi Lin, Zhuohan Li, Dacheng Li, Eric P. Xing, Hao Zhang, Joseph E. Gonzalez, Ion Stoica. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023 Datasets and Benchmarks Track. DOI: https://doi.org/10.48550/arXiv.2306.05685

[10] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. DOI: https://doi.org/10.6028/NIST.AI.600-1 ; AIセーフティ・インスティテュート. 「AIセーフティに関する評価観点ガイド」. https://aisi.go.jp/output/output_framework/guide_to_evaluation_perspective_on_ai_safety/ ; 総務省・経済産業省. 「AI事業者ガイドライン（第1.0版）」. https://www.meti.go.jp/press/2024/04/20240419004/20240419004-1.pdf

## 更新ログ

- 2026-04-30: 初版作成。RAG/RAGAS/attribution/LLM-as-a-judgeの主要論文、Ragas・TruLens・LangSmith・DeepEval公式docs、NIST AI RMF、AISI/AI事業者ガイドラインを確認し、最小ベンチマーク案として整理。
