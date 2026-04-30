---
title: "faithfulnessと正解性の違い"
description: "RAG評価で混同されやすいfaithfulness、groundedness、正解性、factualityを、参照先と失敗モードの違いから整理する。"
aliases:
  - "faithfulnessと正解性"
  - "groundednessとfactuality"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "コンテキストに忠実でも世界知識として誤り、または正しいがコンテキストにない回答という違いをどう評価で切り分けるか。"
source_policy: "RAGAS公式ドキュメント、RAG/RAG評価の原論文、factuality評価論文、AWS/Microsoft/Googleの公式日本語・英語ドキュメントを優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# faithfulnessと正解性の違い

## このノートの問い

RAGの回答評価でいう `faithfulness`、`groundedness`、`answer correctness`、`factuality` は、どれも「嘘をついていないか」を扱うように見える。しかし実際には、回答を何に照らして判定するかが違う。このノートでは、コンテキストに忠実でも世界知識として誤るケース、世界知識として正しいが与えられたコンテキストにはないケースを整理し、RAGAS、groundedness評価、factuality評価論文の読み分けをまとめる。

## 先に要点

- `faithfulness` は「回答中の主張が、取得されたコンテキストから支持・推論できるか」を見る。RAGASの定義では、回答を主張に分解し、コンテキストで支持される主張数を総主張数で割る[1]。
- `answer correctness` は「回答が参照正解・ground truth とどれだけ一致するか」を見る。RAGASの Answer Correctness は、回答と ground truth の factual similarity と semantic similarity を組み合わせる[2]。
- `groundedness` は実務ツールでは faithfulness に近く、Microsoft Foundry では「コンテキスト外の内容を含まない」という precision 側、AWS Bedrock では「取得テキストに関してハルシネーションを避ける度合い」として説明される[8][9]。
- `factuality` は「信頼できる知識源・外部事実に対する正しさ」を扱うことが多い。FActScoreは長文生成を atomic facts に分け、信頼できる知識源で支持される割合として factual precision を測る[5]。
- したがって、RAG評価では最低でも「コンテキスト支持」と「参照正解・世界知識への一致」を別列にする。片方だけを高くしても、もう片方の失敗は隠れる。

## 背景

RAGは、検索で得た文書をLLMに渡して回答させることで、モデル内部知識だけに頼る生成よりハルシネーションを減らす狙いがある。Ragas論文も、RAG評価では「検索が関連コンテキストを取れているか」「LLMがそのコンテキストを忠実に使えているか」「生成自体の品質はどうか」という複数次元を分ける必要があると述べている[3]。

混乱は、評価名が似ていることから起きる。たとえば「この回答は正しいか」と聞くと、評価者は次のどれかを暗黙に選んでしまう。

1. 与えたコンテキストだけから言えるか。
2. 人間が用意した参照正解と一致するか。
3. 世界知識・公式情報・信頼できる外部知識源に照らして正しいか。
4. ユーザーの質問に直接答えているか。

この4つは重なるが同一ではない。特にRAGでは、検索結果そのものが古い、誤っている、偏っている、または足りないことがあるため、「コンテキストに忠実」と「事実として正しい」は分離して測る必要がある。

## 基本概念

### Faithfulness / Groundedness

Faithfulness は、回答の各主張が取得コンテキストにより支持されるかを測る。RAGAS公式ドキュメントは、回答を個別主張へ分解し、各主張が retrieved context から推論できるかを確認し、次の比率でスコア化する[1]。

$$
\mathrm{Faithfulness} =
\frac{\text{コンテキストで支持される回答内主張数}}{\text{回答内主張数}}
$$

Microsoft FoundryのRAG evaluatorsは、Groundednessを「生成応答がコンテキストに合っており、外部の内容を作らないか」を測る precision 側の指標として説明している[9]。AWS Bedrockも retrieve-and-generate 評価で、Faithfulnessを「取得したテキストに関してレスポンスがハルシネーションをどの程度防ぐか」としている[8]。Google Cloudの日本語ドキュメントでは、グラウンディングを「モデルの出力を検証可能な情報源に紐付ける仕組み」と説明し、出力が特定データに結びつくことでねつ造が起こりにくくなるとしている[10]。

### Answer Correctness / 正解性

Answer Correctness は、回答が ground truth や reference answer と一致しているかを測る。RAGASの Answer Correctness は、生成回答と ground truth を比較し、factual similarity と semantic similarity を重み付きで組み合わせる[2]。AWS BedrockのRAG評価でも、Correctnessは「質問への回答の正確性」を測る指標として、Faithfulnessとは別に列挙されている[8]。

ここでいう正解性は、コンテキストの出典とは独立しうる。参照正解が「2026年時点の公式仕様」であるなら、取得コンテキストが古くても、参照正解に合うかどうかで評価される。

### Factuality / Factual Consistency

Factuality は文献によって範囲が揺れるが、生成文が信頼できる知識源または入力文書に対して事実的に正しいかを問う。TRUEは factual consistency metrics を複数データセットで再評価し、NLI系と質問生成・回答系の手法が強く補完的であると報告している[6]。FActScoreは、長文生成に混在する支持済み・未支持の情報を扱うため、文を atomic facts に分解し、信頼できる知識源で支持される割合を測る[5]。

RAGの文脈では、`factuality` が「取得コンテキストへの整合性」を指す場合と、「外部世界への正しさ」を指す場合がある。評価仕様では、どの知識源を factuality の基準にするかを明記する必要がある。

## 主要論点

### 1. 4象限で見ると混同が減る

| 回答タイプ | コンテキスト支持 | 世界知識・参照正解 | 典型例 | 評価上の扱い |
|---|---:|---:|---|---|
| A. 忠実で正しい | 高い | 高い | 取得文書にも公式事実にも合う | 理想 |
| B. 忠実だが誤り | 高い | 低い | 古い社内FAQに忠実に、廃止済み価格を答える | faithfulnessは高いがcorrectness/factualityは低い |
| C. 正しいが非忠実 | 低い | 高い | モデルの事前知識や外部検索で正答するが、提示コンテキストにない | correctnessは高いがfaithfulness/groundednessは低い |
| D. 非忠実で誤り | 低い | 低い | コンテキストにも公式事実にもない作り話 | 両方低い |

この表のBとCが、ユーザーの問いの中心である。RAGアプリではBは「検索・知識ベースの鮮度や品質」の問題、Cは「回答生成がコンテキスト外へ逸脱した」問題として扱うべきで、改善先が違う。

### 2. Faithfulnessは「コンテキストが正しい」ことを保証しない

Faithfulnessの分母は回答内主張、分子はコンテキストで支持される主張である[1]。そのため、コンテキスト自体が誤っていれば、誤情報に忠実な回答が高得点になる。これはRAG評価の仕様上の欠陥というより、評価対象を「生成器が与えられた証拠を逸脱したか」に限定しているためである。

例:

- コンテキスト: 「製品Xの返金期間は90日です」。
- 現実の公式規約: 「製品Xの返金期間は30日です」。
- 回答: 「製品Xは購入から90日以内なら返金できます」。

この回答は faithfulness / groundedness では高く、正解性 / factuality では低い。改善はプロンプトではなく、検索対象文書の更新、文書バージョン管理、公式ソース優先順位付けに向かう。

### 3. Correctnessは「コンテキストに基づいた回答」かを保証しない

Answer Correctnessは ground truth と回答の一致を見る[2]。したがって、コンテキストに含まれない情報をモデルが偶然・事前知識で正しく答えても高得点になりうる。RAGで出典付き回答や監査可能性が必要な場合、correctnessだけでは不十分である。

例:

- コンテキスト: 「マリー・キュリーは1867年11月7日に生まれた」。
- 質問: 「マリー・キュリーはどこで生まれたか」。
- 回答: 「ワルシャワです」。

世界知識としては正しいが、上のコンテキストだけからは場所を支持できない。Microsoftの説明に従えば、Groundednessは「グラウンドコンテキスト外の内容を含まない」ことを重視するため、この回答は groundedness で減点される[9]。

### 4. Attributionでは「引用が正しい」と「本当に引用に依拠した」はさらに違う

2024年の "Correctness is not Faithfulness in RAG Attributions" は、引用文書が主張を支持しているという citation correctness だけでは不十分で、モデルが本当に引用文書に依拠したかという citation faithfulness も見る必要があると整理している[7]。同論文は、モデルが既存知識で答えた後にそれらしい引用を付ける post-rationalization を問題にしている[7]。

これは通常のRAG評価にも関係する。回答が正しく、引用も支持しているように見えても、生成過程で文書を使っていないなら、文書差し替え・コンテキスト汚染・根拠提示の信頼性を検証しにくい。

### 5. 実務では「precision側」と「recall側」を分ける

Groundedness / Faithfulness は、回答に含まれる余計な未支持主張を罰するため、応答アラインメントの precision 側に近い。Microsoft Foundryは Groundednessを precision 側、Response Completenessを ground truth から重要情報を見逃さない recall 側として説明している[9]。AWS Bedrockも、Correctness、Completeness、Faithfulness、Citation precision、Citation coverageを別メトリクスとして並べている[8]。

RAG評価データセットを作るときは、少なくとも次を別列にする。

| 評価列 | 参照先 | 主に検出する失敗 |
|---|---|---|
| Retrieval relevance / context relevance | query と retrieved context | 検索結果が質問に関係ない |
| Context coverage / recall | ground truth と retrieved context | 必要情報が検索されていない |
| Faithfulness / groundedness | response と retrieved context | コンテキスト外の主張、根拠なし生成 |
| Answer correctness | response と ground truth | 答えが正解と違う |
| Factuality | response と信頼できる外部知識源 | 参照正解にない広い事実誤り |
| Citation precision / coverage | claim、citation、source passage | 引用の誤付与、引用不足 |

## 信頼できるソースの読み方

このテーマでは、指標名の定義がツールごとにずれるため、論文と公式ドキュメントを分けて読む。

- RAGAS公式ドキュメントは、実装上の入力列とスコア式を確認する一次資料として使う。Faithfulnessは `response` と `retrieved context`、Answer Correctnessは `answer/response` と `ground truth/reference` の関係として読む[1][2]。
- Ragas論文とARES論文は、RAG評価を retrieval、context、answer generation の複数軸に分ける設計思想を見る資料として使う[3][4]。
- FActScoreとTRUEは、RAGに限らない factuality / factual consistency 評価の背景として使う。とくに atomic facts、NLI、QA-based evaluation の違いを理解するのに向く[5][6]。
- AWS、Microsoft、Googleの公式ドキュメントは、実務ツールが指標をどう分けているかを見る資料として使う。ただしクラウド文書の日本語版は機械翻訳の可能性があるため、重要な文言は英語版またはAPI仕様も確認する[8][9][10]。

## 日本語ソースで確認した点

日本語で確認できる信頼ソースとして、AWS Bedrock、Microsoft Foundry、Google Cloud Vertex AI の公式日本語ドキュメントを確認した。

- AWS Bedrock日本語ドキュメントでは、retrieve-and-generate RAG評価の組み込みメトリクスとして、正確性、完全性、有用性、論理的一貫性、忠実度、引用適合率、引用カバレッジなどが別々に列挙されている。正確性は質問への回答の正確性、忠実度は取得テキストに関するハルシネーション抑制として分けられている[8]。
- Microsoft Foundry日本語ドキュメントでは、Groundednessが「コンテキスト外の内容を含まない」precision側、Response Completenessが ground truth と比べて重要情報を見逃さない recall側として説明されている[9]。
- Google Cloud日本語ドキュメントでは、グラウンディングはモデル出力を検証可能な情報源に紐付ける仕組みで、ねつ造を起こりにくくするものとして説明されている[10]。

日本語の査読論文や国内標準で、この用語差をRAG評価に限定して体系化した資料は今回の範囲では見つけにくかった。そのため、用語定義は英語の原論文・公式ドキュメントを主軸にし、日本語公式ドキュメントは実務用語の確認に使うのが妥当である。

## 限界と未解決問題

- LLM-as-a-judgeで faithfulness や correctness を判定する場合、評価者モデル自体が誤判定する。ARESはこの問題に対し、合成データで軽量 judge を調整し、少量の人手注釈と prediction-powered inference を組み合わせる設計を提案している[4]。
- 「世界知識として正しい」の基準は、分野によって大きく違う。医療、法律、金融、製品仕様、社内規程では、参照すべき公式ソースと有効日を明示しないと factuality 評価が不安定になる。
- RAGのコンテキストが複数文書で矛盾する場合、faithfulness は「どの文書に忠実か」を区別しにくい。文書優先順位、発行日、公式性、引用単位の評価が必要になる。
- Citation correctness と citation faithfulness の区別はまだ実務ツールに十分入っていない。正しい引用を後付けしただけの回答をどう検出するかは、今後の重要な論点である[7]。

## 次に学ぶべき概念

- context precision
- context recall / context coverage
- answer relevance / response relevance
- response completeness
- factual consistency
- atomic facts
- NLI-based evaluation
- QA-based factuality evaluation
- citation precision / citation coverage
- attribution faithfulness
- post-rationalization
- LLM-as-a-judge calibration
- prediction-powered inference

## 関連ノート

- [[faithfulness指標の読み方]]
- [[generation failureの分類]]
- [[retrieval failureの分類]]
- [[unsupported claimの検出]]
- [[LlamaIndexのRAG評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に、faithfulness / groundedness / correctness / factuality の用語整理として本ノートを追加する候補。
- MOCの「grounding と faithfulness」項目の下に、未作成候補として「groundedness評価」「answer correctness」「factuality評価」「citation faithfulness」を並べる候補。
- MOCファイルは並列作業の衝突を避けるため、この作業では直接編集しない。

## 参考文献

[1] Ragas. "Faithfulness." Ragas documentation. https://docs.ragas.io/en/v0.3.3/concepts/metrics/available_metrics/faithfulness/

[2] Ragas. "Answer Correctness." Ragas documentation. https://docs.ragas.io/en/v0.1.21/concepts/metrics/answer_correctness.html

[3] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217, 2023; revised 2025. https://doi.org/10.48550/arXiv.2309.15217

[4] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." arXiv:2311.09476, 2023; NAACL 2024. https://doi.org/10.48550/arXiv.2311.09476

[5] Sewon Min, Kalpesh Krishna, Xinxi Lyu, Mike Lewis, Wen-tau Yih, Pang Wei Koh, Mohit Iyyer, Luke Zettlemoyer, Hannaneh Hajishirzi. "FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation." arXiv:2305.14251, 2023; EMNLP 2023. https://doi.org/10.48550/arXiv.2305.14251

[6] Or Honovich, Roee Aharoni, Jonathan Herzig, Hagai Taitelbaum, Doron Kukliansy, Vered Cohen, Thomas Scialom, Idan Szpektor, Avinatan Hassidim, Yossi Matias. "TRUE: Re-evaluating Factual Consistency Evaluation." NAACL 2022. https://doi.org/10.18653/v1/2022.naacl-main.287

[7] Jonas Wallat, Maria Heuss, Maarten de Rijke, Avishek Anand. "Correctness is not Faithfulness in RAG Attributions." arXiv:2412.18004, 2024. https://doi.org/10.48550/arXiv.2412.18004

[8] Amazon Web Services. "メトリクスを使用して RAG システムのパフォーマンスを把握する." Amazon Bedrock User Guide. https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html

[9] Microsoft. "生成 AI の Retrieval-Augmented 生成 (RAG) エバリュエーター." Microsoft Foundry documentation. https://learn.microsoft.com/ja-jp/azure/ai-foundry/concepts/evaluation-evaluators/rag-evaluators

[10] Google Cloud. "Grounding API." Generative AI on Vertex AI documentation. https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/grounding?hl=ja

## 更新ログ

- 2026-04-30: 初版作成。RAGAS、Ragas論文、ARES、FActScore、TRUE、RAG attribution論文、AWS/Microsoft/Google公式ドキュメントをもとに、faithfulnessと正解性の違いを整理。
