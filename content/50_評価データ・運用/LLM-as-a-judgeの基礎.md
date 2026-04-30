---
title: "LLM-as-a-judgeの基礎"
description: "LLMを評価者として使う仕組み、rubric、pairwise評価、scalar scoring、根拠抽出、MT-Bench、G-Eval、RAGAS、DeepEvalの位置づけを整理する。"
aliases:
  - "LLM-as-a-judge"
  - "LLM as a judge"
  - "LLM評価者"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "LLMを評価者として使うとき、rubric、pairwise評価、scalar scoring、根拠抽出をどう設計し、どこに限界があるのか。"
source_policy: "MT-Bench、G-Eval、RAGASの原論文と、Ragas/DeepEval公式ドキュメントを一次資料として優先し、LLM-as-a-Judgeのサーベイとバイアス研究で限界を補った。日本語資料は国内実装事例・解説として補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# LLM-as-a-judgeの基礎

## このノートの問い

LLM-as-a-judgeは、LLMやRAGアプリケーションの出力を、別のLLMに採点・比較・分類させる評価手法である。単純な文字一致やBLEU/ROUGEでは扱いにくい、役に立つか、文脈に忠実か、根拠があるか、会話として自然か、といった意味ベースの品質を評価しやすい一方で、採点器であるLLM自身のバイアス、再現性、rubricの曖昧さ、人間評価とのズレを持ち込む[1][2][6]。

このノートでは、LLM-as-a-judgeの基本構成を、rubric、pairwise評価、scalar scoring、根拠抽出の4点から整理する。あわせて、MT-Bench、G-Eval、RAGAS、DeepEvalがどの部分を具体化しているのかを見る。

## 先に要点

- LLM-as-a-judgeは「評価対象」「評価基準」「評価形式」「出力形式」を固定し、LLMに評価結果を返させる仕組みである。評価形式は大きく、1つの出力を点数化するscalar scoring、複数出力を比較するpairwise/listwise、条件に合うかを判定する分類に分けられる[5][6]。
- rubricは、評価者LLMに「何を良いとみなすか」を伝える仕様である。良いrubricは、観点、スコア段階、減点条件、参照すべき入力、根拠の扱いを明示する。
- MT-Benchは、複数ターンの質問セットとLLM judgeにより、チャットモデルの応答を評価する代表例である。強いLLM judgeは人間選好と高い一致を示した一方、位置バイアス、長さバイアス、自己強化バイアスなどの限界も報告された[1]。
- G-Evalは、CoT風の評価手順とform-fillingを使って自然言語生成を採点する枠組みであり、summarizationなどで人間評価との相関を高めたが、LLM生成文を好むバイアスも指摘している[2]。
- RAGAS/RagasはRAG評価を、faithfulness、answer/response relevancy、context precision、context recallなどに分ける。特にfaithfulnessでは回答内のclaimを抽出し、retrieved contextで支持される比率として見る[3][4]。
- DeepEvalは、GEval、DAGMetric、QAG型の組み込み指標、ArenaGEvalを提供し、単一出力の採点とpairwise比較の両方を実装しやすくしている[5]。
- LLM-as-a-judgeの結果は「真の正解」ではなく、評価プロンプト、judgeモデル、入力順序、候補の長さ、採点温度、参照情報の有無に依存する測定値である。重要用途では人手ラベル、固定データセット、モデル間比較、再採点、理由ログで校正する必要がある[1][6][7]。

## 背景

LLMアプリケーションの出力は、正解文字列が1つに決まりにくい。RAGであれば、同じ質問に対して複数の妥当な表現がありうるし、回答が正しいだけでなく、検索文脈に基づいているか、必要な根拠を引用しているか、余計な推測を混ぜていないかも重要になる。したがって、完全一致や単純な類似度だけでは品質を測りきれない。

この問題に対して、LLM-as-a-judgeは、自然言語の評価基準をLLMに読ませ、評価対象の回答を採点させる。MT-Benchでは、GPT-4のような強いjudgeが人間選好に近い判断を示すことが報告され、LLM-as-a-judgeが大規模なチャットモデル比較に使える可能性が示された[1]。G-Evalでは、評価手順を明示し、フォームにスコアを埋めさせることで、自然言語生成の自動評価を人間評価に近づける設計が示された[2]。

RAG評価では、RAGASが、検索器と生成器を分けて、retrievalが必要な文脈を取れているか、generationが文脈に忠実か、回答が質問に合っているかを別々に測る枠組みを示した[3]。このvault内の文脈では、[[RAG評価の全体像]]、[[retrieval評価の基本]]、[[generation評価の基本]]、[[faithfulness指標の読み方]]、[[source attributionの基礎]]と合わせて読むと位置づけが見えやすい。

## 基本概念

### 評価対象

評価対象は、通常、`input`、`actual_output`、`expected_output`、`retrieval_context`、`reference`、会話履歴、ツール呼び出しログなどで構成される。DeepEvalは、単一出力の評価では`LLMTestCase`、比較評価では`ArenaTestCase`のように、judgeに見せるフィールドを明示する設計をとる[5]。

RAGでは、少なくとも次の組み合わせを区別する。

| 観点 | judgeに見せる主な情報 | 見たいもの |
|---|---|---|
| answer relevancy | 質問、回答 | 回答が質問の意図に答えているか |
| faithfulness | 回答、retrieved context | 回答内の主張が文脈に支持されるか |
| context precision | 質問、参照回答または判断基準、retrieved context | 関連文書が上位に来ているか |
| context recall | 参照回答、retrieved context | 必要な情報を取り逃していないか |
| source attribution | 回答、引用、根拠文書 | 主張と出典が対応しているか |

### rubric

rubricは、評価の物差しである。単に「良い回答か採点せよ」と書くと、judgeは自分の暗黙基準で判断してしまう。実務では、次の要素を明示する。

- 評価観点: 正確性、網羅性、忠実性、簡潔性、安全性、形式遵守など。
- 入力範囲: 質問だけを見るのか、参照回答を見るのか、retrieved contextを見るのか。
- スコア段階: 0/1、1-5、0.0-1.0など。
- 段階ごとの基準: 5点、3点、1点が何を意味するか。
- 減点条件: 根拠なしの断定、質問逸脱、不要な情報、矛盾、形式違反など。
- 出力形式: JSON、score/reason、winner/reason、claimごとの判定など。

rubricは人間評価者向けの採点表と同じく、曖昧さを減らす道具である。ただし、LLM judgeはrubricを完全に機械的に実行するわけではないため、rubricの改訂時には同じ評価データを再実行してスコア分布の変化を見る必要がある[6][7]。

### scalar scoring

scalar scoringは、1つの出力に対して数値スコアを付ける形式である。例として、1-5点の有用性、0-1のfaithfulness、0-100の総合品質などがある。G-Evalは、評価手順を生成し、フォーム形式でスコアを出させることで、自然言語生成タスクを点数化する[2]。DeepEvalのGEvalや多くの組み込み指標も、単一出力にスコアと理由を返す[5]。

scalar scoringの利点は、回帰テスト、時系列監視、閾値判定に使いやすいことである。弱点は、スコアの絶対値がjudgeモデル・rubric・温度・参照情報に依存しやすいことである。したがって「0.82だから安全」と読むより、「同じ評価器で前版より改善した」「閾値以下のケースを人間確認に回す」と読む方が実務的である。

### pairwise評価

pairwise評価は、同じ入力に対して2つの候補回答A/Bを提示し、どちらが良いかをjudgeに選ばせる形式である。MT-Bench/Chatbot Arena系のモデル比較では、候補間の相対選好を集める設計が中心になる[1]。DeepEvalでは、複数候補の比較にArenaGEvalを使う案内があり、プロンプト版やモデル版の比較に向く[5]。

pairwiseは、絶対点より人間選好に近い判断を得やすい場合がある。ただし、候補A/Bの提示順で結果が変わる位置バイアスがあるため、順序を入れ替えて再評価し、A勝ち/B勝ち/引き分けの安定性を見る必要がある[1][7]。

### 根拠抽出

根拠抽出は、judgeが「なぜそう採点したか」を明示する工程である。RAG評価では特に重要で、回答をclaimに分解し、各claimがretrieved contextのどこで支持されるかを見る。Ragasのfaithfulnessは、回答内のclaimのうち、retrieved contextで支持されるclaimの比率として整理できる[4]。

$$
\text{Faithfulness} =
\frac{\text{retrieved contextで支持される回答内claim数}}
{\text{回答内claim総数}}
$$

この形にすると、低スコアの原因が「回答が質問に答えていない」のか、「回答はよいが根拠文書にない」のか、「必要な文書が検索されていない」のかを分けやすい。関連して、[[unsupported claimの検出]]、[[groundingとは何か]]、[[hallucinationのRAG評価]]も参照できる。

## 主要論点

### 1. MT-BenchはLLM judgeの有用性とバイアスを同時に示した

MT-Benchは、複数ターンの質問セットを使い、チャットモデルの応答をLLM judgeで評価する代表的なベンチマークである。Zhengらは、強いLLM judgeが人間選好と高い一致を示し、LLM-as-a-judgeがスケーラブルで説明可能な評価手段になりうるとした[1]。

ただし同じ研究は、位置バイアス、冗長な回答を好むverbosity bias、自分自身や同系統モデルを好む自己強化バイアス、推論能力の限界も検討している[1]。したがって、MT-Benchの教訓は「LLM judgeは使える」だけでなく、「使うならバイアス対策を評価設計に含める」である。

実務上の対策は、候補順序の入れ替え、同一rubricでの複数回採点、judgeモデルの固定、理由ログの保存、人間評価とのサンプル照合である。

### 2. G-Evalはrubricを評価手順へ落とす方法を示した

G-Evalは、LLMに評価手順を使わせ、form-filling形式でスコアを出させる評価枠組みである。論文では、要約や対話生成の評価で人間評価との相関を改善したと報告されている[2]。

G-Eval型の発想は、rubricを「自然言語の採点基準」から「judgeが実行するステップ」へ変換する点にある。たとえば、RAG回答のfaithfulnessを見るなら、次のように分けられる。

1. 回答から検証可能なclaimを抽出する。
2. 各claimがretrieved contextで支持されるか判定する。
3. 支持されないclaimを列挙する。
4. 支持率と重大度からスコアを決める。

一方、G-Eval論文は、LLM-based evaluatorがLLM生成テキストを好む可能性も指摘している[2]。このため、評価対象とjudgeが同じモデル系列の場合は、自己採点に近い構図になっていないか注意する。

### 3. RAGAS/RagasはRAG評価を部品ごとに分ける

RAGASは、RAGをretrieval moduleとgeneration moduleからなるものと捉え、評価を複数の軸へ分ける。原論文は、ground truth human annotationsなしでRAGの複数側面を評価する枠組みとして、faithfulness、answer relevance、context relevanceなどを扱う[3]。

Ragas公式ドキュメントでは、faithfulnessはresponseがretrieved contextと事実上一貫しているかを見る指標であり、全claimがretrieved contextで支持される場合にfaithfulとみなす[4]。answer/response relevancyは、回答がユーザー入力にどれだけ合っているかを見るが、事実正確性そのものは見ない[4]。context precisionは関連チャンクが上位に置かれているか、context recallは必要情報を取り逃していないかを見る[4]。

この分解は重要である。たとえば、回答が正しそうに見えてもretrieved contextにないならfaithfulnessは低い。逆に、retrieved contextに忠実でも、retrieved context自体が古い・誤っているなら、ユーザーにとっての正しさは保証されない。これは[[faithfulnessと正解性の違い]]の問題である。

### 4. DeepEvalは評価形式の選択肢を整理している

DeepEvalのLLM-as-a-Judgeガイドは、単一出力を評価するGEval/DAGMetric/組み込み指標と、複数候補を比較するArenaGEvalを分けて説明している[5]。GEvalは主観的・カスタムな品質基準に向き、DAGMetricは「JSONでなければ0点」「必須項目がなければ失敗」のような条件分岐を明示したい場合に向く[5]。

RAGでは、標準的なfaithfulness、answer relevancy、contextual relevancy、contextual recallのような組み込み指標を使い、製品固有の観点だけGEvalやDAGMetricで追加するのが現実的である。国内のDeepEval実装事例でも、評価プロンプトを自作するより、フレームワークの指標や出力形式を使うことで評価設計に集中しやすいという実務的な見方が確認できる[8]。

### 5. scalar scoringとpairwiseは目的が違う

scalar scoringは、1件ごとの品質管理に向く。たとえば、faithfulnessが0.6未満なら人間レビューへ回す、answer relevancyが低いケースを回帰テストに追加する、という運用がしやすい。

pairwiseは、モデルAとモデルB、プロンプトAとプロンプトBの相対比較に向く。絶対スコアの校正が難しい場合でも、「どちらの出力がよりrubricに合うか」は比較しやすい。ただし、位置バイアス研究が示すように、pairwise/listwiseでも候補の提示位置が判断に影響するため、A/B順序の反転と集計ルールが必要である[7]。

日本語解説でも、LLM-as-a-Judgeの出力形式はスコアリングとランキングに大別され、pairwise比較はモデルやプロンプト比較に使いやすいと整理されている[9]。ただし、国内記事は実務解説として有用だが、性能主張や数値主張は一次論文・公式docsで確認するのがよい。

### 6. 根拠抽出は「説明」ではなくデバッグ情報として読む

LLM judgeが返すreasonは、人間にとって有用なデバッグ情報になる。どのclaimが支持されないか、どの文脈が足りないか、どのrubric条件に違反したかが分かれば、retriever、prompt、chunking、reranking、citation UIのどこを直すべきか見える。

ただし、reasonもLLM生成物である。採点理由がもっともらしくても、実際の文脈対応が誤っていることはある。重要な失敗例では、judgeのreasonをそのまま信じず、claimと根拠文の対応を人手で確認する。国内のプロンプト改善記事でも、評価を分割し、モデル間比較やプロンプト改善を重ねる必要性が実務上の課題として扱われている[10]。

## 信頼できるソースの読み方

このテーマでは、まず原論文と公式ドキュメントを優先する。MT-Benchは、LLM judgeの人間選好一致とバイアスの両方を確認する一次資料として読む[1]。G-Evalは、rubricを手順化して点数化する発想を確認する資料として読む[2]。RAGAS論文とRagas公式docsは、RAG評価をfaithfulness、answer relevancy、context precision、context recallへ分ける一次資料として読む[3][4]。DeepEval公式docsは、GEval、DAGMetric、QAG型指標、ArenaGEvalの実装上の選択肢を確認する資料として読む[5]。

サーベイ論文は、LLM-as-a-Judgeの分類、信頼性、バイアス、適用領域を俯瞰するために使う[6]。位置バイアス研究は、pairwise/listwise評価を使うときの設計リスクを読むために使う[7]。

日本語資料は、国内の実装文脈、用語の使われ方、ツール導入時のつまずきの確認に役立つ。ただし、国内ブログ記事は一次資料ではないため、指標定義や性能主張は論文・公式docsへ戻って確認する。

## 日本語ソースで確認した点

日本語資料では、DeepEvalを使ったChatbot評価事例、LLM-as-a-Judgeのスコアリング/ランキング整理、評価プロンプト改善の実務課題を確認した[8][9][10]。国内記事では、LLM-as-a-Judgeは人手評価を完全に置き換えるものではなく、評価コメントや理由を得ながら多数ケースを回すための自動評価手段として扱われている。

また、日本語資料では、RAG/Chatbot実装で「評価理由を自然言語で残せる」「評価プロンプトの設計が結果を左右する」「モデルやプロンプトを変えるとスコアが変わる」といった実務上の注意が強調されていた[8][10]。これは、英語圏の論文・公式docsで示されるバイアス、rubric明確化、judge設定固定の必要性と整合する。

## 限界と未解決問題

- judgeモデル依存: 同じrubricでも、GPT系、Claude系、Gemini系、オープンモデルでスコア分布が変わりうる。
- prompt依存: rubricの語尾、順序、例示、減点条件で判定が変わる。
- 位置バイアス: pairwise/listwiseでは、候補の提示順が勝敗に影響しうる[1][7]。
- 長さバイアス: 詳細で長い回答が、簡潔で正確な回答より高く評価される場合がある[1]。
- 自己評価バイアス: 評価対象とjudgeが同じモデル系列だと、文体や癖を好む可能性がある[1][2]。
- 根拠抽出の誤り: judgeがclaim分解や根拠対応を誤ると、faithfulnessやsource attributionのスコアが歪む。
- 正解性との分離: retrieved contextに忠実でも、retrieved context自体が誤っていれば、現実世界の正しさは保証されない。
- 日本語評価の未整備: 日本語RAGでは、文体、敬語、省略、法令・行政文書・社内文書の引用粒度などで英語ベンチマークをそのまま移植しにくい。

## 次に学ぶべき概念

- [[RAG評価の全体像]]
- [[retrieval評価の基本]]
- [[generation評価の基本]]
- [[faithfulness指標の読み方]]
- [[faithfulnessと正解性の違い]]
- [[context precisionの意味]]
- [[context recallの意味]]
- [[answer relevancyの評価]]
- [[source attributionの基礎]]
- [[unsupported claimの検出]]
- Cohen's kappa / Krippendorff's alpha
- Bradley-Terry model
- Elo rating / Arena rating
- calibration dataset
- judge model drift
- inter-rater agreement
- rubric engineering
- claim decomposition
- reference-based evaluation / reference-free evaluation
- human-in-the-loop evaluation

## 関連ノート

- [[LLM-as-a-judgeの限界]]
- [[人間評価とLLM評価の役割分担]]
- [[長文コンテキストLLMとRAG評価]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「LLM-as-a-judgeの基礎」を追加候補。
- 「LLM-as-a-judge の妥当性と限界」の下に、本ノート、今後作成候補「LLM-as-a-judgeのバイアス」「judge modelの校正」を並べる候補。
- 「ツール別」または「評価設計別」の候補として、MT-Bench、G-Eval、RAGAS、DeepEvalを分ける。
- `faithfulness`、`answer relevancy`、`context precision`、`context recall`の既存ノートから、本ノートへの逆リンクを追加候補。

## 参考文献

[1] Zheng, L., Chiang, W.-L., Sheng, Y., et al. (2023). "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023 Datasets and Benchmarks Track. https://doi.org/10.48550/arXiv.2306.05685

[2] Liu, Y., Iter, D., Xu, Y., Wang, S., Xu, R., & Zhu, C. (2023). "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment." arXiv:2303.16634. https://doi.org/10.48550/arXiv.2303.16634

[3] Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2023/2025). "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217. https://doi.org/10.48550/arXiv.2309.15217

[4] Ragas. "Metrics / Faithfulness / Response Relevancy / Context Precision / Context Recall." Ragas official documentation. https://docs.ragas.io/en/stable/concepts/metrics/ ; https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/faithfulness/ ; https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/answer_relevance/ ; https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_precision/ ; https://docs.ragas.io/en/stable/concepts/metrics/available_metrics/context_recall/

[5] Confident AI. "LLM-as-a-Judge Evaluation with DeepEval." DeepEval official documentation. https://deepeval.com/guides/guides-llm-as-a-judge

[6] Gu, J., Jiang, X., Shi, Z., et al. (2024/2025). "A Survey on LLM-as-a-Judge." arXiv:2411.15594. https://doi.org/10.48550/arXiv.2411.15594

[7] Wang, P., Li, L., Chen, L., et al. (2024). "Judging the Judges: A Systematic Study of Position Bias in LLM-as-a-Judge." arXiv:2406.07791. https://doi.org/10.48550/arXiv.2406.07791

[8] Ui, H. (2025). "DeepEvalではじめるChatbot精度の自動評価 - LLM-as-a-Judgeの実践." Zenn. https://zenn.dev/rehabforjapan/articles/deepeval-evaluate-dify

[9] Dentsu Digital Tech Blog. (2025). "LLMアプリケーションの性能評価手法「LLM as a Judge」とは？" note. https://note.com/dd_techblog/n/nd685a8d5f87e

[10] Ueno, A. (2024/2025). "LLMによるLLMの評価（LLM as a judge）の精度改善のためのプロンプトエンジニアリング." Zenn. https://zenn.dev/pharmax/articles/0be099ec150e45

## 更新ログ

- 2026-04-30: 初版作成。MT-Bench、G-Eval、RAGAS/Ragas、DeepEval、LLM-as-a-Judgeサーベイ、位置バイアス研究、日本語実装記事を確認して整理。
