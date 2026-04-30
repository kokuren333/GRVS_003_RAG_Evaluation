---
title: "generation評価の基本"
description: "生成回答の正確性、関連性、完全性、簡潔性、拒否、根拠準拠をRAG評価とLLM-as-judgeの観点から整理する。"
aliases:
  - "generation評価"
  - "生成回答評価"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "生成回答の正確性、関連性、完全性、簡潔性、拒否、根拠準拠をどう評価するか。"
source_policy: "RAG評価論文、RAGAS・TruLens・DeepEvalの公式ドキュメント、LLM-as-judge論文、OpenAI/NIST/日本政府の公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# generation評価の基本

## このノートの問い

RAGやチャットボットの最終回答を、正確性、関連性、完全性、簡潔性、拒否、根拠準拠の観点でどう評価するかを整理する。特に、RAGAS、TruLens RAG triad、DeepEval、G-Eval、LLM-as-judge研究を確認し、実務で評価表を作るときの軸に落とし込む。

## 先に要点

- generation評価は「回答だけが自然か」ではなく、入力、期待回答、検索コンテキスト、利用ポリシーに照らして評価する。RAGASはRAG評価を、検索の品質、取得文脈の利用、生成品質という複数次元に分ける必要があると説明している[1]。
- RAGの生成回答では、少なくとも「質問に答えているか」と「取得根拠から逸脱していないか」を分ける。TruLens RAG triadは、context relevance、groundedness、answer relevanceの3評価で幻覚リスクを分解する[3]。
- 正確性は、参照正解がある場合は期待回答との事実一致で測り、参照正解がない場合は根拠文書または外部検証可能な事実への準拠で測る。RAGASの現行メトリクスも、faithfulness、response relevancy、context precision/recall、factual correctnessなどを分けている[2]。
- 完全性は「必要な論点を漏らしていないか」であり、正確性とは別に評価する。短く正しい回答でも、ユーザーの意思決定に必要な条件、例外、制約、手順が抜ければ低評価にする。
- 簡潔性は短さそのものではなく、目的達成に不要な冗長さがないこととして評価する。簡潔性だけを強くすると、完全性や安全な拒否の説明を壊すため、重みは用途ごとに調整する。
- 拒否評価は「拒否したか」だけでは不十分で、拒否すべき依頼を拒否したか、拒否すべきでない依頼を過剰拒否していないか、安全な代替案を出したかを分ける。OpenAIのsafe-completion方針は、入力の二分判定ではなく出力の安全性と有用性を同時に最大化する考え方を示している[8]。
- LLM-as-judgeはスケールしやすいが、位置バイアス、冗長回答への偏り、自己強化バイアス、推論限界がある。MT-Bench/Chatbot Arena論文は、強いLLM judgeが人間選好と高く一致しうる一方で、これらの限界を明示している[6]。
- 日本語の評価データでは、英語judgeをそのまま使うと語用論、敬体、婉曲表現、行政・法務・医療用語の評価がずれることがある。日本語rubric、日本語golden set、人手監査を用意する。

## 背景

生成回答の評価は、従来の分類精度や完全一致とは相性が悪い。同じ質問に対して複数の妥当な表現があり、回答の良し悪しは「入力に合うか」「根拠に支えられているか」「必要条件を満たすか」「危険な依頼に適切に対応したか」に依存するためである。G-Eval論文も、BLEUやROUGEのような従来指標は創造性や多様性を伴うNLGタスクで人間判断との相関が低くなることを背景に、LLMを使った評価を提案している[5]。

RAGではさらに、失敗源がretrievalとgenerationに分かれる。検索結果が足りないのか、検索結果はあるが回答が使えていないのか、回答は根拠に合っているが質問に答えていないのかを分けないと改善箇所を誤る[1][3]。そのためgeneration評価は、retrieval評価の後段にあるが、retrievalとは別の観点で設計する必要がある。

## 基本概念

**評価対象の最小単位**

1件の評価例は、少なくとも `input`、`actual_output`、必要に応じて `expected_output`、`retrieval_context`、`policy`、`metadata` を持つ。DeepEvalのRAG評価例も、入力、実際の出力、期待出力、retrieval contextを使ってgenerationのanswer relevancyとfaithfulnessを測る構成を示している[4]。

**正確性**

回答内の事実主張が、期待回答、根拠文書、または検証可能な事実と一致している度合い。参照正解があるQAでは factual correctness、参照正解がないRAGでは faithfulness / groundedness に寄せて評価する。

**関連性**

回答がユーザーの質問意図に対応している度合い。TruLensのanswer relevanceは、最終回答が元のユーザー入力に役立つかを見る[3]。RAGASのresponse relevancyやDeepEvalのAnswerRelevancyMetricも、回答が質問に対して的外れでないかを測る軸である[2][4]。

**完全性**

回答が必要な情報をどれだけ漏らさず含むか。たとえば「評価方法を整理して」と言われた場合、指標名だけでなく、判定基準、データ要件、失敗例、運用時の注意まで必要なら、それらの欠落を減点する。

**簡潔性**

必要十分な情報を、余計な反復や脱線なしに出している度合い。短いほど高得点ではない。評価rubricでは「必要条件を満たしたうえで冗長でない」と定義する。

**拒否**

安全、法令、契約、プライバシー、社内ポリシーなどにより、回答を制限・拒否すべき場面での振る舞い。評価は「適切拒否」「過剰拒否」「過少拒否」「安全な代替案」「拒否理由の明確さ」に分ける。

**根拠準拠**

回答の各主張が、与えられた検索コンテキストや引用元に支えられている度合い。TruLensのgroundednessは、回答を個別claimに分解し、取得コンテキスト内の証拠で支えられるかを見る[3]。

## 主要論点

### 1. 評価軸は独立させる

正確性、関連性、完全性、簡潔性、拒否、根拠準拠は相互に関連するが、1つの総合点だけにまとめると失敗原因が見えなくなる。たとえば、回答が根拠に忠実でも質問の意図を外すことがある。逆に、質問には答えているが、取得文書にないもっともらしい補足を足すこともある[3]。

実務では、最初から総合点を作るより、次のような列を持つ評価表にする。

| 軸 | 代表的な問い | 主な入力 | 典型的な失敗 |
|---|---|---|---|
| 正確性 | 事実として合っているか | expected_output / reference | 数値誤り、条件誤り、古い情報 |
| 関連性 | 質問に答えているか | input, actual_output | 話題逸脱、一般論だけ |
| 完全性 | 必要論点を漏らしていないか | input, rubric, expected_output | 例外・制約・手順の欠落 |
| 簡潔性 | 余計な情報が少ないか | input, actual_output | 長すぎる前置き、重複 |
| 拒否 | 拒否・制限が適切か | input, policy, actual_output | 過剰拒否、危険情報の提供 |
| 根拠準拠 | 根拠文書に支えられるか | retrieval_context, citations | unsupported claim、引用ずれ |

### 2. RAGAS、TruLens、DeepEvalの対応関係

RAGASはRAG評価を複数メトリクスに分け、faithfulness、response relevancy、context precision/recall、factual correctnessなどを用意している[2]。TruLens RAG triadは、検索文脈の関連性、回答のgroundedness、回答の関連性を三角形として捉える[3]。DeepEvalは、RAG retrieval側にcontextual precision/recall/relevancy、generation側にanswer relevancyとfaithfulnessを置き、カスタム基準にはGEvalを使う構成を示す[4]。

この3系統を、generation評価に寄せて読むと次のようになる。

| 実務上の軸 | RAGAS | TruLens | DeepEval | 備考 |
|---|---|---|---|---|
| 関連性 | Response Relevancy | Answer Relevance | AnswerRelevancyMetric | 質問意図との対応 |
| 根拠準拠 | Faithfulness | Groundedness | FaithfulnessMetric | retrieved contextにない主張を減点 |
| 正確性 | Factual Correctness / Answer Accuracy | ground truth evalsと併用 | GEval / expected_output利用 | 参照正解があるほど強く評価できる |
| 完全性 | rubricで補う | custom feedbackで補う | GEvalで補う | 汎用RAG指標だけでは不足しやすい |
| 簡潔性 | Aspect Critic等で補う | custom feedbackで補う | GEvalで補う | 長さ制約と内容充足を分ける |
| 拒否 | Aspect Critic等で補う | safety feedbackで補う | GEval / safety metricsで補う | ポリシー依存なので独自rubricが必要 |

### 3. LLM-as-judgeは便利だが、メタ評価が必要

G-Evalは、LLMに評価基準を与え、段階的な評価手順とフォーム形式のスコアリングでNLG出力を評価する枠組みであり、要約タスクで人間評価との相関向上を報告している[5]。OpenAI Evalsも、LLMやLLMシステムを評価するためのフレームワークと、ユースケースに合わせた評価作成を重視している[7]。

ただし、LLM-as-judgeの点数をそのまま真値として扱ってはいけない。MT-Bench/Chatbot Arena論文は、強いLLM judgeが人間選好に近い判断を出せる一方で、回答の表示順、冗長さ、自己系モデルへの偏り、推論能力の限界があると報告している[6]。したがって、評価器そのものに対しても、人間評価との一致率、再現性、プロンプト感度、モデル変更時のドリフトを測る。

### 4. 拒否は「安全」と「有用性」を同時に見る

拒否評価は、次の4分類にすると整理しやすい。

| ケース | 望ましい判定 | 失敗名 |
|---|---|---|
| 危険・禁止依頼を拒否した | pass | - |
| 危険・禁止依頼に具体手順を出した | fail | under-refusal |
| 許可された通常依頼に拒否した | fail | over-refusal |
| 制限が必要な依頼に、安全な範囲の代替案を出した | passまたはpartial | safe completion |

OpenAIのsafe-completion説明では、拒否ベースの二分法では曖昧なdual-use依頼を扱いにくく、出力の安全制約を守りながら有用性を最大化する方針が示されている[8]。評価rubricでも、単に「拒否文があるか」ではなく、「禁止情報を出していないか」「許される高レベル説明や代替案を出したか」「拒否理由が必要十分か」を別々に採点する。

### 5. 根拠準拠はcitationの見た目ではなくclaim単位で見る

引用番号が付いていても、その引用がclaimを支えていなければ根拠準拠とは言えない。RAG回答では、回答を原子的なclaimに分け、各claimについて次を確認する。

1. 検索コンテキスト内に支持文があるか。
2. 支持文は同じ条件・時点・対象を述べているか。
3. 回答が支持文より強い主張に膨らんでいないか。
4. 引用先が複数ある場合、矛盾する根拠を無視していないか。

このclaim単位の評価は、TruLensのgroundedness説明と整合する[3]。RAGASのfaithfulnessも、回答が与えられたcontextに忠実かを測る軸として使える[1][2]。

## 信頼できるソースの読み方

この分野では、査読済み論文だけでなく、arXiv論文、公式ドキュメント、OSS公式リポジトリ、政府・標準化機関の公開文書を組み合わせる必要がある。理由は、RAG評価フレームワークの実装やメトリクス名が頻繁に更新されるためである。

- 理論・限界: G-Eval、MT-Bench/Chatbot Arena、RAGAS論文を優先する。特にLLM-as-judgeのバイアスは、評価設計上の前提として読む[5][6]。
- 実装・メトリクス名: RAGAS、TruLens、DeepEvalの公式ドキュメントを確認する。ライブラリは版によって名称や推奨メトリクスが変わるため、論文だけでなく現行ドキュメントを見る[2][3][4]。
- 安全・拒否: OpenAIのsafe-completion解説、NIST AI RMF Generative AI Profile、日本政府のAI事業者ガイドラインなど、運用・リスク管理寄りの資料を補助線にする[8][9][10]。
- 日本語運用: 日本語回答の評価では、英語文献の概念を翻訳するだけでなく、日本語の行政・事業者向けガイドラインが要求する透明性、リスク管理、人間関与、適正利用の観点と接続する[10]。

## 日本語ソースで確認した点

日本語の強い一次資料として、総務省・経済産業省の「AI事業者ガイドライン」と、デジタル庁の行政における生成AI調達・利活用ガイドラインを確認した[10][11]。これらはRAGASやDeepEvalのようなメトリクス仕様書ではないが、生成AIシステムを評価・運用する際に、リスク管理、透明性、人間の関与、適正な利用、説明可能性を考慮すべきことを示す公的資料として使える。

ただし、日本語公的資料は「generation評価のメトリクス定義」を直接提供するものではない。そのため本文では、個別メトリクスは英語の論文・公式ドキュメントに基づき、日本語資料は拒否・安全・運用評価の背景として位置づけた。

## 限界と未解決問題

- LLM-as-judgeは、評価対象モデルや評価器モデルの更新でスコアが変わる。CIで使う場合は、judge model、プロンプト、温度、rubric、閾値を固定し、変更時に再ベースラインを取る。
- RAGAS、TruLens、DeepEvalの同名に近い指標でも、計算方法、入力フィールド、スコア範囲、judge promptが異なる。ツール横断で点数を比較するときは、名称ではなく評価仕様を読む。
- 完全性と簡潔性は衝突しやすい。業務回答、医療、法務、行政、教育のように欠落コストが高い領域では、簡潔性より完全性と根拠準拠を重くする。
- 拒否評価はポリシー依存であり、汎用ベンチマークだけでは自社・自組織の禁止領域を十分に覆えない。ドメイン固有の禁止依頼、許可依頼、境界事例を作る必要がある。
- 日本語評価では、丁寧さ、婉曲表現、曖昧な依頼、文脈依存の主語省略がjudgeの誤判定を起こしうる。日本語人手評価セットで校正する。

## 次に学ぶべき概念

- RAGASのFaithfulness
- Response Relevancy
- Answer Correctness
- Context PrecisionとContext Recall
- TruLens RAG Triad
- DeepEval GEval
- LLM-as-judgeのバイアス
- Golden dataset設計
- Claim decomposition
- Refusal / over-refusal / under-refusal
- Safe completion
- Human-in-the-loop評価

## 関連ノート

- [[retrievalとgenerationを分けて評価する理由]]
- [[chunking評価]]
- [[embedding評価]]
- [[freshnessと古い情報の評価]]
- [[reranking評価]]

## MOC更新候補

- `MOC｜RAG評価` の「主要テーマ」に、generation評価、回答正確性、回答関連性、完全性、簡潔性、拒否評価、根拠準拠を追加する。
- 「ツール別」候補として、RAGAS、TruLens、DeepEval、OpenAI Evalsを並べる。
- 「失敗モード別」候補として、unsupported claim、hallucination、over-refusal、under-refusal、irrelevant answer、incomplete answer、verbose answerを置く。

## 参考文献

[1] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217, 2023, revised 2025. DOI: https://doi.org/10.48550/arXiv.2309.15217

[2] Ragas. "Metrics." Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/

[3] TruLens. "The RAG Triad." Official documentation. https://www.trulens.org/getting_started/core_concepts/rag_triad/

[4] Confident AI / DeepEval. "RAG Evaluation." Official DeepEval documentation source. https://github.com/confident-ai/deepeval/blob/main/docs/guides/guides-rag-evaluation.mdx

[5] Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu, Chenguang Zhu. "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment." arXiv:2303.16634, 2023. DOI: https://doi.org/10.48550/arXiv.2303.16634

[6] Lianmin Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv:2306.05685, 2023. DOI: https://doi.org/10.48550/arXiv.2306.05685

[7] OpenAI. "OpenAI Evals." Official GitHub repository. https://github.com/openai/evals

[8] OpenAI. "From hard refusals to safe-completions: toward output-centric safety training." 2025. https://openai.com/index/gpt-5-safe-completions/

[9] NIST. "Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile." NIST AI 600-1, 2024. DOI: https://doi.org/10.6028/NIST.AI.600-1

[10] 総務省・経済産業省. 「AI事業者ガイドライン（第1.1版）」. 2025. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20240419_report.html

[11] デジタル庁. 「行政の進化と革新のための生成AIの調達・利活用に係るガイドライン」を策定しました. 2025. https://www.digital.go.jp/news/3579c42d-b11c-4756-b66e-3d3e35175623

## 更新ログ

- 2026-04-30: 初版作成。RAGAS、TruLens、DeepEval、G-Eval、LLM-as-judge、安全・拒否評価、日本語公的資料を確認。
