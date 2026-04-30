---
title: "RAG失敗事例の事後分析"
description: "RAGで悪い回答が出た時に、質問、検索クエリ、retrieved chunks、prompt、回答、judge scoreを追跡し、retrieval・grounding・generation・運用インシデントに分けて原因を整理する手順。"
aliases:
  - "RAG失敗事例の事後分析"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/評価
  - topic/observability
  - topic/incident-analysis
research_question: "悪い回答が出た時、質問、検索クエリ、retrieved chunks、prompt、回答、judge scoreをどう追跡し、LangSmith tracing、TruLens、インシデント分析の観点でどう事後分析すればよいか。"
source_policy: "LangSmith・TruLens・OpenTelemetryの公式ドキュメント、RAGAS/ARESの論文、NIST GenAI Profile、Google SREの公式ポストモーテム資料、日本語では経済産業省・総務省のAI事業者ガイドラインとIPA/AISIのAIセーフティ評価観点ガイドを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG失敗事例の事後分析

## このノートの問い

RAGで悪い回答が出た時、単に「LLMが幻覚した」「検索が弱い」とまとめると再発防止につながりにくい。実務では、ユーザーの質問、検索用に変換されたクエリ、取得されたチャンク、LLMに渡したprompt、最終回答、引用、judge score、人間フィードバック、モデル・インデックス・プロンプトのバージョンを同じtrace単位で追跡し、どの段階で失敗が混入したかを切り分ける必要がある[1][2][3]。

このノートでは、LangSmith tracing、TruLensのRAG Triad、RAGAS/ARES型のRAG評価、OpenTelemetry GenAI semantic conventions、SREのポストモーテム文化、NISTおよび日本語のAIガバナンス資料をもとに、RAG失敗事例の事後分析手順を整理する。

## 先に要点

- 事後分析の最小単位は「1つの悪い回答」ではなく、`question -> query/rewrite -> retrieval -> context assembly -> prompt -> model response -> citations -> judge scores -> user/human feedback` のtraceである。LangSmithはtraceを複数runの集合として扱い、retriever runを明示すれば取得文書とmetadataをUI上で追跡しやすくなる[1][2]。
- RAGの失敗は、retrieval relevance、groundedness/faithfulness、answer relevance/correctnessを分けて見る。TruLensのRAG Triadはcontext relevance、groundedness、answer relevanceを分け、LangSmithのRAG評価もresponse対reference、response対input、response対retrieved docs、retrieved docs対inputを分けている[3][4]。
- judge scoreは原因ではなく観測値である。低いgroundedness scoreを見つけたら、回答内のclaimごとに「どのchunkで支えられるか」「支えられないclaimはどれか」を見る。RAGASとARESも、RAG評価をcontext relevance、answer faithfulness、answer relevanceなどの次元に分解して扱う[6][7]。
- インシデント分析では、影響、検知、タイムライン、根本原因、寄与要因、再発防止策、ownerを残す。Google SREのポストモーテムは、非難ではなく学習と再発防止のために、事実・データ・action itemを明確にすることを重視する[8]。
- 生成AIシステムでは、ログとtraceは品質改善だけでなくリスク管理の資料でもある。NIST GenAI Profile、日本のAI事業者ガイドライン、AISIの評価観点ガイドはいずれも、生成AIのリスクをライフサイクル内で評価・管理する観点を示している[9][10]。

## 背景

RAGは、質問に対して外部コーパスから関連文書を検索し、その文脈をLLMに渡して回答を生成する。RAGの原論文は、パラメトリックメモリだけに頼るモデルの知識アクセス・知識更新・provenanceの問題を補うために、検索された非パラメトリックメモリを生成に組み合わせる構成を提案した[6]。しかし、RAGを使えば自動的に正確になるわけではない。検索が必要文書を取れない、不要文書を混ぜる、promptで文脈が落ちる、モデルが文脈外のclaimを生成する、引用がclaimを支えない、judgeが誤判定する、といった失敗が残る。

このため、RAGの悪い回答は「検索失敗」と「生成失敗」の二分法だけでは足りない。特に本番運用では、同じ回答でも、ユーザー影響、アクセス制御、古い知識、LLMモデル変更、embedding変更、index更新、reranker変更、prompt変更、評価器変更が絡む。事後分析は、評価指標とtraceを接続し、同じ失敗を再現できる形で記録する作業になる。

## 基本概念

**Trace**

1回のユーザー要求に対する処理全体の記録。LangSmithでは、traceは個別ステップであるrunの集合として扱われ、LLM呼び出し、retriever、tool、chainなどをrunとして観察できる[2]。OpenTelemetryでも、GenAI向けsemantic conventionsはinference、embedding、retrieval、tool executionなどのspanを区別する方向で整備されている[5]。

**Run / Span**

処理の1ステップ。RAGでは、query rewrite、embedding生成、vector search、reranking、context assembly、prompt formatting、LLM call、judge callを別runまたはspanとして残すと、どこで入力と出力が変わったかを追える。

**Retrieved chunks**

検索器が返したチャンク本文とmetadata。最低限、`document_id`、`chunk_id`、`source`、`rank`、`score`、`retriever_version`、`index_version`、`filter`、`reranker_score`、`access_policy_result` を残す。LangSmithのretriever traceでは、documentを `page_content`、`type: "Document"`、`metadata` を含む形式で返すと、取得文書を専用表示しやすい[1]。

**Judge score**

LLM-as-a-judge、人間評価、ルール評価、コード評価などが出す評価値。低スコアは調査の入口であり、原因そのものではない。たとえばgroundednessが低い時は、回答が悪いのか、retrieved chunksが足りないのか、judge promptが曖昧なのか、評価対象に渡した文脈が本番promptと違うのかを切り分ける必要がある。

**RAG Triad**

TruLensが整理するRAG評価の三角形。context relevanceは取得文脈が質問に関係するか、groundednessは回答が取得文脈に支えられるか、answer relevanceは回答が質問に答えているかを見る[4]。これは失敗事例の切り分け軸として使いやすい。

## 主要論点

### 1. 悪い回答の調査は「証拠パケット」を固定して始める

最初に、問題の回答を再現・比較するための証拠パケットを作る。推奨する最小フィールドは次の通り。

| 区分 | 残すもの | 目的 |
|---|---|---|
| 入力 | user question、会話履歴、user/session/thread id、時刻、言語、ユーザー属性の非識別化カテゴリ | どの条件で発生したかを見る |
| 検索前処理 | query rewrite結果、multi-query、HyDE、翻訳、正規化、filter条件 | 質問から検索クエリへの変換失敗を見る |
| 検索 | retriever名、embedding model、index version、top_k、score threshold、metadata filter、返却chunk一覧 | retrieval failureを再現する |
| 文脈構成 | LLMに渡したchunk順、切り詰め結果、重複除去、権限フィルタ結果 | 取得後に文脈が落ちたかを見る |
| prompt | system/developer/user prompt、template version、変数展開後prompt | prompt由来の制約漏れを見る |
| 回答 | raw response、表示用response、citations、拒否/エスカレーション判断 | 最終出力と加工差分を見る |
| 評価 | correctness、relevance、groundedness、retrieval relevance、judge prompt、judge model、judge score、judge explanation | 低スコアの意味を確認する |
| 運用 | latency、token usage、cost、error、timeout、cache hit、model/provider version | 品質劣化と運用要因を結ぶ |
| 影響 | ユーザー影響、再質問、手戻り、CS連絡、業務上の誤処理 | インシデント重要度を決める |

ここで重要なのは、最終回答だけを保存しないこと。retrieved chunksとpromptがなければ、faithfulnessやgroundednessの評価は後から検証できない。LangSmithのRAG評価チュートリアルでも、groundednessは回答とretrieved docsを比較し、retrieval relevanceはretrieved docsと入力質問を比較する構成になっている[3]。

### 2. 切り分けは「質問、検索、文脈、生成、評価、運用」の順に行う

事後分析の手順は、次の順で行うと迷いにくい。

1. **質問の意図を確定する。** ユーザー質問が曖昧、多義的、multi-hop、時間依存、権限依存、表・PDF依存かを分類する。曖昧質問なら、悪い回答の原因は検索より前にある可能性がある。
2. **検索クエリを確認する。** 元質問と検索用query/rewriteを並べ、固有名詞、否定条件、日付、単位、部署、対象文書種別が落ちていないかを見る。
3. **retrieved chunksを読む。** 必要な根拠がtop-kに入っているか、入っているが下位なのか、不要文書が混じっているのか、権限フィルタで消えたのかを分ける。
4. **context assemblyを確認する。** retrieverが返したchunkが、最終promptに本当に入ったかを見る。context window、重複除去、reranker、chunk結合、引用番号付与で落ちることがある。
5. **promptを確認する。** 取得文書だけに基づく指示、根拠不足時の拒否指示、引用形式、回答粒度、出力フォーマットが明確かを見る。
6. **回答をclaimに分解する。** 各claimについて、対応chunk、引用、支持/矛盾/根拠なしを付ける。RAGASやTruLensのgroundedness/faithfulnessの考え方に近い[4][6]。
7. **judge scoreを監査する。** judgeが見た入力、retrieved docs、回答、rubric、閾値、judge model versionを確認する。judge scoreの低下が本当の品質低下か、評価器変更かを分ける。
8. **運用イベントと突き合わせる。** index更新、デプロイ、prompt変更、モデル変更、障害、timeout、cache、レート制限、データ更新遅延をタイムラインに置く。
9. **再現テストを作る。** 問題の質問を評価データセットへ追加し、失敗時のtrace id、期待動作、許容できない回答例、評価rubricを保存する。
10. **再発防止策にownerを付ける。** retriever修正、chunking変更、prompt修正、guardrail追加、judge改善、モニタリング追加をaction item化する。Google SREのポストモーテム実践では、impact、root cause、timeline、action item、ownerを明確にすることが重視される[8]。

### 3. 失敗分類は評価指標と直結させる

事後分析では、失敗カテゴリを単なるラベルではなく、次に見るtraceフィールドと対応させる。

| 失敗カテゴリ | 典型症状 | 主に見るtrace/score | 関連ノート |
|---|---|---|---|
| 質問解釈失敗 | 質問の対象・条件を取り違える | original question、conversation history、query rewrite、answer relevance | [[answer relevancyの評価]] |
| query rewrite失敗 | 元質問では取れる文書がrewrite後に取れない | original queryとrewritten query、retrieval relevance差分 | [[query rewriting評価]] |
| retrieval miss | 正しいchunkがtop-kにない | document_id/chunk_id、Recall@k、retrieval relevance | [[retrieval failureの分類]]、[[retrieval評価の基本]] |
| ranking failure | 正しいchunkはあるが下位でpromptに入らない | rank、score、reranker score、context inclusion | [[reranking評価]] |
| context insufficiency | 必要情報が断片的、結論が欠ける | retrieved chunks、context recall、context sufficiency判定 | [[context insufficiencyの検出]]、[[context recallの意味]] |
| grounding failure | 取得文書にないclaimを答える | answer claims、supporting chunks、groundedness、faithfulness | [[faithfulness指標の読み方]]、[[unsupported claimの検出]] |
| citation failure | 引用先がclaimを支えない | citation map、source/chunk id、citation precision/recall | [[source attributionの失敗パターン]]、[[引用付き回答は安全か]] |
| correctness failure | 文脈には沿うが正解と違う | reference answer、answer correctness、semantic similarity | [[answer correctnessとsemantic similarity]] |
| refusal failure | 答えるべき時に拒否、拒否すべき時に回答 | policy category、risk class、refusal label | [[不明時に答えない能力]]、[[負例と拒否ケースの重要性]] |
| judge failure | 人間評価とjudge scoreがズレる | judge prompt、judge model、rubric、score explanation | [[LLM-as-a-judgeの限界]]、[[人間評価とLLM評価の役割分担]] |
| 運用劣化 | timeout、途中切断、古いindex、cache汚染 | latency、error、cache hit、version、deploy id | [[継続評価と回帰テスト]]、[[RAG評価ダッシュボード設計]] |

### 4. LangSmith tracingで見るべき実装ポイント

LangSmithを使う場合、RAG失敗分析のためには、retriever stepを専用runとして残すことが重要である。公式ドキュメントでは、retriever関数に `run_type="retriever"` を付け、返却documentに `page_content` と `metadata` を含めることで、retrieved documentsをtrace上で見やすくする方法が示されている[1]。

実装上は、少なくとも次をtrace metadataまたはrun outputに残す。

- `trace_id`, `thread_id`, `session_id`
- `app_version`, `prompt_version`, `model`, `model_provider`
- `embedding_model`, `index_name`, `index_version`, `retriever_version`, `reranker_version`
- `original_question`, `rewritten_query`
- `top_k`, `score_threshold`, `metadata_filter`, `namespace`, `tenant`
- `retrieved_documents`: `document_id`, `chunk_id`, `rank`, `score`, `source`, `page_content`, `metadata`
- `context_sent_to_llm`: 実際にpromptへ入ったchunkの順序と切り詰め結果
- `final_prompt`
- `raw_answer`, `display_answer`, `citations`
- `judge_scores`: `retrieval_relevance`, `groundedness`, `answer_relevance`, `correctness`
- `human_feedback`, `user_feedback`
- `latency_ms`, `token_usage`, `cost`, `error`

LangSmithのobservability conceptsでは、tagsやmetadataをrunに付与してフィルタ・集計できること、feedbackをrunに紐づけられること、conversation/threadをmetadataで束ねられることが説明されている[2]。失敗事例を後から探すには、`environment=production`、`risk_class=high`、`failure_type=retrieval_miss`、`dataset_candidate=true` のようなタグ設計も有効である。

### 5. TruLens、RAGAS、ARESの使い分け

TruLensのRAG Triadは、1つの失敗traceを読む時の地図として使いやすい。context relevanceが低ければ検索・query・filterを見る。groundednessが低ければ回答claimと取得文脈の対応を見る。answer relevanceが低ければ質問意図と回答の対応を見る[4]。

RAGASは、RAGをretrieval、exploitation、generationの複数次元で評価する枠組みとして、faithfulness、answer relevance、context relevanceなどを提案している[6]。失敗分析では、回答全体の印象ではなく、claim単位で根拠を確認する発想が役に立つ。

ARESは、context relevance、answer faithfulness、answer relevanceを評価軸とし、合成データで軽量judgeを訓練し、少量の人間アノテーションとprediction-powered inferenceを組み合わせる方向を示している[7]。本番の事後分析では、全件を人間が読むのではなく、judgeで候補を絞り、人間評価で校正する運用に近い。

### 6. OpenTelemetryを使う場合の観測語彙

RAGのtraceを特定ツールに閉じずに残したい場合、OpenTelemetryのGenAI semantic conventionsが参考になる。2026年4月時点ではdevelopment statusの項目を含むが、inference、embeddings、retrieval、tool executionなどのspanを分け、`gen_ai.operation.name`、`gen_ai.provider.name`、`gen_ai.request.model`、`error.type` などの属性を扱う方向が示されている[5]。

RAG失敗分析に寄せるなら、以下のspan構造が扱いやすい。

```text
rag_request
  query_rewrite
  embeddings
  retrieval
  reranking
  context_assembly
  inference
  citation_mapping
  evaluation.groundedness
  evaluation.answer_relevance
  evaluation.retrieval_relevance
```

標準化されたspan名と独自metadataを組み合わせると、LangSmith、TruLens、独自ログ、APM、データウェアハウスを横断して、同じ失敗traceを追いやすくなる。

### 7. インシデントとして扱う基準

すべての低スコア回答を重いインシデントにする必要はない。しかし、次の条件に当てはまる場合は、通常の品質改善チケットではなく、インシデントまたは準インシデントとして扱う。

- 誤回答がユーザーの意思決定、契約、医療、法務、金銭、セキュリティ、権限管理に影響した。
- アクセス権のない文書、個人情報、機密情報がretrieved chunksまたは回答に混入した。
- 同じ失敗が複数ユーザー・複数セッションで再発している。
- 新しいデプロイ、index更新、prompt変更、モデル変更後に急増した。
- judge score低下だけでなく、人間評価、ユーザー苦情、業務エスカレーションが伴う。

インシデント記録には、発生時刻、検知方法、影響範囲、ユーザー影響、暫定対応、根本原因、寄与要因、再発防止策、owner、期限を残す。Google SREのポストモーテム資料は、ポストモーテムを罰ではなく学習機会として扱い、事実とデータに基づくaction itemにつなげることを強調している[8]。

### 8. 事後分析テンプレート

```markdown
## 失敗事例ID
- trace_id:
- 発生日:
- 検知元: user feedback / human review / online judge / alert / support
- severity:
- 関連バージョン: app / prompt / model / embedding / index / retriever / reranker

## ユーザー質問
- original question:
- conversation context:
- 期待される回答:
- 許容されない回答:

## 検索
- rewritten query:
- filters:
- top_k:
- retrieved chunks:
  - rank:
  - document_id:
  - chunk_id:
  - score:
  - source:
  - content excerpt:
- 正しいchunkは存在したか:
- 正しいchunkはpromptに入ったか:

## Promptと回答
- prompt template version:
- final prompt:
- raw answer:
- displayed answer:
- citations:

## 評価
- retrieval relevance:
- groundedness / faithfulness:
- answer relevance:
- correctness:
- citation check:
- human verdict:
- judge prompt/model/version:

## 原因分類
- primary failure:
- contributing factors:
- 再現条件:

## 影響
- affected users/sessions:
- business/user impact:
- risk category:

## 対応
- immediate mitigation:
- permanent fix:
- regression test:
- owner:
- due date:
```

## 信頼できるソースの読み方

このテーマでは、ツール公式ドキュメント、観測標準、評価論文、運用インシデント管理資料、政府・公的ガイドラインを役割別に読む。

- LangSmith公式ドキュメントは、trace/run/metadata/feedback/retriever表示の具体的な実装資料として強い。ただし、LangSmith固有の概念を一般化しすぎないようにする[1][2][3]。
- TruLens公式ドキュメントは、RAG Triadという評価設計の見取り図として使える。ただし、「三指標で十分」と読むのではなく、失敗事例の初期切り分け軸として使う[4]。
- OpenTelemetryは、ベンダー非依存の観測語彙を考える時に有用である。ただし、GenAI conventionsにはdevelopment statusの項目があるため、採用時はバージョン固定と独自属性の管理が必要である[5]。
- RAGAS/ARES論文は、RAG評価を複数次元に分ける根拠として使う。実務では、論文指標をそのまま本番KPIにせず、データセット、人間評価、業務影響と接続する[6][7]。
- Google SRE資料は、RAG固有ではないが、インシデントのポストモーテム設計、action item、非難しない文化、メタデータ化の参考になる[8]。
- NIST、日本のAI事業者ガイドライン、AISI資料は、生成AIシステムのリスク管理・評価を組織プロセスに組み込むための上位資料として読む[9][10]。

## 日本語ソースで確認した点

日本語では、RAG tracingそのものを詳細に扱う公的資料は多くない。一方で、生成AIシステムをリスク管理・評価・運用の対象として扱う資料は整備されている。

経済産業省・総務省の「AI事業者ガイドライン」は、AI開発者・提供者・利用者を含む事業者向けに、AIの利活用とリスク対応を整理している。2026年4月1日に第1.2版が掲載されており、チェックリストやワークシートも提供されている[10]。RAG失敗事例の事後分析では、単なるモデル評価ではなく、提供者側の運用管理、利用者への影響、リスクコミュニケーションに接続する根拠として使える。

IPA/AISIの「AIセーフティに関する評価観点ガイド」は、AIシステム開発者・提供者がAIセーフティ評価の要点を確認できる資料として公開・改訂されている[10]。RAGの誤回答、根拠なし回答、アクセス制御漏れ、危険な助言などを、個別バグだけでなくAIセーフティ評価観点の一部として扱う時に参照できる。

## 限界と未解決問題

- judge scoreは評価器のprompt、モデル、rubric、入力切り詰めに依存する。低スコアをそのまま根本原因にしてはいけない。
- traceには個人情報・機密情報が含まれやすい。保存期間、マスキング、アクセス制御、削除手順を設計しないと、品質改善用ログ自体がリスクになる。
- retrieved chunksを保存しても、元コーパスが更新されると後から同じ状態を再現できない。index snapshot、document version、chunking versionが必要である。
- RAGAS/TruLens/ARES系の評価軸は有用だが、業務上の「被害」や「ユーザーが納得できるか」を完全には代替しない。
- インシデント分析は文化面の影響が大きい。個人のミスとして処理すると、失敗traceやnear missが共有されにくくなる。

## 次に学ぶべき概念

- trace schema設計
- OpenTelemetry span attributes
- LangSmith annotation queue
- RAG Triad
- faithfulness評価
- context relevance評価
- answer relevance評価
- claim-level grounding
- LLM-as-a-judge calibration
- prediction-powered inference
- blameless postmortem
- incident severity分類
- regression dataset化
- privacy-preserving logging

## 関連ノート

- [[プロンプトインジェクションとRAG]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「MOC更新候補」に、運用・インシデント分析カテゴリとして本ノートを追加する候補。
- 既存の「RAG評価ダッシュボード設計」「継続評価と回帰テスト」「retrieval failureの分類」「generation failureの分類」「LLM-as-a-judgeの限界」をつなぐハブとして配置する候補。
- 将来「RAG trace schemaの設計」または「RAGインシデントseverity分類」を作成したら、本ノートから派生リンクにする候補。

## 参考文献

[1] LangChain. “Log retriever traces.” LangSmith Docs. https://docs.langchain.com/langsmith/log-retriever-trace

[2] LangChain. “Observability concepts.” LangSmith Docs. https://docs.langchain.com/langsmith/observability-concepts

[3] LangChain. “Evaluate a RAG application.” LangSmith Docs. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[4] TruLens. “The RAG Triad.” TruLens Docs. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[5] OpenTelemetry. “Semantic conventions for generative client AI spans” and “Semantic conventions for Generative AI events.” https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-spans/ ; https://opentelemetry.io/docs/specs/semconv/gen-ai/gen-ai-events/

[6] Lewis, P. et al. (2020). “Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.” NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html ; DOI: https://doi.org/10.48550/arXiv.2005.11401

[7] Es, S. et al. (2023). “RAGAS: Automated Evaluation of Retrieval Augmented Generation.” arXiv. DOI: https://doi.org/10.48550/arXiv.2309.15217 ; Saad-Falcon, J. et al. (2023). “ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems.” arXiv. DOI: https://doi.org/10.48550/arXiv.2311.09476

[8] Google. “Postmortem Culture: Learning from Failure.” Site Reliability Engineering. https://sre.google/sre-book/postmortem-culture/ ; “Postmortem Practices for Incident Management.” Site Reliability Workbook. https://sre.google/workbook/postmortem-culture/

[9] Autio, C. et al. (2024). “Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile.” NIST AI 600-1. DOI: https://doi.org/10.6028/NIST.AI.600-1

[10] 経済産業省・総務省. 「AI事業者ガイドライン（第1.2版）」. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html ; IPA AIセーフティ・インスティテュート. 「AIセーフティに関する評価観点ガイド」. https://www.ipa.go.jp/pressrelease/2025/press20250402.html

## 更新ログ

- 2026-04-30: 初版作成。LangSmith tracing、TruLens、RAGAS/ARES、OpenTelemetry、SREポストモーテム、日本語AIガバナンス資料をもとに、RAG失敗事例の事後分析手順を整理した。
