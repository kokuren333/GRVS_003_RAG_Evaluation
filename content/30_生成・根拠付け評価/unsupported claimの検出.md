---
title: "unsupported claimの検出"
description: "RAG回答の各主張を抽出し、検索チャンクによる支持有無を対応付けて評価する方法を整理する。"
aliases:
  - "unsupported claimの検出"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "回答の各主張を抽出し、どのチャンクに支持されるかを対応付ける評価方法をどう設計するか。"
source_policy: "RAG評価・claim verification・NLI・factual consistencyの査読論文、公式ドキュメント、日本語NLPベンチマーク論文、公式日本語解説を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# unsupported claimの検出

## このノートの問い

RAGの回答を「正しい／間違い」だけで採点すると、回答中のどの主張が、どの検索チャンクに支えられているのかが見えにくい。このノートでは、回答を claim に分解し、各 claim と取得チャンクを対応付け、supported / contradicted / unsupported を判定する評価方法を整理する。特に claim decomposition、NLI、faithfulness evaluator、RAGAS、FActScore、FEVER、RAGTruth、HHEM から使える考え方を確認する。

## 先に要点

- unsupported claim 検出は、回答全体の点数よりも「回答中の最小検証単位を抽出し、各単位が検索チャンクから推論可能かを判定する」設計にすると、修正対象を特定しやすい。[1][2][3]
- 実装上の基本パイプラインは、(1) 回答を atomic claim に分解、(2) 各 claim に対して候補チャンクを検索または全チャンクから選択、(3) premise=チャンク、hypothesis=claim として NLI/LLM judge/専用分類器で判定、(4) claimごとの根拠チャンクIDとラベルを保存、(5) supported率を faithfulness として集計する、という流れになる。[1][2][4]
- `unsupported` は「世界知識として真か」ではなく「与えられた検索チャンクから支持されるか」で判定する。RAG評価では、真実であっても検索結果に根拠がなければ grounded ではない。[1][5]
- NLIを使う場合、entailment は supported、contradiction は contradicted、neutral は unsupported または insufficient evidence として扱うのが自然である。ただし長文チャンク、複数チャンクをまたぐ根拠、数値・時制・否定・比較表現では誤判定が出やすい。[4][6][7]
- 本番評価では、単一スコアだけでなく、`claim_id`, `claim_text`, `supporting_chunk_ids`, `label`, `confidence`, `rationale`, `error_type` を保存する。これにより、検索不備、生成時の飛躍、引用付け不備を分けて改善できる。

## 背景

RAGは検索した外部文書をLLMに与えることでハルシネーションを減らす設計だが、検索結果を使っていても、回答が検索チャンクにない情報を混ぜたり、チャンクの内容と矛盾したりすることがある。[5] そのため、RAG評価では「取得したコンテキストが関連しているか」と「生成回答が取得コンテキストに忠実か」を分けて測る必要がある。[1]

unsupported claim 検出は、後者の faithfulness / groundedness / factual consistency の細粒度版である。RAGASの faithfulness は、回答中の claim を特定し、それぞれが retrieved context から推論可能かを判定し、支持された claim 数を全 claim 数で割る考え方を採る。[1] FActScoreも長文生成を atomic fact に分解し、信頼できる知識源で支持される atomic fact の割合を測るため、RAG回答の細粒度評価に近い発想を提供する。[2]

## 基本概念

**claim / atomic claim**  
評価対象にする最小の事実主張。例として「A社は2023年に設立された」と「本社は東京にある」は別 claim に分ける。FActScoreは長文生成の factual precision を、atomic fact の支持割合として測る。[2]

**supporting chunk**  
claim を含意する、または claim の根拠として十分な検索チャンク。1つのclaimが複数チャンクの組み合わせで初めて支持される場合もある。

**NLI（自然言語推論）**  
premise と hypothesis の関係を entailment / contradiction / neutral などで判定する枠組み。claim verificationでは、チャンクを premise、claim を hypothesis として扱う。FEVERは claim を Supported / Refuted / NotEnoughInfo に分類し、Supported/Refutedでは根拠文も記録する大規模データセットで、この問題設定の代表的な基礎資料である。[4]

**faithfulness score**  
RAGAS型に書けば、次のように表せる。[1]

$$
\text{Faithfulness} =
\frac{\#\{\text{supported claims}\}}{\#\{\text{all extracted claims}\}}
$$

ただし実務では、contradicted と unsupported を同じ減点にするか、contradicted をより重く扱うかを用途別に決める。

## 主要論点

### 1. claim decomposition の粒度を固定する

claim分解が粗すぎると、1文に supported と unsupported が混在しても検出できない。細かすぎると、文脈依存の断片が増えてNLI判定が不安定になる。FActScoreが atomic fact への分解を重視したのは、長文生成では真偽が混在し、文単位の二値判定では評価が粗くなるためである。[2]

実務上は、次の単位を1 claimにする。

- 固有名詞、数値、日付、場所、因果関係、比較、制度条件を含む事実主張
- 「AはBである」「AはBを持つ」「AはBより大きい」「Aの原因はBである」のように、根拠照合できる命題
- 解釈・助言・要約文でも、根拠文書に依存する具体的断定は claim として抽出する

### 2. support は「チャンクに文字列がある」ではなく「推論可能性」で見る

unsupported claim 検出は、単純な文字列一致では不十分である。言い換え、表の読み取り、複数文の統合、単位変換、否定表現があるため、NLIやLLM-as-judgeが使われる。[6] TRUEのメタ評価では、factual consistency評価において大規模NLI手法と質問生成・回答ベース手法が有力な出発点として示されている。[6]

一方で、NLIは万能ではない。チャンクが長いと注意が散り、複数チャンクを合わせた推論、数値計算、時制、否定、表形式データでは誤判定しやすい。日本語ではJGLUE/JNLIのような日本語NLIベンチマークがあるが、RAGの専門文書・長文チャンク・根拠箇所抽出を直接保証するものではない。[7]

### 3. ラベルは少なくとも3分類にする

最小構成は次の3分類である。

| ラベル | 意味 | 典型対応 |
|---|---|---|
| supported | チャンクから claim が推論できる | entailment |
| contradicted | チャンクが claim と矛盾する | contradiction/refuted |
| unsupported | チャンクに十分な根拠がない | neutral/not enough info |

FEVERの Supported / Refuted / NotEnoughInfo は、この3分類設計の典型例である。[4] RAG評価では、unsupported と contradicted を分けると改善策が変わる。unsupported が多い場合は検索漏れまたは生成の飛躍、contradicted が多い場合は検索結果の読み違い・古い情報・プロンプトの根拠優先制御不足を疑う。

### 4. チャンク対応付けは評価結果として保存する

回答全体に1つの faithfulness score を付けるだけでは、どの根拠が不足したのかを追跡できない。RAGTruthはRAG出力のハルシネーションを事例レベルと単語レベルで注釈し、RAGでも retrieved contents に対して unsupported / contradictory な内容が出ることを測れる形にしている。[5] 実務のunsupported claim評価も、スコアより先に claim-to-chunk の対応表を成果物にすべきである。

推奨するログ形式は次の通り。

| フィールド | 内容 |
|---|---|
| `claim_id` | 回答内のclaim番号 |
| `claim_text` | 分解後の主張 |
| `source_sentence_span` | 回答中の元の位置 |
| `candidate_chunk_ids` | 判定に使った候補チャンク |
| `supporting_chunk_ids` | supportedの場合の根拠チャンク |
| `label` | supported / contradicted / unsupported |
| `confidence` | judgeまたは分類器の確信度 |
| `rationale` | 判定理由。長すぎない説明 |
| `error_type` | retrieval miss / generation unsupported / contradiction / ambiguous など |

### 5. faithfulness evaluatorの種類を使い分ける

RAGASのfaithfulnessは、claim抽出と文脈からの推論可能性判定を組み合わせた参照不要評価として実装しやすい。[1] VectaraのHHEMは、premise-hypothesis形式で、与えられた事実に対して生成文が支持されるかを分類スコアとして返すモデルであり、RAGの factual consistency score に使われている。[8] SelfCheckGPTは外部データベースなしに複数サンプル間の整合性からハルシネーションを検出するため、検索チャンクへの支持対応を直接返す方法ではないが、根拠文書がない場面の補助的検出として参考になる。[9]

設計上は、次のように分ける。

- **根拠チャンクがあるRAG評価**: RAGAS型、NLI型、HHEM型を優先する。
- **長文回答の精密採点**: FActScore型に atomic claim を作り、claimごとに根拠を確認する。
- **根拠チャンクがないブラックボックス検査**: SelfCheckGPT型の自己整合性検査を補助にする。
- **人手評価セット作成**: FEVER型に claim、label、evidence sentence を人手で付け、judgeの精度を測る。

### 6. 評価指標は複数持つ

単一の faithfulness だけでは、失敗の種類が分からない。最低限、次の指標を出す。

- `claim_support_rate`: supported claims / all claims
- `unsupported_rate`: unsupported claims / all claims
- `contradiction_rate`: contradicted claims / all claims
- `answer_with_any_unsupported`: unsupported claimを1つ以上含む回答率
- `citation_coverage`: 各claimに根拠チャンクIDが付いている割合
- `evidence_precision`: supporting_chunk_ids とされたチャンクが本当に根拠かを人手サンプルで確認した割合
- `retrieval_miss_rate`: gold evidence がコーパスにあるのに retrieved contexts にない割合

これにより、検索器の失敗と生成器の失敗を分離できる。

## 信頼できるソースの読み方

このテーマでは、一次資料としてはACL/NAACL/EMNLPなどの査読済みNLP論文、arXivでも広く参照される評価手法論文、公式ドキュメント、モデルカードを優先する。FEVER、TRUE、RAGTruthは、claim verificationやfactual consistency評価を研究課題として定義する基礎資料として強い。[4][5][6] RAGASは論文と公式ドキュメントの両方を見ると、研究上の位置づけと実装上の式を対応させやすい。[1]

プロダクト・ライブラリ資料は、最新の実装やAPI挙動を確認するには有用だが、ベンチマーク性能や限界は論文・モデルカード・人手評価で補うべきである。HHEMのようなモデルカードは、入力形式やスコア解釈、対応言語の確認には使えるが、採用時には自分のドメインで再評価する必要がある。[8]

## 日本語ソースで確認した点

日本語NLIについては、JGLUEが日本語の言語理解ベンチマークとして、文ペア分類・QAなどを日本語で構築しており、JNLIは日本語で entailment / contradiction / neutral を扱う基盤になる。[7] ただし、JGLUE/JNLIで高精度なモデルがそのままRAGの長文チャンク照合や専門文書の根拠抽出で高精度とは限らない。

OpenAIの日本語解説では、ハルシネーションは単にモデル精度だけの問題ではなく、不確実な場合に回答を控える設計や評価指標の見直しが重要であることが説明されている。[10] unsupported claim検出も同じで、モデルに「もっと正確に答えさせる」だけでなく、回答後に主張単位で根拠を検査し、根拠不足なら回答を差し戻す仕組みとして設計する必要がある。

日本語の企業技術記事にもRAGASやfaithfulnessの説明はあるが、この記事では主要根拠としては使わず、用語の日本語での流通確認にとどめた。

## 限界と未解決問題

- claim分解はjudgeのプロンプトやモデルに依存する。分解漏れがあると unsupported claim は検出されない。
- 複数チャンクを組み合わせる必要がある claim は、単一チャンクNLIでは neutral と誤判定されやすい。
- 「要約」「推奨」「リスク評価」のような抽象的主張は、根拠文の直接含意ではなく、妥当な推論かどうかの判断になる。
- 表、PDF、画像OCR、コード、法令条文、医学文献などでは、チャンク化の単位と根拠スパンの保持が評価精度を大きく左右する。
- 日本語NLIモデルは利用できるが、ドメイン固有文書での unsupported claim 検出には、少量の人手ラベルで校正・閾値調整するべきである。
- LLM-as-judgeは説明を生成できるが、judge自身が誤る。重要用途では人手評価セット、二重判定、異種モデル比較を入れる。

## 次に学ぶべき概念

- claim decomposition / atomic fact extraction
- natural language inference（NLI）
- textual entailment
- FEVER形式のfact verification
- RAGAS faithfulness
- FActScore
- factual consistency evaluation
- hallucination detection
- evidence retrieval / evidence attribution
- RAGTruth
- HHEM / factual consistency score
- LLM-as-a-judgeの校正

## 関連ノート

- [[faithfulnessと正解性の違い]]
- [[faithfulness指標の読み方]]
- [[generation failureの分類]]
- [[retrieval failureの分類]]
- [[LlamaIndexのRAG評価]]

## MOC更新候補

- `hallucination と unsupported claim` 配下に本ノートを追加する。
- `grounding と faithfulness` 配下に「claim単位のfaithfulness評価」として本ノートを追加する。
- 今後、`RAGAS faithfulness`、`NLIによるRAG評価`、`source attribution` のノートを作ると、MOC上で検索段階・生成段階・根拠対応の3分類に整理しやすい。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16 ; Ragas official docs, "Faithfulness." https://docs.ragas.io/en/v0.3.3/concepts/metrics/available_metrics/faithfulness/

[2] Sewon Min, Kalpesh Krishna, Xinxi Lyu, Mike Lewis, Wen-tau Yih, Pang Wei Koh, Mohit Iyyer, Luke Zettlemoyer, Hannaneh Hajishirzi. "FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation." arXiv. DOI: https://doi.org/10.48550/arXiv.2305.14251

[3] OpenAI Evals documentation. "Evaluating model outputs." Official URL: https://platform.openai.com/docs/guides/evals

[4] James Thorne, Andreas Vlachos, Christos Christodoulopoulos, Arpit Mittal. "FEVER: a Large-scale Dataset for Fact Extraction and VERification." NAACL 2018. DOI: https://doi.org/10.18653/v1/N18-1074

[5] Cheng Niu, Yuanhao Wu, Juno Zhu, Siliang Xu, KaShun Shum, Randy Zhong, Juntong Song, Tong Zhang. "RAGTruth: A Hallucination Corpus for Developing Trustworthy Retrieval-Augmented Language Models." ACL 2024. DOI: https://doi.org/10.18653/v1/2024.acl-long.585

[6] Or Honovich, Roee Aharoni, Jonathan Herzig, Hagai Taitelbaum, Doron Kukliansky, Vered Cohen, Thomas Scialom, Idan Szpektor, Avinatan Hassidim, Yossi Matias. "TRUE: Re-evaluating Factual Consistency Evaluation." NAACL 2022. DOI: https://doi.org/10.18653/v1/2022.naacl-main.287

[7] 栗原健太郎, 河原大輔, 柴田知秀. 「JGLUE: 日本語言語理解ベンチマーク」『自然言語処理』30巻1号, 2023. DOI: https://doi.org/10.5715/jnlp.30.63

[8] Vectara. "Hallucination evaluation." Official docs: https://docs.vectara.com/docs/hallucination-and-evaluation/hallucination-evaluation ; Vectara HHEM model card. DOI: https://doi.org/10.57967/hf/3240

[9] Potsawee Manakul, Adian Liusie, Mark J. F. Gales. "SelfCheckGPT: Zero-Resource Black-Box Hallucination Detection for Generative Large Language Models." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.557

[10] OpenAI. 「言語モデルでハルシネーションがおきる理由」公式日本語記事. https://openai.com/ja-JP/index/why-language-models-hallucinate/

## 更新ログ

- 2026-04-30: 初版作成。claim decomposition、NLI、faithfulness evaluator、RAGAS、FEVER、FActScore、RAGTruth、HHEM、日本語NLI資料を整理。
