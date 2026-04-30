---
title: "freshnessと古い情報の評価"
description: "RAGが最新情報を使う場合に、文書更新日、失効文書、バージョン、時点指定をどう評価するかを、情報検索・ナレッジ管理・source attributionの観点から整理する。"
aliases:
  - "freshness"
  - "古い情報の評価"
  - "RAGの鮮度評価"
tags:
  - vault/RAG評価
  - topic/RAG
  - topic/retrieval
  - topic/source-attribution
  - topic/temporal-information-retrieval
research_question: "RAGが最新情報を使う場合、文書更新日、失効文書、バージョン、時点指定をどう評価するか。"
source_policy: "情報検索の時間情報研究、HTTP/メタデータ/来歴標準、source attribution評価研究、公式ドキュメント、日本語の公的資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# freshnessと古い情報の評価

## このノートの問い

RAGで「最新情報を使って答える」と言うとき、何を評価すればよいのか。特に、文書の更新日、失効・廃止された文書、複数バージョン、ユーザーが指定した時点、回答内の出典表示をどう扱うべきかを整理する。

このノートでは、freshnessを「新しい文書が上に来るか」だけではなく、**質問が要求する時点に対して、取得文書と生成回答が妥当な版・有効期間・来歴を持っているか**として扱う。

## 先に要点

- RAGのfreshness評価は、単純な更新日の新しさではなく、`query_time`、`as_of_time`、`document_valid_from`、`document_valid_until`、`version`、`retrieved_at`を分けて見る必要がある。時間情報検索の研究でも、文書とクエリの時間情報を使って検索品質を上げることが中心課題とされている[1]。
- 「fresh」と「stale」は、HTTPキャッシュでは有効期間と現在のageの比較で定義される。RAGでも同じ発想を借り、期限切れ文書を無条件に捨てるのではなく、再検証が必要な文書として扱うと設計しやすい[2]。
- 更新日だけでは不十分である。DCMI Metadata Termsには、作成日、発行日、更新日、有効期間、版関係、置換関係などを表す語彙があり、RAGの文書メタデータもこれに近い粒度を持つべきである[3]。
- source attributionでは、回答が「どの文書に支えられているか」だけでなく、「その文書がどの版・時点のものか」まで追跡できないと、古い根拠に基づく正しいように見える回答を見逃す[4][7][8]。
- ユーザーが「2024年時点では」「改訂前の規程では」のように時点指定をした場合、最新文書を優先する評価は誤りになる。Mementoのような時間指定アクセスの考え方では、ある時点の資源状態を明示的に取得対象にする[5]。
- 日本語の公的Web情報でも、過去ページは削除・更新されるため、国立国会図書館WARPの保存日や保存版を確認する発想が重要になる[9]。AI事業者ガイドラインのような公的資料も版と変更履歴が明示されるため、RAG評価では「第何版を根拠にしたか」を記録するべきである[10]。

## 背景

RAGは、モデル内部知識ではなく外部文書を検索して回答に使うため、「最新情報に強い」と説明されやすい。しかし実装上は、検索インデックスの更新遅延、古いPDFの残存、同じURL上の内容差し替え、廃止済み規程の混入、回答時点と文書時点のずれが起こる。したがってfreshnessは、モデル能力だけでなく、文書管理、インデックス更新、メタデータ設計、評価データ設計の問題である。

情報検索では、時間情報を文書・クエリ・ランキングに取り込む temporal information retrieval が研究されてきた。Camposらのサーベイは、文書やクエリの時間情報を活用して検索有効性を高める研究領域として整理し、時間情報を使うend-to-end検索システムには未解決課題が残ると述べている[1]。RAGではこの問題がさらに厳しくなる。検索結果がそのままユーザーに表示されるだけでなく、LLMが古い文書を新しい事実のように統合してしまうからである。

## 基本概念

**freshness**

RAGでは「新しい文書であること」ではなく、「質問の要求時点に対して有効な文書・版を使っていること」と定義するのがよい。たとえば「現在の料金を教えて」では最新の有効文書が必要だが、「2023年当時の料金を教えて」では当時有効だった古い文書が正しい。

**stale document**

HTTPキャッシュでは、freshな応答はageがfreshness lifetimeを超えていない応答で、staleな応答はそれを超えた応答である[2]。RAGに置き換えると、stale文書は「使ってはいけない文書」ではなく、「現在の質問に使う前に、より新しい版・置換文書・失効情報を確認すべき文書」である。

**as-of評価**

`as_of_time`は、回答がどの時点の世界について正しい必要があるかを示す。ユーザーが時点を明示しない場合は通常 `query_time` が既定値になるが、履歴分析、法令・規程、価格表、製品仕様、医療・安全情報では明示的に扱うべきである。

**版と置換**

同じ文書でも、第1.0版、第1.1版、第1.2版では結論が変わることがある。DCMIには `hasVersion`、`isVersionOf`、`replaces`、`isReplacedBy`、`modified`、`valid` などの関係がある[3]。RAGインデックスでも、最低限 `version`、`supersedes`、`superseded_by`、`valid_from`、`valid_until` を持たせたい。

**provenance**

PROV-DMは、データやものの生成に関わるentity、activity、agentなどの来歴情報を、品質・信頼性・trustworthinessの評価に使える情報として扱う[4]。RAGでは、文書そのものの出典だけでなく、取得時刻、変換処理、チャンク化、埋め込み作成、インデックス投入時刻もprovenanceに含めると、古い情報の混入経路を追える。

## 主要論点

### 1. 「新しさ」と「正しい時点」は別物

新しい文書が常に正しいとは限らない。ユーザーが「現時点で」と尋ねている場合は最新の有効文書を優先するべきだが、「2022年時点」「旧版の仕様」「改定前の制度」を尋ねている場合は、最新文書だけを検索するシステムは誤答する。

評価データでは、質問ごとに少なくとも次を持つとよい。

| 評価項目 | 意味 |
|---|---|
| `query_time` | ユーザーが質問した時刻 |
| `as_of_time` | 回答が対象とする時点 |
| `expected_version` | 根拠にすべき文書版 |
| `validity_rule` | 現行版優先、指定時点版優先、履歴比較など |
| `allowed_sources` | 正解根拠として許す文書ID・版・保存日 |
| `disallowed_sources` | 失効・置換・撤回などにより根拠にしてはいけない文書 |

### 2. 文書更新日は強いが、単独では危険

Google Search Centralは、検索結果に表示される日付について、ページ上の目立つ日付や構造化データなど複数要因を見ると説明し、単一の日付要因には依存しないとしている[6]。これはRAGにもそのまま当てはまる。PDFファイルの更新日時、HTMLの最終更新日、本文内の発行日、リリース日、施行日、廃止日、クロール日、インデックス作成日は別物である。

RAG評価で混同しやすい日付は次の通り。

| 日付 | 評価上の使い方 |
|---|---|
| `created_at` | 文書・ページが作られた日。内容の有効性とは限らない |
| `published_at` / `issued` | 外部に発行された日。版の識別に使う |
| `modified_at` | 内容変更の可能性を示す。軽微変更か実質変更かは別判定 |
| `valid_from` | その版が効力を持ち始める日 |
| `valid_until` / `expires_at` | その版を現行根拠にできる期限 |
| `retrieved_at` | RAGシステムが取得した日。再現性に必要 |
| `indexed_at` | 検索インデックスに入った日。更新遅延の検出に必要 |

### 3. 失効文書は「不正解根拠」として明示的に評価する

失効文書を含むコーパスでは、単に関連度の高い文書を取れたかを見るだけでは足りない。古い規程、撤回されたFAQ、廃止料金表、旧API仕様は、語彙的には質問に強く一致するため上位に出やすい。したがって、評価セットには「関連しているが現行根拠としては使ってはいけない文書」を負例として入れる必要がある。

具体的には、retrieval評価に次のラベルを加える。

| ラベル | 意味 |
|---|---|
| `current_supporting` | 現行回答の根拠として使える |
| `historical_supporting` | 指定時点の回答なら使える |
| `superseded` | 新版に置換済みで、現行回答には使えない |
| `expired` | 有効期限切れ |
| `withdrawn` | 撤回・削除・無効化済み |
| `related_but_wrong_time` | 内容は関連するが、時点が違う |

このラベル設計により、[[retrieval評価の基本]]や[[context precisionの意味]]で扱う関連度評価に「時間的な適合性」を足せる。

### 4. source attributionは版・時点まで含めて評価する

生成検索やRAGの出典評価では、引用が文を支えているかを citation precision / citation recall として評価する研究がある。Liuらは、生成検索エンジンの回答について、文が引用で十分支えられているか、引用が対応文を本当に支えているかを人手評価している[7]。ALCEも、LLMに引用付き回答を生成させ、fluency、correctness、citation qualityを評価するベンチマークを提案している[8]。

ただしfreshness評価では、「引用が内容を支える」だけでは足りない。引用元が旧版なら、回答は一見faithfulでも現行回答としては誤りになる。したがって、[[source attributionの基礎]]で扱う出典対応に、次の検査を追加する。

- 回答文ごとに、根拠文書ID、版、保存日、取得日、該当箇所を記録する。
- 回答が「現在」と言う場合、根拠が `current_supporting` であることを確認する。
- 回答が「当時」と言う場合、根拠の `valid_from` / `valid_until` が `as_of_time` を含むことを確認する。
- 回答内で旧版と新版を比較する場合、両方の版が明示されていることを確認する。
- 出典が最新ページURLだけを指し、当時版や版番号を指せない場合は、再現性リスクとして記録する。

### 5. 時点指定クエリでは「最新優先」が失敗条件になる

Memento RFC 7089は、Web資源の過去状態にアクセスするためにdatetime negotiationやTimeMapを導入し、ある時点TにおけるOriginal Resourceの状態を取得する考え方を示している[5]。RAGでも、時点指定クエリでは同じ発想が必要になる。

例:

- 「2026年4月30日時点のAI事業者ガイドラインの最新版は？」
- 「第1.0版ではどう書かれていた？」
- 「2025年12月以前のWARPのURL体系では？」
- 「この社内規程が廃止される前の申請手順は？」

これらは、最新文書だけで答えるのではなく、指定時点における版集合を作ってから検索する必要がある。評価指標としては、`time-filter accuracy`、`version accuracy`、`as-of answer correctness`を分けて見るとよい。

### 6. インデックス更新遅延も評価対象である

最新文書が元サイトに存在しても、RAGインデックスが更新されていなければ回答には使えない。したがってfreshness評価では、検索結果そのものに加えて、取り込みパイプラインを評価する。

最低限の監査項目:

- ソースサイトの最新版公開時刻からインデックス反映までの遅延。
- 旧版を置換したとき、旧版が現行検索から除外されるまでの遅延。
- 差し替えではなく追記・訂正が起きたとき、チャンクIDや埋め込みが再生成されたか。
- 取得失敗・パース失敗・OCR失敗により最新版が欠落していないか。
- 回答ログから、旧版根拠の使用が検出できるか。

## 信頼できるソースの読み方

このテーマでは、ソース種別ごとに役割が違う。

| ソース種別 | 何を見るか | 注意点 |
|---|---|---|
| 時間情報検索のサーベイ | 文書・クエリ・ランキングに時間を入れる考え方 | RAG固有の出典生成までは直接扱わない |
| HTTP/RFC | fresh/stale、失効、再検証、時点アクセスの厳密な用語 | キャッシュの定義をRAGにそのまま移植しすぎない |
| DCMI/PROV | 更新日、版、置換、来歴のメタデータ設計 | 実装では独自フィールドに写像する必要がある |
| source attribution論文 | 引用が回答を支えるかの評価設計 | 版・有効期間の正しさは追加評価が必要 |
| 公式検索・Web資料 | 更新日表示や日付推定の実務的注意 | 検索エンジン向け仕様とRAG評価は目的が異なる |
| 日本語公的資料 | 国内サイト・公的文書の保存日、版、変更履歴の扱い | 公的ページでもURL差し替えや旧版残存がある |

## 日本語ソースで確認した点

国立国会図書館WARPは、日本国内のWebサイトを保存し、Web情報は頻繁に更新・削除されるため過去情報が失われる、という問題意識を明示している[9]。またWARPのヘルプでは、保存日で検索・確認でき、保存日が範囲表示される場合はその期間中に更新がなかったコンテンツであること、保存日一覧から別日の保存版へ移動できることが説明されている[9]。これは、RAGで「取得日」「保存日」「ページ内容の時点」を分ける必要があることの日本語の実例になる。

経済産業省のAI事業者ガイドラインページでは、2026年4月1日最終更新のページで「第1.2版」を最新版として掲げ、旧版、変更履歴、見え消し版を分けて公開している[10]。このような公的資料をRAGの根拠にする場合、単に「AI事業者ガイドライン」と引用するだけでは不十分で、「第1.2版」「第1.1版からの見え消し版」「第1.0版別添8は更新なし」のように版を明示する必要がある。

## 限界と未解決問題

- 文書に更新日や有効期間が明示されていない場合、RAG側で推定するしかない。Googleも日付推定に複数要因を見ると説明しており、単一の日付に依存するのは危険である[6]。
- 「実質的な更新」と「表記ゆれ・レイアウト変更」を機械的に区別するのは難しい。最新版クロールだけでは、意味のある変更かどうかを判定できない。
- 古い情報が常に悪いわけではない。歴史的説明、監査、法改正前後の比較、過去契約の解釈では、古い版こそ正解根拠になる。
- source attribution評価は、引用が文を支えるかを見る研究が進んでいるが、引用元の版・有効期間・失効状態まで含む自動評価は別途設計が必要である[7][8]。
- 社内文書では、文書管理システム上の版番号と、ファイル名、PDF内表紙、URL、承認履歴が食い違うことがある。RAG評価では、どれを真の版情報とするかを事前に決める必要がある。

## 次に学ぶべき概念

- temporal information retrieval
- query deserves freshness
- time-sensitive ranking
- validity interval
- as-of query
- document provenance
- Memento / datetime negotiation
- DCMI Metadata Terms
- PROV-DM
- citation precision / citation recall
- versioned knowledge base
- stale-while-revalidate
- index freshness SLA

## 関連ノート

- [[chunking評価]]
- [[embedding評価]]
- [[reranking評価]]
- [[オフライン評価とオンライン評価]]
- [[合成評価データの危険]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「retrieval と generation の分離評価」または「source attribution と引用の信頼性」の近くに、本ノート `freshnessと古い情報の評価` を追加する候補。
- 「継続監視・オンライン評価」系の小見出しを作る場合、`インデックス更新遅延`、`失効文書検出`、`最新版反映SLA` の入口として本ノートを置く候補。
- 今後 `temporal retrievalとRAG`、`as-of queryの評価方法`、`RAGの版管理メタデータ` が作成されたら相互リンクを検討する。

## 参考文献

[1] Ricardo Campos, Gaël Dias, Alípio M. Jorge, Adam Jatowt. "Survey of Temporal Information Retrieval and Related Applications." *ACM Computing Surveys*, 47(2), 2014. DOI: https://doi.org/10.1145/2619088

[2] Roy T. Fielding, Mark Nottingham, Julian Reschke. "RFC 9111: HTTP Caching." IETF, 2022. https://datatracker.ietf.org/doc/html/rfc9111

[3] DCMI Usage Board. "DCMI Metadata Terms." Dublin Core Metadata Initiative, 2020. https://www.dublincore.org/specifications/dublin-core/dcmi-terms/

[4] Luc Moreau, Paolo Missier, et al. "PROV-DM: The PROV Data Model." W3C Recommendation, 2013. https://www.w3.org/TR/2013/REC-prov-dm-20130430/

[5] Herbert Van de Sompel, Michael L. Nelson, Robert Sanderson. "RFC 7089: HTTP Framework for Time-Based Access to Resource States -- Memento." RFC Editor, 2013. DOI: https://doi.org/10.17487/RFC7089

[6] Google Search Central. "Influence your byline dates in Google Search." Google Developers. https://developers.google.com/search/docs/appearance/publication-dates

[7] Nelson F. Liu, Tianyi Zhang, Percy Liang. "Evaluating Verifiability in Generative Search Engines." Findings of EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.467

[8] Tianyu Gao, Howard Yen, Jiatong Yu, Danqi Chen. "Enabling Large Language Models to Generate Text with Citations." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.398

[9] 国立国会図書館. 「国立国会図書館インターネット資料収集保存事業（WARP）について」および「ヘルプ」。https://warp.ndl.go.jp/info/intro 、https://warp.ndl.go.jp/info/help

[10] 経済産業省. 「AI事業者ガイドライン」AI事業者ガイドライン検討会、最終更新日 2026年4月1日。https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

## 更新ログ

- 2026-04-30: 初稿作成。時間情報検索、HTTP freshness、DCMI/PROV、Memento、生成検索の出典評価、日本語公的資料を確認し、RAGのfreshness評価として整理した。
