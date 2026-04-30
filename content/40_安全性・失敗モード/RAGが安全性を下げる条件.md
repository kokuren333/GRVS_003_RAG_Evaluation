---
title: "RAGが安全性を下げる条件"
description: "古い文書、誤文書、プロンプトインジェクション、検索ノイズ、誤引用、過信によってRAGが安全性を下げる条件を整理する。"
aliases:
  - "RAGが危険になる条件"
  - "RAGの安全性低下条件"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
  - topic/RAG
  - topic/AI安全
research_question: "どのような条件で、RAGはLLM単体よりも安全になるどころか、誤情報・攻撃・過信を増幅して危険になるのか。"
source_policy: "RAG原論文、ACL/TACL/USENIX等の査読・主要会議論文、OWASP/NIST/OpenAIのAI安全資料、日本のMETI/IPA公式資料を優先し、未査読preprintは補助的に扱う。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAGが安全性を下げる条件

## このノートの問い

RAGは外部文書を検索して回答を根拠づけるため、古いモデル知識や幻覚を減らす技術として使われる。しかし、検索対象の文書、検索器、コンテキスト構成、引用表示、利用者の信頼設計が悪い場合、RAGは「根拠があるように見える誤答」を増やす。本ノートは、古い文書、誤文書、プロンプトインジェクション、検索ノイズ、誤引用、過信によって、RAGがむしろ安全性を下げる条件を整理する。

## 先に要点

- RAGは「正しい文書を正しく取り出し、モデルがその文書だけを忠実に使い、利用者が引用を検証できる」場合に安全性を上げやすい。逆に、この鎖のどこかが壊れると、誤答にもっともらしい出典が付くため危険度が上がる。
- 典型的な危険条件は、(1) コーパスが古い・誤っている・出所不明、(2) 悪意ある文書が検索対象に混入する、(3) 検索結果にノイズや相互矛盾が多い、(4) 長いコンテキスト中の重要情報をモデルが安定して使えない、(5) 引用が回答主張を本当に支えていない、(6) ユーザーや組織がRAG付き回答を過信する、である。
- RAGはプロンプトインジェクションを自動的には解決しない。OWASPは、RAGやfine-tuningは出力の関連性や正確性を高める目的では有用でも、prompt injectionを十分に緩和するものではないと整理している[1]。
- PoisonedRAGやBadRAGの研究は、検索用データベースそのものが攻撃面になり、少数の悪意ある文書で攻撃者が望む回答や拒否・否定的応答を誘導できることを示している[2][3]。
- RAGでも幻覚は残る。RAGTruthは、RAGを組み込んだLLMでも検索内容に支持されない、または検索内容と矛盾する主張が出るため、RAG専用の幻覚評価が必要だとする[4]。
- 安全側の設計は「RAGを入れる」ではなく、「コーパス統制、鮮度管理、検索評価、引用検証、攻撃テスト、権限分離、人間承認、利用者への不確実性表示」を組み合わせることである。

## 背景

RAGの基本発想は、LLMのパラメトリック記憶だけに頼らず、外部の非パラメトリック記憶を検索して生成に使うことである。LewisらのRAG論文は、知識集約型タスクで、検索付き生成がより具体的・多様・事実的な生成をもたらしうる一方、出典提示や知識更新は重要な課題であると位置づけた[5]。

ただし、RAGの安全性は「検索された文書の安全性」に強く依存する。モデル単体の古い知識を補うためにRAGを入れても、検索コーパスが古い、誤っている、攻撃者に汚染されている、または利用者の問いに合っていなければ、モデルは誤った根拠を自然文として滑らかに統合してしまう。

NISTの生成AIプロファイルは、生成AIのリスクとして幻覚・作話、データプライバシー、情報完全性、サイバーセキュリティ等を管理対象に置く[6]。RAGはこれらを一部減らせるが、外部データとツールを接続するため、同時に新しい攻撃面と運用リスクも導入する。

## 基本概念

**RAG**
: Retrieval-Augmented Generation。質問に対して関連文書を検索し、その文書をコンテキストとしてLLMに渡して回答を生成する方式。

**Grounding**
: 回答の主張が、提示された根拠文書に支えられている状態。検索文書が存在するだけではgroundedとは言えない。

**Faithfulness**
: 回答が根拠文書の内容を歪めず、支持されない追加主張をしない性質。RAG評価では、検索妥当性と別に測る必要がある[4]。

**Indirect prompt injection**
: ユーザー入力ではなく、Webページ、PDF、社内文書、メールなど外部コンテンツに埋め込まれた命令が、検索・要約時にLLMへ渡され、モデルの挙動を変える攻撃。OWASPは、外部ソース由来の入力を受け取るLLMで発生しうると説明している[1]。

**Retrieval poisoning / knowledge corruption**
: 検索対象のデータベースや文書群に悪意ある文書を混入し、検索結果と生成結果を攻撃者の望む方向へ誘導する攻撃[2][3]。

## 主要論点

### 1. 古い文書が「更新された根拠」に見えてしまう

RAGはモデルの学習時点以後の情報を補う目的で使われるが、検索コーパスの更新が止まっていれば、古いモデル知識を古い文書で補強するだけになる。法令、医療、セキュリティ、製品仕様、価格、組織規程のように更新が安全性に直結する領域では、文書の発行日、失効日、版、適用範囲を検索メタデータとして扱わないRAGは危険である。

危険なのは、単なる誤答よりも「最新版の社内文書に基づく回答です」と見える誤答である。生成AIのリスク管理では、出力の正確性だけでなく、情報の来歴、更新、検証可能性を管理する必要がある[6]。

### 2. 誤文書・低品質文書が検索で上位に来る

RAGの検索器は「真偽」ではなく、通常はクエリとの類似度やランキング信号に基づいて文書を返す。したがって、誤ったFAQ、古い議事録、未承認メモ、検索エンジン最適化された低品質ページ、ユーザー投稿、機械翻訳文が高スコアで返ると、モデルはそれを根拠として回答を作る。

RAGTruthが示すように、RAGを使っても、生成結果には検索内容に支持されない主張や矛盾が残る[4]。つまり、検索結果が正しくても生成で崩れることがあり、検索結果が誤っていれば、回答のfaithfulness以前に土台が崩れる。

### 3. プロンプトインジェクションが検索経路から入る

RAGの危険な点は、ユーザーが直接攻撃文を入力しなくても、検索された外部文書が命令としてモデルに読まれることである。OWASPは、RAGアプリケーションのリポジトリ内文書が攻撃者に改変され、その文書が検索されたときに悪意ある命令が出力を変えるシナリオを明示している[1]。

OpenAIも、AI製品ではインターネットなど第三者由来の内容が会話コンテキストに入るため、第三者が悪意ある命令を注入するprompt injectionが新しいセキュリティ課題になると説明している[7]。RAGで外部Web、社内Wiki、メール、チケット、PDFを取り込むほど、このリスクは広がる。

### 4. 検索ノイズと長文コンテキストが重要情報を埋もれさせる

検索recallを上げようとして文書数を増やすと、関係ない断片、重複、古い版、相互矛盾がコンテキストに混ざる。Lost in the Middleは、長い入力コンテキストでは、関連情報の位置が中央にあると性能が落ちやすく、モデルが長いコンテキスト中の情報を頑健に使えないことを示した[8]。

この結果は、RAGで「上位20件を全部入れる」「引用候補を長く詰め込む」設計の危険を示す。情報を多く入れるほど安全、とは限らない。ノイズが増えると、正しい根拠がコンテキスト内に存在していても、モデルが誤った断片や目立つ断片に引っ張られる。

### 5. 誤引用が過信を生む

RAG回答の引用は、利用者に「検証済み」の印象を与える。しかし、引用が次のような状態なら安全性は下がる。

- 引用先は存在するが、回答中の主張を支持していない。
- 引用先は古い版で、最新版と異なる。
- 引用先は一次資料ではなく、誰かの要約や転載である。
- 複数文書の一部をつなぎ合わせ、原文にはない結論を作っている。
- 引用番号だけが正しく、ページ・段落・該当箇所が追えない。

RAGTruthの問題意識はここに近い。RAG出力では、回答全体ではなく単語・句・主張単位で、根拠に支持されるかを確認する必要がある[4]。

### 6. 過信と自動化が被害を拡大する

RAG回答を人間が読むだけなら、誤答の被害は比較的限定される。しかし、回答がワークフロー、権限操作、顧客通知、医療・法務・セキュリティ判断、コード実行に接続されると、誤文書や攻撃文書が実害につながる。OWASPは、least privilege、人間承認、外部コンテンツの分離、adversarial testingを緩和策として挙げる[1]。

日本のAI事業者ガイドライン第1.2版は、AI事業者に向けて継続的なリスク対応、適切な情報提供、ガバナンスの整備を求める資料群として公開されている[9]。IPAも、AIの悪用や脆弱性を狙った攻撃など、AI利用をめぐるサイバーリスクへの対策強化を啓発している[10]。RAG運用も、単なる検索精度改善ではなく、AIシステム全体のリスク管理に含めるべきである。

## 信頼できるソースの読み方

このテーマでは、ソースを次の優先順位で読む。

1. **査読済み・主要会議論文**: RAGの基本性能、幻覚、long-context頑健性、攻撃実験については、NeurIPS、ACL、TACL、USENIXなどを優先する。Lewisら、RAGTruth、Lost in the Middle、PoisonedRAGはこの層に近い。
2. **公式セキュリティ資料**: OWASP、NIST、OpenAIなどは、実運用上の脅威分類、緩和策、設計原則を読むのに適している。
3. **日本の公的資料**: METI/総務省のAI事業者ガイドライン、IPA/AISI系のAIセキュリティ啓発は、日本語圏での説明・組織導入・ガバナンス文脈を確認するために使う。
4. **preprintや技術ブログ**: 新しい攻撃・防御はpreprintが早いが、効果量や一般化可能性は慎重に扱う。BadRAGのようなpreprintは、攻撃面の具体例として有用だが、査読済み資料より強く断定しない。

## 日本語ソースで確認した点

日本語の一次的・公的資料として、METI/総務省の「AI事業者ガイドライン」最新版ページと、IPAの「AI利用者のためのセキュリティ豆知識」を確認した。これらはRAG専用の技術評価資料ではないが、生成AIを事業利用する際のリスク管理、ガバナンス、利用者・開発者双方のセキュリティ意識を確認する資料として有用である[9][10]。

また、日本語でRAG poisoningやprompt injectionの個別論文を追う場合、AIセキュリティポータルの文献データベースは入口として使える。ただし、AI自動付与ラベルや要約は一次根拠ではないため、必ずarXiv、ACL、USENIX等の原典に戻って確認する。

## 限界と未解決問題

- RAGの安全性低下は、モデル、検索器、埋め込み、コーパス、プロンプト、UI、権限設計、ユーザー教育の組み合わせで決まる。単一論文の攻撃成功率をそのまま全システムへ一般化できない。
- PoisonedRAGはUSENIX Security 2025の論文として強い根拠だが、BadRAGはpreprintベースであり、再現条件や防御評価は追加検証が必要である[2][3]。
- 「引用が正しいか」を自動評価する方法は発展途上である。引用先文書が回答主張を支持するか、最新版か、法的・専門的に適用可能かは、人間のレビューやドメインルールが必要になる。
- 日本語RAGでは、日本語文書の分かち書き、表記ゆれ、PDF抽出品質、OCR誤り、縦書き、改訂履歴、法令・行政文書の版管理が英語ベンチマークより問題になりやすい。
- 防御策としてのフィルタ、プロンプト分離、リランキング、引用検証、human-in-the-loopは有効な場合があるが、prompt injectionに完全な防御はないという前提で設計する必要がある[1]。

## 次に学ぶべき概念

- RAGAS / ARESなどのRAG評価指標
- Context precision / context recall
- Faithfulness / groundedness
- Citation support evaluation
- Indirect prompt injection
- Retrieval poisoning / corpus poisoning
- Adversarial retrieval
- Long-context robustness
- Trust boundary / least privilege
- Human-in-the-loop approval
- Data provenance / content provenance
- Document freshness policy

## 関連ノート

- [[RAGが安全性を上げる条件]]
- [[RAGとファインチューニングの安全性比較]]
- [[アクセス制御とRAG安全性]]
- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG失敗事例の事後分析]]

## MOC更新候補

- 「失敗モード別」に「RAGが安全性を下げる条件」を追加する。
- 「セキュリティ・攻撃面」カテゴリを作り、Indirect prompt injection、Retrieval poisoning、Vector and embedding weaknesses、過剰権限を整理する。
- 「評価指標別」に、context precision、faithfulness、citation support、freshness、source provenanceを追加する。
- 「高リスク用途別」に、法務、医療、セキュリティ、社内規程、顧客対応でのRAG安全性評価ノートを追加する。

## 参考文献

[1] OWASP Gen AI Security Project. "LLM01:2025 Prompt Injection." https://genai.owasp.org/llmrisk/llm01-prompt-injection/

[2] Wei Zou, Runpeng Geng, Binghui Wang, Jinyuan Jia. "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models." USENIX Security 2025. https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag

[3] Jiaqi Xue, Mengxin Zheng, Yebowen Hu, Fei Liu, Xun Chen, Qian Lou. "BadRAG: Identifying Vulnerabilities in Retrieval Augmented Generation of Large Language Models." arXiv:2406.00083. https://doi.org/10.48550/arXiv.2406.00083

[4] Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." ACL 2024. https://doi.org/10.18653/v1/2024.acl-long.585

[5] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[6] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. https://doi.org/10.6028/NIST.AI.600-1

[7] OpenAI. "Understanding prompt injections: a frontier security challenge." 2025-11-07. https://openai.com/index/prompt-injections/

[8] Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, Percy Liang. "Lost in the Middle: How Language Models Use Long Contexts." Transactions of the Association for Computational Linguistics, 2024. https://doi.org/10.1162/tacl_a_00638

[9] 経済産業省・総務省. 「AI事業者ガイドライン」第1.2版掲載ページ. 2026-04-01最終更新. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

[10] 独立行政法人情報処理推進機構（IPA）. 「AI利用者のためのセキュリティ豆知識」. 2026-04-02公開. https://www.ipa.go.jp/digital/ai/security/ai_security_tips.html

## 更新ログ

- 2026-04-30: 初版作成。RAG robustness、adversarial retrieval、prompt injection、AI安全資料を確認し、RAGが安全性を下げる条件を整理した。
