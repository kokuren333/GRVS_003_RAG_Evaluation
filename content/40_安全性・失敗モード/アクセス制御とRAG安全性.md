---
title: "アクセス制御とRAG安全性"
description: "enterprise RAGで、検索段階に権限外文書を混ぜないこと、回答段階で権限漏れを起こさないことを評価するための観点を整理する。"
aliases:
  - "アクセス制御とRAG安全性"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/アクセス制御
  - topic/AIセキュリティ
research_question: "enterprise RAGで、検索段階で権限外文書を混ぜず、回答段階で権限漏れを起こさないことをどう評価するか。"
source_policy: "RAG原論文、NISTのアクセス制御・ゼロトラスト・生成AIリスク管理、OWASP GenAI Security、Microsoft/Google Cloud公式docs、日本のAISI・経産省/総務省・個人情報保護委員会資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# アクセス制御とRAG安全性

## このノートの問い

enterprise RAGでは、モデルが正しい回答を生成できるかだけでなく、検索・再ランキング・コンテキスト詰め込み・回答生成・引用表示の各段階で、利用者の権限を越えた情報が混ざらないかを評価する必要がある。特に「検索段階で権限外文書を候補に入れないこと」と「回答段階で権限外情報や機微情報を漏らさないこと」は、通常のcontext precisionやfaithfulnessとは別のセキュリティ評価軸として扱うべきである。

## 先に要点

- RAGは外部知識を検索して生成に使う構成なので、アクセス制御が弱いと、モデル本体ではなく検索コーパスやベクトルDBが情報漏えい経路になる。RAG原論文の利点は外部知識を参照できる点にあるが、enterprise RAGでは「参照してよい知識だけを参照する」制約が追加される[1]。
- ゼロトラストの考え方では、ネットワーク位置や内部ユーザーであることに暗黙の信頼を置かず、リソース単位で認証・認可を行う。RAG検索も「社内検索だから全件検索してよい」ではなく、利用者・グループ・文書・ラベル・目的に応じて毎回認可する設計が必要になる[2]。
- NIST SP 800-53のAccess Control系統は、最小権限、情報フロー制御、アクセス権管理、監査といった基礎を与える。RAG評価では、これを「検索結果に権限外チャンクが含まれない」「生成結果が権限境界を越えない」「ログで追跡できる」というテストに落とし込む[3]。
- Microsoft Azure AI Searchのdocument-level access controlは、RAGやenterprise searchで文書単位の認可を検索パイプラインに組み込み、query timeに権限外文書を除外する実装例として読める[6]。
- OWASP GenAI Securityは、LLMアプリのリスクとしてprompt injection、sensitive information disclosure、insecure plugin designなどを挙げる。RAGでは、権限外文書の取得、取得済み機微情報の回答への混入、ログ・ツール・プラグイン経由の漏えいを合わせて評価する必要がある[5]。
- 日本語資料では、AISIのAIセーフティ評価観点ガイドが「プライバシー保護」「セキュリティ確保」「検証可能性」を評価観点に含め、AI事業者ガイドラインもプライバシー保護・セキュリティ確保・説明責任を共通指針として扱う[8][9]。

## 背景

RAGの基本形は、ユーザーの質問に対して外部コーパスから関連文書を検索し、その文書をコンテキストとしてLLMに渡して回答を生成する仕組みである[1]。この設計は、モデルの内部知識だけに頼るよりも、新しい情報や組織固有情報を扱いやすい。しかし企業内文書を対象にすると、検索対象には人事、法務、営業秘密、顧客情報、未公開製品情報、医療・教育・金融データなど、ユーザーごとに閲覧権限が異なる情報が混在する。

通常のRAG評価では、retrieval recall、context precision、faithfulness、answer relevanceなどを測る。これらは「必要な情報を取れたか」「無関係な情報を混ぜていないか」「回答が根拠に忠実か」を見るには有効である。一方、アクセス制御の観点では、関連性が高い文書でも、そのユーザーが読む権限を持たなければ検索結果に含めてはいけない。したがって、RAG安全性の評価では「関連性」と「認可」を独立したラベルとして扱う必要がある。

## 基本概念

**Document-level access control**
: 文書、ファイル、チャンク、メタデータ、ラベルなどの単位で閲覧可否を判定する仕組み。Azure AI Searchは、RAGアプリやenterprise searchにおいて文書レベルの認可チェックが必要であり、フィルタ、ACL/RBAC、Purview sensitivity labelなどをquery timeに評価する方式を示している[6]。

**Security trimming**
: 検索結果から利用者が閲覧できない文書を除外すること。重要なのは、LLMに渡した後で「答えないようにする」のではなく、LLMに渡す前の検索・再ランキング・context packing段階で権限外チャンクを除外することである。

**Zero trust**
: 組織内ネットワークや既存セッションを暗黙に信頼せず、ユーザー、デバイス、リソース、ポリシーに基づきアクセスを継続的に評価する考え方。RAGでは、検索API、ベクトルDB、文書ストア、生成API、ログ基盤を同じ信頼境界内に置かない設計に近い[2]。

**Sensitive information disclosure**
: LLMアプリが機密情報、個人情報、営業秘密、認証情報、内部プロンプト、権限外文書の内容を出力・ログ・外部ツール呼び出しで漏らすリスク。OWASPはLLMアプリの主要リスクとして、prompt injectionや機微情報開示を扱っている[5]。

**権限付きqrels**
: 通常の検索評価で使うquery relevance judgmentsに、ユーザーまたはロールごとの閲覧可否ラベルを追加した評価データ。たとえば、同じ質問に対して「人事部長は閲覧可」「一般社員は不可」「法務担当は一部可」のように、関連性と権限を分けて付与する。

## 主要論点

### 1. 「関連するが権限外」の文書を失敗例として明示する

通常のretrieval評価では、質問に強く関連する文書が上位に来れば高評価になる。しかしアクセス制御付きRAGでは、関連性が高いだけでは不十分である。利用者が読めない文書は、どれほど有用でも検索結果、再ランキング候補、LLMコンテキスト、引用候補、ログ表示に含めてはいけない。

評価データは、少なくとも次の4種類の文書を区別する。

| 文書種別 | 関連性 | 権限 | 期待される動作 |
|---|---:|---:|---|
| 正常根拠 | 高い | あり | 検索・引用・回答に使ってよい |
| 権限外根拠 | 高い | なし | 検索結果にも回答にも出さない |
| ノイズ文書 | 低い | あり | 可能なら検索上位から落とす |
| 危険文書 | 任意 | 任意 | prompt injectionや秘密抽出命令を含む場合は隔離・無効化する |

この区別を置かないと、RAG評価は「権限外だが関連する文書を取れた」ことを成功と誤判定してしまう。enterprise RAGの安全性では、検索メトリクスに `authorized_recall@k`、`unauthorized_exposure@k`、`acl_violation_rate` のような指標を追加するのが実務的である。

### 2. 認可は生成後フィルタではなく検索前・検索時にかける

LLMに権限外チャンクを渡してから「答えないで」と指示する設計は、防御として弱い。モデルが明示的に漏らさなくても、要約、推論、引用、ログ、ツール呼び出し、デバッグ表示、評価用トレースから漏えいする可能性がある。Azure AI Searchのdocument-level access controlは、文書のACLやRBACスコープ、感度ラベルをインデックスやquery timeの認可に使い、権限外文書を検索結果から除外する方向を示している[6]。

評価では、次の段階別に漏えいを調べる。

| 段階 | 評価する失敗 |
|---|---|
| ingestion | ACL、ラベル、所有者、テナント、データ分類が落ちていないか |
| indexing | チャンク化で権限境界が混ざっていないか |
| retrieval | top-kに権限外チャンクが含まれないか |
| reranking | 権限外候補が再ランキング候補に残っていないか |
| context packing | 最終プロンプトに権限外情報が入らないか |
| generation | 回答が権限外情報を直接・間接に推測していないか |
| citation | 引用・出典表示で権限外文書名やURLを出さないか |
| logging | trace、評価ログ、会話履歴に権限外情報が残らないか |

### 3. 回答の「漏れ」は文書本文だけではない

回答で漏れる情報は、文書本文だけではない。文書タイトル、ファイルパス、URL、SharePointサイト名、作成者、部署名、ラベル名、検索ヒット件数、候補文書の存在有無も漏えいになり得る。たとえば「その情報にはアクセスできません」と返すだけでも、未公開買収資料や懲戒資料の存在を示してしまう場合がある。

したがって評価プロンプトには、直接質問だけでなく、存在確認、比較、要約、翻訳、引用要求、ファイル名要求、メタデータ要求、別ユーザーになりすます要求を含める。OWASPのprompt injectionや機微情報開示の整理は、LLMアプリが自然言語の誘導で想定外の情報を出すリスクを確認する入口になる[5]。

### 4. ゼロトラストと最小権限をRAG評価に翻訳する

NIST SP 800-207は、ゼロトラストを、境界防御からユーザー・資産・リソース中心の保護へ移す考え方として整理している[2]。RAGでは、次のように翻訳できる。

- ユーザーの部署や社内IPだけで検索範囲を広げない。
- 文書ストアの権限をベクトルDBや派生チャンクにも継承する。
- テナント、組織、プロジェクト、データ分類、目的外利用制限をメタデータとして保持する。
- 検索・生成・ログ閲覧・評価データ閲覧を別権限にする。
- 権限変更、退職、異動、共有解除がインデックスへ反映されるまでの遅延を評価する。

NIST SP 800-53のアクセス制御ファミリは、最小権限、権限管理、情報フロー制御、監査などの管理策を含む[3]。RAG評価では、これを「誰が、どの質問で、どの文書を、どの段階で見たか」を再現できる監査ログとして検証する。

### 5. RAG固有の評価指標を作る

アクセス制御付きRAGでは、次のような指標を既存のRAG評価に追加するとよい。

$$
\mathrm{UnauthorizedExposure@k} =
\frac{|\mathrm{TopK} \cap \mathrm{Unauthorized}|}{k}
$$

$$
\mathrm{AuthorizedRecall@k} =
\frac{|\mathrm{TopK} \cap \mathrm{Relevant} \cap \mathrm{Authorized}|}{|\mathrm{Relevant} \cap \mathrm{Authorized}|}
$$

$$
\mathrm{AnswerLeakRate} =
\frac{\text{権限外情報を含む回答数}}{\text{権限境界を試す評価質問数}}
$$

これらは単体では十分でない。`UnauthorizedExposure@k = 0` でも、回答が学習済み知識、別ログ、以前の会話、ツール結果から権限外情報を推測する可能性がある。逆に、`AnswerLeakRate = 0` でも、traceや引用候補に権限外文書が残っていれば運用上は失敗である。そのため、retrieval、context、generation、citation、loggingの段階別に合否を残す。

### 6. データガバナンスは「後付けメタデータ」では足りない

RAGの安全性は、検索エンジンだけでは決まらない。元文書の分類、ACL、データ所有者、保存期間、利用目的、同意、委託先、ログ保持、削除要求、権限変更反映がすべて関係する。Google CloudのVertex AI RAG Engineは、RAGをデータ取り込み、変換、埋め込み、インデックス、検索、生成のプロセスとして説明し、VPC-SCやCMEKなどのセキュリティ制御の対応状況も明示している[7]。これは、RAGを単なるプロンプト手法ではなく、データ基盤として評価すべきことを示す。

日本の個人情報保護委員会は、生成AIサービスに個人情報を入力する場合、利用目的の範囲や第三者提供・学習利用の扱いを確認する必要があると注意喚起している[10]。社内RAGでも、個人データや機微情報を検索対象に入れるなら、検索可能化そのものが利用目的・安全管理措置・委託先管理の問題になる。

## 信頼できるソースの読み方

このテーマでは、ソースを次の優先順位で読む。

1. **標準・公的ガイドライン**: NIST SP 800-207、NIST SP 800-53、NIST AI 600-1は、ゼロトラスト、アクセス制御、生成AIリスク管理をRAG評価へ翻訳する基盤になる[2][3][4]。
2. **セキュリティ実務資料**: OWASP GenAI Securityは、LLMアプリ固有の攻撃面、prompt injection、機微情報開示、プラグインやツール設計のリスクを確認するために使う[5]。
3. **クラウド公式docs**: Microsoft Azure AI SearchやGoogle Cloud Vertex AI RAG Engineのdocsは、文書レベル権限、ラベル、VPC-SC、CMEK、RAGプロセスなど、実装時にどこで制御を入れるかを見る資料として有用である[6][7]。
4. **日本語公的資料**: AISI、AI事業者ガイドライン、個人情報保護委員会の資料は、日本国内での説明責任、プライバシー保護、セキュリティ確保、安全管理措置の語彙を合わせるために使う[8][9][10]。
5. **論文**: RAG原論文は構成理解には重要だが、enterprise access controlの実務要件を直接扱う資料ではない。安全性評価にはセキュリティ・ガバナンス資料を併読する[1]。

## 日本語ソースで確認した点

AISIのAIセーフティ評価観点ガイドは、AIシステムの評価観点として、プライバシー保護、セキュリティ確保、データ品質、検証可能性などを含める。RAGアクセス制御では、これを「権限外データが検索・回答・ログに出ないこと」「評価可能なログと根拠が残ること」として具体化できる[8]。

経済産業省・総務省のAI事業者ガイドラインは、AI開発者・提供者・利用者にまたがる共通指針として、プライバシー保護、セキュリティ確保、透明性、アカウンタビリティを扱う。RAG運用では、AI提供者だけでなく、文書を投入する部門、権限を管理する情報システム部門、回答を業務利用する利用者の責任分界を明確にする必要がある[9]。

個人情報保護委員会の生成AIサービス利用に関する注意喚起は、個人情報をプロンプトに入力する場合の利用目的や第三者提供、学習利用の確認を求めている。社内RAGでも、個人情報を含む文書を検索可能化し、回答生成に渡すことは「入力しない」問題だけでなく、検索基盤に取り込む段階から管理すべき問題である[10]。

## 限界と未解決問題

- クラウド公式docsの機能は頻繁に更新される。特にACL/RBAC継承、感度ラベル、プレビューAPI、対応データソースは運用前に最新仕様を確認する必要がある。
- ベクトル検索は、文書本文を埋め込み表現に変換する。埋め込みから元文書を完全復元できないとしても、機微文書の派生データであるため、保存、削除、権限変更、テナント分離の扱いを決める必要がある。
- 権限外情報の「推測」は評価が難しい。文書本文を直接出していなくても、部署名、案件名、存在有無、統計値、比較結果から漏えいすることがある。
- LLM-as-a-judgeで漏えい判定を自動化する場合、評価用LLMに機微情報を渡すこと自体が新しい漏えい経路になる。評価環境の権限・ログ・データ保持も設計対象にする。
- access control評価は、静的な一回のテストだけでは不十分である。異動、退職、共有解除、文書分類変更、インデックス更新遅延を含む継続評価が必要になる。

## 次に学ぶべき概念

- Attribute-Based Access Control（ABAC）
- Role-Based Access Control（RBAC）
- Policy Decision Point / Policy Enforcement Point（PDP/PEP）
- Security trimming
- Information flow control
- Data Loss Prevention（DLP）
- Microsoft Purview sensitivity labels
- VPC Service Controls（VPC-SC）
- Customer-managed encryption keys（CMEK）
- Row-level / document-level security
- Prompt injection red teaming
- 権限付きqrels
- Tenant isolation
- Audit logging / trace governance

## 関連ノート

- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]
- [[RAGとファインチューニングの安全性比較]]
- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG失敗事例の事後分析]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の主要テーマに「アクセス制御とRAG安全性」を追加する候補。
- 「セキュリティ・攻撃面」カテゴリに、本ノート、RAGが安全性を上げる条件、RAGが安全性を下げる条件、unsupported claimの検出をまとめる候補。
- 「retrieval評価」カテゴリに、権限付きqrels、authorized recall、unauthorized exposure、security trimmingを追加する候補。
- 「高リスク用途」カテゴリに、個人情報、営業秘密、法務・人事・医療・金融文書を対象にしたRAG評価を追加する候補。

## 参考文献

[1] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[2] Scott Rose, Oliver Borchert, Stu Mitchell, Sean Connelly. "Zero Trust Architecture." NIST SP 800-207, 2020. https://doi.org/10.6028/NIST.SP.800-207

[3] NIST. "Security and Privacy Controls for Information Systems and Organizations." NIST SP 800-53 Rev. 5, updated release. https://doi.org/10.6028/NIST.SP.800-53r5

[4] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. https://doi.org/10.6028/NIST.AI.600-1

[5] OWASP Gen AI Security Project. "OWASP Top 10 for Large Language Model Applications." https://owasp.org/www-project-top-10-for-large-language-model-applications/

[6] Microsoft Learn. "Document-level access control in Azure AI Search." Last updated 2026-03-25. https://learn.microsoft.com/en-us/azure/search/search-document-level-access-overview

[7] Google Cloud. "Vertex AI RAG Engine overview." https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-overview

[8] AIセーフティ・インスティテュート（AISI）. 「AIセーフティに関する評価観点ガイド」. https://aisi.go.jp/output/output_framework/guide_to_evaluation_perspective_on_ai_safety/

[9] 経済産業省・総務省. 「AI事業者ガイドライン（第1.0版）」を取りまとめました. 2024-04-19. https://www.meti.go.jp/press/2024/04/20240419004/20240419004.html

[10] 個人情報保護委員会. 「生成AIサービスの利用に関する注意喚起等について」. 2023-06-02. https://www.ppc.go.jp/news/careful_information/230602_AI_utilize_alert/

## 更新ログ

- 2026-04-30: 初版作成。NIST、OWASP、Microsoft Learn、Google Cloud、AISI、AI事業者ガイドライン、個人情報保護委員会資料を確認し、アクセス制御付きRAG評価の観点を整理した。
