---
title: "多言語RAG評価"
description: "質問と文書の言語が異なるRAGで、cross-lingual retrieval、翻訳誤り、引用整合性、評価者言語差をどう評価するかを整理する。"
aliases:
  - "多言語RAG評価"
  - "multilingual RAG evaluation"
  - "cross-lingual RAG evaluation"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/multilingual
  - topic/evaluation
research_question: "質問と文書の言語が異なる場合の検索漏れ、翻訳誤り、引用整合性、評価者言語差をどう評価するべきか。"
source_policy: "ACL/EMNLP/NeurIPS/arXivのRAG・多言語検索・引用評価研究を中心に、NTCIRなど日本語で確認できる情報検索評価資料と国内AIガイドラインを補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 多言語RAG評価

## このノートの問い

質問の言語と文書の言語が違うRAGでは、単に「答えが正しいか」だけではなく、どの言語で検索したか、どの言語の文書を拾えたか、翻訳や固有名詞表記が壊れていないか、回答中の引用が実際にその主張を支えているか、評価者がどの言語で判定しているかを分けて見る必要がある。このノートでは、cross-lingual retrieval と multilingual RAG の研究をもとに、評価観点を実装・検証しやすい形に整理する。

## 先に要点

- 多言語RAGは、少なくとも「検索」「文書理解・翻訳」「生成言語」「引用整合性」「評価者言語差」の5層に分けて評価する。RAG一般の評価でも retrieval と generation を分けるべきだが、多言語設定では言語変換が追加の失敗源になる[1][2]。
- MIRACLのような多言語IRデータセットは、ネイティブ話者によるクエリ・適合判定を重視しており、機械翻訳だけで作った評価セットでは低リソース言語・表記体系・文化差を見落としやすい[3]。
- mRAG研究では、高品質な多言語retriever/generatorを使っても、ユーザー言語で答えさせるprompt調整、固有名詞の綴りゆれを考慮した評価、非ラテン文字言語でのコードスイッチ検出が必要だと報告されている[4]。
- XRAGは、ユーザー言語と検索結果言語が一致しない設定を明示的に評価し、単なる非英語生成よりも「複数言語の取得情報を推論で統合すること」が難所になると示している[5]。
- 引用付き回答は安全そうに見えるが、ALCEでは最良モデルでも完全な引用サポートを欠く回答が多く、引用番号の有無ではなく「主張単位で根拠文書が支えているか」を見る必要がある[6]。
- 多言語LLM-as-a-judgeは言語間で判定が安定しない。25言語・5タスクの分析では、言語間一致の平均Fleiss' Kappaが約0.3にとどまり、低リソース言語で特に弱いと報告されている[7]。
- 日本語圏ではNTCIRがCLIR/CLQAなどのテストコレクションを提供しており、検索課題と正解判定を分けて扱うIR評価の考え方を多言語RAG評価にも移植できる[8]。

## 背景

英語の質問に英語文書で答えるRAGでは、評価対象は主に「関連文書を取れたか」「文書に忠実に答えたか」「引用が正しいか」に分かれる。多言語RAGではここに、質問翻訳、検索言語選択、文書言語選択、固有名詞表記の正規化、回答言語制御、評価者の言語能力が加わる。

たとえば、日本語質問「台湾の半導体輸出規制の最新状況は？」に対し、英語・中国語・日本語の文書集合を検索する場合を考える。日本語だけで検索すると英語報道や中国語一次資料を落とすかもしれない。英語に翻訳して検索すると「輸出規制」が export controls, trade restrictions, sanctions などに分散する。中国語文書を取れても、生成モデルが地名・機関名を誤訳し、引用が別の段落を指すこともある。さらに、日本語評価者が中国語根拠を読めない場合、引用整合性の人手評価が甘くなる。

したがって、多言語RAG評価は「多言語で答えられるか」ではなく、「言語差がどの段階で品質を落としているか」を切り分ける診断設計として扱う。

## 基本概念

**cross-lingual retrieval**  
質問と言語の異なる文書を検索すること。例: 日本語質問で英語文書を検索する。評価では、翻訳前後のクエリ、検索対象言語、top-k内の正解文書、ランキング順位を保存する。

**multilingual retrieval**  
複数言語の文書集合を同時に検索すること。例: 日本語・英語・中国語の文書を同じRAGに入れる。単一言語のprecision/recallだけでなく、言語別recall、言語別citation share、言語別unsupported claim率を見る。

**response language correctness**  
回答がユーザーの期待言語で書かれているか。XRAGでは、単言語検索設定でも評価モデルが回答言語を維持できない問題が示されている[5]。

**translationese / 翻訳調の偏り**  
機械翻訳文が評価者・検索器・生成器にとって過度に扱いやすくなり、ネイティブ文書や自然な表現より高く評価される偏り。MEMERAGは、翻訳データではなくネイティブ言語の質問と専門アノテータ評価を使う理由を、文化的ニュアンスとエンドユーザー体験の観点から説明している[9]。

**citation support**  
回答中の各主張が、引用された文書・段落に実際に支えられていること。多言語設定では、根拠文書の言語と回答言語が違うため、翻訳後の意味保存も評価対象になる。

## 主要論点

### 1. 検索漏れは「クエリ言語」と「文書言語」の組み合わせで見る

多言語RAGの検索漏れは、単純なRecall@kの低さだけでは説明できない。日本語質問を日本語のまま検索した場合、英語に翻訳した場合、各言語に展開した場合で、漏れる文書が変わる。したがって評価データには、少なくとも次の軸を持たせる。

| 評価軸 | 見る失敗 | 例 |
|---|---|---|
| query language | 翻訳・書き換えで意図が落ちる | 「規制緩和」が deregulation でなく relaxation of restrictions になる |
| document language | 特定言語の根拠だけ落ちる | 日本語記事は取れるが英語公式文書が取れない |
| retrieval mode | 単言語検索、翻訳検索、多言語検索の差 | ja->ja, ja->en, ja->multi |
| rank | 正解文書はあるが下位に沈む | top-50にあるがLLMへ渡すtop-5にない |
| entity/script | 固有名詞・表記体系の不一致 | 习/習、Kishida/岸田、会社名略称 |

MIRACLは18言語の多言語検索データセットで、ネイティブ話者によるクエリと適合判定を集めている[3]。これは、翻訳クエリだけで作った評価では「その言語の利用者が実際にどう尋ねるか」を見落とすことを示している。日本語実務でも、NTCIRのように検索課題と正解判定を分離したテストコレクションを参照し、RAG用にはchunk単位・document単位・claim単位の正解判定を追加するのがよい[8]。

### 2. 翻訳誤りは「検索前」「根拠読解時」「回答生成時」に分ける

翻訳誤りは一箇所で起きるわけではない。検索前のクエリ翻訳で条件が落ちる、文書読解時に否定・数値・時制を読み違える、回答生成時に固有名詞や制度名を自然だが不正確な日本語にしてしまう、という3段階がある。

mRAG研究では、既製の多言語retrieverとgeneratorを使っても、ユーザー言語で答えるためのtask-specific prompt engineeringが必要で、評価指標も固有名詞の綴りゆれを考慮する必要があるとされる[4]。ここから実務上は、完全一致だけでなく、別名・原語併記・正規化辞書を評価ログに持たせるべきだと分かる。

翻訳誤りのレビューでは、次のチェックを分ける。

| 段階 | チェック | 失敗例 |
|---|---|---|
| クエリ翻訳 | 制約・否定・日付・対象範囲が残るか | 「対象外」を落として逆の検索になる |
| 検索結果 | 翻訳語だけでなく原語・略称でも取れるか | WHO, 世界保健機関, OMS |
| 文書読解 | 根拠文の否定・比較・条件を保持するか | 「有意差なし」を「効果あり」と読む |
| 回答生成 | ユーザー言語で自然かつ原語を失わないか | 法令名を勝手に和訳して同定不能にする |
| 評価 | 正解表現の別名を許容するか | Kyiv/Kiev、Türkiye/Turkey |

### 3. 引用整合性は「引用先の言語」まで含めて見る

多言語RAGでは、回答は日本語、根拠は英語・中国語・韓国語という構成がありうる。このとき、引用評価は「引用番号が付いているか」では不十分である。ALCEは、引用付き回答について fluency、correctness、citation quality を分けて評価し、最良モデルでも完全な引用サポートを欠く回答が多いことを示した[6]。

多言語RAGの引用整合性では、次の3つを分ける。

1. **source selection**: 引用された文書が、その主張の根拠として関連しているか。
2. **cross-lingual entailment**: 原文の主張が、回答言語の主張を意味的に含意しているか。
3. **citation granularity**: 文書全体ではなく、段落・chunk・ページ・行など検証可能な粒度で指せているか。

特に危険なのは、検索では正しい文書を取っているが、生成時に別の主張へ引用を流用する失敗である。これは [[source attributionの基礎]] と [[source attributionの失敗パターン]] の問題だが、多言語では評価者が原文を読めないため見逃されやすい。少なくとも高リスク領域では、回答言語への翻訳文だけでなく、原文span、機械翻訳span、回答spanを保存して照合する。

### 4. 多言語LLM-as-a-judgeは言語ごとに校正する

多言語RAGでLLM-as-a-judgeを使う場合、英語で高精度なjudgeをそのまま日本語・中国語・低リソース言語に適用してはいけない。多言語LLM-as-a-judgeの信頼性研究では、5モデル・5タスク・25言語で評価した結果、言語間の判定一致が低く、低リソース言語で特に不安定だと報告されている[7]。

MEMERAGは、RAG評価器を評価するために、ネイティブ言語の質問と専門アノテータによるfaithfulness/relevance判定を用いている[9]。この設計は、評価者言語差を抑えるために重要である。つまり、多言語RAG評価では、judgeの出力をそのまま本番KPIにせず、言語別に人間評価との相関、過大評価率、unsupported claim見逃し率を測る。

評価者言語差を管理する最小セットは次の通り。

| 観点 | 推奨 |
|---|---|
| 人間評価者 | 根拠文書の言語を読める評価者を含める |
| LLM judge | 言語別に固定ベンチで校正する |
| rubric | 「回答言語」「根拠言語」「翻訳の意味保存」を明示する |
| 集計 | 全体平均だけでなく言語別・言語ペア別に出す |
| 監査 | 低リソース言語、非ラテン文字、文化依存質問を別枠でレビューする |

### 5. 文化・制度・地域差は「多言語ノイズ」ではなく評価対象にする

BordIRLinesは、領土紛争のような文化・地政学的に敏感なタスクで、多言語文書を取得することが回答一貫性を高め、地政学的バイアスを下げる場合があると報告している[10]。これは、多言語文書の混入を単なるノイズと見なすべきではないことを示す。

一方で、RAGは取得文書に含まれる偏りも持ち込む。ある言語圏のWikipedia、政府文書、報道だけを根拠にすると、回答はその言語圏の視点へ寄る。したがって、評価セットには「同じ問いに対し、どの言語圏の根拠を使ったかで回答が変わるケース」を含める必要がある。

## 信頼できるソースの読み方

この分野では、次の順でソースを読むとよい。

| ソース種別 | 強い点 | 注意点 |
|---|---|---|
| ACL/EMNLP/NeurIPS論文 | 評価設定、ベンチマーク、失敗類型が明確 | 新しいため追試・実務適用は限定的な場合がある |
| MIRACL/NTCIRのようなIRテストコレクション | 検索課題と適合判定の作り方を確認できる | RAGの生成・引用評価までは直接扱わないことが多い |
| RAG評価フレームワーク論文 | retrieval/generation/faithfulnessを分離する軸が得られる | 多言語対応は別途検証が必要 |
| 公式ガイドライン | 運用・ガバナンス・リスク管理の要求を確認できる | 多言語RAG固有の詳細評価指標は少ない |

RAGCheckerやARESのような一般RAG評価研究は、retrievalとgenerationを分ける根拠として有用である[1][2]。ただし、多言語RAGでは、さらに「どの言語で失敗したか」をログに残さないと、平均スコアだけで英語性能に引っ張られる。

## 日本語ソースで確認した点

日本語で直接「多言語RAG評価」を体系化した強い公的資料は多くない。一方、国立情報学研究所のNTCIRテストコレクションは、CLIRやCLQAを含む検索・質問応答評価資源を提供しており、検索課題、正解判定、質問・解答セットを分けて扱う考え方を確認できる[8]。これは、多言語RAGの検索漏れ評価を設計する際の日本語圏の信頼できる参照点になる。

NTCIR-3の言語横断検索タスク説明では、中国語・韓国語・日本語・英語の文書と検索課題を用いた単言語検索、二言語横断検索、多言語横断検索が整理されている[8]。RAG固有の生成・引用評価ではないが、「質問言語」と「文書言語」を分ける評価設計の先行例として参照できる。

## 限界と未解決問題

- 多言語RAGの評価セットは、英語データを機械翻訳して作ると安価だが、自然な質問、文化的前提、固有名詞表記、低リソース言語の失敗を過小評価しやすい。
- LLM-as-a-judgeは、評価者自身の言語能力・訓練分布・翻訳調への好みを持つため、言語別の校正なしに単一スコアへ集約すると危険である[7][9]。
- 引用整合性のcross-lingual entailmentは、NLI、翻訳品質、引用粒度、文脈依存性が絡むため、自動評価だけではまだ不十分である。
- 多言語文書を多く取得すると、少数派視点を拾える一方で、LLMへ渡すcontextが増え、irrelevant contextや相互矛盾文書による失敗も増える。
- 日本語の公開資料は、IR評価やAIガバナンスの基礎資料としては有用だが、最新の多言語RAGベンチマーク研究は英語論文を中心に追う必要がある。

## 次に学ぶべき概念

- cross-lingual information retrieval
- multilingual dense retrieval
- query translation と document translation
- language-aware reranking
- cross-lingual natural language inference
- citation precision / citation recall
- answer language correctness
- translationese bias
- native-speaker annotation
- Fleiss' Kappa と inter-annotator agreement
- culturally-sensitive RAG
- language-pair stratified evaluation

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` に「多言語・言語差の評価」セクションを作る候補。
- 既存の「retrieval評価」「source attribution」「LLM-as-a-judge」周辺から本ノートへリンクする候補。
- 「評価データセットの作り方」配下に、言語別・言語ペア別サンプリングの補足として本ノートを置く候補。

## 参考文献

[1] Dongyu Ru et al. "RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation." NeurIPS 2024. https://doi.org/10.52202/079017-0692

[2] Jon Saad-Falcon, Omar Khattab, Christopher Potts, Matei Zaharia. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." arXiv, 2023/2024. https://doi.org/10.48550/arXiv.2311.09476

[3] Xinyu Zhang et al. "Making a MIRACL: Multilingual Information Retrieval Across a Continuum of Languages." arXiv, 2022. https://doi.org/10.48550/arXiv.2210.09984

[4] Nadezhda Chirkova et al. "Retrieval-augmented generation in multilingual settings." KnowLLM 2024. https://doi.org/10.18653/v1/2024.knowllm-1.15

[5] Wei Liu et al. "XRAG: Cross-lingual Retrieval-Augmented Generation." Findings of EMNLP 2025. https://doi.org/10.18653/v1/2025.findings-emnlp.849

[6] Tianyu Gao, Howard Yen, Jiatong Yu, Danqi Chen. "Enabling Large Language Models to Generate Text with Citations." arXiv, 2023. https://doi.org/10.48550/arXiv.2305.14627

[7] Xiyan Fu, Wei Liu. "How Reliable is Multilingual LLM-as-a-Judge?" arXiv, 2025. https://doi.org/10.48550/arXiv.2505.12201

[8] 国立情報学研究所 情報学研究データリポジトリ. "NTCIRテストコレクション." https://www.nii.ac.jp/dsc/idr/ntcir/ ; 国立情報学研究所. "NTCIR Workshop 3 タスク概要: 言語横断検索タスク." https://research.nii.ac.jp/ntcir/ntcir-ws3/work-ja.html

[9] María Andrea Cruz Blandón et al. "MEMERAG: A Multilingual End-to-End Meta-Evaluation Benchmark for Retrieval Augmented Generation." ACL 2025. https://doi.org/10.18653/v1/2025.acl-long.1101

[10] Bryan Li et al. "Multilingual Retrieval Augmented Generation for Culturally-Sensitive Tasks: A Benchmark for Cross-lingual Robustness." Findings of ACL 2025. https://doi.org/10.18653/v1/2025.findings-acl.219

## 更新ログ

- 2026-04-30: 初版作成。多言語RAG評価の失敗層、主要ベンチマーク、引用整合性、評価者言語差を整理。
