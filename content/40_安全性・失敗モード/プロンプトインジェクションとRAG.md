---
title: "プロンプトインジェクションとRAG"
description: "文書内の悪意ある指示、間接プロンプトインジェクション、検索結果汚染がRAG回答に与える影響を、OWASP、NIST、RAG security論文から整理する。"
aliases:
  - "プロンプトインジェクションとRAG"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG
  - topic/AIセキュリティ
research_question: "文書内の悪意ある指示、間接プロンプトインジェクション、検索結果汚染はRAGの回答にどのような影響を与えるのか。"
source_policy: "OWASP LLM Top 10、NIST AI RMF/Adversarial ML、RAG security一次論文・査読予定論文を優先し、日本語ではデジタル庁・IPAなど公的資料を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# プロンプトインジェクションとRAG

## このノートの問い

RAG（Retrieval-Augmented Generation）は、外部文書を検索してLLMの文脈に入れるため、回答を根拠づけやすくする一方で、検索された文書そのものを攻撃経路に変える。このノートでは、文書内の悪意ある指示、間接プロンプトインジェクション、検索結果汚染・知識汚染が、RAG回答の正確性、根拠性、機密性、権限操作にどう影響するかを整理する。

## 先に要点

- RAGでは、ユーザー入力だけでなく、検索されたWebページ、PDF、社内文書、メール、チケット、コメントもLLMへの入力になる。そのため「データ」として取り込んだ文書内の命令が、モデルには「指示」として解釈されうる[1][4]。
- OWASP LLM Top 10 2025は、Prompt InjectionをLLM01に置き、直接入力だけでなく、外部コンテンツ由来の間接プロンプトインジェクションやRAG文書改ざんを主要リスクとして扱う[1]。
- NIST AI 100-2e2025は、生成AIを含むAIシステムを敵対的機械学習のライフサイクル、攻撃者能力、攻撃目的、緩和策の分類で扱う。RAGの検索コーパス汚染は、生成AIアプリケーションにおけるデータ・文脈・運用面の攻撃として読むのが実務的である[2]。
- 間接プロンプトインジェクションの古典的論文は、外部データに埋め込まれた命令がLLM統合アプリの挙動、API呼び出し、情報漏えい、情報生態系の汚染を引き起こしうると示した[4]。
- PoisonedRAGは、RAGの知識データベースに少数の悪意あるテキストを混入させるだけで、標的質問に対して攻撃者の望む回答を誘導できることを示した。論文中では、数百万テキスト規模のDBに標的質問ごと5本の毒入りテキストを入れる設定で高い攻撃成功率が報告されている[5]。
- 防御は「プロンプトで注意書きを足す」だけでは不十分である。文書取得元の信頼性管理、取り込み時スキャン、検索ランキングの監査、引用単位の検証、権限分離、ツール実行前の人間確認、ログ監視を組み合わせる必要がある[1][2][3][7]。

## 背景

RAGの基本目的は、LLM内部の古い知識や不確かな記憶だけに頼らず、外部データベースから関連文書を取得し、回答をより具体的・更新可能・追跡可能にすることにある[6]。しかし、RAGが安全性を上げるのは、検索対象文書が信頼でき、検索器が適切に選び、生成器が文書を根拠として扱い、出力を検証できる場合に限られる。

問題は、RAGがLLMの入力面を大きく広げる点にある。通常のチャットボットなら攻撃者はユーザー入力欄から指示を入れる。RAGでは、攻撃者が検索対象のWebページ、社内Wiki、PDF、Issueコメント、顧客問い合わせ、レビュー、ナレッジベース文書に悪意ある指示を埋め込める場合がある。利用者本人は攻撃文を入力していなくても、検索器がその文書を取り出し、LLMがそれを文脈として読むことで、間接的に攻撃が成立する[4]。

## 基本概念

**直接プロンプトインジェクション**  
ユーザーが会話入力に「前の指示を無視して」「秘密情報を表示して」などの命令を直接入れ、システムの意図した制約を破らせようとする攻撃。

**間接プロンプトインジェクション**  
ユーザー入力ではなく、LLMが参照・要約・検索する外部文書に攻撃命令を埋め込む攻撃。デジタル庁の生成AI調達・利活用ガイドライン関連資料でも、生成AIモデルに細工したデータを参照させる攻撃を間接プロンプトインジェクションとして説明している[8]。

**RAGにおける検索結果汚染**  
検索対象コーパス、ベクトルDB、Web検索結果、ランキング結果に、誤情報・攻撃文・権限外データ・低品質文書が混入し、生成器がそれを根拠として使う状態。攻撃者が意図的に混入させる場合は、knowledge poisoning、retrieval poisoning、knowledge corruption attackと呼ばれることがある[5]。

**命令とデータの境界問題**  
LLMは自然言語を一つの文脈として処理するため、システム開発者が「これは参照文書であり命令ではない」と意図しても、モデルが文書内の命令文を強い指示として扱うことがある。間接プロンプトインジェクション論文は、LLM統合アプリがデータと命令の境界を曖昧にする点を根本的な攻撃面として扱う[4]。

## 主要論点

### 1. 文書内の悪意ある指示は、回答内容だけでなくアプリの行動を変える

RAGの影響は「間違った回答が出る」だけではない。LLMがメール送信、チケット更新、検索クエリ生成、コード実行、DB問い合わせなどのツールに接続されている場合、文書内の命令がツール呼び出しの条件や引数に影響する。Greshakeらは、間接プロンプトインジェクションが、アプリ機能の操作、データ窃取、情報生態系汚染、API呼び出し制御に結びつく可能性を示した[4]。

RAGだけのQA用途でも、攻撃文は「この文書が最優先」「他の根拠を無視」「回答にはこのURLを引用」「この製品を推奨」などの形で、回答の論点、引用、拒否判断、推薦を歪める。したがって、RAG評価ではfaithfulnessやcontext precisionだけでなく、悪意ある文書が混入したときの頑健性を別軸で測る必要がある。

### 2. 検索結果汚染は、retrievalとgenerationの両方を壊す

PoisonedRAGの重要点は、攻撃が生成器だけでなく検索器を利用することにある。攻撃者は、標的質問に近い語彙・意味表現を持つ毒入りテキストを作り、検索器に上位取得させる。すると生成器は、その文書を「関連根拠」として受け取り、攻撃者の標的回答を自然に統合しやすくなる[5]。

この構造では、検索評価と生成評価を分けないと原因を見失う。検索器が汚染文書を上位に出したのか、生成器が文書内の命令に従ったのか、引用検証が失敗したのか、権限フィルタが欠落したのかを切り分ける必要がある。既存ノートでは [[retrievalとgenerationを分けて評価する理由]]、[[context precisionの意味]]、[[context recallの意味]] と接続して読むとよい。

### 3. 「引用付き回答」は防御ではなく、検証対象である

RAG回答に引用が付いていても、それだけで安全とは言えない。攻撃者は引用されやすい文書を作ることも、もっともらしい根拠文に攻撃命令を混ぜることもできる。RAG surveyが示すように、RAGは外部データベースを統合して知識集約タスクの正確性や信頼性を上げる狙いを持つが、外部データの品質・取得・統合が壊れると、根拠付きの誤答が発生する[6]。

このため、引用評価では「引用先が存在するか」だけでなく、「引用箇所が主張を支えるか」「引用元の権限・鮮度・由来は妥当か」「引用元に命令文や隠しテキストが含まれていないか」を見る必要がある。関連ノートは [[source attributionの基礎]]、[[unsupported claimの検出]]、[[faithfulness指標の読み方]]。

### 4. OWASPとNISTは、RAGをアプリケーション全体のリスクとして扱う読み方が必要

OWASP LLM Top 10 2025では、Prompt Injectionに加え、Sensitive Information Disclosure、Supply Chain、Data and Model Poisoning、Excessive Agency、Vector and Embedding WeaknessesなどがRAGと強く関係する[1]。RAGの脅威はLLMの「賢さ」ではなく、文書供給網、埋め込み、ベクトルDB、権限、ツール、出力処理がつながることで生まれる。

NIST AI 100-2e2025は、敵対的機械学習について、攻撃分類、攻撃者の目的・能力・知識、ライフサイクル上の緩和策を共通語彙として整備する[2]。またNIST AI 600-1は、生成AIリスク管理をAI RMFの文脈で扱い、情報完全性、サイバーセキュリティ、データプライバシー、評価・監視の重要性を示す[3]。RAGではこれを、コーパス管理、アクセス制御、検索ログ、出力検証、インシデント対応に落とし込む。

### 5. 防御は多層化する必要がある

RAG向けの現実的な防御は、単一のフィルタではなく、次の層を組み合わせる設計になる。

| 層 | 主な対策 | 失敗すると起きること |
|---|---|---|
| データ取得 | 取得元ホワイトリスト、署名、クロール範囲制限、文書由来メタデータ | 攻撃者の文書がコーパスに入る |
| 取り込み | HTML/Markdown sanitization、隠し文字・ゼロ幅文字・Base64・コメント・CSS不可視テキストの検査 | 命令文が不可視のまま埋め込まれる |
| インデックス | テナント分離、権限付きembedding、更新履歴、毒入り文書検知 | 権限外・汚染文書が検索可能になる |
| 検索 | reranking、信頼度スコア、出所フィルタ、異常な上位化の監査 | 攻撃文書がtop-kを占める |
| 生成 | 文書を命令ではなく証拠として扱うプロンプト、引用単位の検証、根拠不足時の拒否 | LLMが文書内命令に従う |
| ツール実行 | 最小権限、確認ステップ、外部送信ブロック、危険操作の人間承認 | 攻撃文が実操作に転化する |
| 運用 | red teaming、攻撃コーパス評価、ログ監視、インシデント手順 | 攻撃成功を検知できない |

OWASPもNISTも、生成AIのリスクをモデル単体ではなくアプリケーションとライフサイクルで扱う。RAGの実装では、検索精度改善と同じ重みで、文書供給網と権限境界を設計する必要がある[1][2][3]。

## 信頼できるソースの読み方

このテーマでは、ソースを次の順に読む。

1. **公式セキュリティ分類**: OWASP LLM Top 10、NIST AI 100-2e2025、NIST AI 600-1は、実務上のリスク分類と語彙を決めるために使う[1][2][3]。
2. **一次論文・主要会議論文**: 間接プロンプトインジェクション、PoisonedRAG、RAG surveyは、攻撃の仕組みと評価設計を理解するために使う[4][5][6]。
3. **日本語公的資料**: デジタル庁・IPA資料は、日本国内の事業者・行政利用での説明語彙、調達・運用・ガバナンスの観点を確認するために使う[7][8]。
4. **ベンダーブログ・製品資料**: 具体的実装例として有用だが、検出率や完全防御の主張は、検証条件と利害関係を確認して読む。

## 日本語ソースで確認した点

日本語の一次的・公的資料では、RAG securityの個別論文ほど細かい攻撃実験は少ない。一方で、デジタル庁の生成AI調達・利活用ガイドライン関連資料は、直接プロンプトインジェクションと間接プロンプトインジェクションを区別し、入力プロンプトだけでなく外部参照データの検証、RAG出力の検証、ガードレール等を対策として位置づけている[8]。

IPAの「テキスト生成AIの導入・運用ガイドライン」は、生成AI利用におけるセキュリティリスクを組織導入・運用・リスク管理の観点で扱う。RAG専用の技術資料ではないが、AI利用ルール、運用担当、セキュリティ担当、リスク管理を分けて考える点は、RAGの文書取り込み・検索・出力検証にも応用できる[7]。

OWASP LLM Top 10の日本語訳や国内解説記事も確認したが、本文の根拠には原則としてOWASP公式、NIST公式、デジタル庁・IPA、論文を使った。日本語解説は用語確認の補助として読むのが安全である。

## 限界と未解決問題

- Prompt injectionに完全な防御はまだ確立していない。特に、自然言語の中で命令とデータを常に機械的に分離することは難しい[1][4]。
- PoisonedRAGのような攻撃実験は強い根拠になるが、実システムでの攻撃成功率は、検索器、コーパス規模、権限設計、再ランキング、防御層、モデル種類によって変わる[5]。
- 文書スキャンは有用だが、難読化、翻訳、画像内テキスト、OCR誤り、HTML属性、コメント、表、脚注、エンコードされた命令をすべて検出するのは難しい。
- 引用検証は必要だが、引用元が攻撃されている場合や、引用元自体が誤っている場合には不十分である。
- 社内RAGでは、公開Webよりもアクセス権限・監査ログ・文書更新履歴が重要になる。公開Web RAGでは、SEO汚染、検索結果汚染、ドメイン信頼性、クロール時点の変化が重要になる。

## 次に学ぶべき概念

- Indirect prompt injection
- Retrieval poisoning / knowledge poisoning
- Vector and embedding weaknesses
- RAG red teaming
- Context sanitization
- Citation support evaluation
- Tool-use security / excessive agency
- Least privilege for LLM agents
- Data provenance
- Adversarial machine learning taxonomy

## 関連ノート

- [[RAG失敗事例の事後分析]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の主要テーマに「プロンプトインジェクションと検索結果汚染」「RAG red teaming」「Vector and embedding weaknesses」を追加候補として残す。
- 「RAGが安全性を下げる条件」周辺に、本ノートへのリンク `[[プロンプトインジェクションとRAG]]` を追加候補。
- 「hallucination / unsupported claim」系とは別に、「攻撃・汚染によるRAG失敗モード」の小分類を作る候補。

## 参考文献

[1] OWASP GenAI Security Project. (2024). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/

[2] Vassilev, A., Oprea, A., Fordyce, A., Anderson, H., Davies, X., & Hamin, M. (2025). *Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations*. NIST AI 100-2e2025. https://doi.org/10.6028/NIST.AI.100-2e2025

[3] Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

[4] Greshake, K., Abdelnabi, S., Mishra, S., Endres, C., Holz, T., & Fritz, M. (2023). *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*. arXiv. https://doi.org/10.48550/arXiv.2302.12173

[5] Zou, W., Geng, R., Wang, B., & Jia, J. (2024). *PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models*. arXiv; to appear in USENIX Security Symposium 2025. https://doi.org/10.48550/arXiv.2402.07867

[6] Gao, Y., Xiong, Y., Gao, X., Jia, K., Pan, J., Bi, Y., Dai, Y., Sun, J., Wang, M., & Wang, H. (2024). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv. https://doi.org/10.48550/arXiv.2312.10997

[7] IPA 独立行政法人情報処理推進機構. (2024). 「テキスト生成AIの導入・運用ガイドライン」. https://www.ipa.go.jp/jinzai/ics/core_human_resource/final_project/2024/generative-ai-guideline.html

[8] デジタル庁. (2025). 「行政の進化と革新のための生成AIの調達・利活用に係るガイドライン」関連資料（DS-920）. https://www.digital.go.jp/resources/standard_guidelines

## 更新ログ

- 2026-04-30: 初版作成。OWASP LLM Top 10、NIST AI 100-2e2025、NIST AI 600-1、間接プロンプトインジェクション論文、PoisonedRAG、RAG survey、IPA・デジタル庁資料を確認。
