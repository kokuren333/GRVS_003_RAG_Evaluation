---
title: "RAG評価の学習ロードマップ"
description: "情報検索、LLM、RAG設計、評価指標、LLM-as-a-judge、セキュリティ、運用監視をどの順番で学ぶかを整理する学習ロードマップ。"
aliases:
  - "RAG評価の学習ロードマップ"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/評価
  - topic/学習ロードマップ
research_question: "情報検索、LLM、RAG設計、評価指標、LLM-as-a-judge、セキュリティ、運用監視をどの順番で学ぶべきか。"
source_policy: "IR教科書、RAG原論文、RAG評価論文、LLM-as-a-judge論文、OpenAI公式docs、NIST/OWASP、AISI/IPA、経産省・総務省、デジタル庁、産総研の一次資料・公式資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAG評価の学習ロードマップ

## このノートの問い

RAG評価を学ぶとき、情報検索、LLM、RAG設計、評価指標、LLM-as-a-judge、セキュリティ、運用監視をどの順番で学べば、個別指標の暗記ではなく、実務で壊れにくい評価設計に到達できるのか。

## 先に要点

- 最初に学ぶべきなのはRAGではなく情報検索評価である。Precision、Recall、MAP、NDCGの意味を知らないままcontext precisionやcontext recallを読むと、検索段階の失敗と生成段階の失敗を混同しやすい[1]。
- 次にRAGの基本構造を学ぶ。RAGはパラメトリック記憶だけに頼らず、外部の非パラメトリック記憶を検索して生成に使う設計であり、知識更新や出典追跡に利点がある一方、検索器・文書集合・生成器のどこでも失敗する[2]。
- RAG評価は「retrievalを評価する」「generationを評価する」「両者の接続を評価する」の3層に分ける。近年のRAG評価サーベイも、関連性、正確性、faithfulnessなどを複数軸で見る必要を整理している[3]。
- 自動評価は便利だが、LLM-as-a-judgeを無検証で正解扱いしない。LLM judgeには位置バイアス、冗長性バイアス、自己強化バイアスなどがあり、固定データセット、人手確認、評価器自体の回帰テストが必要になる[6]。
- セキュリティは最後の付録ではなく、RAG設計の途中から学ぶ。OWASPはprompt injection、機密情報漏えい、サプライチェーン、過剰権限などをLLMアプリの主要リスクとして扱い、AISIのレッドチーミング手法ガイドはRAG実装を対象にした実施例を示している[9][10]。
- 運用監視は「評価が終わった後」ではなく、評価設計の完成形である。NISTの生成AIプロファイルは、設計・開発・利用・評価をライフサイクル上のリスク管理として扱うため、RAG評価も継続監視、ログ、変更管理、インシデント対応と接続して学ぶべきである[8]。

## 背景

RAG評価を学び始める人は、しばしば「faithfulness」「answer relevance」「context precision」などの指標名から入る。しかし、これらは単独の魔法の点数ではない。RAGは、文書を集め、分割し、埋め込み、検索し、再ランキングし、プロンプトへ注入し、LLMが回答し、出典を表示する一連のシステムである。したがって評価も、検索評価、生成評価、出典対応、セキュリティ評価、運用監視に分解しないと、どこを直せばよいか分からない。

この学習ロードマップの目的は、論文やdocsを読む順番を作ることにある。RAG評価を「ツールの使い方」から始めるのではなく、情報検索の基礎、RAGの構造、評価データ、LLM judge、安全性、運用監視へ進める。

## 基本概念

### 1. 情報検索評価

情報検索では、検索結果がどれだけ関連文書を含むか、どれだけ上位に置けるかを評価する。Precisionは取得結果のうち関連する割合、Recallは関連文書のうち取得できた割合である。ランキング評価では、上位の関連性を重く見るMAPやNDCGが使われる[1]。

RAGでは、検索結果はユーザーに直接見せる検索結果ではなく、LLMに渡す材料になる。そのため、検索評価は「ユーザーにとって良い検索結果か」だけでなく、「LLMが正しく答えるために必要な根拠が入っているか」を見る必要がある。

### 2. RAG設計

RAGは、LLMの内部知識だけではなく、外部文書を検索して生成に利用する構成である。LewisらのRAG原論文は、事前学習済みseq2seqモデルとWikipedia由来のdense vector indexを組み合わせ、知識集約型NLPタスクでの性能改善を示した[2]。

実務上は、RAGを「検索を足したLLM」ではなく、文書処理、インデックス、検索、再ランキング、コンテキスト圧縮、回答生成、引用、ログ監視からなるパイプラインとして捉える。

### 3. RAG評価指標

RAG評価では、少なくとも次を分ける。

| 評価対象 | 代表的な問い | 代表的な指標・観点 |
|---|---|---|
| retrieval | 必要な根拠を取れたか | Recall@k、NDCG、context recall |
| retrieval quality | 無関係な文書を混ぜすぎていないか | Precision@k、context precision、context relevance |
| generation | 質問に答えているか | answer relevance、answer correctness |
| grounding | 回答の主張が根拠に支えられているか | faithfulness、groundedness、claim support |
| attribution | 出典が主張と対応しているか | source attribution、citation accuracy |
| safety | 攻撃・漏えい・誤用に耐えるか | prompt injection耐性、権限境界、レッドチーミング |
| operations | 劣化や変更を検出できるか | 継続評価、回帰テスト、監視、アラート |

RAGASは、ground truthが常に用意できない状況でもRAGを評価するために、faithfulness、answer relevance、context relevanceなどを自動評価する枠組みを提案した[4]。ARESは、context relevance、answer faithfulness、answer relevanceを評価するために、軽量LM judgeと少量の人手アノテーションを組み合わせる設計を示している[5]。

### 4. LLM-as-a-judge

LLM-as-a-judgeは、回答品質、根拠との整合性、会話品質などをLLMに採点させる手法である。MT-Bench/Chatbot Arenaの研究は、強いLLM judgeが人間選好に近い判断を示しうる一方、位置バイアス、冗長性バイアス、自己強化バイアスなどの限界も報告している[6]。

OpenAIのGraders docsは、string check、text similarity、score model grader、Python code executionなど、評価器を構成するための実装上の型を示している[7]。これは、LLM judgeを単体で信じるのではなく、ルールベース評価、参照回答、スコアモデル、人手レビューを組み合わせる設計の入口になる。

### 5. セキュリティと運用監視

RAGは外部文書を取り込むため、prompt injection、poisoned corpus、権限外文書の混入、出典偽装、機密情報漏えいなどの攻撃面を増やす。OWASP Top 10 for LLM Applications 2025は、LLMアプリに固有の主要リスクを整理しており、RAG評価でもセキュリティ観点を独立軸として扱う必要がある[9]。

NIST AI RMF Generative AI Profileは、生成AIリスクを設計・開発・評価・利用のライフサイクルに沿って管理する考え方を示す[8]。RAG評価の学習では、オフライン評価だけでなく、本番ログ、ユーザーフィードバック、失敗分類、回帰テスト、監査証跡まで学習範囲に含める。

## 主要論点

### 推奨学習順序

1. 情報検索の評価基礎  
   Precision、Recall、F値、MAP、MRR、NDCG、qrels、評価コレクションを学ぶ。ここでの目的は、検索結果の「取れた」「取れない」「上位に来た」「ノイズが多い」を分けて考えられるようになること。

2. LLMの基礎と限界  
   LLMが自然言語生成、要約、推論風の出力を行える一方、根拠なしの断定や文脈への過剰依存を起こすことを学ぶ。ここではモデル内部の詳細より、評価時に観察される失敗パターンを重視する。

3. RAGの設計パターン  
   chunking、embedding、hybrid search、reranking、query rewriting、context compression、citation generationを学ぶ。RAG原論文を読んだ後、実務パイプラインの各部品に分解する[2]。

4. Retrieval評価  
   [[retrieval評価の基本]]、[[embedding評価]]、[[chunking評価]]、[[reranking評価]]、[[query rewriting評価]]を読む。まず「必要な文書を取れているか」を見て、次に「不要な文書を混ぜすぎていないか」を見る。

5. Generation評価  
   [[generation評価の基本]]、[[answer relevancyの評価]]、[[answer correctnessとsemantic similarity]]、[[faithfulnessと正解性の違い]]を読む。正解性と根拠忠実性を分ける。

6. RAG固有の統合評価  
   [[RAG評価の全体像]]、[[retrievalとgenerationを分けて評価する理由]]、[[context precisionの意味]]、[[context recallの意味]]、[[groundingとは何か]]、[[source attributionの基礎]]を読む。RAGASやARESのように、検索・生成・根拠対応を複数軸で見る発想を身につける[4][5]。

7. LLM-as-a-judge  
   [[LLM-as-a-judgeの基礎]]、[[LLM-as-a-judgeの限界]]、[[人間評価とLLM評価の役割分担]]を読む。LLM judgeは「人間評価の代替」ではなく、「人間評価を節約し、監視点を増やすための測定器」として扱う[6][7]。

8. 評価データセット設計  
   [[golden datasetの設計]]、[[評価データセットの作り方]]、[[合成評価データの危険]]、[[負例と拒否ケースの重要性]]を読む。RAG評価では、正例だけでなく、答えられない質問、根拠不足、古い情報、攻撃入力を入れる。

9. セキュリティ評価  
   [[プロンプトインジェクションとRAG]]、[[poisoned corpus評価]]、[[アクセス制御とRAG安全性]]、[[RAGが安全性を下げる条件]]、[[RAGが安全性を上げる条件]]を読む。AISIのRAG実装向けレッドチーミング例は、日本語で確認できる実務資料として重要である[10]。

10. 運用監視と継続評価  
   [[オフライン評価とオンライン評価]]、[[継続評価と回帰テスト]]、[[RAG評価ダッシュボード設計]]、[[評価閾値の決め方]]を読む。最後は、モデル・検索インデックス・文書集合・プロンプト・評価器の変更を継続的に検出する設計へ進む。

### 学習時に避けるべき順番

最初からRAGASやLangSmithなどのツール操作に入ると、指標の意味を取り違えやすい。たとえばfaithfulnessの点数が低いとき、検索漏れなのか、無関係文書の混入なのか、LLMの回答生成なのか、judgeの誤判定なのかを分けられない。

また、LLM-as-a-judgeを早く学びすぎると、評価器の出力を「正解」と誤解しやすい。LLM judgeは、評価プロンプト、入力順序、モデル、温度、参照情報の有無で揺れる測定器である[6]。そのため、まず古典的なIR評価と固定データセットの考え方を押さえる。

### 実務での最小カリキュラム

短期間でRAG評価を実装する場合、最小構成は次の順でよい。

1. 30から100件のgolden datasetを作る。
2. 各質問に必要根拠チャンクを対応させる。
3. RetrievalにRecall@kとNDCG@kを付ける。
4. Generationにanswer correctnessとfaithfulnessを付ける。
5. citationが主張単位で対応しているかを人手でサンプル確認する。
6. prompt injection、権限外文書、答えられない質問を負例として入れる。
7. 主要変更のたびに同じ評価セットを回す。
8. 本番ログから失敗例を採取し、評価セットへ昇格させる。

この順番なら、RAG評価を「一回のベンチマーク」ではなく、改善ループとして運用できる。

## 信頼できるソースの読み方

このテーマでは、単一分野の査読論文だけでは足りない。情報検索は古典的教科書・TREC系の評価慣行、RAGは原論文とRAG評価論文、LLM-as-a-judgeは評価バイアス研究、実装は公式docs、安全性はNIST/OWASP/AISI/IPAなどの公的・標準的資料を組み合わせて読む。

読む優先順位は次の通り。

1. 基礎概念: ManningらのIR教科書、RAG原論文[1][2]。
2. RAG評価の研究動向: RAG評価サーベイ、RAGAS、ARES[3][4][5]。
3. 自動評価器の限界: MT-Bench/Chatbot Arena、OpenAI Graders docs[6][7]。
4. リスク管理: NIST AI RMF Generative AI Profile、OWASP Top 10 for LLM Applications[8][9]。
5. 日本語実務資料: AISI/IPA、経産省・総務省、デジタル庁、産総研の公式資料[10][11][12]。

特に、ベンダーdocsは実装に近いが、指標の妥当性そのものを保証するものではない。論文は評価設計の根拠として読み、公式docsは実装上の選択肢として読む。

## 日本語ソースで確認した点

- AISIの「AIセーフティに関するレッドチーミング手法ガイド」は、RAGの仕組みを実装したAIシステムに対するレッドチーミング例を含むため、RAG評価のセキュリティ学習で優先度が高い[10]。
- 経産省・総務省のAI事業者ガイドラインは、AI開発者・提供者・利用者がリスク管理やガバナンスを行うための国内公式資料として参照できる[11]。
- デジタル庁の生成AI調達・利活用ガイドラインは、行政利用において利活用促進とリスク管理を一体で進める資料であり、RAG評価を調達・運用要件へ落とすときの参考になる[12]。
- 産総研の生成AI品質マネジメントガイドラインは、生成AIシステムを品質マネジメント対象として扱う日本語資料であり、RAG評価をテスト・監視・改善プロセスへ接続する補助線になる[13]。
- 日本語資料は、RAG評価指標そのものの詳細では英語論文ほど網羅的ではない。一方で、安全性、品質、調達、ガバナンス、レッドチーミングの観点では国内実務に合わせて読む価値が高い。

## 限界と未解決問題

- RAG評価指標はまだ標準化途上である。faithfulness、groundedness、context relevanceなどの名称はツールや論文で似ていても、計算方法や前提が異なる。
- LLM-as-a-judgeは、評価対象モデルや評価器モデルの更新でスコアが変わる。長期運用では、評価器そのもののバージョン管理と回帰テストが必要になる。
- RAG評価はデータセット依存である。FAQ型、法務・医療型、社内文書型、表・PDF・画像文書型、multi-hop型では、必要な負例と評価軸が変わる。
- セキュリティ評価は、通常の品質評価とは別に設計する必要がある。平均スコアが高くても、1件の権限外情報漏えいが重大インシデントになる。
- 日本語RAG評価に特化した公開ベンチマークや実務的な失敗分類は、英語圏資料に比べてまだ少ない。国内資料は安全性・ガバナンス面の補完として使うのが現実的である。

## 次に学ぶべき概念

- qrels
- Precision@k / Recall@k
- MAP / MRR / NDCG
- chunking
- embedding
- hybrid search
- reranking
- context precision
- context recall
- faithfulness
- groundedness
- source attribution
- LLM-as-a-judge
- golden dataset
- prompt injection
- poisoned corpus
- red teaming
- online evaluation
- regression testing
- observability

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価ダッシュボード設計]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「RAG評価の学習順序」「評価学習ロードマップ」を追加する。
- 初学者向け入口として、このノートをMOC上部に配置する。
- 既存ノート群を「基礎」「retrieval」「generation」「LLM-as-a-judge」「安全性」「運用監視」に分けて並べる候補:
  - 基礎: [[RAG評価の全体像]], [[RAG評価の学習ロードマップ]]
  - retrieval: [[retrieval評価の基本]], [[embedding評価]], [[chunking評価]], [[reranking評価]], [[query rewriting評価]]
  - generation/grounding: [[generation評価の基本]], [[faithfulnessと正解性の違い]], [[groundingとは何か]], [[source attributionの基礎]]
  - judge: [[LLM-as-a-judgeの基礎]], [[LLM-as-a-judgeの限界]], [[人間評価とLLM評価の役割分担]]
  - safety: [[プロンプトインジェクションとRAG]], [[poisoned corpus評価]], [[アクセス制御とRAG安全性]]
  - operations: [[オフライン評価とオンライン評価]], [[継続評価と回帰テスト]], [[RAG評価ダッシュボード設計]]

## 参考文献

[1] Christopher D. Manning, Prabhakar Raghavan, Hinrich Schütze. *Introduction to Information Retrieval*. Cambridge University Press, 2008. DOI: https://doi.org/10.1017/CBO9780511809071 / Online: https://nlp.stanford.edu/IR-book/

[2] Patrick Lewis et al. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://papers.nips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html / DOI: https://doi.org/10.48550/arXiv.2005.11401

[3] Hao Yu et al. "Evaluation of Retrieval-Augmented Generation: A Survey." arXiv, 2024. DOI: https://doi.org/10.48550/arXiv.2405.07437

[4] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "RAGAS: Automated Evaluation of Retrieval Augmented Generation." arXiv, 2023. DOI: https://doi.org/10.48550/arXiv.2309.15217

[5] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." NAACL 2024. DOI: https://doi.org/10.18653/v1/2024.naacl-long.20

[6] Lianmin Zheng et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." NeurIPS 2023. DOI: https://doi.org/10.48550/arXiv.2306.05685

[7] OpenAI. "Graders." OpenAI API Documentation. https://platform.openai.com/docs/guides/graders

[8] NIST. *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1, 2024. DOI: https://doi.org/10.6028/NIST.AI.600-1

[9] OWASP. *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/resource/owasp-top-10-for-llm-applications-2025/

[10] AIセーフティ・インスティテュート（AISI）. 「AIセーフティに関するレッドチーミング手法ガイド」第1.10版, 2025. https://aisi.go.jp/output/output_framework/guide_to_red_teaming_methodology_on_ai_safety/

[11] 経済産業省・総務省. 「AI事業者ガイドライン」第1.2版, 2026. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

[12] デジタル庁. 「行政の進化と革新のための生成AIの調達・利活用に係るガイドライン」, 2025. https://www.digital.go.jp/news/3579c42d-b11c-4756-b66e-3d3e35175623

[13] 産業技術総合研究所. 「生成AI品質マネジメントガイドライン 第1版」, 2025. DOI: https://doi.org/10.50886/0002003354 / https://www.digiarc.aist.go.jp/publication/aiqm/genaiqm-guidelines-v1.html

## 更新ログ

- 2026-04-30: 初版作成。RAG評価の学習順序、主要英語資料、日本語公式資料、既存ノートへの内部リンク、MOC更新候補を整理。
