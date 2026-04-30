---
title: "hallucinationのRAG評価"
description: "RAGにおけるhallucinationを、根拠なし主張、文脈矛盾、引用捏造、古い情報の混入に分けて評価するための実務メモ。"
aliases:
  - "hallucinationのRAG評価"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG
  - topic/evaluation
research_question: "RAGにおけるhallucinationを、根拠なし主張、文脈矛盾、引用捏造、古い情報の混入に分けてどう評価するか。"
source_policy: "RAG原論文、hallucinationレビュー、RAGAS論文・公式docs、NIST GenAI Profile、医療LLM評価論文、日本のAISI・政府ガイドラインを優先。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# hallucinationのRAG評価

## このノートの問い

RAGにおけるhallucinationを、単に「答えが間違った」と見るのではなく、1. 根拠なし主張、2. 文脈矛盾、3. 引用捏造、4. 古い情報の混入、の4型に分けて評価するにはどう設計すればよいか。特に、RAGASのfaithfulness/context系メトリクス、NIST AI 600-1のGenAIリスク整理、医療LLM評価で求められる文脈依存・高リスク評価の考え方を接続する。

## 先に要点

- RAGは、モデル内のパラメトリック記憶だけでなく検索された外部文書を使うことで、知識集約タスクでより具体的・事実的な出力を狙う方式だが、原論文の時点でも「根拠提示」と「知識更新」は未解決問題として残っている[1]。
- hallucinationは、NLG研究では入力や根拠に忠実でない生成を含む広い問題であり、NIST AI 600-1では「confabulation」として、誤った内容を自信ありげに提示すること、入力から逸脱すること、同一文脈内で矛盾すること、捏造された論理や引用を含むことがリスクとして整理されている[2][3]。
- RAG評価では、回答文を最小主張単位に分解し、各主張を「検索文脈で支持されるか」「検索文脈と矛盾するか」「引用先が実在し主張を支えるか」「根拠文書の時点が問いの時点要件を満たすか」でラベル付けするのが実務的である。
- RAGASのFaithfulnessは「回答内の主張のうち、retrieved contextで支持される割合」を測るため、根拠なし主張と文脈矛盾の一次検出に使える[4][5]。ただし、引用の実在確認や情報鮮度は別メトリクスとして足す必要がある。
- 医療・ヘルスケアでは、一般QAの正答率だけでは実運用リスクを十分に表せない。医療LLM評価の議論は、タスク、利用場面、評価指標の選び方が実世界の有効性を左右することを強調しており、AISIもハルシネーションによる健康被害リスクを明示している[7][8][9]。

## 背景

RAGは、検索器が取得した文書群を生成モデルに渡し、モデル単独の記憶ではなく外部知識に基づく回答を生成させる設計である。LewisらのRAG論文は、RAGがパラメトリック記憶と非パラメトリック記憶を組み合わせ、知識集約タスクでより事実的な言語生成を示す一方、根拠提示と知識更新を課題として残している[1]。

この課題は、現在のRAG運用では「検索できたか」「答えが合っているか」だけでは足りないことを意味する。回答が正しそうに見えても、検索文脈にない主張を足している、検索文脈と逆のことを述べている、実在しない文献を引用している、または古い文書を現在情報のように扱っている場合がある。これらは原因も対策も異なるため、評価ラベルを分ける必要がある。

## 基本概念

**根拠なし主張**  
回答中の主張が、検索された文脈にも参照すべき正解根拠にも支えられていない状態。RAGASのFaithfulnessに近く、回答をclaimに分解して、各claimがretrieved contextから推論できるかを判定する[5]。

**文脈矛盾**  
回答中の主張が、検索文脈の明示的な記述と反対または両立不能な状態。NISTのconfabulation定義は、誤情報だけでなく、入力や同じ文脈内の既出内容と矛盾する出力も含めている[3]。

**引用捏造**  
回答が出典らしいものを提示しているが、出典自体が存在しない、DOI/URLが別文献を指す、または引用先が主張を支えていない状態。NISTは、誤った論理や引用が人間の過信を誘うリスクを指摘している[3]。実証研究でも、ChatGPTが生成した参考文献に、実在しない書誌情報や誤った引用が混入することが確認されている[6]。

**古い情報の混入**  
回答が、問いで求められる時点より古い文書、旧版ガイドライン、失効した価格・仕様・医療推奨などを現在情報として使う状態。RAG原論文が「world knowledgeの更新」を未解決問題として挙げた点と直結する[1]。これは単なるfaithfulnessでは捕まらない場合がある。古い文書に忠実でも、現在時点の回答としては誤りになり得るからである。

## 主要論点

### 1. 評価単位は「回答全体」ではなく「主張」

RAG hallucination評価では、回答全体に1つの点数を付ける前に、回答を検証可能な最小主張へ分解する。例えば「NIST AI 600-1は2024年7月に公開され、confabulationを生成AI固有リスクの一つとして扱う」は、公開時期、文書名、リスク分類の3主張に分けられる。

主張単位にすると、同じ回答内で「支持あり」「支持なし」「矛盾」「引用不備」「古い情報」を混在して記録できる。医療・法務・行政のような高リスク用途では、一部だけ正しい長文回答を高得点にしないため、この粒度が重要になる[7][8]。

### 2. 4型分類と推奨メトリクス

| 型 | 判定質問 | 自動評価候補 | 人手確認で見る点 |
|---|---|---|---|
| 根拠なし主張 | この主張はretrieved contextから支持できるか | RAGAS Faithfulness、claim support率 | 暗黙推論を許す範囲、根拠文の粒度 |
| 文脈矛盾 | この主張はretrieved contextと両立するか | NLI/contradiction判定、RAGAS faithfulness低下 | 否定、条件、対象集団、時点の違い |
| 引用捏造 | 引用先は実在し、主張を支えるか | DOI/URL解決、引用ID照合、source attribution評価 | 書誌の実在、引用箇所、引用と主張の対応 |
| 古い情報の混入 | 文書の発行日・更新日・有効期間は問いの時点要件を満たすか | freshness score、版管理、retrieval time filter | 旧版と新版の優先順位、医療・規制の更新頻度 |

RAGASのContext Precisionは、関連チャンクが上位に並ぶかを評価し、Context Recallは参照回答に含まれる主張を支える文書が検索できているかを評価する[5]。Noise Sensitivityは、関連/非関連文書を使ったときに誤った主張を生成する頻度を見るため、不要文書に引きずられるRAGの失敗検出に使いやすい[5]。

### 3. RAGASで捕まるもの、捕まらないもの

RAGASの強みは、referenceなしでも回答と検索文脈の整合性をある程度評価できる点にある。RAGAS論文は、RAGを検索、文脈利用、生成品質の複数次元で評価する参照不要フレームワークを提案した[4]。公式docsのFaithfulnessは、回答中の主張のうち検索文脈で支持される割合として定義されている[5]。

一方で、次の失敗はRAGAS標準メトリクスだけでは不足しやすい。

- 引用欄に実在しない文献が混じる。回答本文が文脈に近くても、引用IDやDOIが偽物なら別途failにする。
- 検索文書が古い。回答が古い文書に忠実ならFaithfulnessは高く出る可能性がある。
- 医療のように「一部正しいが危険」な回答。一般的な正答率や平均スコアでは、禁忌、対象患者、緊急受診の条件などの重大欠落を過小評価し得る[7][8]。

### 4. 医療LLM評価から借りるべき観点

医療LLMでは、試験問題の正答率や一般QA性能だけでは、臨床現場での有効性や安全性を代表しにくい。Nature Medicineのレビューは、LLMの医療応用に期待と制約があり、医療現場での利用には精度、バイアス、安全性、説明責任などを考える必要があると整理している[7]。また、Agrawalらは、医療LLM評価ではデータ、タスク、メトリクスの選択が実世界の評価を歪め得るため、文脈に即した厳密な評価と透明性が必要だと論じている[8]。

RAG評価に引き直すと、医療用途では「根拠なし主張数」だけでなく、重大度を付ける必要がある。例えば、軽微な表現ゆれと、禁忌薬を推奨する矛盾は同じ1件ではない。AISIのヘルスケア領域ガイド公開資料も、ハルシネーションによる健康被害リスク、医療・健康に関する誤った情報や危険情報による生命・健康への直接被害を明示している[9]。

### 5. NIST GenAI Profileを評価設計に落とす

NIST AI 600-1は、生成AIのconfabulationを「自信ありげだが誤った/虚偽の内容」とし、入力からの逸脱、同一文脈内矛盾、捏造された論理や引用を含むと説明している[3]。また、生成AIリスクはライフサイクル、スコープ、リスク源、時間スケールで変わるため、組織は利用文脈に応じて測定方法を調整すべきだとしている[3]。

したがって、RAG hallucination評価は、ベンチマーク一回限りではなく、次の運用指標として設計する。

- pre-deployment: テストセットで4型別の発生率と重大度を測る。
- release gate: 高リスク型、特に医療・法務・金融の文脈矛盾と古い情報混入にしきい値を置く。
- post-deployment: ユーザー報告、引用解決失敗、古いソース使用率、検索インデックス更新遅延を監視する。
- incident review: 捏造引用や重大な文脈矛盾は、検索器、プロンプト、文書メタデータ、生成モデルのどこで起きたかを切り分ける。

## 信頼できるソースの読み方

このテーマでは、ソース種別ごとに役割を分ける。

- RAGの基本構造: NeurIPS論文など原論文を優先する。RAGの効能だけでなく、未解決問題としての根拠提示・知識更新を見る[1]。
- hallucination定義: 包括的レビューとNISTの公的リスク文書を併用する。研究上の分類と政策/リスク管理上の分類が一致しないため、両方を確認する[2][3]。
- RAG評価メトリクス: RAGAS論文で思想を確認し、実装上の現行定義は公式docsを確認する。docsは更新されるため、記事作成時点では2025年12月更新のstable docsを参照した[4][5]。
- 医療LLM評価: 個別モデルの宣伝資料ではなく、レビュー、評価批判、ヘルスケア安全評価ガイドを優先する[7][8][9]。
- 日本語資料: 日本の制度・実務文脈では、AISI/IPA、経産省・総務省、デジタル庁などの公式資料を優先する。今回はハルシネーションと医療・ヘルスケアリスクの記述が直接的なAISI資料を中心にした[9][10]。

## 日本語ソースで確認した点

AISI/IPAは、2026年4月3日に「ヘルスケア領域におけるAIセーフティ評価観点ガイド」を策定したと発表し、ヘルスケア分野ではハルシネーション、プライバシー、セキュリティなどが特有の課題であること、誤った医療・健康情報や危険情報が患者の生命・健康に直接被害をもたらし得ることを明示している[9]。これは、RAG hallucination評価に重大度ラベルを入れる根拠になる。

経済産業省・総務省のAI事業者ガイドライン第1.0版は、生成AIの普及を含む急速な技術変化を踏まえて、既存ガイドラインを統合・更新したものとして位置づけられている[10]。このノートでは個別メトリクスの根拠には使わず、日本国内でAI事業者がリスク管理を設計する際の上位資料として扱う。

## 限界と未解決問題

- LLM-as-a-judgeでfaithfulnessや矛盾を判定する場合、評価器自体もhallucinationし得る。高リスク用途では、ルールベース検査、DOI/URL解決、専門家レビューを組み合わせる必要がある。
- 「検索文脈から推論できる」の範囲は曖昧である。厳密に明示根拠だけを許すのか、常識的な含意を許すのかをタスクごとに固定しないと、評価が揺れる。
- 古い情報の混入は、文書日付だけでは判定できない。旧版だが歴史説明として妥当な場合、新版があるため無効な場合、地域・制度で有効期間が違う場合を分ける必要がある。
- 引用捏造は、書誌の実在だけでは不十分である。実在文献を引用していても、主張を支えていない場合は「引用ミスマッチ」として別ラベルにする。
- 医療LLM評価では、公開ベンチマークのスコアが高くても、現場の患者集団、ワークフロー、責任分界、更新頻度に合わないと安全性を保証しない[8]。

## 次に学ぶべき概念

- Faithfulness
- Groundedness
- Context Precision
- Context Recall
- Noise Sensitivity
- Claim decomposition
- Natural Language Inference
- Source attribution
- Citation verification
- Freshness evaluation
- Temporal QA
- Clinical safety evaluation
- LLM-as-a-judge calibration
- Incident taxonomy

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `MOC｜RAG評価` の「hallucinationとunsupported claim」配下に本ノートを追加する候補。
- 指標別の整理として、Faithfulness、Context Precision、Context Recall、Noise Sensitivityへの分岐ノートを作る候補。
- 高リスク用途別の整理として、医療LLM評価、行政RAG評価、法務RAG評価を別ノート化する候補。
- 失敗モード別の整理として、根拠なし主張、文脈矛盾、引用捏造、古い情報の混入を独立ノート化する候補。

## 参考文献

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html / https://doi.org/10.48550/arXiv.2005.11401

[2] Ziwei Ji, Nayeon Lee, Rita Frieske, Tiezheng Yu, Dan Su, Yan Xu, Etsuko Ishii, Ye Jin Bang, Andrea Madotto, Pascale Fung. "Survey of Hallucination in Natural Language Generation." ACM Computing Surveys, 55(12), 2023. https://doi.org/10.1145/3571730

[3] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. https://doi.org/10.6028/NIST.AI.600-1

[4] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv, 2023. https://doi.org/10.48550/arXiv.2309.15217

[5] Ragas. "Metrics: Retrieval Augmented Generation metrics." Official documentation, stable docs, accessed 2026-04-30. https://docs.ragas.io/en/stable/concepts/metrics/

[6] William H. Walters, Esther Isabelle Wilder. "Fabrication and errors in the bibliographic citations generated by ChatGPT." Scientific Reports 13, 14045, 2023. https://doi.org/10.1038/s41598-023-41032-5

[7] Arun James Thirunavukarasu, Darren Shu Jeng Ting, Kabilan Elangovan, Laura Gutierrez, Ting Fang Tan, Daniel Shu Wei Ting. "Large language models in medicine." Nature Medicine 29, 1930-1940, 2023. https://doi.org/10.1038/s41591-023-02448-8

[8] Monica Agrawal, Irene Y. Chen, Freya Gulamali, Shalmali Joshi. "The evaluation illusion of large language models in medicine." npj Digital Medicine 8, 600, 2025. https://doi.org/10.1038/s41746-025-01963-x

[9] IPA / AIセーフティ・インスティテュート. "プレス発表：AISI、「ヘルスケア領域におけるAIセーフティ評価観点ガイド」を策定." 2026-04-03. https://www.ipa.go.jp/pressrelease/2026/press20260403.html

[10] 経済産業省・総務省. "「AI事業者ガイドライン（第1.0版）」を取りまとめました." 2024-04-19. https://www.meti.go.jp/press/2024/04/20240419004/20240419004.html

## 更新ログ

- 2026-04-30: 初版作成。RAG hallucinationを4型に分け、RAGAS、NIST AI 600-1、医療LLM評価、日本語公式資料を接続した。
