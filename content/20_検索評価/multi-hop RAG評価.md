---
title: "multi-hop RAG評価"
description: "複数文書をまたいだRAGで、検索の網羅性と生成の根拠接続を評価する観点を整理する。"
aliases:
  - "multi-hop RAG evaluation"
  - "マルチホップRAG評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
research_question: "複数文書をまたいだ推論で、検索の網羅性と生成の根拠接続をどう評価するか。"
source_policy: "ACL/TACL/OpenReviewなどの一次論文、RAGAS・LangSmith・TruLens・AWS・Google Cloudの公式資料、日本語公式資料とJ-GLOBAL/CiNii系書誌を確認する。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# multi-hop RAG評価

## このノートの問い

複数文書をまたいで答える RAG では、単に「関連文書が1つ取れたか」「答えが正しそうか」だけでは足りない。必要な証拠集合が全ホップ分そろっているか、生成文がそれらの証拠を正しい順序・関係で接続しているか、引用や根拠が各主張に対応しているかを、どう分けて評価するべきかを整理する。

## 先に要点

- multi-hop RAG 評価は、検索を「関連チャンクの有無」ではなく「必要な証拠集合を全ホップ分そろえたか」で見る必要がある。HotpotQA は複数文書の supporting facts を明示し、multi-hop QA 評価で答えと根拠を同時に扱う出発点になった [1]。
- ただし HotpotQA 型のデータは、表面的な手がかりや片方のホップだけで解ける例を含む可能性が指摘されてきた。MuSiQue は connected reasoning を要求するように単一ホップ質問を合成し、2から4ホップのより厳しい評価を設計している [2]。
- RAG では「検索の網羅性」と「生成の根拠接続」を分ける。前者は gold evidence に対する recall、hop coverage、support set recall、ranked retrieval の average precision などで測り、後者は claim 単位の faithfulness、citation support、reasoning chain の接続性で見る。
- RAGAS 系の context precision、context recall、faithfulness、response relevancy は RAG 評価の基本部品になるが、multi-hop では「全ホップの証拠がそろわないと失敗」とする集合評価や、証拠間の関係を使ったかを見る追加ルーブリックが必要になる [4][5]。
- 実務評価では、少数の人手ラベルを含むテストセットを作り、LLM-as-a-judge は補助にとどめるのが堅い。ARES のように context relevance、answer faithfulness、answer relevance を分け、人手注釈で評価器の誤差を補正する発想が参考になる [6]。

## 背景

通常の RAG 評価では、検索器が質問に関連するチャンクを返したか、生成器が取得コンテキストに忠実か、回答が質問に答えているかを分ける。LangSmith の公式チュートリアルも、correctness、response relevance、groundedness、retrieval relevance を分けて評価する考え方を示している [7]。

multi-hop RAG では、この分解に「ホップの網羅性」と「証拠間関係の使用」が加わる。たとえば「A の監督が以前所属した会社の創業者は誰か」という問いでは、A から監督を特定する証拠と、その監督から会社・創業者へ進む証拠の両方が必要になる。片方だけ取れても、回答生成モデルが事前知識や推測で埋めれば見かけ上の正答が出るため、答えの exact match だけでは検索・推論の失敗を隠す。

RAG の実務資料でも、検索メカニズムが重要で、取得情報が無関係だと生成が根拠づいていても話題から外れる可能性があると説明されている [8]。AWS Bedrock の RAG 評価も、検索評価ではコンテキストの関連性・対象範囲、検索と生成の評価では正確性・完全性・忠実性などを分けて扱う [9]。multi-hop では、この「対象範囲」や「完全性」をホップ単位に落とすのが要点になる。

## 基本概念

**ホップ**  
ある答えに到達するための中間推論ステップ。multi-hop QA では、前段で得た中間エンティティや事実を次の検索・推論に使う。

**gold evidence / supporting facts**  
答えに必要な正解証拠。HotpotQA は文レベルの supporting facts を提供し、答えだけでなく説明可能性を評価できるようにした [1]。

**support set recall**  
必要証拠集合 \(G = \{g_1, ..., g_n\}\) のうち、取得結果 \(R\) に含まれる証拠の割合。単純化すれば \( |G \cap R| / |G| \)。multi-hop では、平均 recall に加えて「全 gold evidence が少なくとも1つずつ入ったか」を別に見る。

**hop coverage**  
証拠単位ではなく、推論ホップ単位での網羅率。各ホップ \(h_i\) に必要な証拠集合 \(G_i\) があるとき、すべての \(i\) について \(R \cap G_i \neq \emptyset\) なら全ホップ被覆とみなす。

**connected reasoning**  
各ホップが独立に答えられるのではなく、前のホップの結果が次のホップに必要になる推論。MuSiQue はこの条件を重視し、単一ホップモデルが抜け道で解けるデータを減らす設計を採っている [2]。

**faithfulness / groundedness**  
生成文の各主張が取得コンテキストで支持されるか。multi-hop では、単一文献に支持される主張だけでなく、複数証拠を結ぶ主張が正しく接続されているかを見る必要がある。

## 主要論点

### 1. 検索評価は「関連性」だけでなく「全ホップの証拠集合」を見る

通常の retrieval relevance は、返された文書が質問に関係しているかを見る。しかし multi-hop では、上位 k 件に質問語と強く一致する文書が多くても、中間エンティティを渡す証拠が欠ければ失敗である。HotpotQA のような supporting facts 付きデータでは、文レベルまたは段落レベルの gold evidence に対する recall と precision を計算できる [1]。

実務向けには、次の4種類を分けると読みやすい。

- `evidence recall@k`: gold evidence のうち top-k に入った割合。
- `all-hop coverage@k`: すべてのホップについて少なくとも1証拠を取得したか。
- `joint evidence success@k`: gold evidence 全体、または各ホップの必須証拠がそろったか。
- `rank-aware evidence score`: 必須証拠がどれだけ上位に来たか。RAGAS の context precision は、関連チャンクが上位に並ぶかを見る平均精度系の発想に近い [5]。

MultiHop-RAG は、multi-hop query、ground-truth answer、supporting evidence、ニュース記事由来の knowledge base を組み合わせ、検索と推論の両方をベンチマーク対象にしている [3]。この種のデータでは、検索器だけの評価と、取得証拠を与えたうえでの生成器評価を切り分けられる。

### 2. 生成評価は「答えの正解性」と「証拠接続」を分ける

multi-hop RAG で生成結果が正しいように見えても、次の3つは別問題である。

- answer correctness: 最終回答が reference answer と一致するか。
- claim support: 回答中の各主張が取得コンテキストに支持されるか。
- evidence connection: 複数証拠をまたぐ関係づけが、取得証拠から正しく導かれるか。

RAGAS は faithfulness、answer relevance、context relevance などを通じて、検索・コンテキスト利用・生成品質を分ける枠組みを提案した [4]。ただし、RAGAS の標準指標だけでは、文Aと文Bを接続する中間関係が欠けている失敗を明示的に検出しにくい。multi-hop では claim decomposition 後に、各 claim が「単一証拠で支持」「複数証拠の接続で支持」「証拠なし」「接続関係が誤り」のどれかを分類するほうがよい。

引用付き生成の評価も参考になる。ALCE は、検索コーパスから証拠を取り、回答に引用を付けるシステムを、fluency、correctness、citation quality の3軸で評価する [10]。multi-hop RAG では、引用が付いているだけでなく、複数引用が同じ claim の必要条件を分担しているか、引用先が claim の全体を支えるかを見る。

### 3. RAGAS派生指標は「ホップ単位」に拡張して使う

RAGAS 公式ドキュメントは、RAG 向けの context precision、context recall、context entities recall、noise sensitivity、response relevancy、faithfulness などを列挙している [5]。multi-hop では、これらを次のように拡張する。

| 通常指標 | multi-hopでの拡張 | 失敗例 |
|---|---|---|
| context recall | hop-wise context recall / all-hop coverage | 第1ホップの文書だけ取れて、第2ホップが欠落 |
| context precision | hop-aware context precision | 関連そうな文書は多いが、必須ホップ証拠が下位に埋もれる |
| context entities recall | bridge entity recall | 中間エンティティが取得・抽出されない |
| faithfulness | claim-level faithfulness + cross-evidence support | 個々の文は根拠ありだが、結論への接続が飛躍 |
| response relevancy | multi-hop answer completeness | 最終回答だけ短く正しいが、必要な根拠説明が欠落 |

評価セットにホップID、必須証拠、bridge entity、期待する中間答えを持たせると、RAGAS 系のスコアをホップごとに集計できる。逆に、reference answer しかないデータでは、検索の網羅性や根拠接続を強く評価するのは難しい。

### 4. データセット選定では「抜け道で解けるか」を確認する

HotpotQA は multi-hop QA の代表的ベンチマークだが、multi-hop らしさの強さは設計やサンプルに依存する [1]。MuSiQue は、既存 multi-hop ベンチマークがショートカットで解ける場合があるという問題意識から、connected reasoning、train-test leakage の低減、2から4ホップ、unanswerable contrast question などを設計に入れている [2]。

したがって、RAG 評価用データを作るときは、次を最低限チェックする。

- 片方の証拠だけで最終回答を推測できないか。
- bridge entity が質問文に露出しすぎていないか。
- answer-only 評価で検索失敗が隠れないか。
- 取得文書に gold evidence 以外の強いリークがないか。
- 各ホップに対応する証拠ラベルを持てるか。

### 5. LLM-as-a-judge は便利だが、校正なしで主評価にしない

ARES は context relevance、answer faithfulness、answer relevance を個別に評価する軽量 LM judge を使い、少数の人手注釈と prediction-powered inference で評価誤差を補う [6]。この発想は multi-hop RAG でも重要で、LLM judge に「この回答は根拠に忠実か」と聞くだけでは、見落とされたホップや引用の過剰評価が残る。

実務では、次の二層にするのが扱いやすい。

- 自動スコア: retrieval recall@k、all-hop coverage、RAGAS 系指標、claim support 判定。
- 人手監査: 失敗例サンプルを、検索欠落、ノイズ混入、接続飛躍、引用不一致、回答不完全に分類する。

## 信頼できるソースの読み方

この分野では、HotpotQA、MuSiQue、MultiHop-RAG のようなベンチマーク論文は「何を正解証拠としてラベル付けするか」を見る一次資料として強い。RAGAS、ARES、ALCE は「自動評価の設計思想」を見る資料として使う。RAGAS、LangSmith、AWS、Google Cloud の公式ドキュメントは、実務上どの評価軸が採用されているかを確認する資料として有用だが、製品仕様や実装は更新されるため、論文上の検証結果とは分けて読む。

## 日本語ソースで確認した点

日本語で査読済みの multi-hop RAG 評価解説は、英語文献に比べると見つけにくい。今回は日本語公式資料として、Google Cloud の RAG 解説が「検索メカニズムの重要性」「取得情報が無関係だと生成が根拠づいていても誤りうること」「groundedness などの評価指標」を説明している点を確認した [8]。AWS の日本語発表では、Amazon Bedrock の RAG 評価が検索のみと検索+生成を分け、コンテキスト関連性・対象範囲、正確性・完全性・忠実性などを評価対象にしている点を確認した [9]。

また、J-GLOBAL には MultiHop-RAG の日本語書誌・機械翻訳要約が登録されており、日本語で文献同定する入口として使える。ただし本文の評価設計は、OpenReview/COLM または arXiv/公式リポジトリ側で確認するのがよい [3]。

## 限界と未解決問題

- gold evidence の粒度が文、段落、チャンク、表セルで変わるため、スコアの比較可能性が弱い。
- 取得チャンクが長い場合、gold sentence が含まれるだけで本当に利用されたかは分からない。
- LLM judge は、もっともらしい接続説明に引きずられて evidence connection を過大評価する可能性がある。
- multi-hop と long-context の境界が曖昧で、検索器の失敗なのか、生成器の長文読解失敗なのかが混ざりやすい。
- 業務文書では正解証拠が複数あり、唯一の gold chain を決めにくい。

## 次に学ぶべき概念

- supporting facts
- bridge entity
- connected reasoning
- disconnected reasoning
- hop-wise recall
- all-hop coverage
- claim decomposition
- citation precision / citation recall
- LLM-as-a-judge calibration
- prediction-powered inference

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `MOC｜RAG評価.md` の「主要テーマ」に「multi-hop RAG評価」を追加する候補。
- 「retrieval と generation の分離評価」配下に、本ノートを「複数文書・複数ホップ評価」の入口として追加する候補。
- 「grounding と faithfulness」配下に、claim-level faithfulness と citation support の関連ノート候補を追加する候補。

## 参考文献

[1] Yang, Z., Qi, P., Zhang, S., Bengio, Y., Cohen, W. W., Salakhutdinov, R., & Manning, C. D. (2018). HotpotQA: A Dataset for Diverse, Explainable Multi-hop Question Answering. Proceedings of EMNLP 2018. DOI: https://doi.org/10.18653/v1/D18-1259 / Project: https://hotpotqa.github.io/

[2] Trivedi, H., Balasubramanian, N., Khot, T., & Sabharwal, A. (2022). MuSiQue: Multihop Questions via Single-hop Question Composition. Transactions of the Association for Computational Linguistics, 10, 539-554. DOI: https://doi.org/10.1162/tacl_a_00475

[3] Tang, Y., & Yang, Y. (2024). MultiHop-RAG: Benchmarking Retrieval-Augmented Generation for Multi-Hop Queries. COLM 2024 / OpenReview. https://openreview.net/forum?id=t4eB3zYWBK / arXiv DOI: https://doi.org/10.48550/arXiv.2401.15391 / J-GLOBAL: https://jglobal.jst.go.jp/en/detail?JGLOBAL_ID=202402212253449817

[4] Es, S., James, J., Espinosa-Anke, L., & Schockaert, S. (2024). RAGAs: Automated Evaluation of Retrieval Augmented Generation. Proceedings of EACL 2024 System Demonstrations. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16

[5] Ragas. Metrics. Official documentation. https://docs.ragas.io/en/stable/concepts/metrics/

[6] Saad-Falcon, J., Khattab, O., Potts, C., & Zaharia, M. (2024). ARES: An Automated Evaluation Framework for Retrieval-Augmented Generation Systems. Proceedings of NAACL 2024. https://aclanthology.org/2024.naacl-long.20/

[7] LangChain. Evaluate a RAG application. LangSmith documentation. https://docs.langchain.com/langsmith/evaluate-rag-tutorial

[8] Google Cloud. 検索拡張生成（RAG）とは. Official Japanese documentation. https://cloud.google.com/use-cases/retrieval-augmented-generation?hl=ja

[9] AWS. Amazon Bedrock で RAG 評価のサポートを開始（一般提供）. Official Japanese announcement. https://aws.amazon.com/jp/about-aws/whats-new/2025/03/amazon-bedrock-rag-evaluation-generally-available/

[10] Gao, T., Yen, H., Yu, J., & Chen, D. (2023). Enabling Large Language Models to Generate Text with Citations. Proceedings of EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.emnlp-main.398

## 更新ログ

- 2026-04-30: 初版作成。HotpotQA、MuSiQue、MultiHop-RAG、RAGAS、ARES、ALCE、RAG評価公式資料をもとに、multi-hop RAG の検索網羅性と根拠接続評価を整理。
