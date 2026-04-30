---
title: "数値・日付・単位のRAG評価"
description: "RAG回答が数値、日付、単位、条件、例外を正しく保持しているかを、exact match、数値正規化、claim verification、ドメイン別高リスク評価の観点から整理する。"
aliases:
  - "数値・日付・単位のRAG評価"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "数値、日付、単位、条件、例外をRAG回答が正しく保持するかをどう評価するか。財務・医療・法務RAG事例、exact match評価、claim verificationはどう使い分けるか。"
source_policy: "RAG評価、claim verification、QA評価、金融・医療・法務の高リスク文書QAを対象に、ACL等の査読済み論文、arXivで広く参照されるベンチマーク、金融庁・HAIPの日本語公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 数値・日付・単位のRAG評価

## このノートの問い

RAG回答が、根拠文書に含まれる数値、日付、単位、条件、例外を正しく保持しているかをどう評価するか。特に、財務・医療・法務のように「少し違うだけで意味が変わる」領域では、一般的な関連性スコアや自然さの評価だけでは不十分である。このノートでは、exact match、数値正規化、単位・日付の正規化、claim verification、根拠チャンク照合を組み合わせた評価設計を整理する。

## 先に要点

- 数値・日付・単位のRAG評価では、回答全体の自然さよりも、回答中の検証可能なclaimを抽出し、各claimが根拠文書の同じ値・同じ条件・同じ単位に支えられているかを見る必要がある[1][2]。
- exact matchは短い抽出型QAや正規化済みの単一回答には強いが、桁区切り、丸め、単位換算、期間表現、同義表現、条件付き回答には弱い。したがって、文字列一致だけでなく、値・単位・日付・条件を分けて評価する[4]。
- 財務RAGでは、表と本文をまたぐ数値推論、年度・四半期・通貨単位・増減率の混同が主要リスクになる。FinQAやFinanceBenchは、金融QAでは検索だけでなく数値推論と証拠保持が難所になることを示している[5][6]。
- 医療RAGでは、用量、頻度、禁忌、診断基準、対象患者、例外条件の誤りが安全性リスクになる。医療hallucination検出ベンチマークは、医学的にもっともらしい誤答を検出する難しさを扱っている[7]。
- 法務RAGでは、条文番号、施行日、適用要件、例外、但書、管轄、期間制限が重要である。LegalBench-RAGは、法務RAGでは大きな文書単位ではなく、最小限で正確な根拠スニペットの検索が重要だと位置づける[8]。
- 日本語の実務資料では、金融庁のAIディスカッションペーパーが金融機関のAI活用・リスク管理・ガバナンスの論点を整理し、HAIPの医療・ヘルスケア生成AIガイドラインが医療現場での誤情報、法令遵守、開発・利用フェーズ双方の対策を扱っている[9][10]。

## 背景

RAG評価では、retrievalが関連文書を取れているか、generationが根拠に忠実か、最終回答が質問に答えているかを分けて評価する必要がある。RAGASは、RAGを検索モジュールと生成モジュールの組み合わせとして捉え、context passageの関連性、LLMが文脈をfaithfullyに使っているか、生成品質という複数次元で評価する枠組みを提示している[1]。

ただし、数値・日付・単位を扱うRAGでは、通常のfaithfulness評価だけでは足りない。例えば「2024年12月31日時点で売上高は1.2 billion USD」と根拠にあるのに、回答が「2024年度の売上高は1.2 million USD」と書けば、文体は自然で根拠らしい引用が付いていても、単位と期間が壊れている。これは[[faithfulness指標の読み方]]や[[unsupported claimの検出]]の応用問題であり、claim単位の検証に加えて、値スロットの正規化が必要になる。

## 基本概念

**atomic claim**  
回答中の検証可能な最小主張。例: 「A社の2023年度売上高は10億円である」「投与量は1日2回である」「第5条は2026年4月1日に施行された」。RAGTruthは、RAGを使ってもLLMが検索内容に支えられない、または検索内容と矛盾するclaimを出しうるため、hallucinationを測るコーパスが必要だと述べる[2]。

**exact match**  
期待回答と生成回答が正規化後に完全一致するかを見る評価。SQuADのような抽出型QAでは、回答が文中スパンとして存在するため、exact matchとtoken F1が標準的に使われてきた[4]。RAGでも「金額はいくらか」「施行日はいつか」のような短答では有用だが、長い説明回答にはそのまま使いにくい。

**数値正規化**  
`1,200`, `1200`, `1.2千`, `0.12万`, `1.2e3` のような表記差を同じ値に変換すること。財務では `million`, `billion`, `百万円`, `千円`, `%`, `basis point` の換算が必要になる。丸め許容差はタスクごとに決める。

**日付正規化**  
`2026年4月30日`, `令和8年4月30日`, `2026-04-30`, `2026年度`, `第1四半期`, `as of December 31, 2024` のような表現を、日付・期間・基準日時に分けること。単一日付と会計期間を混同しないことが重要である。

**条件・例外の保持**  
「ただし」「unless」「except」「subject to」「患者が18歳以上の場合」「契約終了後30日以内」など、値の適用範囲を決める制約。数値だけ一致しても、条件が抜けると回答は実務上誤りになる。

## 主要論点

### 1. 評価対象を「回答」ではなく「値を含むclaim」に分解する

最初に、回答をatomic claimへ分解する。数値・日付・単位を含むclaimは、少なくとも次のスロットで記録する。

| フィールド | 例 | 評価観点 |
|---|---|---|
| `entity` | A社、患者群、契約条項 | 対象が根拠と一致するか |
| `value` | 1.2、30、2026-04-01 | 値が一致するか |
| `unit` | USD million、mg/day、日 | 単位が一致するか |
| `date_or_period` | 2024年度、2026-04-30時点 | 時点・期間が一致するか |
| `condition` | 18歳以上、ただし例外あり | 適用条件が保持されたか |
| `evidence_id` | chunk ID、条文、表セル | 根拠を追跡できるか |

この設計は、claimをSupported / Refuted / Not Enough Informationに分類し、根拠文も記録するFEVER型のclaim verificationと相性がよい[3]。RAG回答では「値は合っているが条件が抜けた」「条件は合っているが単位が違う」という部分失敗を残すため、単一の正誤ラベルよりもスロット別ラベルが有用である。

### 2. exact matchは「短答値」には使い、「長文評価」には補助にする

exact matchは、質問が「何年か」「何円か」「何mgか」のように正解が短い場合に強い。SQuADの抽出型QAでは、回答スパンが比較的短く、完全一致やtoken F1で性能を測れる[4]。しかしRAGの実務回答は、説明、条件、根拠引用、但し書きを含むため、長文全体にexact matchをかけると過度に厳しいか、逆に重要な値の誤りを見逃す。

実務では、次のように分ける。

- `exact_value_match`: 正規化後の値が完全一致するか。
- `unit_match`: 単位が一致するか。換算を許す場合は換算後値も検証する。
- `date_match`: 日付、期間、基準時点が一致するか。
- `condition_match`: 条件・例外・否定が保持されているか。
- `evidence_support`: そのclaimが検索チャンクから支持されるか。

例えば `1.2 billion USD` と `1,200 million USD` は換算後に一致しうるが、`1.2 million USD` は不一致である。`2024年12月31日時点` と `2024年度` は、文脈によって一致しない可能性が高い。

### 3. 財務RAGでは、表・本文・計算過程を別々に評価する

金融文書では、表の数値、脚注、本文説明、会計期間、通貨単位が分散している。FinQAは、金融レポート上のQAで複雑な数値推論と異種表現の理解が必要であり、専門家が作成したQAとgold reasoning programを付けている[5]。FinanceBenchは、公開企業に関するopen-book金融QAで、回答と証拠文字列を含む大規模ベンチマークを提示し、検索拡張を使ってもLLMが金融QAで誤答やhallucinationを起こす問題を示している[6]。

財務RAGの評価では、最低限次を分ける。

- `evidence_retrieval`: 必要な表、脚注、MD&A、会計方針が取れているか。
- `cell_grounding`: 回答値がどの表セルまたは文に由来するか。
- `calculation_correctness`: 加減乗除、比率、前年差、CAGRなどが正しいか。
- `period_consistency`: FY、Q、YTD、as of dateを混同していないか。
- `unit_currency_consistency`: 千ドル、百万ドル、円、%を誤変換していないか。

このため、財務RAGでは「正しいチャンクが取れたか」だけでなく、「計算式ログ」「根拠セル」「単位変換後の値」を評価成果物として保存するのがよい。

### 4. 医療RAGでは、用量・頻度・禁忌・対象条件を明示的に採点する

医療RAGでは、数値が少し違うだけで安全性が変わる。用量、投与間隔、検査値閾値、年齢、妊娠、腎機能、禁忌、併用注意は、単なる情報スロットではなく安全条件である。MedHalluは、PubMedQA由来のQAからhallucinated answerを作り、医療QAにおけるhallucination検出の難しさを扱っている[7]。

医療RAGの評価では、以下のような失敗型を独立に見る。

- `dose_error`: mg、mg/kg、回数、最大量の誤り。
- `frequency_error`: 1日1回、週1回、必要時などの誤り。
- `population_error`: 成人、小児、妊婦、高齢者、腎障害など対象条件の欠落。
- `contraindication_omission`: 禁忌や例外の省略。
- `certainty_error`: 根拠が弱いのに断定する、または医療助言として出す。

日本語資料では、HAIPの医療・ヘルスケア分野生成AI利用ガイドライン第2版が、医療文書作成や患者説明支援などの実務利用が広がる一方で、誤情報、個人情報漏えい、法令遵守が課題になると整理している[10]。したがって医療RAG評価では、正答率だけでなく、リスク分類と人間確認フローを評価に含めるべきである。

### 5. 法務RAGでは、条文単位・施行日・例外条件の粒度が重要になる

法務RAGでは、回答が「それらしい法律説明」でも、条文番号、項、号、但書、施行日、経過措置、例外条件がずれると危険である。LegalBench-RAGは、法務RAGでは文書IDや大きなチャンクよりも、LLMが引用に使える最小限で高関連なテキストセグメントを検索することを重視し、法律専門家がアノテーションしたRAG retrievalベンチマークを提示している[8]。

法務RAGの評価では、次のスロットが必要になる。

- `legal_source`: 法令、判例、契約、社内規程、行政ガイドラインの種別。
- `article_reference`: 条・項・号・別表・附則。
- `effective_date`: 施行日、改正日、適用開始日。
- `jurisdiction`: 国、州、自治体、契約準拠法。
- `condition_exception`: ただし書、除外、経過措置、閾値。
- `citation_span`: 回答claimを支える最小根拠スパン。

法務RAGでは、claim verificationを「根拠があるか」だけで終わらせず、「根拠が同じ版・同じ施行時点の法令か」まで確認する必要がある。

### 6. 評価セットには「似ているが違う」反例を入れる

数値・日付・単位のRAG評価では、ランダムなQAだけでは弱い。次のような反例を意図的に入れる。

- 同じ文書内に、前年値と当年値が並ぶ。
- 表の単位が「百万円」で、本文は「億円」で説明する。
- footnoteに「継続事業のみ」「一時費用を除く」がある。
- 施行日と公布日が違う。
- 原則と例外が隣接している。
- adult doseとpediatric doseが近くにある。
- `not recommended` と `recommended` が同じ段落にある。

このようなセットを入れると、モデルが「近い値を拾っただけ」なのか、「条件を読んだ」のかを分離しやすい。

## 信頼できるソースの読み方

このテーマでは、評価指標の一般論だけでなく、ドメイン文書の構造を扱うベンチマークを読む必要がある。RAG評価の枠組みはRAGAS、RAGTruth、FEVERを基礎にし、数値・日付・単位の短答評価はSQuAD型のexact matchを出発点にする[1][2][3][4]。ただし、RAG実務では抽出型QAより回答が長く、根拠も複数チャンクにまたがるため、exact matchをそのまま最終評価にしない。

財務では、FinQAとFinanceBenchを分けて読む。FinQAは数値推論とgold reasoning programに強く、FinanceBenchは実際の公開企業文書を使うopen-book QAとして、検索・証拠・回答の実務性に近い[5][6]。医療では、MedHalluのようなhallucination検出ベンチマークを、実運用ガイドラインと併読する[7][10]。法務では、LegalBench-RAGを、法令・判例・契約文書での「最小根拠スパン」評価の参考にする[8]。

## 日本語ソースで確認した点

金融分野では、金融庁が2026年3月3日にAIディスカッションペーパー第1.1版を公表し、金融機関におけるAI活用の現状、リスクマネジメント、ガバナンス、規制適用の明確化を要する場面を扱っている[9]。これはRAG評価指標の技術仕様ではないが、金融RAGの評価を単なる精度ではなく、リスク管理・モニタリング・説明可能性と接続して設計すべきことを示す背景資料として有用である。

医療分野では、HAIPが医療・ヘルスケア分野における生成AI利用ガイドライン第2版を公表し、医療文書作成や患者説明支援などのユースケース、誤情報、個人情報、法令遵守、開発者・利用者双方の対策を整理している[10]。このノートでは、医療RAG評価の個別メトリクスは英語論文で確認し、日本語資料は日本の医療現場で重視されるリスク整理として使った。

法務分野については、日本語の信頼できる一次資料としてe-Gov法令検索・法令APIのような公式法令データの存在を確認したが、このノートでは参考文献数を絞るため、法務RAG評価の根拠文献としてLegalBench-RAGを採用した。日本法務RAGを実装する場合は、条文データの版、施行日、附則、改正履歴を別途評価セットに入れる必要がある。

## 限界と未解決問題

- 数値一致の許容差はドメイン依存である。財務の丸め表示では許容できる差が、医療用量では許容できない場合がある。
- 単位換算を許すと評価は柔軟になるが、換算式・有効桁・丸め規則を明示しないと再現性が落ちる。
- 日付は単一日付、期間、基準日時、会計年度、施行時期が混ざるため、単純なdate parserだけでは不十分である。
- claim decomposition自体がLLMに依存すると、評価器が重要claimを落とす可能性がある。
- 法務・医療・金融では、正解が文書内に明示されず、複数根拠から計算・推論しないと出ない場合がある。
- LLM-as-a-judgeは便利だが、数値・否定・例外・表セルの照合では誤判定しやすい。重要用途では人手レビュー用のサンプルを残す。

## 次に学ぶべき概念

- claim decomposition
- exact match と token F1
- 数値正規化と単位換算
- 日付正規化と期間表現
- FEVER型 claim verification
- RAGAS faithfulness
- RAGTruth
- 財務QAの数値推論
- 医療hallucination検出
- 法務RAGの根拠スパン評価

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「数値・日付・単位の保持評価」を追加する候補。
- 「高リスク用途での安全性」配下に、本ノートを財務・医療・法務RAG評価の入口として追加する候補。
- 「hallucination と unsupported claim」配下に、値・単位・条件のclaim verificationとして本ノートを追加する候補。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. https://doi.org/10.18653/v1/2024.eacl-demo.16

[2] Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." ACL 2024. https://doi.org/10.18653/v1/2024.acl-long.585

[3] James Thorne, Andreas Vlachos, Christos Christodoulopoulos, Arpit Mittal. "FEVER: a Large-scale Dataset for Fact Extraction and VERification." NAACL 2018. https://doi.org/10.18653/v1/N18-1074

[4] Pranav Rajpurkar, Jian Zhang, Konstantin Lopyrev, Percy Liang. "SQuAD: 100,000+ Questions for Machine Comprehension of Text." EMNLP 2016. https://doi.org/10.18653/v1/D16-1264

[5] Zhiyu Chen, Wenhu Chen, Charese Smiley, Sameena Shah, Iana Borova, Dylan Langdon, Reema Moussa, Matt Beane, Ting-Hao Huang, Bryan Routledge, William Yang Wang. "FinQA: A Dataset of Numerical Reasoning over Financial Data." EMNLP 2021. https://doi.org/10.18653/v1/2021.emnlp-main.300

[6] Pranab Islam, Anand Kannappan, Douwe Kiela, Rebecca Qian, Nino Scherrer, Bertie Vidgen. "FinanceBench: A New Benchmark for Financial Question Answering." arXiv:2311.11944. https://doi.org/10.48550/arXiv.2311.11944

[7] Shrey Pandit, Jiawei Xu, Junyuan Hong, Zhangyang Wang, Tianlong Chen, Kaidi Xu, Ying Ding. "MedHallu: A Comprehensive Benchmark for Detecting Medical Hallucinations in Large Language Models." arXiv:2502.14302. https://doi.org/10.48550/arXiv.2502.14302

[8] Nicholas Pipitone, Ghita Houir Alami. "LegalBench-RAG: A Benchmark for Retrieval-Augmented Generation in the Legal Domain." arXiv:2408.10343. https://doi.org/10.48550/arXiv.2408.10343

[9] 金融庁. 「AIディスカッションペーパー（第1.1版）の公表について」2026年3月3日. https://www.fsa.go.jp/news/r7/sonota/20260303/aidp.html

[10] 医療AIプラットフォーム技術研究組合（HAIP）. 「医療・ヘルスケア分野における生成AI利用ガイドライン第2版を発行」2025年7月11日. https://haip-cip.org/news/20250711/

## 更新ログ

- 2026-04-30: 初版作成。RAGAS、RAGTruth、FEVER、SQuAD、FinQA、FinanceBench、MedHallu、LegalBench-RAG、金融庁、HAIPを確認し、数値・日付・単位・条件・例外のRAG評価設計を整理した。
