---
title: "表・PDF・画像文書のRAG評価"
description: "表、PDF、スキャン文書、レイアウト、OCR誤りがRAGのretrievalとgroundingに与える影響を整理するノート。"
aliases:
  - "表・PDF・画像文書のRAG評価"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/OCR
  - topic/DocumentAI
  - topic/PDF
research_question: "表、PDF、スキャン、レイアウト、OCR誤りはretrievalとgroundingをどのように壊し、どの評価軸で検出すべきか。"
source_policy: "OCR-RAG論文、Document AI論文、表認識サーベイ、Microsoft/Google公式Document AI docs、国立国会図書館のOCR関連資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# 表・PDF・画像文書のRAG評価

## このノートの問い

表、PDF、スキャン画像、段組み、注記、図表、OCR誤りを含む文書をRAGに入れると、単純なテキスト文書とは違う失敗が起きる。問いは、文書変換のどの段階で情報が壊れ、その壊れ方がretrieval、context precision/recall、grounding、faithfulness、source attributionにどう現れるかである。

特に見るべきなのは、文字認識率だけではない。読順の崩れ、表の行列関係の消失、ヘッダーとセルの対応ずれ、ページまたぎの分断、図表キャプションの欠落、スキャン品質の低さ、透明テキスト付きPDFの未校正テキストなどが、検索対象コーパスの意味構造を変えてしまう。

## 先に要点

- PDF・画像文書RAGでは、失敗原因を「OCR文字誤り」「レイアウト解析誤り」「表構造誤り」「チャンク化誤り」「retrieval誤り」「grounding誤り」に分けて評価する必要がある。RAGASもRAG評価をretrieval、LLMによる文脈利用、生成品質の複数次元に分ける必要を示している[8]。
- OCR-RAGを直接調べたOHRBenchは、OCRノイズをsemantic noiseとformatting noiseに分け、OCR由来のノイズがRAGの検索・生成段階へ連鎖することを評価対象にしている[1]。
- 文字認識精度が高くてもRAGが良くなるとは限らない。金融系画像文書QAの研究では、生のOCR出力をそのままRAGへ入れると誤り率が増え、構造化した表形式への変換がRAG性能を改善したと報告されている[2]。
- レイアウトは補助情報ではなく検索対象の一部である。LayoutLMv3のようなDocument AIモデルは、テキストと画像パッチの対応を学習し、文書理解・レイアウト解析の両方を扱う設計になっている[3]。
- 表は「テキストの集合」ではなく、行、列、ヘッダー、セル結合、注記、単位、ページまたぎを含む構造体である。表認識サーベイでは、表認識をtable detection、table structure recognition、table content recognitionに分けて扱う[5]。
- 公式Document AIサービスも、単なるOCRではなく、段落、行、単語、テーブル、選択マーク、図、セクションなどの構造抽出を別要素として返す。Azure Document Intelligenceは表セルに行列インデックスやヘッダー種別を持たせ、Markdown/HTML形式での出力も扱う[6]。
- 日本語資料では、国立国会図書館が大規模OCRで、古い資料や複雑な資料では新刊書より文字認識性能が下がることを明示している[9]。また、未校正OCRテキストには誤字やレイアウト崩れが多数含まれ得ると説明している[10]。
- 評価セットには、テキストだけでなく、ページ画像、OCR結果、レイアウトJSON、表HTML/CSV、チャンク、検索結果、回答、引用位置を保存する。最終回答だけを採点すると、失敗原因を切り分けられない。

## 背景

多くのRAG実装は、PDFを抽出してテキスト化し、一定文字数でチャンク化し、embeddingして検索する。この流れは、本文が線形に読める資料では動きやすい。しかし実務文書は、請求書、契約書、仕様書、規程、論文、官公庁資料、スキャンされた古い本、表中心の報告書のように、視覚レイアウトが意味を持つ。

たとえば、2段組みPDFで左段の途中から右段へ読み順が飛ぶと、1つのチャンクに無関係な文が混ざる。表のセルを行方向に単純連結すると、数値がどの項目・年度・単位に属するかが消える。画像PDFにOCRをかけると、似た文字、罫線、斜めスキャン、低解像度、旧字体、縦書き、ルビ、脚注、数式、手書きによって誤認識が入る。

この問題は、RAG評価では「検索器が悪い」「LLMが幻覚した」と見えやすい。しかし実際には、検索器が参照しているコーパスそのものが、元文書の意味構造を失っている場合がある。したがって、PDF・画像文書RAGでは、ingestion pipelineを評価対象に含める。

## 基本概念

**OCR文字誤り**

画像内の文字を文字列へ変換する際の誤り。評価にはCER、WER、文字単位一致率などが使われる。ただしRAGでは、1文字の誤りが同じ重みではない。人名、会社名、法令番号、金額、日付、単位、否定表現、列見出しの誤認識は、検索と回答の両方に大きく効く。

**読順**

ページ上の文字ブロックをどの順序で読むか。PDFは表示形式であり、内部テキスト順が人間の読順と一致するとは限らない。段組み、脚注、ヘッダー、サイドバー、キャプションが混ざると、チャンク単位で意味が壊れる。

**レイアウト解析**

ページ内の領域を、本文、見出し、表、図、キャプション、脚注、ヘッダー、フッターなどに分け、位置関係を推定する処理。DocLayNetは多様な文書レイアウトのための人手注釈データセットで、科学論文由来だけのデータでは多様なレイアウトに弱いという問題意識から作られている[4]。

**表構造認識**

表の検出、行列構造の復元、セル内容の認識を分けて扱う。表認識サーベイは、表認識をtable detection、table structure recognition、table content recognitionの3タスクに分け、公開データセットと評価指標を整理している[5]。

**grounding**

回答内の主張が、検索された文脈や元文書の該当箇所に支えられている状態。表・PDF・画像文書では、根拠は文字列だけでなく、ページ番号、表番号、行列位置、セル、キャプション、画像領域、レイアウト構造にまたがる。

## 主要論点

### 1. OCR精度だけではRAG品質を説明できない

OCR評価では文字単位・単語単位の正確さがまず重要になる。しかしRAGでは、「正しく読めた文字の割合」よりも、「質問に答えるためのキー情報が検索可能な形で残っているか」が重要になる。

OCR-RAG研究では、OCR由来データがRAG性能へ与える影響を体系的に扱う研究はまだ限られているとされる[2]。同研究では、OCR精度が高い場合でも、生のOCR出力をそのままRAGに入れると誤り率が増え、OCR出力を構造化した表形式へ変換すると性能が改善したと報告している[2]。これは、RAG性能がOCR精度だけでなく、後段で使える構造表現に強く依存することを示す。

評価設計では、次を分ける。

| 層 | 評価するもの | 代表的な失敗 |
|---|---|---|
| OCR | 文字・単語の正しさ | 金額、日付、固有名詞、否定語の誤認識 |
| レイアウト | 領域と読順 | 段組み混在、脚注混入、見出し欠落 |
| 表構造 | 行列・ヘッダー・セル | セル結合の崩れ、単位の紐付け消失 |
| チャンク | 検索単位 | 表の途中分断、注記と本体の分離 |
| retrieval | 必要根拠の取得 | 正しいページは取れたが正しいセルを取れない |
| grounding | 回答と根拠の対応 | 表中の別列を根拠に回答する |

### 2. formatting noiseはretrievalを静かに壊す

OHRBenchは、OCRの影響をsemantic noiseとformatting noiseに分けている[1]。semantic noiseは文字列や意味そのものの誤りで、formatting noiseは改行、表構造、読順、ブロック関係の崩れに近い。後者は人間がぱっと見て気づきにくいが、embedding、BM25、reranker、LLMの文脈利用に効く。

例として、表の「2024年」「売上」「営業利益」という見出しが本文から離れ、数値だけのチャンクが作られると、retrievalでは「営業利益」を含むチャンクが上がらない。逆に、表全体を1つの巨大チャンクにすると検索には引っかかるが、LLMへ渡す情報密度が低くなり、context precisionが下がる。

このため、PDF RAG評価では、通常の[[retrieval評価の基本]]に加えて、表・レイアウト専用のretrieval判定を置くとよい。たとえば「正しい文書を取ったか」だけでなく、「正しいページ」「正しい表」「正しい行」「正しい列」「正しいセル」「関連する注記」を段階的に見る。

### 3. 表はテキストチャンク化の例外として扱う

表は、自然文のように先頭から末尾へ読めば意味が復元できるとは限らない。列見出し、行見出し、単位、注記、脚注、セル結合、複数ページ表が意味を決める。表認識の研究領域でも、検出、構造認識、内容認識を分けて評価するのが基本である[5]。

RAG用には、表を少なくとも次の複数表現で保存する。

| 表現 | 用途 | 評価観点 |
|---|---|---|
| 元ページ画像と座標 | 人手検証、引用、監査 | 根拠追跡可能性 |
| HTML table | 行列・結合セルの保持 | grounding、LLM入力 |
| CSV/JSON | 検索、フィルタ、計算 | 数値QA、集計QA |
| 行単位テキスト | embedding検索 | retrieval recall |
| 表キャプション・注記 | 解釈条件 | unsupported claim防止 |

表の評価質問も、単純なセル抽出だけでは不足する。「A社の2024年売上は何か」だけでなく、「前年比が最も大きい項目はどれか」「脚注を踏まえると比較対象から除外すべき列はどれか」「単位は百万円か千円か」のように、構造と注記の両方を要求する問題を入れる。

### 4. PDFは「ネイティブPDF」と「画像PDF」で分ける

ネイティブPDFは内部テキストを持つが、抽出順、フォント、埋め込み文字、タグ、段組みの問題が残る。画像PDFはOCRが必要で、スキャン品質、傾き、解像度、ノイズ、手書き、古い活字の影響を受ける。

Google Document AIのEnterprise Document OCRは、PDFや画像からテキストとレイアウト情報を抽出し、ブロック、段落、行、単語、記号レベル情報、回転補正、画像品質スコアなどを扱う[7]。Azure Document IntelligenceのLayout modelも、テキスト、表、選択マーク、文書構造を抽出し、表セルには行列インデックスやヘッダー種別などを持たせる[6]。

つまり、PDF RAGの入力評価では、抽出テキストだけでなく、抽出器が返すレイアウト構造を保存し、後から失敗を再現できるようにする。とくにPDFからMarkdownへ変換する場合、見出し階層、表HTML、リスト、選択マーク、ページ境界がどう表現されたかを確認する。

### 5. grounding評価は「文字列根拠」から「位置根拠」へ拡張する

通常の[[groundingとは何か]]では、回答の主張がretrieved contextに支えられているかを見る。しかし表・PDF・画像文書では、根拠が文字列だけで閉じないことが多い。

たとえば、回答「2023年度の営業利益率は8.2%」は、営業利益と売上高の2セル、年度列、単位、計算式、脚注の組み合わせで支えられる。この場合、grounding判定は「回答文に似た文字列があるか」ではなく、根拠セルと計算過程が元文書に対応しているかを見る必要がある。

評価ログには、次を残すとよい。

- 回答内の各claim
- claimを支えるページ番号
- 表番号または図番号
- セル座標、行列インデックス、またはbounding box
- 使った注記・脚注・単位
- 生成時に渡したチャンクID
- OCR/レイアウト抽出器のバージョン

### 6. 日本語文書では古い資料、縦書き、混植、旧字体を別枠で見る

国立国会図書館の令和3年度OCRテキスト化事業では、提供するデジタル化資料の多くが画像データであり、約247万点、約2.2億画像を対象にOCRテキスト化を行った[9]。同資料は、昭和前期以前の資料が多く、既存OCRではシンプルな新刊書に比べて文字認識性能が大きく下がることを課題としている[9]。

また、国立国会図書館は、未校正テキストデータについて、OCRをかけただけのため誤字やレイアウト崩れが含まれ、文字校正がないため間違いが多数ある可能性があると説明している[10]。透明テキスト付きPDFも、見た目は元画像でも裏側のテキストが未校正なら、RAGの検索対象としては誤ったテキストになり得る[10]。

日本語PDF RAGでは、英語論文PDFとは別に、縦書き、ルビ、旧字体、異体字、表記揺れ、漢数字、和暦、縦横混在、本文と注釈の分離、句読点の欠落を評価セットへ入れる。

## 信頼できるソースの読み方

このテーマでは、ソースを次の優先順位で読む。

1. OCR-RAGを直接扱う論文: OHRBenchやOCR品質とRAG性能の関係を調べた研究は、RAGのどの段階にOCRノイズが伝播するかを見る根拠になる[1][2]。
2. Document AI論文・データセット: LayoutLMv3、DocLayNetなどは、文書理解にテキスト・画像・レイアウトの統合が必要であることを確認する材料になる[3][4]。
3. 表認識サーベイ: 表を検出、構造、内容に分ける評価軸を得るために読む[5]。
4. 公式Document AI docs: AzureやGoogleの公式資料は、実装でどの構造情報が取れるか、サービスが何を保証していないかを確認するために読む[6][7]。
5. 日本語公的資料: 国立国会図書館のOCR関連資料は、日本語・歴史資料・スキャン資料でOCR品質が落ちる現実と、未校正テキストの扱いを確認するために読む[9][10]。

注意点として、ベンダーdocsは機能説明としては強いが、特定データセット上の性能保証ではない。ブログ記事は実務上のヒントにはなるが、評価設計の主根拠にする場合は、論文・公式docs・再現可能なベンチマークと照合する。

## 日本語ソースで確認した点

日本語の信頼ソースとして、主に国立国会図書館資料を確認した。

- NDLラボの令和3年度OCRテキスト化資料では、約247万点・約2.2億画像規模のOCRテキスト化、古い資料や複雑な資料でOCR性能が下がる課題、全文検索サービスへの活用が確認できる[9]。
- 国立国会図書館の学術文献テキストデータ製作資料では、未校正OCRテキストには誤字やレイアウト崩れが含まれ、透明テキスト付きPDFのテキストも未校正である場合があることが確認できる[10]。
- これらはRAG専用資料ではないが、日本語スキャン文書をRAGの検索対象にする際、OCR済みテキストを「正しい本文」とみなしてはいけないという根拠になる。

## 限界と未解決問題

- OCR-RAG評価の標準ベンチマークはまだ成熟途上であり、OHRBenchのような研究は重要だが、すべての業務文書・日本語文書・歴史資料に一般化できるとは限らない[1]。
- 表RAGでは、HTML/CSV/JSON/画像のどの表現をLLMに渡すべきかがタスク依存である。セル抽出、計算、比較、説明生成、引用提示では最適表現が異なる。
- grounding評価では、文字列一致ではなく、ページ・座標・セル・注記・計算過程まで対応させる必要があるが、人手アノテーションコストが高い。
- OCR品質、レイアウト品質、retrieval品質、generation品質の相互作用が強く、単独メトリクスだけでは改善優先度を決めにくい。
- 日本語文書では、縦書き・旧字体・ルビ・和暦・表記揺れ・混植の評価セットが不足しやすい。

## 次に学ぶべき概念

- OCR評価: CER、WER、文字正解率、フィールド単位正解率
- Document layout analysis
- Reading order detection
- Table detection / table structure recognition / table content recognition
- TEDS、cell adjacency、表HTML評価
- PDF tagging、logical structure、透明テキスト
- Multimodal RAG / Vision-language model retrieval
- Chunking evaluation
- Context precision / context recall
- Faithfulness / groundedness
- Citation precision / citation recall
- Evidence span annotation
- Layout-aware embedding

## 関連ノート

- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「主要テーマ」に「PDF・画像文書・表のRAG評価」を追加候補。
- 「retrieval と generation の分離評価」配下に、本ノート「表・PDF・画像文書のRAG評価」を追加候補。
- 「grounding と faithfulness」配下に、表セル・ページ座標・レイアウト根拠を扱う派生項目を追加候補。
- 今後のMOCカテゴリ候補: `文書タイプ別RAG評価`、`OCR/Document AI評価`、`表・レイアウト評価`。

## 参考文献

[1] Junyuan Zhang, Qintong Zhang, Bin Wang, Linke Ouyang, Zichen Wen, Ying Li, Ka-Ho Chow, Conghui He, Wentao Zhang. 2024. "OCR Hinders RAG: Evaluating the Cascading Impact of OCR on Retrieval-Augmented Generation." arXiv:2412.02592. DOI: https://doi.org/10.48550/arXiv.2412.02592 / Paper page: https://huggingface.co/papers/2412.02592

[2] Minchae Song. 2026. "Defining the problem: The impact of OCR quality on retrieval-augmented generation performance and strategies for improvement." *Information Processing & Management*, 63(1), 104368. DOI: https://doi.org/10.1016/j.ipm.2025.104368

[3] Yupan Huang, Tengchao Lv, Lei Cui, Yutong Lu, Furu Wei. 2022. "LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking." ACM Multimedia 2022. Microsoft Research: https://www.microsoft.com/en-us/research/publication/layoutlmv3-pre-training-for-document-ai-with-unified-text-and-image-masking/ / arXiv DOI: https://doi.org/10.48550/arXiv.2204.08387

[4] Birgit Pfitzmann, Christoph Auer, Michele Dolfi, Ahmed S. Nassar, Peter Staar. 2022. "DocLayNet: A Large Human-Annotated Dataset for Document-Layout Segmentation." KDD 2022. DOI: https://doi.org/10.1145/3534678.3539043 / IBM Research: https://research.ibm.com/publications/doclaynet-a-large-human-annotated-dataset-for-document-layout-segmentation

[5] Chenglong Yu, Weibin Li, Wei Li, Zixuan Zhu, Ruochen Liu, Biao Hou, Licheng Jiao. 2024. "A survey for table recognition based on deep learning." *Neurocomputing*, 600, 128154. DOI: https://doi.org/10.1016/j.neucom.2024.128154

[6] Microsoft Learn. "Document layout analysis - Document Intelligence - Foundry Tools." Official documentation. https://learn.microsoft.com/en-us/azure/ai-services/document-intelligence/prebuilt/layout?view=doc-intel-4.0.0

[7] Google Cloud. "Enterprise Document OCR | Document AI." Official documentation. https://cloud.google.com/document-ai/docs/process-documents-ocr

[8] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. 2024. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." *Proceedings of EACL 2024: System Demonstrations*, 150-158. DOI: https://doi.org/10.18653/v1/2024.eacl-demo.16 / ACL Anthology: https://aclanthology.org/2024.eacl-demo.16/

[9] 国立国会図書館 NDLラボ. "1 令和3年度デジタル化資料のOCRテキスト化." https://lab.ndl.go.jp/data_set/ocr/r3_text/

[10] 国立国会図書館. "学術文献のテキストデータの製作." https://www.ndl.go.jp/library/supportvisual/supportvisual-02/text

## 更新ログ

- 2026-04-30: 初版作成。OCR-RAG、Document AI、表認識、Azure/Google公式Document AI docs、国立国会図書館OCR資料を確認し、表・PDF・画像文書RAGの評価観点として整理した。
