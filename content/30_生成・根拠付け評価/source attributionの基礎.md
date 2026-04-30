---
title: "source attributionの基礎"
description: "RAG回答に出典を付ける意味、引用粒度、チャンクID、ページ番号、URL、DOI、引用位置を整理する。"
aliases:
  - "source attribution"
  - "出典付与"
  - "回答の根拠提示"
tags:
  - "vault/RAG評価"
  - "topic/RAG"
  - "topic/source-attribution"
research_question: "RAGやLLM回答に出典を付けるとは何を保証し、どの粒度でどの識別子を残すべきか。"
source_policy: "RAG原論文、ACL/CLの引用評価研究、OpenAI/LlamaIndex/AWSの公式ドキュメント、日本語の著作権・DOI・参照文献資料を優先した。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# source attributionの基礎

## このノートの問い

RAGやLLM回答で「出典を付ける」とは、単に参考文献リストを末尾に置くことではなく、回答中の各主張がどの取得文書・どの箇所に支えられているかを読者や評価器が追跡できるようにすることである。このノートでは、引用粒度、チャンクID、ページ番号、URL、DOI、引用位置を、実装と評価の両面から整理する。

## 先に要点

- source attribution は「回答の外部世界に関する主張が、特定済みの独立ソースで検証できるか」を扱う。AISは、生成文を独立した提供ソースに照らして評価する枠組みとして定義されている[1]。
- RAGは外部知識を検索して生成に使うため、精度だけでなく provenance、つまり判断や回答の出所を示すことが重要になる。RAG原論文も、知識の操作、provenance、知識更新を課題として明示している[2]。
- 実装では「回答文全体に参考文献を付ける」より、「回答の部分文字列 span」と「取得チャンク、文書URI、ページ、文字位置、チャンクID」を対応させる方が検証しやすい。AWS Bedrock の Citation API は、引用が生成応答とソース文書の traceability を提供し、位置情報として文字位置・ページ番号・チャンク識別子を持てると説明している[3]。
- 引用粒度は小さいほど検証しやすいが、断片化しすぎると前後文脈を失う。LlamaIndex の CitationQueryEngine は `citation_chunk_size` と `citation_chunk_overlap` で引用ソースの粒度を調整する設計になっている[4]。
- DOIは論文・学術資料の安定識別子として優先する。国立国会図書館は DOI を電子データに付与される国際的識別子と説明し、`https://doi.org/` を付けることでURLとして機能するとしている[5]。
- 日本語文献では、引用・参照の「所在をたどれる正式な情報」を省略しないことが重要である。J-STAGE FAQ は、引用文献を個別に参照しても内容がわかるよう正式な文献情報を書くこと、DOI追記を推奨すること、URLは半角で記入することを示している[6]。

## 背景

LLM回答の出典表示には、少なくとも三つの目的がある。第一に、読者が事実確認できるようにすること。第二に、評価者が「回答の主張」と「根拠箇所」の対応を判定できるようにすること。第三に、運用者が誤答をデバッグし、検索、チャンク分割、プロンプト、生成のどこで失敗したかを切り分けられるようにすることである。

RAGでは、検索器が外部文書を取得し、生成器がその文脈を使って回答する。RAGASは、RAG評価を「検索器が関連し焦点の合った文脈を取れるか」「LLMがその文脈を faithful に使えるか」「生成品質は十分か」という複数次元の問題として整理している[7]。したがって、source attribution は「見栄えのよい脚注」ではなく、検索結果と生成文の対応を残す評価・監査データである。

## 基本概念

**source attribution**

回答中の主張を、識別可能なソースへ結び付けること。研究上は attribution、grounding、faithfulness、support、citation quality など近い語があるが、ここでは「読者・評価者が根拠を再確認できる出典対応」として扱う。

**引用位置**

回答テキスト内で、どの部分に引用が対応するかを示す位置。文末の `[1]` だけでも人間には読めるが、APIや評価ログでは `answer_span_start` / `answer_span_end` のような文字オフセットを持たせると、後から自動評価やUIハイライトに使える。Amazon Bedrock Knowledge Bases は、引用オブジェクトに生成応答部分の `span` と、取得参照の content、metadata、URI/URL location を含める構造を示している[8]。

**引用粒度**

出典を文書単位、ページ単位、節単位、チャンク単位、文単位のどこで示すか。粒度が粗いと「この文書のどこにあるか」が不明になり、粒度が細かすぎると必要な前後文脈を失う。実務上は、読者に見せる引用はページ・節・URLアンカー程度、評価ログにはチャンクID・文字位置・抽出テキストを残す二層構造が扱いやすい。

**チャンクID**

検索インデックス内の分割単位を一意に示すID。例: `doc_id=policy_2024_pdf`, `chunk_id=policy_2024_pdf:p12:c03`, `page=12`, `char_start=3450`, `char_end=4120`。チャンクIDだけでは読者に意味が伝わりにくいため、表示用にはタイトル、ページ、URL、DOIを併記する。

**URLとDOI**

URLは現在の所在を示す。DOIは永続識別子として文献やデジタル資料を同定し、`https://doi.org/{DOI}` の形で解決できる[5]。RAG実装では、学術論文なら DOI URL、行政・仕様・公式ドキュメントなら公式URL、社内文書なら文書管理システムの安定URLや版IDを優先する。

**ページ番号**

PDF、書籍、長い報告書ではページ番号が検証の要になる。ただし PDF の物理ページ、印刷ページ、抽出器が返すページ番号がずれることがある。実装ログには `page_label` と `pdf_page_index` を分けて持つとよい。

## 主要論点

### 1. 出典表示は「文献リスト」ではなく「主張と根拠の対応」である

回答末尾に参考文献を並べるだけでは、どの主張がどのソースに支えられているかが曖昧になる。AISは、外部世界に関するNLG出力を「独立した提供ソースに対して検証する」ことを中心に置く[1]。したがって、source attribution の最低単位は「回答内の検証可能な主張」と「根拠箇所」のペアである。

### 2. 引用粒度は用途別に分ける

ユーザー向けUIでは、引用が多すぎると読みづらい。一方、評価・監査では、粗い文書単位の引用だけでは unsupported claim を見つけにくい。現実的には次の二層に分ける。

| 用途 | 推奨粒度 | 例 |
|---|---|---|
| 読者向け表示 | 文・段落に脚注、文書タイトル、ページ、URL/DOI | `...である[3]`、脚注で p.12 |
| 評価・監査ログ | answer span、source chunk、page、char offsets、retrieval score | `span=42-81`, `chunk_id=docA:p12:c03` |

LlamaIndex の CitationQueryEngine が citation chunk size を明示的なパラメータにしているのは、引用ソースの粒度が品質と検証性に影響するためである[4]。

### 3. 引用は「取得した」だけでは不十分

RAGで関連文書を取得していても、生成文がその文書に支えられているとは限らない。Yue et al. は、LLMが外部参照を使って主張を支える流れが増える一方で、生成文が引用先に完全に支持されるかの評価は未解決問題だと述べ、attribution error の類型と自動評価を検討している[9]。したがって、検索評価の context precision/recall と、生成評価の faithfulness/attribution は分けて見る必要がある。

### 4. チャンクIDは運用上の識別子であり、引用表示の代替ではない

チャンクIDはデバッグと再現に必要だが、読者がそれだけで出典をたどることはできない。チャンクIDは、少なくとも `source_document_id`、`title`、`version`、`page`、`section`、`url_or_doi` と結び付けるべきである。文書更新がある場合は、同じURLでも内容が変わるため、取得日時、版、ハッシュ、インデックス作成日時も残す。

### 5. 引用位置は answer span と source span の両方を持つ

引用位置には二種類ある。ひとつは回答中の引用対象範囲、もうひとつはソース中の根拠範囲である。前者は「回答のどの文を検証するか」、後者は「ソースのどの箇所を見るか」を示す。AWSの Citation 型は、生成応答とソース文書の traceability を説明し、ソース位置として文字位置、ページ番号、チャンク識別子を含め得るとする[3]。

### 6. 日本語・法務文脈では「出所明示」と混同しない

日本の著作権法上の引用では、公表された著作物を公正な慣行に合致し正当な範囲内で利用できるという第32条と、一定の場合に合理的な方法・程度で出所を明示すべきという第48条が関係する[10]。ただし、RAGの source attribution は著作権法上の適法引用を自動的に満たすものではない。短い根拠表示、要約、検索ログ、UI脚注はそれぞれ法的な「引用」とは別に検討する必要がある。

## 信頼できるソースの読み方

この分野では、ソース種別ごとに読むべき点が違う。

| ソース種別 | 強い点 | 注意点 |
|---|---|---|
| RAG原論文・サーベイ | RAGが外部知識、provenance、知識更新を扱う背景を確認できる | 現代のプロダクトAPIの引用仕様までは直接示さない |
| AIS・ALCE・AttrScore等の評価研究 | 「引用が正しい」とは何かを評価問題として定義する | ベンチマーク設定と実運用文書では失敗モードが異なる |
| OpenAI/LlamaIndex/AWS公式docs | 実装上のメタデータ、チャンク、annotation、citation構造を確認できる | API仕様は変わるので参照日とバージョン管理が必要 |
| J-STAGE/NDL/CRIC等の日本語資料 | DOI、参照文献、出所明示の日本語実務を確認できる | RAG固有の評価語彙は英語文献で補う必要がある |

## 日本語ソースで確認した点

日本語資料では、RAG固有の source attribution 研究は英語文献ほど多く見つからなかった。その代わり、参照文献・DOI・出所明示に関する信頼できる資料を確認した。

- 国立国会図書館は DOI を国際的識別子として説明し、`https://doi.org` を付けることでURLとして機能すると説明している[5]。RAGの文献引用でも DOI URL を優先する根拠になる。
- J-STAGE FAQ は、引用文献は個別に参照して内容がわかる正式な文献情報を書くこと、DOIの追記を推奨すること、URLは半角で記入することを示している[6]。
- SIST 02 2007年版についての解説は、印刷媒体と電子媒体の双方に対応できる参照文献記述を意図して改訂されたことを説明している[11]。
- CRIC掲載の著作権法条文では、第32条の引用要件と第48条の出所明示義務を確認できる[10]。RAGの脚注は「検証可能性」のための設計であり、著作権上の引用要件とは別に扱う必要がある。

## 限界と未解決問題

- 自動評価器が「この引用は支持している」と判定しても、専門領域では人間の評価が必要な場合がある。Yue et al. も、attributionの自動評価には有望な信号と課題があると位置づけている[9]。
- ひとつの回答文が複数ソースの合成で成り立つ場合、単一チャンクへの脚注では支えきれない。
- PDF抽出、OCR、表、画像、脚注、数式では、ページ番号や文字オフセットが安定しないことがある。
- URLはリンク切れや内容変更が起こる。DOI、版ID、取得日時、アーカイブURL、文書ハッシュを併用する設計が必要になる。
- 出典付き回答は、出典があるように見えるだけで信頼感を過剰に高める危険がある。引用先が実際に主張を支持するかを評価する工程が欠かせない。

## 次に学ぶべき概念

- grounding
- faithfulness
- AIS（Attributable to Identified Sources）
- ALCE（Automatic LLMs' Citation Evaluation）
- citation precision / citation recall
- context precision / context recall
- answer span と source span
- チャンク分割戦略
- PDFページ番号とページラベル
- DOI、URI、URL、永続識別子
- JATS / XMLにおける引用文献メタデータ

## 関連ノート

- [[source attributionの失敗パターン]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` の「source attribution と引用の信頼性」配下に本ノートを追加する候補。
- 将来 `RAG評価/引用評価` または `RAG評価/source attribution` の小分類を作る場合、本ノートを基礎ノートとして配置する候補。
- 関連候補として、AIS、ALCE、RAGAS、faithfulness、grounding、citation precision / recall のノートが増えたら相互リンクを検討する。

## 参考文献

[1] Hannah Rashkin, Vitaly Nikolaev, Matthew Lamm, Lora Aroyo, Michael Collins, Dipanjan Das, Slav Petrov, Gaurav Singh Tomar, Iulia Turc, David Reitter. "Measuring Attribution in Natural Language Generation Models." Computational Linguistics, 49(4):777-840, 2023. DOI: https://doi.org/10.1162/coli_a_00486

[2] Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Kuttler, Mike Lewis, Wen-tau Yih, Tim Rocktaschel, Sebastian Riedel, Douwe Kiela. "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks." NeurIPS 2020. https://proceedings.neurips.cc/paper/2020/hash/6b493230205f780e1bc26945df7481e5-Abstract.html

[3] Amazon Web Services. "Citation - Amazon Bedrock API Reference." https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_Citation.html

[4] LlamaIndex. "CitationQueryEngine - LlamaIndex Documentation." https://docs.llamaindex.ai/en/stable/api_reference/query_engine/citation/

[5] 国立国会図書館. 「国立国会図書館におけるDOI付与」. https://www.ndl.go.jp/dlib/cooperation/doi

[6] J-STAGE. 「FAQ（J-STAGE登載機関向け）」. https://www.jstage.jst.go.jp/static/pages/FAQs/TAB2/-char/ja

[7] Shahul Es, Jithin James, Luis Espinosa Anke, Steven Schockaert. "RAGAs: Automated Evaluation of Retrieval Augmented Generation." EACL 2024 System Demonstrations, pp.150-158. https://aclanthology.org/2024.eacl-demo.16/

[8] Amazon Web Services. "Query a knowledge base and generate responses based off the retrieved data - Amazon Bedrock." https://docs.aws.amazon.com/bedrock/latest/userguide/kb-test-retrieve-generate.html

[9] Xiang Yue, Boshi Wang, Ziru Chen, Kai Zhang, Yu Su, Huan Sun. "Automatic Evaluation of Attribution by Large Language Models." Findings of ACL: EMNLP 2023. DOI: https://doi.org/10.18653/v1/2023.findings-emnlp.307

[10] 公益社団法人著作権情報センター（CRIC）. 「著作権法」国内法令 著作権データベース. https://www.cric.or.jp/db/domestic/a1_index.html

[11] 古谷実. 「改訂された『参照文献の書き方』―SIST 02 2007年版について―」情報管理, 50(3), 155-161, 2007. DOI: https://doi.org/10.1241/johokanri.50.155

## 更新ログ

- 2026-04-30: 初版作成。RAG実装docs、引用評価研究、日本語のDOI・参照文献・出所明示資料を確認し、引用粒度とメタデータ設計を整理した。
