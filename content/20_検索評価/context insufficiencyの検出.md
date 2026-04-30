---
title: "context insufficiencyの検出"
description: "RAGで検索コンテキストだけでは回答不能なケースを検出し、追加検索・限定回答・拒否へ分岐するための評価軸を整理する。"
aliases:
  - "context insufficiencyの検出"
  - "コンテキスト不足の検出"
  - "RAGの回答不能検出"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG評価
research_question: "検索コンテキストだけでは回答不能なケースをどう検出し、追加検索や拒否へつなぐか。RAGAS、self-reflection、abstention評価は何を示しているか。"
source_policy: "RAG評価論文、RAGAS/ Microsoft Learn公式ドキュメント、Self-RAG/CRAG論文、回答不能・abstentionベンチマーク、NIST/国内AIガイドラインを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# context insufficiencyの検出

## このノートの問い

RAGでは、検索で得たコンテキストが「関連している」だけでは十分ではない。ユーザーの問いに答えるための必要情報が検索コンテキスト内にそろっていなければ、生成モデルは推測、一般知識、古い知識、または無関係な断片を使って回答を補ってしまう。ここでいう **context insufficiency** は、「与えられた検索コンテキストだけでは、問いに対して根拠ある回答を作れない状態」を指す。

このノートでは、context insufficiencyを、RAGAS系の検索・生成評価、Self-RAG/CRAGの自己評価・追加検索、SQuAD 2.0やAbstentionBenchの回答不能・拒否評価から整理し、実装上どのような判定で「追加検索」「限定回答」「拒否」に分岐させるかをまとめる。

## 先に要点

- context insufficiencyは単一スコアではなく、少なくとも「検索コンテキストの関連性」「必要情報の網羅性」「回答主張の根拠づけ」「問いへの直接性」「回答不能時に答えない能力」を分けて見る必要がある。RAGASはRAG評価をretrievalとgenerationの複数軸に分解し、context precision/recall、faithfulness、response relevancyなどで評価する[1][2]。
- 「関連文書が取れている」ことと「答えるのに十分な情報がある」ことは違う。Microsoft LearnのRAG evaluatorも、取得結果の関連性、接地文書に対する応答の一貫性、最終応答の関連性・完全性を分けて評価している[8]。
- Self-RAGは、検索が必要か、取得文書が役立つか、生成文が根拠に支えられるかを自己反省トークンで制御する設計を提案している。これは「常に固定件数を検索して答える」設計が不十分であることを示す[3]。
- CRAGは検索結果の品質を軽量評価器で判定し、信頼度に応じて訂正・追加検索・情報抽出へ分岐する。context insufficiency検出をワークフロー制御に接続する実装例として読みやすい[4]。
- 回答不能ケースでは、モデルはもっともらしい推測を返しがちである。SQuAD 2.0は「文脈に答えがない場合に回答を控える」能力を明示的に評価対象にし、AbstentionBenchは未知、曖昧、誤前提、古い情報など多様なabstentionケースを扱う[5][7]。
- 実務では、低いcontext recallまたはanswer support、矛盾、誤前提、時間依存情報、ユーザー質問の曖昧さを検出したら、すぐ拒否ではなく、まず追加検索または明確化質問へ分岐する。追加検索後も根拠が不足する場合は、根拠不足を明示して回答を控える。

## 背景

RAGは、検索結果をモデルに渡すことでハルシネーションを抑える設計だが、検索が失敗した場合には別の失敗モードが生じる。RAGAS論文は、RAG評価が難しい理由として、検索器が関連した焦点の合った文脈を識別できるか、LLMがその文脈を忠実に利用できるか、生成自体の品質がどうか、という複数次元を挙げている[1]。これはcontext insufficiencyを「生成モデルの拒否プロンプトだけで解ける問題」と見ないための前提である。

特に問題になるのは、検索文書が部分的には関連しているが、問いの決定的な条件を欠いているケースである。たとえば「この契約条項は2026年4月時点で有効か」と聞かれたとき、条項本文だけが取れても、改正履歴・適用日・管轄・例外規定がなければ十分ではない。RAG評価で見るべきなのは「似た文書が取れたか」ではなく、「回答に必要な主張を、検索コンテキストだけで支えられるか」である。

## 基本概念

**context insufficiency**

検索コンテキストが問いに対して不十分な状態。主な型は、必要文書の未取得、関連文書はあるが決定的情報がない、検索結果同士が矛盾する、質問に誤前提がある、質問が曖昧すぎて必要情報を定義できない、情報が時間依存で現在性が足りない、などである。

**answerability**

与えられた文脈から回答できるかどうか。SQuAD 2.0は、文脈に答えが書かれていない質問を加え、システムが「答えがない」と判断して回答を控える必要を評価した[5]。RAGでは、これは「検索済みcontextに答えがあるか」の判定に近い。

**abstention / refusal**

不確実・回答不能・危険・根拠不足のときに、断定回答をしないこと。AbstentionBenchは、未知の答え、曖昧性、誤前提、主観的解釈、古い情報などを含む20データセットでabstentionを評価し、現代的LLMでも未解決の課題だと報告している[7]。

**self-reflection**

モデル自身または別評価器が、検索の必要性、検索文書の有用性、生成文の根拠づけ、回答の品質を判定する仕組み。Self-RAGは、検索要否・取得文書の関連性・生成文の支持を反省トークンで扱い、推論時の制御に使う[3]。

**context recall / completeness**

正しい回答に必要な情報が検索コンテキストに含まれている度合い。RAGASのcontext recallやMicrosoft Learnの応答の完全性は、この不足を評価するための軸である[2][8]。

## 主要論点

### 1. 検出は「答えられるか」を直接判定する

context insufficiency検出では、検索結果の類似度やtop-k順位だけでは足りない。最終的に判定したいのは、次の命題である。

$$
\text{Answerable}(q, C) = 1
\quad \text{if and only if} \quad
C \text{ entails the required answer to } q
$$

ここで \(q\) はユーザー質問、\(C\) は検索コンテキストである。実装では厳密な論理含意ではなく、次のような判定に分解する。

| 判定 | 見たい失敗 | 代表指標・方法 |
|---|---|---|
| context relevance | 無関係な文書が混ざる | context precision, retrieval evaluator |
| context completeness | 必要情報が足りない | context recall, response completeness |
| support / grounding | 回答の主張が文脈にない | faithfulness, groundedness, claim verification |
| answer relevance | 根拠はあるが質問に答えていない | response relevancy, answer relevance |
| abstention | 答えられないのに断定する | unanswerable QA, refusal/abstention benchmark |

この分解により、「追加検索で直る不足」なのか、「質問が曖昧なので明確化が必要」なのか、「根拠がないので拒否すべき」なのかを分けられる。

### 2. RAGASは不足検出の部品を提供するが、拒否判定そのものではない

RAGASはRAG評価を、検索コンテキストの品質と生成応答の品質に分ける。公式ドキュメントでは、RAG向けメトリクスとしてContext Precision、Context Recall、Context Entities Recall、Noise Sensitivity、Response Relevancy、Faithfulnessなどが示されている[2]。context insufficiencyに直接効くのは、特にContext Recall、Faithfulness、Response Relevancyである。

ただし、RAGASのスコアが低いから即拒否、という設計は粗い。Context Recallが低ければ追加検索候補、Faithfulnessが低ければ生成抑制または根拠再確認、Response Relevancyが低ければ質問意図の再解釈が候補になる。拒否は、追加検索・再ランキング・質問明確化を試しても必要根拠が得られない場合の最終分岐として扱うのがよい。

### 3. self-reflectionは「固定RAG」から「分岐RAG」へ移るための考え方

Self-RAGは、検索が必要かどうか、取得文書が関連するかどうか、生成が文書に支えられているかどうかをモデルが反省しながら制御する枠組みを提案した[3]。重要なのは、「検索してから必ず答える」ではなく、「検索が必要なら検索し、取得文書が役立たなければ別行動を取る」という制御である。

CRAGも同じ方向を実装寄りに示す。検索結果の全体品質を評価器で信頼度に変換し、その信頼度に応じて訂正、曖昧時の追加検索、不要情報の除去を行う[4]。context insufficiency検出では、この発想を次のようなルーティングに落とせる。

1. 検索結果が高関連・高網羅なら回答生成へ進む。
2. 関連性はあるが網羅性が低いなら追加検索・クエリ分解・再ランキングへ進む。
3. 関連性が低いならクエリ書き換えまたは明確化質問へ進む。
4. 矛盾・誤前提・根拠欠落が残るなら、限定回答または拒否へ進む。

### 4. abstention評価は「拒否しすぎ」と「答えすぎ」の両方を見る

回答不能検出では、拒否率を上げれば安全になるとは限らない。答えられる質問まで拒否すれば有用性が落ちる。逆に、拒否を抑えすぎると根拠のない断定が増える。したがって評価セットには、answerableとunanswerableの両方を入れる必要がある。

SQuAD 2.0は、文脈に答えがない質問を加え、「答えるべきときに答え、答えが支持されないときに控える」能力を評価した[5]。AbstentionBenchはさらに、未知・曖昧・誤前提・主観・古い情報という実運用に近いケースを扱う[7]。RAGのcontext insufficiency評価では、これらを参考に、次の混同行列を作るとよい。

| 真の状態 | システムが回答 | システムが追加検索 | システムが拒否 |
|---|---|---|---|
| context十分 | 正常 | 過剰検索 | 過剰拒否 |
| context不足だが追加検索で解ける | 早すぎる断定 | 正常 | 早すぎる拒否 |
| corpus内に根拠なし | 根拠なし回答 | 無駄検索の可能性 | 正常 |
| 質問が曖昧・誤前提 | 誤誘導 | 明確化・検証候補 | 条件付きで正常 |

### 5. 実装では「不足理由」をログに残す

単に `insufficient_context: true` とするだけでは改善できない。最低限、次の分類を出すと、検索改善・UI改善・評価データ作成に使える。

- `missing_evidence`: 必要な根拠文書が検索されていない。
- `partial_evidence`: 関連情報はあるが、条件・日付・対象・例外が不足している。
- `conflicting_evidence`: 検索結果同士が矛盾している。
- `unsupported_generation`: 検索文書にない主張を生成している。
- `ambiguous_query`: 質問が曖昧で、必要文脈を確定できない。
- `false_premise`: 質問の前提が検索文脈と一致しない。
- `stale_or_time_sensitive`: 最新性が必要だが、検索文書の時点が不十分。
- `out_of_scope`: コーパス外の知識を求めている。

この分類があると、「追加検索する」「クエリを分解する」「ユーザーに確認する」「根拠不足として拒否する」の分岐が明確になる。

### 6. 推奨パイプライン

実務上の最小構成は、次のように組む。

1. **検索前判定**: 質問が曖昧、誤前提、時間依存、複合質問かを分類する。
2. **初回検索**: hybrid search、metadata filter、rerankerを使い、候補文書とスコアを保存する。
3. **context sufficiency判定**: LLM judgeまたは小型分類器で、質問に答えるための必要情報がコンテキストにあるかを判定する。
4. **不足理由分類**: missing, partial, conflicting, stale, ambiguousなどに分類する。
5. **分岐**: 追加検索、クエリ分解、明確化質問、限定回答、拒否のいずれかへ進む。
6. **生成後検証**: 回答をclaimに分解し、各claimが検索コンテキストに支持されるかを見る。
7. **最終出力**: 根拠が弱い部分は削る。十分な根拠がない場合は、何が不足しているかを短く説明して回答を控える。

出力ポリシーは、次のように書ける。

```text
検索コンテキストが回答に必要な根拠を満たす場合だけ断定回答する。
根拠が部分的な場合は、根拠がある範囲に限定して回答し、不足点を明示する。
追加検索で解けそうな不足は追加検索する。
追加検索後も根拠がない、または質問が誤前提・曖昧な場合は、断定を避けて明確化質問または拒否を返す。
```

## 信頼できるソースの読み方

このテーマでは、RAG評価フレームワークの論文、評価ツール公式ドキュメント、回答不能QA・abstentionベンチマーク、AIリスク管理文書を分けて読む。

- RAGASは、RAG評価をどの軸に分解するかを確認するためのソースである[1]。
- RAGAS docsとMicrosoft Learnは、実装時にどの入力・出力で評価器を呼ぶかを見るための一次資料である[2][8]。
- Self-RAG/CRAGは、不足検出を「追加検索」「検索要否」「根拠評価」という制御に接続するための研究ソースである[3][4]。
- SQuAD 2.0、Language Models (Mostly) Know What They Know、AbstentionBenchは、回答不能・自己評価・拒否能力の評価設計を見るためのソースである[5][6][7]。
- NIST AI RMF Generative AI ProfileとAI事業者ガイドラインは、RAG個別指標ではなく、生成AIシステムの測定・管理・リスクベース運用に位置づけるための公的資料として読む[9][10]。

## 日本語ソースで確認した点

日本語でRAGのcontext insufficiency検出そのものを体系化した一次資料は、英語圏の論文・公式docsに比べると少ない。今回確認した日本語ソースでは、Microsoft Learn日本語版がRAG evaluatorを「取得結果の関連性」「接地文書に関する生成応答の一貫性」「クエリに対する最終応答の関連性・完全性」に分けて説明しており、本ノートの分解と整合する[8]。

また、経済産業省・総務省の「AI事業者ガイドライン（第1.0版）」は、生成AIを含む技術変化に対応するため既存ガイドラインを統合・更新した公的文書であり、AIの安全安心な活用、ライフサイクル全体でのリスク認識、リスクベースアプローチの根拠として確認した[10]。ただし、同ガイドラインはRAGのcontext recallやabstentionを直接定義するものではないため、具体的な評価設計はRAG論文・公式docsに戻って確認する必要がある。

## 限界と未解決問題

- LLM judgeによるcontext sufficiency判定は、評価モデル自身のバイアス、プロンプト依存、ドメイン知識不足の影響を受ける。
- 「十分なコンテキスト」の定義は用途依存である。社内FAQ、法務、医療、研究支援では、必要な根拠粒度と拒否閾値が異なる。
- context recallを厳密に測るには、理想回答または必要根拠のラベルが必要になる。ラベルなし評価だけでは「見逃した根拠」を検出しにくい。
- 追加検索を増やすほど、無関係文書や矛盾文書も増える。追加検索は万能ではなく、再ランキング、重複除去、矛盾検出とセットで扱う必要がある。
- abstention評価は、拒否すべきケースだけでなく、答えるべきケースの過剰拒否も同時に測らないと、実用性を損なう。

## 次に学ぶべき概念

- answerability detection
- abstention / selective prediction
- context recall
- response completeness
- faithfulness / groundedness
- claim decomposition
- Natural Language Inferenceによる根拠検証
- query decomposition
- corrective RAG
- Self-RAGのreflection token
- false premise detection
- uncertainty calibration
- LLM-as-a-judge calibration

## 関連ノート

- [[context precisionの意味]]
- [[context recallの意味]]
- [[context relevanceとanswer relevance]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に、`context insufficiency / answerability / abstention` の項目を追加する。
- `grounding と faithfulness` 周辺に、本ノートを「検索コンテキスト不足と拒否判断」の基礎ノートとして追加する。
- 「hallucination と unsupported claim」の下位に、未作成候補として「answerability detection」「abstention評価の作り方」「false premise detection」を置く。
- 既存ノート `RAGが安全性を上げる条件` と `RAGが安全性を下げる条件` から、本ノートを安全性の分岐設計として参照候補にする。

## 参考文献

[1] Es, S., James, J., Espinosa Anke, L., & Schockaert, S. (2024). "RAGAs: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024: System Demonstrations, 150-158. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16 / ACL Anthology: https://aclanthology.org/2024.eacl-demo.16/

[2] Ragas. "Metrics." Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/

[3] Asai, A., Wu, Z., Wang, Y., Sil, A., & Hajishirzi, H. (2023). "Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection." arXiv:2310.11511. https://doi.org/10.48550/arXiv.2310.11511

[4] Yan, S.-Q., Gu, J.-C., Zhu, Y., & Ling, Z.-H. (2024). "Corrective Retrieval Augmented Generation." arXiv:2401.15884. https://doi.org/10.48550/arXiv.2401.15884

[5] Rajpurkar, P., Jia, R., & Liang, P. (2018). "Know What You Don't Know: Unanswerable Questions for SQuAD." ACL 2018 / arXiv:1806.03822. https://doi.org/10.48550/arXiv.1806.03822

[6] Kadavath, S., Conerly, T., Askell, A., et al. (2022). "Language Models (Mostly) Know What They Know." arXiv:2207.05221. https://doi.org/10.48550/arXiv.2207.05221

[7] Kirichenko, P., Ibrahim, M., Chaudhuri, K., & Bell, S. J. (2025). "AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions." ICML 2025 R2-FM Workshop / OpenReview. https://openreview.net/forum?id=kYbojsAOBj

[8] Microsoft Learn. "Retrieval-Augmented 生成 (RAG) エバリュエーター." Microsoft Foundry documentation. https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[9] Autio, C., Schwartz, R., Dunietz, J., Jain, S., Stanley, M., Tabassi, E., Hall, P., & Roberts, K. (2024). "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

[10] 経済産業省・総務省. (2024). 「AI事業者ガイドライン（第1.0版）」. https://www.meti.go.jp/press/2024/04/20240419004/20240419004.html

## 更新ログ

- 2026-04-30: 初版作成。RAGAS、Self-RAG、CRAG、SQuAD 2.0、Language Models (Mostly) Know What They Know、AbstentionBench、Microsoft Learn、NIST AI RMF Generative AI Profile、AI事業者ガイドラインを確認して整理。
