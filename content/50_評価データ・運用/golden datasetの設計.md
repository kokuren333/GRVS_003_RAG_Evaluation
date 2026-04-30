---
title: "golden datasetの設計"
description: "RAGやLLMアプリ評価で人手作成するgolden datasetについて、サイズ、分布、難問、負例、更新管理、レビュー方法を整理する。"
aliases:
  - "golden datasetの設計"
  - "ゴールデンデータセット設計"
  - "評価用ゴールドデータ設計"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/評価データセット
  - topic/golden-dataset
research_question: "人手で作る評価セットのサイズ、分布、難問、負例、更新管理、レビュー方法をどう設計すればよいか。"
source_policy: "IR評価の一次資料・公式資料、QAベンチマーク論文、LangSmith公式ドキュメント、データセット文書化論文、日本語のNTCIR/NII公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# golden datasetの設計

## このノートの問い

RAGやLLMアプリケーションの評価で、人手で作る「golden dataset」をどう設計するべきか。特に、評価セットのサイズ、分布、難問、負例、更新管理、レビュー方法を、IR評価、QAベンチマーク、LangSmith evaluation資料の観点から整理する。

## 先に要点

- golden datasetは「入力と期待出力の表」ではなく、評価対象、参照文書集合、正解ラベル、メタデータ、レビュー履歴を持つ小さなテストコレクションとして設計するのがよい。IRのテストコレクションは、文書集合、検索要求、適合判定から構成されるという考え方が土台になる[1][2]。
- サイズに万能な正解はない。最初はレビュー可能な 50-100 件程度で失敗モードを発見し、回帰評価用に 200-500 件、主要リリース判定用に 1,000 件以上を目標に育てる、という段階設計が現実的である。これは固定ルールではなく、TREC/NTCIRのような共同評価基盤と、SQuADのような大規模QAベンチマークの間を、プロダクト評価の費用に合わせて縮約した実務上の目安である[1][2][5]。
- 分布は本番トラフィックの頻度だけに合わせない。通常例、重要業務例、低頻度だが高リスクな例、検索漏れが起きやすい例、根拠がない例、曖昧な例を明示的に層化する。BEIRが多様なドメイン・タスクでIRモデルの汎化性能を測ったように、単一分布だけの評価は過信を生みやすい[3]。
- 難問と負例は必須である。SQuAD 2.0は、答えられる質問だけでなく、答えが文脈に存在しないが答えられそうに見える質問を追加し、モデルに「答える」だけでなく「答えない」判断を要求した[6]。
- 更新管理では、データセットの版、追加・削除理由、ラベル変更理由、評価に使った版を残す。LangSmithはデータセット変更ごとにバージョンを作り、タグ付き版や split / filter に対する評価をサポートしている[8]。
- レビューは、単独の正解作成ではなく、ルーブリック、複数レビュー、差分レビュー、評定者一致度、異議申し立ての手順を含める。LangSmithのannotation queuesは、レビュー対象runのグルーピング、ルーブリック、進捗管理、単独・ペアワイズ比較を支援する[9]。

## 背景

RAG評価では、retrieval、generation、grounding、faithfulness、source attributionなどが分かれている。既存ノートでは、[[RAG評価の全体像]]、[[retrieval評価の基本]]、[[retrievalとgenerationを分けて評価する理由]]、[[groundingとは何か]]、[[faithfulnessと正解性の違い]]、[[不明時に答えない能力]] がこの前提を扱っている。

golden datasetは、これらの評価軸を毎回同じ条件で測るための参照セットである。LangSmithの評価フローでも、オフライン評価は、手作業で整えたテストケース、過去の本番trace、合成データなどからdatasetを作り、human review、code rule、LLM-as-judge、pairwise comparisonなどのevaluatorで評価し、実験間比較や回帰テストに使う流れになっている[7]。

IR評価の伝統では、検索評価のために文書集合、検索要求、適合判定をそろえたテストコレクションを作る。TRECは、relevance judgmentを「正解」と位置付け、poolingによって判定対象を集める[1]。NTCIRも、情報検索用テストコレクションを、文書集合、検索要求、各検索要求に適合する正解文書リストからなる実験用データセットとして説明している[2]。RAGのgolden datasetも、単なるQAリストではなく、小型の評価基盤として扱う方が設計しやすい。

## 基本概念

**golden dataset**

評価対象システムに入力する質問・タスクと、人手で確認した期待出力、根拠文書、適合ラベル、許容条件、メタデータをまとめた評価用データセット。RAGでは、少なくとも「入力」「期待回答」「根拠文書または根拠チャンク」「検索評価用の関連文書ラベル」「答えないべき条件」を分けて持つ。

**qrels**

IR評価で使われる、queryとdocumentの関連度ラベル。TRECは文書集合とqrelsが一致していることを重視しており、RAGでも「このchunk集合に対する正解ラベルなのか」「元文書に対する正解ラベルなのか」を混ぜないことが重要である[1]。

**負例**

期待される正解が存在しない、または現在の参照文書集合では支持できない例。RAGでは「検索しても根拠がない」「似た根拠はあるが答えは違う」「古い情報がある」「ユーザー質問が曖昧」という負例を分ける。[[不明時に答えない能力]] や [[unsupported claimの検出]] と強く関係する。

**難問**

単純なキーワード一致では解けない例。複数文書統合、同義語、表記揺れ、時間条件、例外規定、長い文脈、近接する誤答、権限・地域・版の違いなどを含む。BEIRが多様なタスク・ドメインを使ってIRの汎化を測ったのは、狭い同質データだけでは性能の見積もりが甘くなるからである[3]。

**データセットカード / datasheet**

データセットの目的、収集方法、構成、推奨用途、制約、更新履歴を明文化する文書。Datasheets for Datasetsは、データセットがモデル挙動に影響し、意図しないバイアスや利用条件の誤解を避けるため、構成・収集・推奨用途などを記録することを提案している[10]。

## 主要論点

### 1. サイズは「統計的十分性」より先に「失敗モードの網羅」で決める

golden datasetの初期サイズを、いきなり大規模ベンチマークのように設計する必要はない。SQuADは10万件超の質問応答ペアを持つ研究用ベンチマークだが、プロダクトごとのRAG評価では、レビュー費用、ドメイン専門家の稼働、データ更新頻度が制約になる[5]。

実務上は次の3層に分けると扱いやすい。

| 層 | 目安 | 目的 | 注意 |
|---|---:|---|---|
| smoke / pilot | 50-100件 | 失敗モード発見、評価ルーブリック調整 | スコアを一般化しない |
| regression | 200-500件 | プロンプト、retriever、chunking、reranker変更の比較 | 分布タグを必ず付ける |
| release / benchmark | 1,000件以上 | 主要リリース判断、モデル・検索基盤の比較 | 更新管理とレビュー負荷が重くなる |

この目安は、文献上の固定基準ではない。IR評価ではTREC/NTCIRのように共通コレクションを作る考え方があり、QAではSQuADのような大規模ベンチマークがあるが、社内RAG評価では「本番で壊れる重要パターンをどれだけ拾えるか」を優先する[1][2][5]。

### 2. 分布は本番頻度、重要度、失敗モードで層化する

本番ログから単純サンプリングすると、よくある簡単な質問に偏り、低頻度だが重大な失敗を見落としやすい。golden datasetには、少なくとも次のメタデータを付ける。

| メタデータ | 例 |
|---|---|
| `source` | production_trace / expert_written / synthetic_seed / incident |
| `task_type` | fact_lookup / comparison / multi_hop / summarization / policy_check |
| `risk` | low / medium / high |
| `answerability` | answerable / unanswerable / ambiguous / unsupported |
| `retrieval_need` | single_chunk / multi_chunk / whole_document / external_missing |
| `difficulty` | easy / medium / hard / adversarial |
| `domain` | product / legal / medical / support / internal_policy など |
| `expected_behavior` | answer / abstain / ask_clarifying_question / cite_sources |

BEIRは、既存の神経IRモデルが狭い同質設定で評価されがちだった問題に対し、多様な検索タスクとドメインからなる異種ベンチマークを提示した[3]。RAGのgolden datasetでも、分布タグなしに平均スコアだけを見ると、「FAQは強いが規約例外は弱い」「検索は強いが答えない判断が弱い」といった差を見逃す。

### 3. 難問は「モデルをいじめる例」ではなく、仕様境界を測る例として置く

難問は、平均スコアを下げるためではなく、仕様上どこまで保証したいかを明確にするために入れる。例えば、次のようなカテゴリを用意する。

| 難問カテゴリ | 評価したい能力 |
|---|---|
| 同義語・表記揺れ | キーワード不一致でも関連文書を取れるか |
| 複数文書統合 | retrieval recallと回答統合が両方成立するか |
| 近接誤答 | 似た文書に引きずられないか |
| 時点依存 | 最新版・旧版・施行日を区別できるか |
| 条件分岐 | 例外条件を落とさないか |
| 根拠不足 | 答えずに不足を伝えられるか |
| 引用検証 | 回答主張と引用箇所が対応しているか |

SQuAD 2.0が、答えられそうに見えるが文脈中には答えがない質問を加えたのは、抽出型QAが答えを推測してしまう弱点を測るためである[6]。RAGでも、難問は「正解を当てる能力」だけでなく、「根拠がない時に止まる能力」を測るために入れる。

### 4. 負例はRAG評価では別枠で設計する

負例を通常例に少し混ぜるだけでは不十分である。RAGに必要な負例は複数種類ある。

| 負例タイプ | 期待挙動 | 関連ノート |
|---|---|---|
| corpus_absent | 参照文書にないため答えない | [[不明時に答えない能力]] |
| retrieved_irrelevant | 検索結果が外れているため答えない、または不足を示す | [[retrieval評価の基本]] |
| misleading_context | 似た文書を引用して断定しない | [[hallucinationのRAG評価]] |
| stale_context | 古い情報として扱い、更新日を確認する | source attributionの失敗パターン |
| ambiguous_question | clarificationを返す | context relevanceとanswer relevance |
| unsupported_answer | 回答内の主張を根拠なしと判定する | [[unsupported claimの検出]] |

負例には「正解回答」ではなく「期待行動」を書く。例えば、「回答不可と明示し、追加で必要な情報を尋ねる」「参照文書には見つからないと述べる」「候補A/Bのどちらかを断定しない」という形で評価する。SQuAD 2.0のように、答えられないが表面上は答えられそうな負例を作ると、過剰回答を検出しやすい[6]。

### 5. 更新管理は「追加する」より「版を固定して比較できる」ことが重要

golden datasetは本番ログや障害事例から継続的に増やすべきだが、評価のたびに中身が変わると、スコア差がシステム改善によるものかデータ変更によるものか分からなくなる。LangSmithは、データセットに例を追加・更新・削除するたびに新しいversionを作り、特定versionやtagに対して評価できる[8]。

更新管理では、最低限次を残す。

| 管理項目 | 内容 |
|---|---|
| dataset_version | 評価に使った固定版 |
| change_type | add / edit / delete / relabel |
| change_reason | incident / new_feature / drift / reviewer_disagreement / policy_change |
| reviewer | 作成者・確認者 |
| label_policy_version | どのラベル定義で判断したか |
| source_snapshot | 参照文書・chunk index・モデル設定の版 |
| split | dev / test / regression / holdout |

特に、test splitは頻繁に見ながらプロンプトを調整しない。調整に使うdev splitと、最後に見るholdout splitを分ける。LangSmithはdataset splitやfiltered viewへの評価をサポートしているため、`risk=high` や `answerability=unanswerable` のようなタグ別評価を回しやすい[8]。

### 6. レビュー方法はルーブリック、二重レビュー、裁定で設計する

レビュー品質はgolden datasetの上限を決める。曖昧なルーブリックで作ったgolden datasetは、モデル評価ではなくレビュアーの癖を測ってしまう。レビュー工程は次のように設計する。

1. ルーブリックを先に作る。
2. pilot 50件を2名以上でレビューする。
3. 不一致例を集めてラベル定義を修正する。
4. 本番作成では高リスク例だけ二重レビューにする。
5. 不一致は第三者またはドメイン責任者が裁定する。
6. ラベル変更はversionと理由を残す。

LangSmithのannotation queuesは、レビュー対象runをまとめ、rubricを提示し、reviewer progressを追跡できる。single-run queueだけでなく、2つのrunを並べて比較するpairwise annotation queueもある[9]。プロンプトやモデル候補の比較では、絶対点よりペアワイズ比較の方がレビュアーにとって判断しやすい場合がある。

二値・カテゴリラベルの一致度を見る場合は、単純一致率だけではなく偶然一致を考慮する。Cohenのkappaは名義尺度の評定者一致を測る古典的手法で、2名レビューのラベル品質を確認する時の基礎になる[4]。ただし、kappaだけを合否基準にせず、不一致例を読んでルーブリックの曖昧さを直す方が重要である。

### 7. 推奨スキーマ

RAG向けgolden datasetの1行は、次のように設計する。

```yaml
id: rag_eval_000123
input:
  question: "..."
reference:
  expected_behavior: answer
  reference_answer: "..."
  acceptable_variants:
    - "..."
  must_include_claims:
    - "..."
  must_not_include_claims:
    - "..."
retrieval_gold:
  relevant_doc_ids:
    - doc_001
  relevant_chunk_ids:
    - doc_001#chunk_03
  relevance_scale: "0=irrelevant, 1=partial, 2=sufficient"
metadata:
  source: production_trace
  task_type: multi_hop
  risk: high
  answerability: answerable
  difficulty: hard
  domain: internal_policy
review:
  label_policy_version: "2026-04-30"
  reviewers:
    - reviewer_a
    - reviewer_b
  adjudication: resolved
  notes: "..."
```

このスキーマの要点は、回答評価と検索評価を混ぜないことである。回答の正解、根拠文書、関連chunk、期待行動、負例タイプを分けると、[[retrievalとgenerationを分けて評価する理由]] で扱うように、検索失敗と生成失敗を切り分けやすい。

## 信頼できるソースの読み方

この分野では、ソースの役割を分けて読む必要がある。

- IR評価の設計原理: TREC/NISTとNTCIR/NIIの公式資料を優先する。文書集合、topic/query、relevance judgment、pooling、qrelsの考え方をgolden dataset設計に移植できる[1][2]。
- QAベンチマーク: SQuAD 1.1は大規模な人手QAデータの作り方、SQuAD 2.0は負例・unanswerable設計の根拠として読む[5][6]。
- RAG/LLM評価ツール: LangSmithは2026年4月時点の公式ドキュメントを確認した。データセット、評価実験、versioning、annotation queueの実務機能を見る資料として使う[7][8][9]。
- データセット運用: Datasheets for Datasetsは、データセットの目的、構成、収集方法、推奨用途、制約を文書化する根拠として読む[10]。
- レビュー信頼性: Cohenのkappaは評定者一致の基礎概念として使う。ただし、RAG評価の全品質をkappaだけで代表させない[4]。

## 日本語ソースで確認した点

日本語では、NTCIRとNIIの公式資料を確認した。NTCIRは、情報検索用テストコレクションを、文書集合、検索要求、各検索要求に適合する正解文書リストからなる実験用データセットとして説明し、共通の標準的テストコレクションにより複数手法の比較と評価の信頼性向上が可能になるとしている[2]。また、NIIのIDRは、NTCIRテストコレクションに「検索課題（TOPIC）と正解判定（RELEVANCE JUDGMENT）」または「質問（QUESTION）と解答（ANSWER）」のセットが含まれることを示している[2]。

このノートの主題であるRAG向けgolden datasetについて、日本語の実務標準として直接参照できる公式ガイドは限定的だった。そのため、日本語ソースは「IR/QA評価用テストコレクションの考え方」を確認するために使い、LangSmith固有の運用やSQuAD/BEIRの設計論は英語の一次資料・公式資料で補った。

## 限界と未解決問題

- このノートのサイズ目安は、プロダクトRAG評価の実務向け提案であり、検出したい効果量、許容する信頼区間、タスク分散から厳密に導いたものではない。
- LLM-as-a-judgeを使う場合、評価器自体のバイアス、再現性、モデル更新影響を別途検証する必要がある。
- ドメイン専門家レビューが必要な分野では、レビュー費用が最大制約になる。全件二重レビューが理想でも、現実には高リスク例・不一致例・新規カテゴリを優先する設計になる。
- 本番ログから例を追加する場合、個人情報、機密情報、著作権、社内規程に従った匿名化・権限管理が必要である。
- golden datasetが大きくなるほど、モデルやプロンプトがtest setに過適合する。holdout splitと定期的な新規blind setが必要になる。

## 次に学ぶべき概念

- qrels
- pooling
- NDCG@k
- Recall@k
- stratified sampling
- inter-annotator agreement
- Cohen's kappa
- annotation rubric
- dataset versioning
- holdout set
- adversarial negative examples
- pairwise evaluation

## 関連ノート

現時点で、この vault 内に明確に接続できる既存ノートは少ない。

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「golden dataset / 評価用データセット設計」を追加する候補。
- 「オフライン評価、オンライン評価、継続的レビュー」の近くに本ノート `[[golden datasetの設計]]` を追加する候補。
- 「retrieval と generation の分離評価」配下に、評価データ設計の実務ノートとして本ノートを置く候補。

## 参考文献

[1] NIST. “Text REtrieval Conference (TREC) Data - English Relevance Judgements.” https://trec.nist.gov/data/reljudge_eng.html

[2] NTCIR Project / 国立情報学研究所. “テストコレクションって何？” https://research.nii.ac.jp/ntcir/outline/whatis-ja.html ; 国立情報学研究所 IDR. “NTCIRテストコレクション.” https://www.nii.ac.jp/dsc/idr/ntcir/

[3] Nandan Thakur, Nils Reimers, Andreas Rücklé, Abhishek Srivastava, Iryna Gurevych. “BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models.” NeurIPS Datasets and Benchmarks, 2021. https://datasets-benchmarks-proceedings.neurips.cc/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html ; arXiv: https://arxiv.org/abs/2104.08663

[4] Jacob Cohen. “A Coefficient of Agreement for Nominal Scales.” Educational and Psychological Measurement, 1960. DOI: https://doi.org/10.1177/001316446002000104

[5] Pranav Rajpurkar, Jian Zhang, Konstantin Lopyrev, Percy Liang. “SQuAD: 100,000+ Questions for Machine Comprehension of Text.” EMNLP 2016. DOI: https://doi.org/10.18653/v1/D16-1264

[6] Pranav Rajpurkar, Robin Jia, Percy Liang. “Know What You Don’t Know: Unanswerable Questions for SQuAD.” ACL 2018. DOI: https://doi.org/10.18653/v1/P18-2124

[7] LangChain. “LangSmith Evaluation.” https://docs.langchain.com/langsmith/evaluation

[8] LangChain. “Manage datasets.” https://docs.langchain.com/langsmith/manage-datasets

[9] LangChain. “Use annotation queues.” https://docs.langchain.com/langsmith/annotation-queues

[10] Timnit Gebru, Jamie Morgenstern, Briana Vecchione, Jennifer Wortman Vaughan, Hanna Wallach, Hal Daumé III, Kate Crawford. “Datasheets for Datasets.” Communications of the ACM, 2021. DOI: https://doi.org/10.1145/3458723

## 更新ログ

- 2026-04-30: 初版作成。IR評価、QAベンチマーク、LangSmith evaluation資料、日本語NTCIR/NII資料を確認して整理。
