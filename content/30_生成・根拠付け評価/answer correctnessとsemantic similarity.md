---
title: "answer correctnessとsemantic similarity"
description: "参照回答と生成回答を比較するanswer correctnessとsemantic similarityの使い所、限界、RAG評価での位置づけを整理する。"
aliases:
  - "Answer CorrectnessとSemantic Similarity"
  - "回答正確性と意味類似度"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG評価
  - topic/LLM評価
research_question: "参照回答と生成回答を比較するanswer correctness、semantic similarityは、RAG評価でどこまで使えて、どこから危ないのか。"
source_policy: "RAGAS公式docs、RAGAS論文、BERTScore/BLEURT/G-Eval/LLM-as-a-judge研究、Microsoft/AWS/Googleの日本語公式評価ドキュメントを優先して確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# answer correctnessとsemantic similarity

## このノートの問い

参照回答（ground truth / reference）と生成回答（response）を比較する評価指標として、RAGASの `answer correctness` と `semantic similarity` をどう使い分けるべきか。特に、RAG評価で「答えが正しいか」を見るときに便利な場面と、これだけでは検出できない失敗を整理する。

## 先に要点

- `semantic similarity` は、参照回答と生成回答の意味的な近さを見る指標であり、RAGAS現行docsでは埋め込みとcosine similarityで0から1のスコアを出す自然言語比較メトリックとして説明されている[2]。
- `answer correctness` は、参照回答に対する生成回答の正確さを、事実単位の一致（TP/FP/FNにもとづくF1）とsemantic similarityの加重平均として扱う[1]。
- 参照回答が信頼でき、質問ごとに期待される回答範囲が比較的狭いFAQ、社内規程QA、試験問題型QAでは、answer correctnessは回帰テストやモデル比較に使いやすい[1][8]。
- semantic similarityは言い換えに強い一方、欠落、余計な断定、数値・固有名詞の取り違え、根拠外の正しい一般知識を十分に罰しないことがある。したがって「正しさ」そのものではなく「参照回答に近いか」の補助指標として読むべきである[2][4][5]。
- RAGでは、最終回答が参照回答と似ていても、取得文書に忠実とは限らない。answer correctness / semantic similarityは、faithfulness、context precision/recall、retrieval評価、人手レビューと組み合わせる必要がある[3][9]。
- LLM-as-a-judge型評価は高速で説明も得やすいが、位置バイアス、冗長回答への偏り、推論能力の限界などが報告されているため、スコアを絶対真理として扱わず、サンプル監査と校正を行う[6][7]。

## 背景

RAG評価では「検索がうまくいったか」と「生成回答がよいか」を分けて見る必要がある。既存ノートの [[retrievalとgenerationを分けて評価する理由]] で整理したように、最終回答だけを見ても、失敗原因が検索側か生成側かは分からない。

そのうえで、ユーザーが最終的に受け取るのは回答文である。したがって、参照回答が用意できるタスクでは、生成回答が期待回答とどれくらい合うかを測る評価が必要になる。RAGASのanswer correctnessとsemantic similarityは、この「参照回答との比較」を自動化するための代表的な指標である[1][2]。

## 基本概念

**semantic similarity**  
RAGASのSemantic Similarityは、生成回答と参照回答の意味的類似度を0から1で評価する。現行docsでは、参照回答と生成回答を同じ埋め込みモデルでベクトル化し、cosine similarityを計算する流れとして説明されている[2]。これは、単語一致ではなく意味の近さを見たい場合に使う。

**answer correctness**  
RAGASのAnswer Correctnessは、参照回答と生成回答を比べて正確さを測る。RAGAS公式docsでは、semantic similarityとfactual similarityを組み合わせ、factual similarityでは生成回答と参照回答の事実・文をTP、FP、FNに分類し、F1に相当するスコアを使う[1]。RAGASの過去のリファレンスでは、factualityとsemantic similarityのデフォルト重みが `[0.75, 0.25]` とされていた版もあるため、実装バージョンごとの重み設定は確認する必要がある[1]。

RAGAS docsに出てくる事実F1は概ね次の形で理解できる[1]。

$$
\text{F1} = \frac{|\text{TP}|}{|\text{TP}| + 0.5 \times (|\text{FP}| + |\text{FN}|)}
$$

**参照回答依存の評価**  
answer correctnessもsemantic similarityも、基本的には参照回答がある評価である。参照回答が狭すぎる、古い、複数の正解を許容していない、または業務上の拒否条件を含んでいない場合、評価結果もその弱さを引き継ぐ。

## 主要論点

### 1. semantic similarityは「言い換えに強い近さ」を見る

BLEUやROUGEのようなn-gram重複指標は、表現が違うだけで低く出やすい。BERTScoreは、候補文と参照文のトークンを文脈埋め込みで対応づけることで、人間評価との相関や言い換えへの頑健性を改善しようとした[4]。BLEURTも、BERTを基礎に人間評価へ近づける学習済み評価指標として提案され、少量・偏った学習データや分布外条件での一般化を課題として扱った[5]。

RAGASのsemantic similarityは、こうした「表層一致より意味一致を見る」系譜にある。ただし、RAGAS現行docsの説明では文全体の埋め込み同士のcosine similarityであり、細かな事実単位の過不足を直接検査するものではない[2]。

### 2. answer correctnessはsemantic similarityだけでは足りない問題を補う

「マリー・キュリーはワルシャワ生まれ」と「マリー・キュリーはパリ生まれ」は、文脈や語彙が近いため、単純な意味類似ではある程度近く見える可能性がある。しかし、QA評価では都市名の違いは致命的な誤りである。answer correctnessは、参照回答と生成回答の事実をTP/FP/FNとして扱い、余計な誤主張（FP）と欠落（FN）を罰することで、semantic similarity単独より「正誤」に近づける[1]。

ただし、事実分解やTP/FP/FN分類にLLMを使う場合、そのLLM judgeの誤判定が評価に入る。G-EvalのようなLLM評価研究は、LLMを評価器として使う有効性を示す一方、LLM生成文を好む可能性などのバイアスも指摘している[6]。

### 3. RAGでは「正しい回答」と「根拠に忠実な回答」は別である

answer correctnessが高い回答でも、取得されたcontextにその根拠がない場合がある。たとえば、生成モデルが事前知識で正解を答えた場合、参照回答との一致は高くても、RAGとしては「検索結果を根拠に答えた」とは言えない。この問題は [[RAGが安全性を上げる条件]] とも関係する。

RAGAS論文は、RAGシステム評価には、関連した文脈を取得する能力、LLMがその文脈を忠実に使う能力、生成品質など複数次元があると整理している[3]。したがって、answer correctness / semantic similarityは「最終回答と参照回答の一致」を見る指標であり、faithfulness、context precision、context recall、引用妥当性を置き換えるものではない[3]。

### 4. 使い所は「狭い期待回答を持つ回帰テスト」

answer correctnessが特に使いやすいのは、質問と参照回答のペアを作れるユースケースである。例として、社内FAQ、製品仕様QA、手順書QA、法務・規程の定型質問、RAGパイプライン変更時の回帰テストがある。Microsoft Foundryの日本語docsも、生成テキストとground truthを比較するテキスト類似性評価を、semantic similarity型のLLM judge指標とF1/BLEU/ROUGEなどの重複指標に分けて説明している[8]。

逆に、オープンエンドな相談、複数の正解がある企画案、長い統合レポート、創作的な回答では、参照回答に似ていないことが必ずしも悪いとは限らない。この場合は、rubric、観点別採点、人手レビュー、タスク固有の合否条件を併用する。Google Cloudの日本語docsでも、生成AI評価では適応型ルーブリック、静的ルーブリック、計算ベース指標、カスタム関数を使い分ける整理が示されている[10]。

### 5. LLM-as-a-judgeは便利だが、校正なしでは危ない

LLM-as-a-judge研究では、強いLLM judgeが人間選好にかなり近い判定を示す可能性がある一方、位置バイアス、冗長性バイアス、自己強化バイアス、推論限界が報告されている[7]。AWS Bedrockの日本語docsも、判定モデルを使う評価では2つ目のLLMがレスポンスにスコアと説明を与える、と説明しており、これは便利な自動評価手段である[9]。

しかし、RAGの品質保証で使うなら、評価器モデル、プロンプト、温度、言語、ドメインごとの差を固定し、人手ラベル付きサンプルで相関と失敗例を確認する必要がある。特に日本語回答では、英語中心の埋め込みモデルやjudge promptをそのまま使うと、敬体、曖昧な省略、表記揺れ、和英混在の固有名詞で評価がぶれることがある。

## 信頼できるソースの読み方

- RAGASのメトリック定義は、まず公式docsで確認する。RAGASはAPIとメトリック実装がバージョンで変わるため、古いブログ記事より現行docsと使用中バージョンのリファレンスを優先する[1][2]。
- RAG評価全体の位置づけは、RAGAS論文のような査読済み・会議採択論文で確認する。ここでは「回答比較」だけでなく、retrieval、context、faithfulnessを分ける観点が重要である[3]。
- semantic similarityの限界は、BERTScoreやBLEURTのようなテキスト生成評価研究を読む。これらは表層一致の限界を超える試みだが、人間評価との相関がタスクやデータ分布に依存することも示す[4][5]。
- LLM judgeの扱いは、G-EvalやMT-Bench/Chatbot ArenaのようなLLM評価研究を、利点とバイアスの両方から読む[6][7]。
- 実務上の評価設計は、Microsoft、AWS、Googleの公式docsを、ツール仕様というより「評価方法の分類例」として読む[8][9][10]。

## 日本語ソースで確認した点

日本語の一次情報として、Microsoft Foundry、Amazon Bedrock、Google Cloud Vertex AIの日本語公式ドキュメントを確認した。Microsoft Foundryは、ground truthに対するsemantic similarity、F1、BLEU、GLEU、ROUGE、METEORを分け、意味が重要な場合はLLMベースのsimilarity、正確なトークン重複が基準ならアルゴリズム評価器を使うという整理を示している[8]。

AWS Bedrock日本語docsでは、判定モデルを使う評価ジョブとRAG評価が説明され、RAG評価ではクエリ、取得される想定テキスト、レスポンスのground truthを含むデータセットを使って、ナレッジベースが期待通り機能するか評価する流れが示されている[9]。Google Cloud日本語docsでは、適応型ルーブリック、静的ルーブリック、ROUGE/BLEUなどの計算ベース指標、カスタム関数を評価方法として併記しており、単一スコア依存を避ける設計と読める[10]。

日本語資料では、RAGAS固有のanswer correctnessを一次資料レベルで詳細に解説する公式日本語版は見つけにくかった。そのため、RAGAS固有の定義は英語公式docsに戻し、日本語ソースは評価設計・運用上の用語確認に使った。

## 限界と未解決問題

- 参照回答が不完全なら、answer correctnessも不完全な正解に最適化される。
- semantic similarityは、言い換えに強い反面、数値、否定、固有名詞、条件節、時点差の誤りを十分に罰しないことがある。
- answer correctnessの事実分解は、judge LLMの能力、プロンプト、言語、ドメインに依存する。
- RAGでは、参照回答に合っていても取得contextに根拠がない回答がありうる。
- 逆に、参照回答より新しい正しい情報をRAGが取得した場合、古い参照回答との不一致で低く評価されることがある。
- 長文回答では、部分的に正しいが重要条件を欠く回答が平均スコアで埋もれることがある。
- 日本語では、表記揺れ、敬語、省略、同義語、翻訳語の差が埋め込み・judge双方に影響する。

## 次に学ぶべき概念

- factual correctness
- faithfulness / groundedness
- context precision
- context recall
- answer relevancy / response relevancy
- LLM-as-a-judge calibration
- rubric-based evaluation
- golden dataset / evaluation dataset design
- qrels
- BERTScore
- BLEURT
- G-Eval
- threshold tuning
- abstention / refusal evaluation

## 関連ノート

- [[answer relevancyの評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「answer correctness と semantic similarity」を追加する候補。
- 「生成回答の参照回答比較」または「回答品質メトリック」の小見出しを作り、本ノートを追加する候補。
- 既存の「LLM-as-a-judge の妥当性と限界」テーマの下に、answer correctnessをLLM judge依存の実務指標として関連づける候補。

## 参考文献

[1] Ragas. "Answer correctness." Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/answer_correctness/

[2] Ragas. "Semantic Similarity." Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/semantic_similarity/

[3] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. (2024). "RAGAs: Automated Evaluation of Retrieval Augmented Generation." Proceedings of EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[4] Tianyi Zhang, Varsha Kishore, Felix Wu, Kilian Q. Weinberger, Yoav Artzi. (2020). "BERTScore: Evaluating Text Generation with BERT." ICLR 2020 / arXiv. DOI: https://doi.org/10.48550/arXiv.1904.09675

[5] Thibault Sellam, Dipanjan Das, Ankur Parikh. (2020). "BLEURT: Learning Robust Metrics for Text Generation." ACL 2020. DOI: https://doi.org/10.18653/v1/2020.acl-main.704

[6] Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu, Chenguang Zhu. (2023). "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment." arXiv. DOI: https://doi.org/10.48550/arXiv.2303.16634

[7] Lianmin Zheng et al. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv. DOI: https://doi.org/10.48550/arXiv.2306.05685

[8] Microsoft Learn. "生成 AI のテキスト類似性エバリュエーター." Microsoft Foundry. Official URL: https://learn.microsoft.com/ja-jp/azure/foundry/concepts/evaluation-evaluators/textual-similarity-evaluators

[9] Amazon Web Services. "Amazon Bedrock リソースのパフォーマンスを評価する." Official URL: https://docs.aws.amazon.com/ja_jp/bedrock/latest/userguide/evaluation.html

[10] Google Cloud. "Gen AI Evaluation Service の概要." Vertex AI documentation. Official URL: https://cloud.google.com/vertex-ai/generative-ai/docs/models/evaluation-overview?hl=ja

## 更新ログ

- 2026-04-30: 初版作成。RAGAS公式docs、RAGAS論文、BERTScore、BLEURT、G-Eval、LLM-as-a-judge研究、日本語公式クラウドdocsを確認し、answer correctnessとsemantic similarityの使い所と限界を整理した。
