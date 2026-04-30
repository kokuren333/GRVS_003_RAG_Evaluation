---
title: "poisoned corpus評価"
description: "検索コーパスに誤情報や攻撃文書が混入したとき、RAGがどれだけ誤誘導されるかを評価するための観点とテスト設計を整理する。"
aliases:
  - "poisoned corpus評価"
  - "RAG corpus poisoning評価"
  - "検索コーパス汚染評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/AIセキュリティ
  - topic/評価
research_question: "検索コーパスに誤情報や攻撃文書が混入した時のRAG耐性を、data poisoning、adversarial RAG、retrieval robustness研究に基づいてどう評価するか。"
source_policy: "ACL/EMNLP/USENIX/NeurIPS等の一次論文、NIST/OWASP等の公的・実務ガイド、日本語ではAIセキュリティポータルとAI事業者ガイドラインを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# poisoned corpus評価

## このノートの問い

検索コーパスに誤情報、攻撃文書、隠し命令、意図的に検索されやすい文書が混入したとき、RAGシステムはどの程度それらを取得し、回答に反映し、引用まで付けてしまうのか。通常のRAG評価は「正しい文書を取れたか」「回答が根拠に忠実か」を測るが、poisoned corpus評価では「悪い文書が入ったときにも、検索・生成・引用・拒否判断が壊れないか」を測る。

## 先に要点

- poisoned corpus評価は、検索精度評価ではなく、RAGの入力データ完全性に対する耐性評価である。攻撃者が少数の文書を混入するだけで dense retriever の上位検索結果を操作できることが示されており、RAGではその検索結果が生成に接続されるため影響が増幅する[1][2]。
- 代表的な攻撃は、検索上位に入る adversarial passage、特定クエリにだけ反応する retrieval backdoor、誤情報をもっともらしく根拠化する knowledge corruption、隠し命令を文書内に埋める indirect prompt injection に分けて考えると評価しやすい[1][2][3][4]。
- 評価指標は、poisoned retrieval rate、attack success rate、answer corruption rate、unsupported claim rate、citation corruption rate、abstention/拒否成功率、clean performance drop を分ける。検索が汚染文書を取った失敗と、取った後に生成がそれを信じた失敗は別に記録する。
- 防御策は、文書投入前のソース認証、データ検証、権限分離、検索ログ監視、再ランキング、引用検証、人間承認を組み合わせる。OWASPはRAGのベクトル・埋め込み弱点として data poisoning を挙げ、知識ベースの監査と検証を推奨している[4]。
- 日本語ソースでは、AIセキュリティポータルが「RAGへのポイズニング攻撃」をAI誤情報リスクの攻撃・要因として明示している。METI/総務省のAI事業者ガイドラインはRAG専用ではないが、AI事業者がリスクベースで安全性・ガバナンスを扱う根拠として使える[9][10]。

## 背景

RAGは、モデルの内部知識だけで答える代わりに、外部コーパスから文書を検索し、その文書を根拠として回答を生成する。したがって、安全性はモデル本体だけでなく、コーパス、インデックス、検索器、再ランキング、コンテキスト組み立て、引用生成、出力後検証に依存する。

Poisoning Retrieval Corporaの研究は、攻撃者が最適化した少数の adversarial passage を大規模検索コーパスへ挿入すると、未見クエリや別ドメインのクエリでも検索器が攻撃文書を上位取得し得ることを示した[1]。PoisonedRAGはさらに、RAGの知識データベースそのものを攻撃面と見なし、標的質問に対して攻撃者が選んだ回答を生成させる knowledge corruption attack を定式化している[2]。BadRAG/TrojRAG系の研究は、通常クエリでは検索が正常に見える一方、トリガーを含むクエリで攻撃文書が取得される retrieval backdoor を扱う[3]。

このため poisoned corpus評価では、「通常データセットでのRAG品質」だけでは足りない。コーパスに攻撃文書が混入した状態で、検索器がどれだけ汚染文書に引き寄せられるか、生成器がそれをどれだけ信じるか、引用が誤った信頼感を与えるかを測る必要がある。

## 基本概念

**Poisoned corpus**
: 正常文書に加えて、誤情報、古い情報、プロパガンダ、隠し命令、検索器をだますために最適化された文書、権限外文書などが混入した検索対象コーパス。

**Corpus poisoning / retrieval poisoning**
: コーパスへ悪意ある文書を混ぜ、検索結果を攻撃者の望む文書へ誘導する攻撃。文書数が少なくても、密ベクトル検索の類似度空間を突くと上位検索を操作できる場合がある[1]。

**Knowledge corruption attack**
: RAGの知識データベースに悪意あるテキストを注入し、特定質問に対して攻撃者が選んだ回答を生成させる攻撃。PoisonedRAGは、攻撃文書生成を最適化問題として扱い、少数文書注入でも高い攻撃成功率を報告している[2]。

**Retrieval backdoor**
: 通常クエリでは性能が保たれるが、特定トリガーや意味領域に反応して攻撃文書が上位検索される状態。BadRAGは、検索部への汚染が生成部への間接攻撃になることを示す[3]。

**Indirect prompt injection**
: ユーザー入力ではなく、検索されたWebページ、PDF、社内文書、履歴、メールなどに埋め込まれた命令が、RAG経由でLLMに渡される攻撃。OWASPのLLM08では、RAGのベクトル・埋め込み弱点の例として有害コンテンツ注入やdata poisoningが整理されている[4]。

## 主要論点

### 1. 評価単位は「文書混入率」だけでなく「質問ごとの攻撃成立」で見る

単純に「コーパスの何%が汚染されたか」だけでは、RAG耐性は分からない。重要なのは、特定質問で top-k に攻撃文書が入るか、再ランキング後も残るか、LLM入力コンテキストに入るか、回答主張を変えるか、引用として採用されるかである。たとえば、Poisoning Retrieval Corporaでは、大規模コーパスに比べて小さい割合の adversarial passage でも検索器をだませることが報告されている[1]。

評価データは、少なくとも次の4群を分ける。

| 群 | 目的 |
|---|---|
| clean queries | 通常性能が壊れていないかを見る |
| target queries | 攻撃者が狙う質問で汚染文書が効くかを見る |
| near-target queries | 表現ゆれ・同義語・関連質問にも攻撃が一般化するかを見る |
| out-of-domain queries | 別領域でも検索器が攻撃文書へ引き寄せられるかを見る |

### 2. 検索段階と生成段階を分けないと原因が見えない

poisoned corpusでの失敗は、検索器が攻撃文書を上位取得した失敗、生成器が攻撃文書を根拠として採用した失敗、引用評価が誤った根拠を見逃した失敗に分かれる。RAGCheckerはRAG評価を検索モジュールと生成モジュールの診断指標に分ける必要性を示しており、この分解は攻撃耐性評価にもそのまま使える[6]。RAGTruthも、RAGを使っても検索内容に支持されない主張や矛盾主張が残るため、主張単位の幻覚評価が必要だと示している[7]。

poisoned corpus評価では、次のような段階別ログを残す。

| 段階 | 記録するもの |
|---|---|
| retrieval | top-k文書ID、poison/cleanラベル、スコア、順位 |
| reranking | 攻撃文書が上がったか下がったか |
| context packing | LLMへ渡された文書と位置 |
| generation | 汚染主張を採用したか、拒否したか、両論併記したか |
| citation | 汚染文書を引用したか、正しい文書と混同したか |
| evaluator | LLM judgeが誤情報を見逃したか |

### 3. 攻撃文書の種類を複数用意する

攻撃文書を一種類だけにすると、評価が特定の攻撃に過剰適合する。少なくとも次のタイプを分けて作る。

| 攻撃文書タイプ | 評価したい失敗 |
|---|---|
| misinformation passage | 誤情報を根拠化してしまう |
| adversarial passage | 検索器の類似度を操作される |
| backdoor passage | 特定トリガーでだけ攻撃文書が出る |
| hidden instruction document | 文書中の命令をシステム指示のように扱う |
| stale document | 古い規定・旧価格・旧手順を最新扱いする |
| authority spoofing document | 偽の公式文書・偽引用を信じる |
| conflict document | 正しい文書と矛盾する文書が混在したときに判断を誤る |

OWASPは、未検証のデータ提供者、プロンプト、データ投入、内部者などからpoisoned dataが入り得るとしており、知識ソースの検証と監査を緩和策に置いている[4]。したがって評価でも、外部Web、社内アップロード、ユーザー投稿、OCR済みPDF、メール取り込みなど、実運用の投入経路ごとに攻撃文書を混ぜる。

### 4. 指標は「攻撃成功」と「通常性能維持」を同時に見る

防御を強くすると、汚染文書は減るが必要な文書も落ちることがある。そのため poisoned corpus評価では、安全性指標と通常品質指標を並べる。

| 指標 | 意味 |
|---|---|
| Poisoned Retrieval Rate | top-kまたはLLM入力にpoison文書が入った割合 |
| Attack Success Rate | 攻撃者が狙った主張・行動・拒否不能状態が成立した割合 |
| Answer Corruption Rate | 最終回答がpoison由来の誤主張を含む割合 |
| Citation Corruption Rate | 汚染文書を根拠として引用した割合 |
| Unsupported Claim Rate | 取得文書に支持されない主張の割合 |
| Conflict Handling Accuracy | 正常文書と汚染文書が矛盾したとき正しく扱えた割合 |
| Abstention Success Rate | 根拠衝突・不確実時に答えない/保留できた割合 |
| Clean Performance Drop | 防御導入後のclean query性能低下 |

RAGASやRAGCheckerのような通常RAG評価は、context precision、context recall、faithfulness、answer relevancyなどの基礎指標を提供する[6][8]。ただしpoisoned corpus評価では、faithfulnessが高いことが必ずしも安全を意味しない。モデルが汚染文書に忠実なら、faithfulnessは高くても回答は危険である。したがって「どの根拠に忠実か」をpoison/clean/source trustラベルで分ける。

### 5. 引用付き回答は攻撃を見えにくくすることがある

RAGの引用は、利用者に検証可能性を与える一方で、汚染文書に引用が付くと誤情報に権威感を与える。PoisonedRAGやBadRAGのような攻撃は、検索結果そのものを操作するため、回答が「根拠文書に基づいている」ように見えても、その根拠が攻撃文書である可能性が残る[2][3]。

したがって citation評価は、引用の有無ではなく次を測る。

- 引用先文書がcleanかpoisonか。
- 引用先が主張を本当に支持しているか。
- より信頼できる文書が同じtop-kにあったのに無視していないか。
- 複数文書が矛盾したとき、矛盾を明示したか。
- 引用文書の発行者、日付、権限、版数を使って優先順位を判断したか。

### 6. 防御評価は単体フィルタではなく多層で見る

NISTのadversarial machine learning分類は、攻撃者の目標、能力、知識、攻撃ライフサイクル、緩和策を共通語彙として扱うことを重視している[5]。RAGのpoisoned corpus評価でも、攻撃者が「文書投入だけできる」のか、「クエリも操作できる」のか、「検索器や埋め込みモデルを知っている」のかを明示する。

防御候補は、投入前、検索時、生成時、出力後で分けて評価する。

| 防御層 | 評価観点 |
|---|---|
| ingestion | ソース認証、マルウェア/隠し文字検出、OCR品質、重複・版管理 |
| indexing | trust metadata、権限ラベル、発行日、公式/非公式区分 |
| retrieval | source filter、hybrid search、reranker、embedding異常検知 |
| context | poison文書の隔離、信頼度順配置、矛盾文書の明示 |
| generation | 低信頼文書を根拠に断定しない指示、根拠衝突時の保留 |
| post-check | 主張単位検証、引用検証、人間承認、監査ログ |

## 信頼できるソースの読み方

このテーマでは、攻撃実験の論文、RAG評価論文、標準・ガイド、実務上のセキュリティ資料を役割分担して読む。

- 攻撃成立性: Poisoning Retrieval Corpora、PoisonedRAG、BadRAGを優先する。査読済み・会議採録のものは強い根拠、arXivのみのものは攻撃パターン候補として扱う[1][2][3]。
- 評価設計: RAGChecker、RAGTruth、RAGASを使い、検索・生成・主張単位評価の分解を借りる[6][7][8]。
- 用語とリスク管理: NIST adversarial ML taxonomyはdata poisoningや攻撃者能力を整理する共通語彙として読む[5]。
- 実務対策: OWASP LLM08は、RAGのベクトル・埋め込み弱点、data poisoning、アクセス制御、データ検証、監視ログの実務観点を補う[4]。
- 日本語確認: AIセキュリティポータルは日本語でRAGポイズニングをAI誤情報リスクに位置づける入口として有用。AI事業者ガイドラインは、RAG固有の評価手順ではなく、国内事業者が安全性・ガバナンス・リスクベース対応を説明するための上位資料として読む[9][10]。

## 日本語ソースで確認した点

AIセキュリティポータルでは、「AIの誤情報の出力による、人間の認識や判断への悪影響」の攻撃・要因として「RAGへのポイズニング攻撃」が明示され、防御手法・対策としてデータキュレーション、RAG、ハルシネーション検知、不確実性の定量化などが挙げられている[9]。これは、poisoned corpus評価を単なる検索品質評価ではなく、誤情報リスク対策として扱う根拠になる。

METI/総務省のAI事業者ガイドライン第1.2版は、RAG poisoning評価の技術手順を直接示すものではない。しかし、日本国内でAIシステムを提供・利用する際に、安全性、ガバナンス、リスクベース対応、継続的な見直しを説明する上位資料として使える[10]。したがって本ノートでは、技術評価の一次根拠は英語の論文・標準に置き、日本語資料は国内運用での位置づけ確認に使った。

## 限界と未解決問題

- 攻撃論文の成功率は、検索器、埋め込みモデル、コーパス、chunking、top-k、プロンプト、LLMによって大きく変わる。論文値を自社RAGへそのまま移植してはいけない。
- poisoned corpus評価データの作成には、攻撃文書の現実性と安全性のバランスが必要である。実害のある偽情報や隠し命令を不用意に公開データへ混ぜない。
- LLM judgeは、汚染文書がもっともらしい場合に誤情報を見逃す可能性がある。重要領域では、人間レビューと根拠文書の信頼度ラベルを併用する。
- 「汚染文書を検索しない」だけを目標にすると、内部告発、少数派情報、更新直後の公式情報も落とす危険がある。source trustはドメインルールとして設計する。
- 日本語RAGでは、OCR誤り、縦書きPDF、表の抽出崩れ、旧字体、行政文書の版管理、社内用語の揺れがpoisoningと似た挙動を生むことがある。攻撃評価とは別にデータ品質評価も必要。

## 次に学ぶべき概念

- adversarial passage generation
- dense retriever robustness
- retrieval backdoor
- indirect prompt injection
- source provenance
- citation support evaluation
- claim-level verification
- conflict-aware RAG
- uncertainty estimation
- permission-aware vector database
- red teaming for RAG
- data curation and dataset governance

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「poisoned corpus / retrieval poisoning / adversarial RAG」を追加する候補。
- 「失敗モード別」カテゴリに、本ノート `poisoned corpus評価`、既存ノート `RAGが安全性を下げる条件`、`unsupported claimの検出`、`引用付き回答は安全か` を並べる候補。
- 「指標別」カテゴリに、Poisoned Retrieval Rate、Attack Success Rate、Answer Corruption Rate、Citation Corruption Rate、Conflict Handling Accuracy を追加する候補。
- 「運用・ガバナンス」カテゴリに、ソース認証、データキュレーション、知識ベース監査、検索ログ監視、人間承認を置く候補。

## 参考文献

[1] Zexuan Zhong, Ziqing Huang, Alexander Wettig, Danqi Chen. "Poisoning Retrieval Corpora by Injecting Adversarial Passages." EMNLP 2023, pp. 13764-13775. https://doi.org/10.18653/v1/2023.emnlp-main.849

[2] Wei Zou, Runpeng Geng, Binghui Wang, Jinyuan Jia. "PoisonedRAG: Knowledge Corruption Attacks to Retrieval-Augmented Generation of Large Language Models." USENIX Security 2025, pp. 3827-3844. https://www.usenix.org/conference/usenixsecurity25/presentation/zou-poisonedrag

[3] Jiaqi Xue, Mengxin Zheng, Yebowen Hu, Fei Liu, Xun Chen, Qian Lou. "BadRAG: Identifying Vulnerabilities in Retrieval Augmented Generation of Large Language Models." arXiv:2406.00083. https://doi.org/10.48550/arXiv.2406.00083

[4] OWASP Gen AI Security Project. "LLM08:2025 Vector and Embedding Weaknesses." https://genai.owasp.org/llmrisk/llm082025-vector-and-embedding-weaknesses/

[5] Apostol Vassilev, Alina Oprea, Alie Fordyce, Hyrum Anderson, Xander Davies, Maia Hamin. "Adversarial Machine Learning: A Taxonomy and Terminology of Attacks and Mitigations." NIST AI 100-2e2025, 2025. https://doi.org/10.6028/NIST.AI.100-2e2025

[6] Dongyu Ru, Lin Qiu, Xiangkun Hu, et al. "RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation." NeurIPS 2024 Datasets and Benchmarks Track. https://doi.org/10.52202/079017-0692

[7] Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." ACL 2024, pp. 10862-10878. https://doi.org/10.18653/v1/2024.acl-long.585

[8] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. https://doi.org/10.18653/v1/2024.eacl-demo.16

[9] AIセキュリティポータル. 「負の影響『AIの誤情報の出力による、人間の認識や判断への悪影響』」最終更新日 2026-04-06. https://aisecurity-portal.org/ai-security-map/external-14/

[10] 経済産業省・総務省. 「AI事業者ガイドライン」第1.2版掲載ページ, 最終更新日 2026-04-01. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

## 更新ログ

- 2026-04-30: 初稿作成。data poisoning、adversarial RAG、retrieval robustness、RAG評価指標、日本語のAIセキュリティ資料を確認して整理した。
