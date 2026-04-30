---
title: "RAG評価の全体像"
description: "RAGが安全性を上げるかを、検索、生成、根拠付け、忠実性、文脈のprecision/recall、幻覚、出典帰属、LLM-as-a-judgeに分解して評価するための全体像。"
aliases:
  - "RAG評価の全体像"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "RAGは本当に安全性を上げるのか。どの評価軸に分解すれば、その問いを検証可能にできるのか。"
source_policy: "RAG評価フレームワークの論文、公式docs、査読済み・会議論文、NIST文書、日本政府ガイドラインを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価の全体像

## このノートの問い

RAG（Retrieval-Augmented Generation）は「外部文書を検索してから回答する」ため、LLM単体より安全だと言われやすい。しかし、本当に安全性が上がったかは、RAGという構成そのものではなく、検索された文脈が適切か、生成文が文脈に忠実か、出典が追跡可能か、評価器が信頼できるかを分けて測らないと判断できない。

このノートでは、RAGの安全性を retrieval、generation、grounding、faithfulness、context precision、context recall、hallucination、source attribution、LLM-as-a-judge に分解し、RAGAS論文、Ragas公式docs、TruLens、DeepEval、LangSmith、NIST AI RMF、国内AI事業者ガイドラインの観点を対応づける。

## 先に要点

- RAGは「安全性を自動的に上げる仕組み」ではなく、「外部根拠に基づく検証可能性を増やす設計パターン」と見る方がよい。検索が不十分、無関係、古い、または汚染されていれば、生成はむしろ誤った根拠をもっともらしく織り込む可能性がある[1][6][7]。
- RAG評価は、少なくとも「retrieval評価」と「generation評価」に分ける。DeepEvalはretrieverとgeneratorを別々に評価すべきだと説明し、retrieval側に contextual precision / recall / relevancy、generation側に answer relevancy / faithfulness を置く[3]。
- RagasはRAG向けに context precision、context recall、noise sensitivity、response relevancy、faithfulness などを提供し、RAGAS論文は、人手の正解アノテーションなしでもRAGの複数側面を評価する枠組みを提案した[1][2]。
- TruLensのRAG Triadは、context relevance、groundedness、answer relevanceの3点で見る。これは「検索文脈が問いに関係あるか」「回答の主張が検索文脈に支えられているか」「回答が問いに答えているか」を切り分ける実務的な型である[4]。
- LangSmithのRAG評価チュートリアルも、correctness、relevance、groundedness、retrieval relevanceを分け、groundednessでは回答がretrieved docsに正当化されるか、retrieval relevanceでは取得文書が問いに関係するかを評価する[5]。
- LLM-as-a-judgeはスケールしやすいが、位置バイアス、冗長性バイアス、自己強化バイアス、推論能力の限界があるため、評価器そのものの校正・人手監査・固定テストセットが必要である[8]。
- NIST AI RMF Generative AI Profileは、生成AIのリスク管理を設計・開発・利用・評価に組み込むための文書であり、RAG評価も「品質指標」だけでなく、リスク管理プロセスの一部として扱うべきである[9]。

## 背景

RAG評価が難しい理由は、失敗箇所が一つではないからである。検索器が必要な文書を取れない、取れたが順位が悪い、不要な文書を混ぜる、生成器が文脈を無視する、文脈にない主張を足す、出典番号を誤る、評価器が見逃す、といった失敗が別々に起きる。

RAGAS論文は、RAGシステムを retrieval module と LLM based generation module からなるものとして捉え、検索器が関連性の高い文脈を識別できるか、LLMがその文脈を忠実に使えるか、生成品質が十分か、という複数次元の評価が必要だと述べる[1]。この整理は、「RAGを入れたから安全」という主張を、「どの部品のどの失敗率が下がったのか」という問いに変える。

また、RAGの限界は理論上の話だけではない。RAGに関する幻覚低減レビューは、RAGがリアルタイム・ドメイン固有知識の扱いを改善しうる一方で、retrieval段階とgeneration段階の制約が生成物の幻覚を引き起こすと整理している[6]。さらに、LLMは無関係な文脈に容易に影響されることがICML 2023の研究で示されており、context precisionを無視して「たくさん入れる」設計は安全性を下げうる[7]。

## 基本概念

**Retrieval**

ユーザー入力に対して、知識ベース、検索インデックス、ベクトルDB、文書集合などから文脈候補を取得する段階。評価対象は、必要な情報が含まれるか、無関係な情報が少ないか、重要文書が上位に来るかである。

**Generation**

取得した文脈とユーザー入力を使って回答を生成する段階。評価対象は、問いに答えているか、文脈を使っているか、文脈にない主張を加えていないか、出典表記が整合しているかである。

**Grounding**

回答の主張が、提示された文脈・参照資料・データに支えられている状態。LangSmithは、groundednessを「回答がretrieved documentsにより正当化されるか」として評価例を示している[5]。

**Faithfulness**

回答の個々の主張が、retrieved contextsと矛盾せず、そこから支持できるかを測る軸。RagasはRAG用メトリクスとして faithfulness を提供し、DeepEvalもgeneration側の指標として faithfulness を置く[2][3]。

**Context precision**

検索された文脈のうち、どれだけが問いや期待回答に役立つか、特に関連文書が上位に並んでいるかを見る。Ragas docsは context precision をRAG用メトリクスに含め、DeepEvalは contextual precision を「関連ノードを無関係ノードより高く順位づけているか」の評価として説明する[2][3]。

**Context recall**

回答に必要な情報が検索文脈にどれだけ含まれているかを見る。Ragas docsとDeepEvalはいずれも context recall / contextual recall をRAG評価の主要指標として扱う[2][3]。

**Hallucination**

ここでは、回答中の主張が参照文脈・正解・実世界の事実に支持されない状態を広く指す。RAGでは「モデルの内部知識由来の捏造」だけでなく、「検索結果の読み違い」「無関係文脈の混入」「出典番号の誤帰属」も含めて見る必要がある[4][6]。

**Source attribution**

回答の各主張が、どの文書・ページ・チャンク・行・URLに基づくかを追跡できること。RAGの安全性を評価する場合、単に引用URLを末尾に並べるだけでは足りず、「主張単位で支持根拠が対応しているか」を確認する必要がある。

**LLM-as-a-judge**

LLMを評価器として使い、回答の正確性、関連性、groundedness、faithfulnessなどを判定する方法。Zhengらは、強いLLM judgeが人間選好と高い一致を示しうる一方で、位置・冗長性・自己強化などのバイアスと推論限界を検討している[8]。

## 主要論点

### 1. 「RAGは安全性を上げる」は条件付きの主張である

RAGは外部文書を使うため、知識更新、ドメイン固有情報、出典追跡の面で利点がある。しかし安全性が上がるのは、検索対象が信頼でき、検索器が必要情報を取り、生成器が文脈に忠実で、出典が検証可能で、評価が継続されている場合に限られる。

したがって、RAG導入の評価仮説は次のように分解する。

| 仮説 | 対応する評価軸 |
|---|---|
| 必要な情報を取れている | context recall |
| 余計な情報を混ぜていない | context precision / context relevance |
| 回答が問いに答えている | answer relevance / response relevancy |
| 回答が文脈に支えられている | grounding / faithfulness |
| 根拠が追跡できる | source attribution |
| 評価が再現可能で偏りにくい | LLM-as-a-judgeの校正、人手監査 |
| リスクが許容範囲にある | NIST AI RMF型のリスク管理 |

### 2. Retrieval評価は「取れたか」と「余計なものを取っていないか」を分ける

context recallは、期待回答に必要な情報が検索文脈に含まれるかを見る。これは「検索漏れ」の評価である。context precisionは、取得された文脈がどれだけ有用か、関連文脈が上位に来ているかを見る。これは「検索ノイズ」と「順位」の評価である[2][3]。

この二つはトレードオフになりやすい。top-kを増やすとrecallは上がるかもしれないが、precisionは下がり、無関係な文脈にLLMが引きずられる危険が増える。Shiらの研究は、LLMが無関係な文脈で性能を落としうることを示しており、RAG評価では「情報を多く渡せば安全」と考えない方がよい[7]。

### 3. Generation評価は「正しい」だけでなく「根拠に忠実」を見る

回答が正解に近いかを測る correctness / answer accuracy と、回答が検索文脈に支えられているかを測る groundedness / faithfulness は別物である。たまたま正しいが検索文脈にない回答は、RAGとしては危険な成功である。逆に、文脈に忠実でも、検索文脈が古い・誤っているなら、最終回答は危険になりうる。

TruLensのRAG Triadは、context relevance、groundedness、answer relevanceの3点を見る[4]。LangSmithも、正解回答がある場合のcorrectness、回答と入力のrelevance、回答とretrieved docsのgroundedness、retrieved docsと入力のretrieval relevanceを分けている[5]。この分解により、「検索が悪いのか」「生成が文脈を無視したのか」「評価データが足りないのか」を切り分けやすくなる。

### 4. Faithfulnessは「主張単位」で見る

faithfulnessを実務に落とすなら、回答を文単位または原子的主張に分解し、それぞれが取得文脈から支持されるかを判定する。TruLensはgroundednessの確認として、responseを個々のclaimに分け、retrieved context内に支持証拠があるかを探す考え方を示している[4]。

簡略化すると、次のような指標になる。

$$
\text{Faithfulness} = \frac{\text{retrieved contextに支持される主張数}}{\text{回答中の検証対象主張数}}
$$

ただし、数式だけでは不十分である。主張の粒度、曖昧な要約、推論を含む主張、複数文書を組み合わせる主張、否定・条件つき主張をどう扱うかを、評価プロンプトまたは人手基準で固定する必要がある。

### 5. Source attributionは「引用があるか」ではなく「引用が合っているか」

RAGの出典表示は、ユーザーの検証可能性を上げる。しかし、source attributionの評価では、次を分ける必要がある。

- citation presence: 回答に出典番号・URL・文書IDがあるか。
- citation precision: 付けられた出典が、その主張を実際に支持しているか。
- citation recall: 重要主張に必要な出典が漏れていないか。
- citation granularity: URL全体ではなく、ページ、段落、チャンク、行など十分な粒度で追えるか。
- citation stability: 参照先が更新・削除されたときに再検証できるか。

RAGは「引用らしさ」を生成できるため、出典表記そのものも評価対象にしなければならない。特に法務、医療、金融、社内規程のような高リスク領域では、source attributionをUI機能ではなく安全要件として扱うべきである。

### 6. LLM-as-a-judgeは便利だが、評価器のリスクを持ち込む

RAGAS、Ragas、DeepEval、LangSmithの多くの評価はLLM-as-a-judgeを活用できる。これは、参照正解がないケースや、大量の回帰テストで特に有用である。一方、LLM judgeにはバイアスと限界がある。Zhengらは、LLM-as-a-judgeの位置バイアス、冗長性バイアス、自己強化バイアス、限定的な推論能力を検討している[8]。

そのため、RAG評価でLLM-as-a-judgeを使う場合は、次の実務ガードを置く。

- 固定した評価プロンプトと評価モデルをバージョン管理する。
- 評価モデル変更時に過去データで再ベンチマークする。
- 重要な失敗ケースは人手でラベルし、judgeとの一致率を見る。
- pass/failだけでなく、理由、根拠文、該当claimを保存する。
- 本番監視ではjudgeスコアだけで自動承認せず、リスクに応じて人手レビューへ回す。

### 7. 安全性評価はメトリクスの集合ではなくリスク管理である

NIST AI RMF Generative AI Profileは、生成AIのリスク管理を設計、開発、利用、評価に組み込むための横断的文書である[9]。国内のAI事業者ガイドラインも、AIのライフサイクル全体でリスクを認識し、自主的に必要な対策を実行すること、リスクベースアプローチをとることを示している[10]。

したがって、RAG評価の結論は「faithfulness 0.86だから安全」ではない。用途ごとの危害、利用者、誤回答の影響、検証可能性、運用監視、修正手順を含めて、しきい値を決める必要がある。

例:

| 用途 | 評価の重点 |
|---|---|
| 社内FAQ | retrieval recall、answer relevance、古い文書の検出 |
| 法務・規程検索 | source attribution、citation precision、拒否すべき質問の判定 |
| 医療・安全領域 | unsupported claim率、人手監査、禁忌・例外条件のrecall |
| 顧客対応 | hallucination、トーン、エスカレーション判定、監査ログ |
| 研究支援 | 出典粒度、論文DOI、反証可能性、引用漏れ |

## 信頼できるソースの読み方

この分野では、次の優先順位で読むとよい。

1. RAG評価の原論文・査読論文・会議論文: RAGAS論文、LLM-as-a-judge論文、無関係文脈への脆弱性研究、幻覚低減レビュー。
2. 評価ツールの公式docs: Ragas、TruLens、DeepEval、LangSmith。実装上のメトリクス名、入力列、評価対象の違いを確認する。
3. リスク管理文書・標準・政府資料: NIST AI RMF Generative AI Profile、国内AI事業者ガイドライン。ツールスコアを安全性判断へ接続する枠組みとして読む。
4. 実務ブログ・ベンダー記事: 具体例としては有用だが、指標定義が独自だったり、商用ツールの文脈に偏ることがあるため、一次資料・公式docsと照合する。

RAG評価では、同じ語がツールごとに少し違う意味で使われる。たとえば groundedness、faithfulness、response groundedness、hallucination detection は近いが完全には同じではない。必ず「何を、何に対して比較しているか」を確認する。

## 日本語ソースで確認した点

日本語でRAG評価そのものを体系的に扱う一次資料は、英語圏の論文・公式docsに比べると少ない。今回の日本語確認では、RAG固有のメトリクス定義ではなく、生成AIの安全安心な活用、ライフサイクル全体のリスク認識、リスクベースアプローチを中心に確認した。

経済産業省・総務省の「AI事業者ガイドライン（第1.0版）」は、生成AIの普及を含む技術変化に対応して既存ガイドラインを統合・更新したもので、AIの安全安心な活用、ライフサイクル全体でのリスク認識と対策、リスクベースアプローチを示している[10]。RAG評価に引き寄せるなら、これは「ツールを導入したか」ではなく「用途別リスクに見合う評価・監視・改善を行っているか」を問う根拠になる。

また、AISIはNIST AI RMF 1.0およびPlaybookの日本語翻訳版を公開している。ただし翻訳版は理解促進のための資料であり、原文確認が必要とされている。したがって本ノートではNIST AI RMF Generative AI Profileの英語原文を主引用にし、日本語資料は国内での読み替え・導入文脈の確認に使った。

## 限界と未解決問題

- LLM-as-a-judgeは評価対象と同じ系統のモデルを使うと、共通の盲点を持つ可能性がある。
- faithfulnessが高くても、検索対象の文書が誤っていれば安全とは言えない。
- context recallを正しく測るには、期待回答や必要情報のラベルが必要になることが多い。
- source attributionはUI上の引用表示だけでは評価できず、主張と根拠の対応を検査する必要がある。
- 多段推論RAG、エージェント型RAG、マルチターンRAGでは、どのターンのどの文脈が回答を支えたかが複雑になる。
- 日本語RAG評価では、評価用データセット、表記ゆれ、長文文書、敬語・曖昧表現、法令・行政文書の引用粒度など、英語docsをそのまま移植しにくい問題が残る。

## 次に学ぶべき概念

- 情報検索評価: precision@k、recall@k、MRR、nDCG
- RAGAS / Ragasのfaithfulnessとcontext precisionの具体的計算
- Groundedness evaluation
- Claim decomposition
- Natural Language Inference（NLI）
- Citation precision / citation recall
- Gold dataset / synthetic testset generation
- LLM-as-a-judge calibration
- Human-in-the-loop evaluation
- Observability / tracing for RAG
- NIST AI RMFのGOVERN / MAP / MEASURE / MANAGE

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価ダッシュボード設計]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「RAG評価の全体像」を追加候補。
- 指標別カテゴリ候補: RAGASの評価指標、context precision / recall、faithfulness / groundedness。
- リスク管理カテゴリ候補: NIST AI RMF、AI事業者ガイドライン、用途別しきい値設計。
- ツール別カテゴリ候補: Ragas、TruLens、DeepEval、LangSmith。

## 参考文献

[1] Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2023/2025). "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217. https://doi.org/10.48550/arXiv.2309.15217

[2] Ragas. "Metrics." Ragas official documentation. https://docs.ragas.io/en/stable/concepts/metrics/

[3] Confident AI. "RAG Evaluation." DeepEval documentation/source. https://github.com/confident-ai/deepeval/blob/main/docs/guides/guides-rag-evaluation.mdx

[4] TruLens. "The RAG Triad." TruLens official documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[5] LangChain. "Evaluate a RAG application." LangSmith documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[6] Zhang, W., & Zhang, J. (2025). "Hallucination Mitigation for Retrieval-Augmented Large Language Models: A Review." Mathematics, 13(5), 856. https://doi.org/10.3390/math13050856

[7] Shi, F., Chen, X., Misra, K., Scales, N., Dohan, D., Chi, E. H., Schärli, N., & Zhou, D. (2023). "Large Language Models Can Be Easily Distracted by Irrelevant Context." Proceedings of the 40th International Conference on Machine Learning, PMLR 202:31210-31227. https://proceedings.mlr.press/v202/shi23a.html

[8] Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv:2306.05685. https://doi.org/10.48550/arXiv.2306.05685

[9] Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

[10] 総務省・経済産業省. (2024). 「AI事業者ガイドライン（第1.0版）」. https://www.meti.go.jp/press/2024/04/20240419004/20240419004-1.pdf

## 更新ログ

- 2026-04-30: 初版作成。RAGAS/Ragas、TruLens、DeepEval、LangSmith、LLM-as-a-judge、NIST AI RMF、国内AI事業者ガイドラインを確認して整理。
