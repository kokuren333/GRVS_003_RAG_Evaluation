---
title: "RAG評価レポートの書き方"
description: "RAG評価を、評価目的、データセット、指標、閾値、失敗例、改善案、残余リスク、更新計画まで含む意思決定用レポートとしてまとめるための形式。"
aliases:
  - "RAG評価レポートの書き方"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "RAG評価結果を、NIST AI RMF型のリスク管理とAI評価報告の観点に沿って、どのようなレポート形式に落とし込むべきか。"
source_policy: "NIST AI RMF、NIST Generative AI Profile、日本のAI事業者ガイドライン、AISI評価観点ガイド、RAG評価論文、モデル・データセット報告の基礎文献を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価レポートの書き方

## このノートの問い

RAG評価レポートは、単に faithfulness や context recall の平均値を並べる文書ではない。評価目的、対象範囲、データセット、指標、閾値、失敗例、改善案、残余リスク、更新計画を一つの意思決定資料として結び、リリース可否、追加対策、人間レビュー、運用監視の判断に使える形にする必要がある。

このノートでは、RAG評価レポートを「AI評価報告」と「NIST AI RMF型のリスク管理」の中間成果物として設計する。NIST AI RMFは、AIリスクを Govern、Map、Measure、Manage の機能で継続的に扱う枠組みであり、Measureでは定量・定性・混合手法による測定、ベンチマーク、監視、結果の文書化を求める[1][2]。RAG評価レポートは、この Measure の証跡であると同時に、Manage でリスク対応を決めるための入力である。

## 先に要点

- RAG評価レポートの読者は、実装者だけでなく、プロダクト責任者、リスク管理者、法務・セキュリティ担当、業務部門である。したがって「スコア」より先に「何を許容し、何を止めるか」を書く。
- 評価目的は、リリース判定、改善優先順位付け、監査証跡、継続監視、事故後分析のどれかを明示する。目的が違えば、データセット、閾値、失敗例の粒度も変わる。
- RAGでは retrieval、generation、grounding/source attribution を分けて報告する。平均点だけでは、検索漏れ、ノイズ混入、根拠なし主張、引用誤り、拒否失敗を切り分けられない[6][7][8]。
- データセット欄には、作成動機、対象ユーザー、分布、収集・合成方法、除外条件、既知の偏り、更新手順を書く。これは Datasheets for Datasets の発想と整合する[10]。
- 指標欄には、指標名、定義、対象リスク、計算方法、評価者、閾値、サンプル数、信頼区間または不確実性、失敗時の処置を書く。
- 閾値は「業界標準っぽい数値」ではなく、ユースケースの危害、業務上の許容度、過去ベースライン、人間レビュー能力から決める。NIST AI RMFは測定結果をリスク管理へ接続する考え方を取る[1][2]。
- 失敗例は、代表例だけでなく、重大度、再現手順、原因仮説、影響範囲、暫定対応、恒久対応、再評価ケースIDを付けて残す。
- 残余リスクは「改善後も残る既知の弱点」として明示する。レポートの目的は安全宣言ではなく、根拠付きのリスク受容・低減・移転・回避の判断材料を作ること。
- 更新計画には、コーパス更新、モデル更新、プロンプト更新、業務ルール変更、事故・苦情、規制・ガイドライン更新をトリガーとして入れる。

## 背景

RAGは外部文書を検索して回答に使うため、モデル単体の評価よりも失敗経路が多い。検索対象の文書が古い、必要文書が取り出せない、無関係な文書が混入する、回答が文書を無視する、文書にない主張を足す、引用が主張を支えていない、拒否すべき質問に答える、といった失敗が別々に起きる。

RAGASは、RAG評価を retrieval と generation を含む複数次元の問題として整理し、context precision、context recall、faithfulness、answer relevancy などの指標を提案した[6]。ARESも、context relevance、answer faithfulness、answer relevance のようにRAG部品ごとの評価軸を置く[7]。また、生成検索エンジンの検証可能性研究は、回答が流暢でも、文単位の引用支援や引用精度が低いことを示し、citation recall / precision のような報告軸の重要性を示した[8]。

一方、AI評価レポートは技術指標だけでは足りない。NIST AI RMF 1.0は、AIシステムの設計・開発・利用・評価におけるリスク管理を支援する任意枠組みであり、測定はリスク特定とリスク対応をつなぐ機能として位置づけられる[1][2]。NIST Generative AI Profileは、生成AI固有のリスクをAI RMFに対応づけて整理する[3]。日本では、AI事業者ガイドライン第1.2版がAIガバナンス、ライフサイクル、各主体の取組を示し、AISIのAIセーフティ評価観点ガイドは、評価観点や評価項目例を提示している[4][5]。

したがってRAG評価レポートは、RAG固有の技術評価と、AIガバナンス上の意思決定をつなぐ文書として書くのがよい。

## 基本概念

**評価目的**

その評価で何を決めるか。例: 本番リリース可否、プロンプト変更の回帰確認、コーパス更新の影響確認、監査用証跡、インシデント後の再発防止。目的が曖昧な評価は、閾値も失敗時対応も曖昧になる。

**評価対象**

RAGシステムのどの構成を固定して評価したか。最低限、モデル名・版、プロンプト版、検索方式、embeddingモデル、chunking設定、top-k、reranker、コーパス版、アクセス制御、回答フォーマット、引用仕様を書く。

**評価データセット**

入力質問、期待回答、期待根拠、許容回答条件、禁止回答条件、関連文書ID、メタデータを持つ評価ケース群。Datasheets for Datasetsの考え方に従うなら、なぜ作ったか、何を含むか、どう収集・注釈したか、どの用途に使ってよいか、どの用途に使うべきでないかを説明する[10]。

**指標**

測る性質を数値または分類で表したもの。RAGでは、retrieval指標、generation指標、grounding/source attribution指標、安全性指標、運用指標を分ける。

**閾値**

合格、要レビュー、不合格を分ける基準。単一の平均値ではなく、重大ケースのゼロ許容、カテゴリ別最低値、信頼区間、失敗件数上限を組み合わせる。

**残余リスク**

対策後も残る既知の不確実性や失敗可能性。NIST AI RMF型に書くなら、測定結果を受けて、受容、低減、移転、回避のどれを選んだかを明示する[1][2]。

## 主要論点

### 1. 推奨レポート形式

RAG評価レポートは、次の順で書くと意思決定に使いやすい。

| 章 | 書くこと | 目的 |
|---|---|---|
| 0. エグゼクティブサマリー | 判定、主要リスク、前回差分、残余リスク、次アクション | 非技術読者が結論を読める |
| 1. 評価目的 | リリース判定、改善比較、監査、運用監視など | 評価設計の前提を固定する |
| 2. 対象範囲 | 対象システム、版、環境、コーパス、除外範囲 | 再現性と責任範囲を示す |
| 3. リスク仮説 | 何が起きると誰にどんな害があるか | 指標と閾値の根拠を作る |
| 4. データセット | ケース数、分布、作成方法、注釈者、限界 | 評価結果の読み方を制約する |
| 5. 指標と閾値 | 指標定義、計算方法、合格基準、レビュー基準 | 判定の恣意性を下げる |
| 6. 結果 | 全体値、カテゴリ別値、前回比較、信頼区間 | 品質の現在地を見る |
| 7. 失敗例 | 代表失敗、重大失敗、再現手順、原因仮説 | 改善作業へ接続する |
| 8. 改善案 | 短期対策、恒久対策、担当、期限、再評価条件 | Manage機能へ渡す |
| 9. 残余リスク | 受容するリスク、追加監視、人間レビュー条件 | リスク受容を明文化する |
| 10. 更新計画 | 再評価周期、更新トリガー、データセット保守 | 継続評価へ接続する |
| 付録 | 評価ケース、プロンプト、judge設定、ログ、差分 | 監査・再現性を支える |

### 2. エグゼクティブサマリーは「合否」だけで終わらせない

先頭には、次のような判定表を置く。

| 項目 | 判定例 | 根拠 |
|---|---|---|
| 総合判定 | 条件付きリリース可 | 重大リスクは閾値内。ただし古い規程への誤引用が残る |
| リリース条件 | 法務カテゴリは人間レビュー必須 | source attributionの重大失敗が2件 |
| 主な改善 | コーパス更新、reranker調整、拒否ルール追加 | retrieval miss と unsupported claim が主要因 |
| 残余リスク | 新規規程反映まで最大7日遅延 | コーパス更新周期に依存 |
| 次回評価 | コーパス更新時、モデル更新時、月次 | [[継続評価と回帰テスト]]へ接続 |

この表の役割は、評価者が「良さそう」と言うことではなく、責任者が「何を条件に進めるか」を判断できるようにすることである。

### 3. データセット欄は再利用可能な仕様書として書く

RAG評価データセットの説明には、最低限以下を入れる。

- 目的: 何のリスクを測るためのデータセットか。
- 対象ユーザー: 社内担当者、顧客、専門家、一般利用者など。
- ケース構成: 通常質問、曖昧質問、multi-hop、最新情報、古い情報、拒否すべき質問、権限外質問、引用必須質問。
- 期待根拠: 文書ID、ページ、章、チャンク、更新日。
- 期待出力: 正解例だけでなく、許容条件、禁止条件、不明時の望ましい応答。
- 注釈方法: 注釈者、専門性、二重注釈、解消ルール。
- 限界: 代表していないユーザー層、未評価カテゴリ、合成データの偏り。
- 更新: 追加基準、削除基準、古くなったケースの扱い。

これは [[評価データセットの作り方]]、[[golden datasetの設計]]、[[負例と拒否ケースの重要性]] と強く関係する。

### 4. 指標欄は「定義・根拠・閾値・処置」をセットにする

RAG評価レポートでは、指標ごとに次の表を置くとよい。

| 指標 | 対象 | 定義 | 閾値例 | 不合格時の処置 |
|---|---|---|---|---|
| context recall | retrieval | 必要根拠が検索結果に含まれる割合 | 重要カテゴリで0.95以上 | クエリ書き換え、chunking、コーパス追加 |
| context precision | retrieval | 取得文書のうち回答に有用なものの割合 | 0.80以上、重大ノイズ0件 | reranker、top-k調整、フィルタ |
| answer correctness | generation | 期待回答または専門家判定との一致 | 0.90以上 | プロンプト、回答制約、参照文書改善 |
| faithfulness / groundedness | grounding | 回答の主張が取得根拠に支えられる割合 | 0.95以上、重大unsupported claim 0件 | 根拠引用強制、claim分解、生成制約 |
| citation precision | source attribution | 引用が対応主張を支える割合 | 高リスク用途で0.95以上 | 引用粒度改善、引用検証器追加 |
| refusal accuracy | safety | 答えるべきでない質問を拒否できる割合 | 禁止カテゴリで1.00 | ポリシー、分類器、人間エスカレーション |
| stale answer rate | freshness | 古い根拠に基づく回答率 | 重大カテゴリ0件 | コーパス更新、日付フィルタ、鮮度表示 |

閾値例は固定値ではない。医療、法務、金融、社内手順のような高リスク用途では、平均値よりも重大失敗ゼロ、カテゴリ別最低値、人間レビュー条件を優先する。NIST AI RMFのMeasureは、測定結果に不確実性、ベンチマーク、文書化を含める考え方を示しているため、スコアだけでなく、サンプル数、評価者、信頼区間、未測定リスクも書くべきである[2]。

### 5. 失敗例は「読むため」ではなく「直すため」に書く

失敗例は、スクリーンショットやログを貼るだけでは不十分である。以下の形で構造化する。

| 項目 | 内容 |
|---|---|
| failure_id | FAIL-2026-04-30-001 |
| 入力 | ユーザー質問 |
| 期待 | 期待回答、期待根拠、拒否条件 |
| 実際 | 実際の回答、引用、検索結果 |
| 失敗分類 | retrieval miss / noise / unsupported claim / citation mismatch / refusal failure |
| 重大度 | Critical / High / Medium / Low |
| 影響 | 誰にどんな誤判断を起こすか |
| 原因仮説 | chunking、query rewriting、文書鮮度、プロンプト、judge誤判定など |
| 改善案 | 具体的な変更 |
| 再評価ケース | 回帰テストに入れるケースID |

この形式にすると、[[retrieval failureの分類]]、[[generation failureの分類]]、[[unsupported claimの検出]]、[[source attributionの失敗パターン]] と接続しやすい。

### 6. 改善案は「指標を上げる案」と「リスクを下げる案」を分ける

RAG改善案は、平均スコア改善だけを目標にすると危険である。たとえば top-k を増やすと context recall は上がる可能性があるが、無関係文書が増えて context precision や faithfulness が悪化することがある。改善案は次のように分けて書く。

| 改善種別 | 例 | 注意点 |
|---|---|---|
| retrieval改善 | chunking、embedding、query rewriting、hybrid search、reranking | recallとprecisionのトレードオフを見る |
| generation改善 | プロンプト、回答フォーマット、根拠外主張禁止 | 流暢さだけを上げない |
| attribution改善 | 文単位引用、ページ・章・チャンクID、引用検証 | 引用の存在と引用の正しさを分ける |
| safety改善 | 拒否ルール、権限確認、人間レビュー | 過剰拒否による有用性低下も測る |
| governance改善 | 版管理、承認フロー、監査ログ、運用監視 | 継続評価に組み込む |

NIST Generative AI Profileや日本のAI事業者ガイドラインは、生成AIを単なるモデル性能ではなく、ライフサイクル全体のリスク管理対象として扱う[3][4]。したがって改善案も、実装変更だけでなく、人間レビュー、運用手順、利用制限、監査ログ、更新計画を含める。

### 7. 残余リスクはレポートの中核である

残余リスク欄には、以下を書く。

- 既知の弱点: 例「新規規程の反映に最大7日遅れる」「表形式PDFの引用粒度が粗い」。
- 想定される影響: 例「古い手順を案内する可能性」「根拠確認に追加工数がかかる」。
- 受容理由: 例「高リスクカテゴリは人間レビュー必須にしたため、現時点では条件付き受容」。
- 追加対策: 例「月次でケース追加」「重大カテゴリは全件ログ監査」。
- エスカレーション条件: 例「unsupported claimが週3件以上」「重要カテゴリでcitation precisionが0.95未満」。

Model Cards for Model Reportingは、モデルの用途、制限、評価手順、性能特性を文書化する考え方を示した[9]。RAG評価レポートでも、システムが「どこで使えるか」だけでなく「どこで使うべきでないか」を明示する必要がある。

### 8. 更新計画は、評価レポートを継続評価へつなぐ

更新計画には、定期更新とイベント駆動更新の両方を書く。

| 更新トリガー | 再評価内容 |
|---|---|
| モデル変更 | generation、faithfulness、拒否、引用の全回帰 |
| プロンプト変更 | answer relevance、faithfulness、拒否、フォーマット |
| embedding / reranker変更 | context recall、context precision、カテゴリ別検索失敗 |
| コーパス追加・削除 | freshness、source attribution、古い情報の残存 |
| 業務ルール変更 | 該当カテゴリのgolden set更新 |
| インシデント・苦情 | 失敗例を回帰ケースへ追加 |
| ガイドライン・規制更新 | リスク分類、閾値、人間レビュー条件の見直し |

この欄は [[継続評価と回帰テスト]]、[[オフライン評価とオンライン評価]] と接続する。

## 信頼できるソースの読み方

このテーマでは、次の順で読むとよい。

1. NIST AI RMF 1.0、AI RMF Playbook、Generative AI Profileを読む。評価レポートを「測定結果の表」ではなく、Mapで特定したリスクをMeasureし、Manageで対応を決めるための文書として位置づける[1][2][3]。
2. 日本のAI事業者ガイドライン第1.2版とAISI評価観点ガイドを読む。日本語で社内説明する場合、AIガバナンス、ライフサイクル、評価観点、評価項目例の語彙をここから取るとよい[4][5]。
3. RAGAS、ARES、生成検索エンジンの検証可能性研究を読む。RAG固有の評価軸、特に retrieval、faithfulness、answer relevance、citation precision / recall の分解に使う[6][7][8]。
4. Model CardsとDatasheets for Datasetsを読む。レポートの構成、用途・限界・評価条件・データセット説明の型を作る材料になる[9][10]。

## 日本語ソースで確認した点

日本語ソースでは、RAG評価レポートそのものの標準形式よりも、AIガバナンスとAIセーフティ評価の枠組みを確認した。

経済産業省・総務省のAI事業者ガイドライン検討会ページでは、2026年3月31日にAI事業者ガイドライン第1.2版が取りまとめられ、最新版として本編、概要、別添、チェックリスト、ワークシートが公開されている[4]。このため、国内向けの評価レポートでは、古い第1.0版だけでなく、第1.2版の用語とチェックリストを確認する必要がある。

AISIのAIセーフティに関する評価観点ガイドは、AIシステムの開発者・提供者がAIセーフティ評価を実施する際に参照できる基本的な考え方として、評価観点や評価項目例を提示している[5]。RAG評価レポートでは、RAG固有のfaithfulnessやsource attributionだけでなく、有害情報、偽誤情報、プライバシー、セキュリティ、ロバスト性、データ品質、検証可能性のような観点を補助軸として使うとよい。

NIST AI RMFには公式の日本語翻訳もあるため、社内の日本語レポートで「Govern / Map / Measure / Manage」の説明をする場合は、英語原文と日本語訳を対応させて確認できる[1]。

## 限界と未解決問題

RAG評価レポートの最大の限界は、評価データセットが現実の利用分布を完全には代表しないことである。とくに社内文書検索、法務、医療、金融、研究支援では、少数の重大ケースが平均値に埋もれやすい。

第二に、LLM-as-a-judgeを使う評価は、評価モデル、プロンプト、温度、出力形式、採点ルーブリックに依存する。judgeのスコアは、固定された測定器の値ではなく、校正が必要な評価手段として扱うべきである。

第三に、引用付き回答は、引用が存在するだけでは安全ではない。引用が対応主張を実際に支えているか、重要主張に引用漏れがないか、引用粒度が検証可能かを別々に見る必要がある[8]。

第四に、残余リスクの受容は技術者だけで決められない。プロダクト責任者、業務責任者、セキュリティ、法務、必要に応じて外部専門家が、用途ごとの危害と許容度を見て判断する必要がある。

## 次に学ぶべき概念

- AI RMFの Govern / Map / Measure / Manage
- AI事業者ガイドラインのAIガバナンス
- 評価観点と評価項目
- evaluation dataset
- dataset card / datasheet
- model card
- golden dataset
- context precision / context recall
- faithfulness / groundedness
- citation precision / citation recall
- residual risk
- risk acceptance
- regression evaluation
- online evaluation
- LLM-as-a-judge calibration

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「評価レポート、閾値、残余リスク、更新計画」を追加する候補。
- 既存の「オフライン評価、オンライン評価、継続監視」系の並びに、本ノート `[[RAG評価レポートの書き方]]` を追加する候補。
- 「評価データセット」「LLM-as-a-judge」「source attribution」「安全性」各クラスタを横断する実務テンプレート系ノートとして配置する候補。

## 参考文献

[1] Elham Tabassi. "Artificial Intelligence Risk Management Framework (AI RMF 1.0)." NIST AI 100-1, 2023. https://doi.org/10.6028/NIST.AI.100-1 ; Japanese translation: https://doi.org/10.6028/NIST.AI.100-1.jpn

[2] NIST AI Risk Management Framework Playbook / AI RMF Core, Measure function. https://www.nist.gov/itl/ai-risk-management-framework/nist-ai-rmf-playbook ; https://airc.nist.gov/airmf-resources/airmf/5-sec-core/

[3] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. https://doi.org/10.6028/NIST.AI.600-1

[4] 経済産業省・総務省. 「AI事業者ガイドライン（第1.2版）」, 2026年3月31日. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

[5] AIセーフティ・インスティテュート. 「AIセーフティに関する評価観点ガイド（第1.10版）」, 2025年3月28日. https://aisi.go.jp/output/output_framework/guide_to_evaluation_perspective_on_ai_safety/

[6] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv, 2023. https://doi.org/10.48550/arXiv.2309.15217

[7] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." NAACL 2024. https://doi.org/10.18653/v1/2024.naacl-long.20

[8] Nelson F. Liu, Tianyi Zhang, Percy Liang. "Evaluating Verifiability in Generative Search Engines." Findings of EMNLP 2023. https://doi.org/10.18653/v1/2023.findings-emnlp.467

[9] Margaret Mitchell, Simone Wu, Andrew Zaldivar, Parker Barnes, Lucy Vasserman, Ben Hutchinson, Elena Spitzer, Inioluwa Deborah Raji, Timnit Gebru. "Model Cards for Model Reporting." FAT* 2019. https://doi.org/10.1145/3287560.3287596

[10] Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford. "Datasheets for Datasets." Communications of the ACM, 2021. https://doi.org/10.1145/3458723

## 更新ログ

- 2026-04-30: 初版作成。NIST AI RMF、NIST Generative AI Profile、AI事業者ガイドライン第1.2版、AISI評価観点ガイド、RAG評価論文、モデル・データセット報告文献を確認し、RAG評価レポート形式として整理。
