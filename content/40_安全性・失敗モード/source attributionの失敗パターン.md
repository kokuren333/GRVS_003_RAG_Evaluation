---
title: "source attributionの失敗パターン"
description: "RAGや生成検索で起こる出典付与の失敗を、存在しない出典、無関係な出典、支持しない出典、引用順序ミスなどに分けて整理する。"
aliases:
  - "source attributionの失敗パターン"
  - "出典付与の失敗パターン"
tags:
  - vault/RAG評価
  - 種類/リサーチノート
research_question: "RAGや引用付き生成で、source attributionはどのように失敗し、RAGAS、source verification、citation evaluation研究では何を測っているのか。"
source_policy: "ACL Anthology、MIT Press、公式ドキュメント、政府ガイドライン、CiNii/J-STAGEを優先し、実務ブログは中心根拠にしない。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# source attributionの失敗パターン

## このノートの問い

RAGや生成検索の回答に `[1]` のような出典が付いていても、それだけでは「主張が検証可能である」とは限らない。このノートでは、存在しない出典、関係ない出典、出典自体は正しいが主張を支持しないケース、引用番号や順序の誤りを、RAG評価・source verification・citation evaluationの観点から整理する。

## 先に要点

- source attributionの中心問題は「出典があるか」ではなく、「どの主張が、どの特定ソースから、どの程度推論可能か」である。AISは、自然言語生成の出力を「識別されたソースに帰属可能か」として評価する枠組みを提案した[1]。
- RAGASはRAG評価を、検索文脈の関連性・文脈利用・生成回答のfaithfulnessなどに分解する。特にfaithfulnessは「回答内の主張が取得文脈から支持される割合」としてsource attribution失敗の検出に近い[2][3]。
- 生成検索の検証研究では、citation recallとcitation precisionを分ける。前者は「すべての主張に十分な引用があるか」、後者は「付いた引用が実際にその文を支持するか」であり、両者は別々に壊れる[4]。
- ALCEは引用付きLLM回答を、fluency、correctness、citation qualityの3軸で評価する。出典付きに見えても完全な引用支持を欠く回答が多いことを示し、検索器・長文文脈・複数ソース統合の改善を論点化した[5]。
- 実務上の失敗分類は、(1) 出典識別失敗、(2) ソース到達失敗、(3) 関連性失敗、(4) 支持関係失敗、(5) 引用粒度失敗、(6) 順序・マッピング失敗、(7) 時点・版管理失敗、(8) 検証プロセス失敗に分けると扱いやすい。

## 背景

RAGは、外部文書を検索してLLMに与えることで、モデル内部記憶だけに依存する回答よりも検証可能性を高めようとする。しかし、取得文書が回答に使われたか、使われたとして主張を支持しているか、提示された引用番号が正しい文書を指しているかは別問題である。RAGASが強調するように、RAG評価には検索器が関連文脈を取る能力、生成器が文脈をfaithfulに利用する能力、生成品質そのものという複数次元がある[2]。

source attributionは、学術論文の引用作法と似ているが、LLM/RAGではより機械的な障害が混ざる。存在しない論文やURLを作る、実在するが別内容の文献を挙げる、出典は正しいが本文主張が飛躍している、引用番号の対応がずれる、検索結果の上位ノイズを根拠として扱う、といった失敗である。FActScoreが長文生成をatomic factに分解して支持率を見るのも、1つの段落に支持済み事実と未支持事実が混在するからである[6]。

日本語実務でも、生成AIのハルシネーションが文献・ILL依頼のような出典確認業務に入り込む問題が報告されている[10]。また、経済産業省・総務省のAI事業者ガイドライン最新版は、AIシステムの安全性・アカウンタビリティ・利用者への注意喚起を扱う公式枠組みであり、出典付き生成の評価にも「人間が検証できる説明と運用」を要求する背景資料になる[9]。

## 基本概念

**Attribution / AIS**  
AISは、外部世界についての自然言語生成が、与えられた独立ソースに照らして検証可能かを評価する枠組みである。重要なのは「回答が正しそうか」ではなく、「According to the source, その文が成り立つか」という支持関係である[1]。

**Faithfulness**  
RAGASのfaithfulnessは、回答中の主張を抽出し、それぞれがretrieved contextから推論できるかを確認し、支持された主張数を全主張数で割る発想である[3]。これは「出典は実在するが主張を支持しない」失敗を見つけるのに近い。

**Citation recall / citation precision**  
生成検索の検証研究では、citation recallを「生成文がどれだけ完全に引用で支持されているか」、citation precisionを「引用が対応文を本当に支持しているか」として分ける[4]。未引用の主張はrecall失敗、関係ない引用はprecision失敗である。

**Atomic fact / claim-level verification**  
FActScoreやRAGCheckerは、長い回答を細かな事実・claimに分解して評価する方向を採る[6][8]。段落単位で「だいたい正しい」と見ると、1文の中の未支持な固有名詞、年、比較、因果関係を見落とす。

## 主要論点

### 失敗パターン一覧

| パターン | 典型例 | 何が壊れているか | 関連する評価観点 |
|---|---|---|---|
| 1. 存在しない出典 | 架空DOI、架空論文、存在しないURL | source identification | 人手照合、DOI/URL解決、bibliographic validation |
| 2. 到達できない出典 | URL切れ、ログイン不可、参照版が不明 | verifiability | source availability、版管理 |
| 3. 関係ない出典 | 実在するが別トピックの文献を引用 | citation precision低下 | context precision、citation precision |
| 4. 出典は近いが主張を支持しない | 文献はRAGについてだが、本文の数値や因果を述べていない | entailment/support失敗 | faithfulness、AIS、claim verification |
| 5. 出典は支持するが粒度が粗すぎる | 段落末にまとめて `[1][2][3]` を置く | claim-source mapping不明 | citation quality、atomic fact評価 |
| 6. 引用順序・番号の誤り | `[2]` が本文では論文Aを指すが参考文献では論文B | citation mapping失敗 | 構文検査、人手検査 |
| 7. 複数ソース統合の飛躍 | Aは定義、Bは事例だけなのに、合わせて因果結論を作る | synthesis/entailment失敗 | multi-hop verification |
| 8. 時点・版の不一致 | 旧版ガイドラインを最新版として引用 | temporal attribution失敗 | versioned source check |
| 9. 検索ノイズの利用 | 上位チャンクにある無関係情報を根拠化 | retrieval precision低下 | RAGAS context precision、RAGChecker retriever診断 |
| 10. 引用による信頼の演出 | 根拠ではなく装飾として引用を付ける | user trust calibration失敗 | verifiability監査 |

### 存在しない出典と、実在するが無関係な出典は分ける

存在しない出典は、DOI、URL、書誌情報、著者名、巻号頁の照合で比較的検出しやすい。一方、実在するが無関係な出典は、リンクチェックだけでは通ってしまう。後者は、citation precisionやAIS型の支持判定で、出典本文と主張を突き合わせる必要がある[1][4]。

### 「出典は正しいが主張を支持しない」が最も危険

実務で最も見逃しやすいのは、出典自体は信頼でき、本文テーマにも近いが、実際の主張を支持していないケースである。例えば、RAGAS論文はRAG評価の次元を論じるが、それを引用して「RAGASだけで法務RAGの安全性を保証できる」と書くなら過剰主張になる。RAGASやARESは評価フレームワークであり、ドメイン固有の安全性・規制適合・利用者影響まで単独で保証するものではない[2][7]。

### 引用順序の誤りは、評価指標だけでは拾いにくい

引用番号がずれる、参考文献順が本文順と一致しない、同じ `[3]` が途中で別ソースを指す、といった失敗は、semantic faithfulness以前の構造的なエラーである。LLM-as-a-judge型の評価は本文と文脈の意味関係を見られる一方、Markdownや脚注の番号対応、同一IDの再利用、参考文献欄の欠落は、別途パーサや静的検査で見る方が安定する。

### RAG評価指標は「出典の完全性」を直接保証しない

RAGASのfaithfulnessは、回答主張がretrieved contextから支持されるかを測るため、回答本文と取得文脈の整合性には強い[3]。しかし、ユーザーに提示された引用番号が正しいチャンクを指しているか、参考文献欄のURLが同じソースか、公開後もURLが読めるかまでは別問題である。ALCEや生成検索のverifiability研究がcitation quality、citation recall、citation precisionを明示的に扱うのはこのためである[4][5]。

### Source attribution評価はclaim単位に寄せる

長文回答を1スコアで判定すると、重要な未支持主張が平均に埋もれる。FActScoreはatomic factごとの支持判定を使い、RAGCheckerもclaim-levelの診断を強める[6][8]。source attribution失敗を修正可能な形で返すには、「どの文の、どのclaimが、どの出典から支持されないか」まで落とす必要がある。

## 信頼できるソースの読み方

このテーマでは、一次論文・査読済み会議論文・公式ドキュメントを優先する。RAGAS、ALCE、ARES、FActScore、生成検索のverifiability研究はACL Anthology上の論文を優先し、RAGASの実装上の定義は公式docsを補助的に読む。AISはComputational Linguistics掲載論文とGoogle Researchの公開データセットを合わせて読むと、概念定義とアノテーション実務の両方を確認できる[1]。

注意点は、各評価枠組みが見ている対象の違いである。RAGASはRAGパイプライン評価、ALCEは引用付き回答生成、FActScoreは長文生成の事実精度、AISはソース帰属可能性、ARESやRAGCheckerはRAG部品診断に近い[2][5][6][7][8]。これらを混同して「source attributionの総合正解率」として扱うと、評価したつもりのない失敗を見落とす。

## 日本語ソースで確認した点

日本語では、source attributionそのものをRAG評価指標として体系化した資料は英語論文ほど多くない。確認できた強い日本語ソースとしては、経済産業省・総務省のAI事業者ガイドライン第1.2版が、AIの安全性、アカウンタビリティ、利用者への注意喚起を含む公式ガバナンス資料として使える[9]。

また、医学図書館分野では、ILL依頼事例における生成AIのハルシネーションが日本語で報告されている[10]。これはRAGASやALCEのような評価フレームワーク論文ではないが、存在しない文献や誤った書誌情報が図書館・文献確認業務に入り込む実務的なリスクを示す日本語事例として有用である。

## 限界と未解決問題

- 自動評価器自体がLLMに依存する場合、判定器のハルシネーション、過剰推論、ドメイン知識不足が残る。ARESは少数の人手注釈とprediction-powered inferenceで補正を試みるが、完全な代替ではない[7]。
- 「支持する」の基準はドメイン依存である。医療・法律・金融では、一般的な意味的含意だけでなく、最新版、管轄、適用条件、禁忌、例外条項まで確認する必要がある。
- 引用粒度の標準は未統一である。文ごと、claimごと、段落ごと、表のセルごとなど、どの単位に出典を付けるべきかは用途によって変わる。
- 複数ソースを統合した結論は、単一出典照合より難しい。AとBが個別には正しくても、A+Bから導いた総合主張が妥当とは限らない。
- UI上の引用表示も評価対象にする必要がある。ツールチップ、引用番号、チャンクハイライト、参考文献欄がずれると、モデル内部の文脈利用が正しくてもユーザー検証は失敗する。

## 次に学ぶべき概念

- AIS（Attributable to Identified Sources）
- Faithfulness
- Context precision
- Citation recall
- Citation precision
- Citation quality
- Atomic fact
- Claim-level entailment
- Prediction-powered inference
- Retrieval noise
- Evidence attribution
- Versioned citation

## 関連ノート

- [[source attributionの基礎]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「source attribution と引用の信頼性」配下に、本ノート「source attributionの失敗パターン」を追加する候補。
- 失敗モード別の小見出し候補: 存在しない出典、無関係な出典、unsupported claim、引用順序ミス、版管理ミス。
- 将来、RAGAS、ALCE、AIS、FActScore、RAGCheckerの個別ノートが作られたら、評価手法別MOCに再整理する候補。

## 参考文献

[1] Hannah Rashkin, Vitaly Nikolaev, Matthew Lamm, Lora Aroyo, Michael Collins, Dipanjan Das, Slav Petrov, Gaurav Singh Tomar, Iulia Turc, and David Reitter. 2023. "Measuring Attribution in Natural Language Generation Models." Computational Linguistics, 49(4), 777-840. DOI: https://doi.org/10.1162/coli_a_00486 / dataset: https://github.com/google-research-datasets/AIS

[2] Shahul Es, Jithin James, Luis Espinosa Anke, and Steven Schockaert. 2024. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[3] Ragas official documentation. "Faithfulness" and "Context Precision." https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/faithfulness/ / https://docs.ragas.io/en/latest/concepts/metrics/available_metrics/context_precision/

[4] Nelson F. Liu, Tianyi Zhang, and Percy Liang. 2023. "Evaluating Verifiability in Generative Search Engines." Findings of EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.467

[5] Tianyu Gao, Howard Yen, Jiatong Yu, and Danqi Chen. 2023. "Enabling Large Language Models to Generate Text with Citations." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.398

[6] Sewon Min, Kalpesh Krishna, Xinxi Lyu, Mike Lewis, Wen-tau Yih, Pang Wei Koh, Mohit Iyyer, Luke Zettlemoyer, and Hannaneh Hajishirzi. 2023. "FActScore: Fine-grained Atomic Evaluation of Factual Precision in Long Form Text Generation." EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.741

[7] Jon Saad-Falcon, Omar Khattab, Christopher Potts, and Matei Zaharia. 2024. "ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems." NAACL 2024. DOI: https://doi.org/10.18653/v1/2024.naacl-long.20

[8] Dongyu Ru et al. 2024. "RAGChecker: A Fine-grained Framework for Diagnosing Retrieval-Augmented Generation." Amazon Science / arXiv. https://www.amazon.science/publications/ragchecker-a-fine-grained-framework-for-diagnosing-retrieval-augmented-generation / https://arxiv.org/abs/2408.08067

[9] 経済産業省・総務省. 2026. 「AI事業者ガイドライン（第1.2版）」. https://www.meti.go.jp/shingikai/mono_info_service/ai_shakai_jisso/20260331_report.html

[10] 八木澤ちひろ. 2024. 「ILL依頼事例における生成AIのハルシネーション」『医学図書館』71(4), 217-218. DOI: https://doi.org/10.7142/igakutoshokan.71.4_217

## 更新ログ

- 2026-04-30: 初版作成。RAGAS、AIS、ALCE、生成検索verifiability、FActScore、ARES、RAGChecker、日本語の公式ガイドライン・図書館事例を確認して整理。
