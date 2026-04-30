---
title: "DeepEvalで見るRAG評価"
description: "DeepEval公式docs/GitHubを基準に、faithfulness、contextual precision、contextual recall、contextual relevancy、CIテストでの使い方を整理する。"
aliases:
  - "DeepEval RAG評価"
  - "DeepEvalで見るRAG評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - RAG
  - 評価
  - DeepEval
research_question: "DeepEvalのRAG評価指標は何を測り、CIテストではどう使えばよいか。"
source_policy: "DeepEval公式docsと公式GitHub READMEを一次情報として優先し、RAGAS論文、G-Eval、MT-Bench論文で評価設計の背景を確認した。日本語ソースは実務解説として補助的に確認した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# DeepEvalで見るRAG評価

## このノートの問い

DeepEvalでRAGを評価するとき、`FaithfulnessMetric`、`ContextualPrecisionMetric`、`ContextualRecallMetric`、`ContextualRelevancyMetric` はそれぞれ何を測るのか。さらに、これらを `deepeval test run` と `pytest` 風のテストに組み込み、CIで回帰検知に使うとき、どの入力項目・しきい値・失敗解釈に注意すべきかを整理する。

## 先に要点

- DeepEvalは、LLMアプリケーションをPytest風に評価できるオープンソースの評価フレームワークで、RAG、エージェント、会話、MCP、マルチモーダルなどの評価に対応すると説明している[1][2]。
- RAG評価では、生成器の根拠整合性を見る `faithfulness` と、検索器・リランカー側を見る `contextual precision`、`contextual recall`、`contextual relevancy` を分けて読む必要がある[3][4][5][6]。
- `FaithfulnessMetric` は `actual_output` の主張が `retrieval_context` と事実上一致するかをLLM-as-a-judgeで判定する。DeepEval公式docsは、これはRAG生成器の品質を見る指標であり、回答そのものの世界知識上の正しさを保証するものではないと読める[3]。
- `ContextualPrecisionMetric` は、関連するretrieval context nodeが非関連nodeより上位に置かれているかを評価する。DeepEval公式docsは、特にretriever内のre-rankerの並び順を見る指標だと説明している[4]。
- `ContextualRecallMetric` は、理想回答である `expected_output` のstatementが `retrieval_context` によってどれだけ支えられるかを見る。実回答ではなく期待回答を使うため、「検索器が必要情報を拾えたか」の評価に寄る[5]。
- `ContextualRelevancyMetric` は、`retrieval_context` 内のstatementが `input` に関連している割合を見る。ノイズの少なさを見るには有用だが、必要情報を拾えたかは `contextual recall` と併用する[6]。
- CIでは、少数の代表的golden datasetから始め、`assert_test(test_case, metrics)` と `deepeval test run tests/...` でしきい値未満を失敗にする。しきい値は絶対的な品質保証ではなく、同一評価条件下の回帰検知ラインとして扱うのが実務的である[1][2][7]。

## 背景

RAGは、外部コーパスから取得した文脈をLLMへ渡して回答を生成する構成である。RAG評価の難しさは、失敗原因が「検索が必要文書を拾えていない」「関連文書は拾ったが順序が悪い」「文脈は十分だが生成器が根拠外の主張をした」「回答は根拠に忠実だが質問に答えていない」のように分解される点にある。RAGAS論文も、RAG評価ではretrieval、context利用、generation品質など複数次元を評価する必要があると位置づけている[8]。

DeepEvalはこの分解を、RAG向けの組み込みmetricsとして提供する。公式GitHub READMEでは、RAG metricsとして Answer Relevancy、Faithfulness、Contextual Recall、Contextual Precision、Contextual Relevancy、RAGASを挙げている[2]。このノートでは、ユーザー指定の4指標とCIテスト利用に絞る。

## 基本概念

### LLMTestCaseの主要フィールド

DeepEvalの単一ターン評価では、多くの場合 `LLMTestCase` に次の情報を入れる。

```python
from deepeval.test_case import LLMTestCase

test_case = LLMTestCase(
    input="ユーザー質問",
    actual_output="RAGアプリが実際に返した回答",
    expected_output="理想回答または参照回答",
    retrieval_context=[
        "RAG retrieverが実際に返したチャンク1",
        "RAG retrieverが実際に返したチャンク2",
    ],
)
```

`actual_output` は生成器の出力、`expected_output` は評価用の理想回答、`retrieval_context` は実際に検索された文脈である。DeepEvalのLLM-as-a-judgeガイドは、faithfulnessは `retrieval_context` に対して `actual_output` の根拠づけを見る一方、contextual recallは `expected_output` と `retrieval_context` を使う、と整理している[7]。

### 4指標の役割

| 指標 | 主に見る対象 | 必須入力の要点 | 低スコア時に疑う箇所 |
|---|---|---|---|
| Faithfulness | generator | `input`, `actual_output`, `retrieval_context` | 根拠外主張、文脈矛盾、回答生成プロンプト |
| Contextual Precision | retriever / reranker | `input`, `actual_output`, `expected_output`, `retrieval_context` | 関連チャンクの順位、リランキング、top-kの順序 |
| Contextual Recall | retriever | `input`, `expected_output`, `retrieval_context` | 必要情報の取り漏れ、chunking、query rewriting、top-k |
| Contextual Relevancy | retriever / context selection | `input`, `actual_output`, `retrieval_context` | 無関係チャンク混入、検索クエリ、フィルタ、chunk粒度 |

## 主要論点

### 1. Faithfulnessは「根拠に忠実か」を見る

DeepEval公式docsによると、`FaithfulnessMetric` はRAG pipelineのgenerator品質を見る指標で、`actual_output` が `retrieval_context` の内容と事実上一致するかをLLM-as-a-judgeで評価する[3]。計算手順は、まず `actual_output` からclaimを抽出し、各claimが `retrieval_context` の事実と矛盾しないかを分類する、というものだと説明されている[3]。

式としては次のように読める。

$$
\text{Faithfulness} =
\frac{\text{truthful claims}}{\text{total claims}}
$$

重要なのは、faithfulnessが「検索文脈に対する忠実性」であり、「現実世界で正しいか」や「ユーザーの質問に十分答えたか」を単独では保証しない点である。検索文脈そのものが古い、誤っている、または不十分な場合、回答がその文脈に忠実でもユーザーにとって正しいとは限らない。この論点は既存ノート [[faithfulness指標の読み方]] と [[faithfulnessと正解性の違い]] で深掘りできる。

### 2. Contextual Precisionは「関連チャンクが上に来ているか」を見る

DeepEval公式docsは、`ContextualPrecisionMetric` を、`retrieval_context` 内の関連nodeが非関連nodeより高順位に置かれているかを評価するRAG retriever向け指標として説明している[4]。特に、retrieverのre-rankerのランキング順序を評価する用途が強い[4]。

公式docsの計算説明は、各位置 $k$ のnodeが関連するかをLLMで判定し、関連nodeが上位に現れるほど高くなるweighted cumulative precision型のスコアとして読める[4]。これは情報検索のAverage Precisionに近い発想であり、単に「何件関連文書が入ったか」ではなく、「上位に置けたか」を見る。

実務では、低スコアなら次を疑う。

- リランカーが質問意図ではなく表層一致を重視している。
- chunkが大きすぎて、関連部分と無関係部分が同居している。
- top-kは十分でも、重要根拠が後ろに押し出されている。
- `expected_output` の作り方が曖昧で、judgeが何を関連と見るべきか不安定になっている。

関連する基礎は [[context precisionの意味]]、[[reranking評価]]、[[retrieval評価の基本]] を参照する。

### 3. Contextual Recallは「必要情報を拾えているか」を見る

`ContextualRecallMetric` は、`expected_output` のstatementを抽出し、それぞれが `retrieval_context` に帰属できるかを判定する[5]。DeepEval公式docsは、`actual_output` ではなく `expected_output` を使う理由を、理想出力に対するretriever品質を測るためだと説明している[5]。

式としては次のように読める。

$$
\text{Contextual Recall} =
\frac{\text{attributable statements}}{\text{total statements in expected output}}
$$

この指標が低い場合、生成器以前にretrievalが必要な材料を渡せていない可能性が高い。改善候補は、chunking、query rewriting、hybrid search、metadata filter、top-k、reranking前候補数の調整である。既存ノートでは [[context recallの意味]]、[[query rewriting評価]]、[[hybrid search評価]]、[[chunking評価]] と接続する。

### 4. Contextual Relevancyは「文脈が質問に関係しているか」を見る

`ContextualRelevancyMetric` は、`retrieval_context` 内のstatementを抽出し、それぞれが `input` に関連するかを判定する[6]。DeepEval公式docsの説明では、`AnswerRelevancyMetric` と似た計算発想だが、対象は回答ではなくretrieval contextである[6]。

式としては次のように整理できる。

$$
\text{Contextual Relevancy} =
\frac{\text{relevant statements}}{\text{total statements in retrieval context}}
$$

これは、検索結果にノイズが混じっていないかを見る指標である。ただし、relevancyが高くてもrecallが高いとは限らない。たとえば、検索された2チャンクがどちらも質問に関係していても、理想回答に必要な3つ目の根拠が抜けていればcontextual recallは低くなる。逆にrecallを上げるためにtop-kを増やすと、ノイズが増えてcontextual relevancyやcontextual precisionが下がることがある。

関連する既存ノートは [[context relevanceとanswer relevance]]、[[retrievalとgenerationを分けて評価する理由]]、[[retrieval failureの分類]]。

### 5. CIでは「品質保証」より「回帰検知」として始める

DeepEvalは `assert_test` と `deepeval test run` により、LLM評価をPytest風のテストとして実行できる[1][2]。公式GitHub READMEも、DeepEvalはLLMアプリ向けのPytestに似たフレームワークで、CI/CD環境に統合できると説明している[2]。

最小例は次の形になる。

```python
import pytest
from deepeval import assert_test
from deepeval.metrics import (
    FaithfulnessMetric,
    ContextualPrecisionMetric,
    ContextualRecallMetric,
    ContextualRelevancyMetric,
)
from deepeval.test_case import LLMTestCase

GOLDENS = [
    {
        "input": "返品ポリシーを教えて",
        "expected_output": "購入後30日以内なら返金可能で、送料は無料である。",
    }
]

@pytest.mark.parametrize("golden", GOLDENS)
def test_rag_regression(golden):
    actual_output, retrieval_context = rag_app(golden["input"])

    test_case = LLMTestCase(
        input=golden["input"],
        actual_output=actual_output,
        expected_output=golden["expected_output"],
        retrieval_context=retrieval_context,
    )

    metrics = [
        FaithfulnessMetric(threshold=0.8),
        ContextualPrecisionMetric(threshold=0.7),
        ContextualRecallMetric(threshold=0.7),
        ContextualRelevancyMetric(threshold=0.7),
    ]
    assert_test(test_case, metrics)
```

実行は次のようにする。

```bash
deepeval test run tests/test_rag_eval.py
```

CIに入れるときは、最初から大量・高コストな評価を全PRで走らせるより、次の段階に分けると扱いやすい。

1. PRごと: 代表的な10から30件のsmoke eval。高リスクな既知失敗ケースを含める。
2. main merge後: 100件以上のregression eval。モデル・プロンプト・retrieverの変更差分を見る。
3. 定期実行: 本番ログ由来の難例、古い情報、権限境界、拒否ケースを含む評価。

LLM-as-a-judgeには、位置バイアス、長文回答を好む傾向、自己強化バイアスなどの限界が報告されている[9]。G-Eval論文も、LLM評価器がLLM生成文を好む可能性を指摘している[10]。したがって、CIの閾値は「この点を超えたから安全」ではなく、「前回より品質が落ちた疑いを検出する線」として設計する。

## 信頼できるソースの読み方

このテーマでは、一次情報の優先順位を次のように置いた。

- DeepEval公式docs: 実装上の入力項目、metric定義、計算手順、デフォルト引数、CIでの使い方を確認する一次情報[1][3][4][5][6][7]。
- DeepEval公式GitHub README: OSSとしての位置づけ、提供metrics、Pytest風テスト、CI/CD統合の説明を確認する一次情報[2]。
- RAGAS論文: RAG評価をretrievalとgenerationの複数次元に分ける背景を確認する研究ソース[8]。
- MT-Bench / G-Eval論文: LLM-as-a-judgeを使う利点とバイアスを確認する研究ソース[9][10]。
- 日本語ソース: 実務者向けの概念整理・国内説明として確認する。ただし、metricの厳密なAPIや計算式は公式docsへ戻って確認する。

## 日本語ソースで確認した点

日本語では、RAG評価においてfaithfulness、answer relevancy、context precision、context recallを組み合わせて見る説明が複数見つかる。たとえばrenueの記事は、DeepEvalをpytest互換・CI/CDに組み込みやすいRAG評価フレームワークとして紹介し、RAG評価ではfaithfulness、answer relevancy、context precision、context recallを組み合わせる実務観点を説明している[11]。Tech Fun Magazineの記事も、RAG評価指標の全体像としてRAGAS、TruLens、DeepEvalなどを挙げ、DeepEvalをpytest風インターフェースで評価を実行できるフレームワークとして整理している[12]。

ただし、日本語記事は二次解説が中心で、DeepEvalの最新API名、必須フィールド、デフォルトモデル、計算手順は公式docsの更新に追随しない可能性がある。この記事では、日本語ソースは用語確認と実務的な読み方の補助にとどめ、指標の定義はDeepEval公式docsに基づけた。

## 限界と未解決問題

- DeepEvalのスコアはjudge model、評価プロンプト、threshold、`expected_output` の品質に依存する。数値を異なる評価設定間で単純比較してはいけない。
- `ContextualRecallMetric` は理想回答に依存する。理想回答が過剰に詳しすぎると、retrieverが本来不要な情報を拾えていないだけで低スコアになる。
- `ContextualPrecisionMetric` と `ContextualRelevancyMetric` は、retrieval contextの粒度に影響される。大きすぎるchunkは関連部分と無関係部分を混ぜ、小さすぎるchunkは複数根拠の組み合わせを評価しにくくする。
- `FaithfulnessMetric` が高くても、回答が不十分、古い、質問に答えていない、権限上出してはいけない情報を含む、といった問題は残る。
- CIでLLM評価を走らせると、コスト、レート制限、非決定性、外部API障害がテスト安定性に影響する。重要なパイプラインでは、少数のdeterministicテスト、人間レビュー、ログ監査を併用する。

## 次に学ぶべき概念

- LLM-as-a-judge
- faithfulnessと正解性の違い
- context precision / Average Precision
- context recall / Recall@K
- contextual relevancyとanswer relevancyの違い
- golden dataset
- regression eval
- threshold calibration
- judge model drift
- query rewriting評価
- reranking評価
- chunking評価
- unsupported claim detection

## 関連ノート

- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価ダッシュボード設計]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」内に、ツール別または評価フレームワーク別の項目として本ノート `DeepEvalで見るRAG評価` を追加する候補。
- `faithfulness`、`context precision`、`context recall`、`LLM-as-a-judge` の既存ノート群から、本ノートへ逆リンクを追加する候補。
- 将来、RAGAS、DeepEval、TruLens、LangSmithなどを比較する「評価フレームワーク」クラスタを作る候補。

## 参考文献

[1] Confident AI. "Introduction to DeepEval." DeepEval official documentation. https://deepeval.com/docs/introduction

[2] Confident AI. "confident-ai/deepeval: The LLM Evaluation Framework." GitHub README. https://github.com/confident-ai/deepeval

[3] Confident AI. "Faithfulness." DeepEval official documentation. https://deepeval.com/docs/metrics-faithfulness

[4] Confident AI. "Contextual Precision." DeepEval official documentation. https://deepeval.com/docs/metrics-contextual-precision

[5] Confident AI. "Contextual Recall." DeepEval official documentation. https://deepeval.com/docs/metrics-contextual-recall

[6] Confident AI. "Contextual Relevancy." DeepEval official documentation. https://deepeval.com/docs/metrics-contextual-relevancy

[7] Confident AI. "LLM-as-a-Judge Evaluation with DeepEval." DeepEval official guide. https://deepeval.com/guides/guides-llm-as-a-judge

[8] Shahul Es, Jithin James, Luis Espinosa-Anke, Steven Schockaert. "Ragas: Automated Evaluation of Retrieval Augmented Generation." arXiv:2309.15217. https://doi.org/10.48550/arXiv.2309.15217

[9] Lianmin Zheng, Wei-Lin Chiang, Ying Sheng, et al. "Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena." arXiv:2306.05685. https://doi.org/10.48550/arXiv.2306.05685

[10] Yang Liu, Dan Iter, Yichong Xu, Shuohang Wang, Ruochen Xu, Chenguang Zhu. "G-Eval: NLG Evaluation using GPT-4 with Better Human Alignment." arXiv:2303.16634. https://doi.org/10.48550/arXiv.2303.16634

[11] 株式会社renue. "RAG評価とは？RAGAS・DeepEval・Faithfulnessメトリクスの実装ガイド【2026年版】." https://renue.co.jp/posts/rag-evaluation-ragas-deepeval-faithfulness-metrics-guide-2026

[12] Tech Fun Magazine. "RAGの評価指標 - 何を・どう測るかを整理する." https://www.techfun.co.jp/services/magazine/generative-ai/rag-evaluation-metrics.html

## 更新ログ

- 2026-04-30: 初版作成。DeepEval公式docs/GitHub、RAGAS論文、LLM-as-a-judge関連論文、日本語実務解説を確認し、RAG評価4指標とCI利用を整理した。
