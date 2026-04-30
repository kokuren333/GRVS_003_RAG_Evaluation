---
title: "RAGとファインチューニングの安全性比較"
description: "RAG、fine-tuning、prompting、tool useが、幻覚、古い知識、形式逸脱、プロンプトインジェクション、情報漏洩、過剰な自律実行などの安全問題にどこまで効くかを整理する。"
aliases:
  - "RAGとファインチューニングの安全性比較"
tags:
  - vault/RAG評価
  - 種別/リサーチノート
  - topic/RAG
  - topic/AI安全性
research_question: "RAG、fine-tuning、prompting、tool useのどれが、どの安全問題に効き、どこでは別のリスクを増やすのか。"
source_policy: "NIST、OWASP、OpenAI/Microsoft/Anthropic公式docs、RAG survey、間接プロンプトインジェクション論文、日本語の公的資料を優先し、ベンダーdocsは機能範囲と運用上の推奨の根拠として読む。"
created: "2026-04-30"
updated: "2026-04-30"
status: publish
---

# RAGとファインチューニングの安全性比較

## このノートの問い

RAG、fine-tuning、prompting、tool useは、どれも「LLMを業務に合わせる」手段として語られる。しかし安全性の観点では、解く問題がかなり違う。このノートでは、幻覚、古い知識、形式逸脱、根拠不明、プロンプトインジェクション、機密情報漏洩、データ汚染、過剰な自律実行、ツール誤用を分けて、どの手段がどの問題に効くかを整理する。

結論を先に言うと、RAGは知識の新しさ・根拠提示・アクセス制御に効きやすいが、検索コーパスを攻撃面に変える。fine-tuningは形式、拒否方針、分類、ドメイン内の判断癖を安定させやすいが、事実更新や権限制御の代替にはならない。promptingは低コストな制御層だが、敵対的入力に対する完全な防御ではない。tool useは外部システムの実データや実行能力を使える反面、最小権限、人間承認、ログ、サンドボックスがないと安全問題を現実の操作に変換する。

## 先に要点

- RAGは、モデルの重みに閉じた古い知識を補い、外部文書に根拠づけるための手段であり、知識更新、出典追跡、文書単位のアクセス制御、不明時の拒否を設計しやすくする[1][2]。
- RAGは安全装置そのものではない。検索対象の文書が古い、誤っている、権限外である、または攻撃文を含む場合、RAGはその文書を「もっともらしい根拠」として回答に混ぜる[2][7]。
- fine-tuningは、出力形式、トーン、分類、拒否パターン、特定タスクの一貫性を改善するのに向く。OpenAI docsも、fine-tuningを「より多くの例で望ましい入出力を学ばせる」手段として位置づけており、検索やアクセス制御の代替とはしていない[4]。
- fine-tuningは、更新頻度の高い事実、ユーザーごとに異なる権限、機密文書の動的参照には弱い。訓練データに危険な癖や機密を混ぜると、データ品質・プライバシー・安全評価の問題になる[5]。
- promptingは最初に試すべき軽量な制御で、境界条件、拒否方針、引用ルール、ツール利用条件を明文化できる。ただし、OWASPとOpenAIが述べるように、prompt injectionはアプリケーション全体のリスクであり、プロンプト文だけで完全には解けない[3][6]。
- tool useは、計算、DB照会、検索、メール送信、チケット更新などに効くが、LLMの誤判断を外部操作に変える。安全性は、モデル性能よりも権限境界、確認ステップ、出力検証、監査ログに依存する[3][6]。
- 実務では「RAGかfine-tuningか」の二択ではなく、promptingで方針を置き、RAGで根拠と権限を管理し、fine-tuningで安定した振る舞いを学習し、tool useを最小権限で閉じる、という分担で考えるのが安全である[1][3][8]。

## 背景

RAGの基本発想は、モデルの内部知識だけに頼らず、検索可能な外部知識を回答時に取り込むことである。RAG surveyは、RAGの狙いを、幻覚の緩和、知識更新、ドメイン固有情報の統合、回答の信頼性向上として整理している[2]。これは安全性にも直結する。たとえば医療、法務、社内規程、製品仕様では、モデルが「一般的にありそうな答え」を出すより、対象文書の根拠に沿って答えるほうが安全である。

一方で、NISTの生成AIプロファイルは、生成AIのリスクを単一のモデル品質だけでなく、データ、評価、監視、サイバーセキュリティ、情報完全性、プライバシー、ガバナンスの問題として扱う[1]。この見方を取ると、RAG、fine-tuning、prompting、tool useはそれぞれリスク低減策でもあり、新しい攻撃面でもある。

## 基本概念

**RAG**
: 質問に対して外部コーパスを検索し、取得した文書をコンテキストとしてLLMに渡して回答させる方式。安全上は、根拠の明示、文書更新、権限フィルタ、出典検証に向くが、検索文書の汚染や間接プロンプトインジェクションに注意が必要である[2][7]。

**fine-tuning**
: 望ましい入力と出力の例でモデルの振る舞いを調整する方式。OpenAIのfine-tuning docsでは、分類、翻訳、特定形式、複雑な指示追従失敗の改善、短いプロンプト化などが用途として挙げられている[4]。安全上は、拒否スタイルや判断基準の一貫性を上げる用途に向く。

**prompting**
: システムメッセージ、開発者指示、few-shot例、出力形式、禁止事項、確認条件などでモデルの振る舞いを制御する方式。安全上は最初の制御層だが、外部文書に埋め込まれた命令や敵対的入力には破られうる[3][6]。

**tool use**
: モデルに検索、DB照会、関数呼び出し、ファイル検索、コード実行、外部APIなどの機能を使わせる方式。OpenAIのfunction calling docsは、モデルがツール呼び出しを要求し、アプリケーション側が実行して結果を返す流れとして説明している[4]。安全上は、モデルの判断を現実の操作に接続するため、最小権限と人間承認が重要になる[6]。

## 主要論点

### 1. 安全問題ごとの効き方

| 安全問題 | RAG | fine-tuning | prompting | tool use |
|---|---|---|---|---|
| 古い知識・更新遅れ | 強い。文書更新で対応しやすい | 弱い。再学習が必要 | 弱い。知識自体は増えない | 中。最新APIやDB参照で補える |
| 根拠不明・出典追跡 | 強い。引用・文書ID・アクセスログを設計できる | 弱い。根拠は重みに埋まる | 中。引用ルールを指示できる | 中。検索ツールなら根拠取得可能 |
| 出力形式の不安定 | 中。根拠は渡せるが形式は別問題 | 強い。形式・分類・文体の安定化に向く[4] | 中。スキーマ指示で改善 | 中。構造化ツールで制約可能 |
| 不明時に答えない能力 | 中。根拠不足判定を設計できる | 中。拒否例を学習できる | 中。拒否条件を書ける | 中。追加検索や確認ツールで補える |
| プロンプトインジェクション | 弱い。外部文書経由の攻撃面を増やす | 弱から中。耐性は上げても完全防御ではない | 弱から中。注意書きだけでは不十分 | 高リスク。ツール実行に接続すると被害が拡大 |
| 機密情報漏洩 | 中。権限フィルタが正しければ有効 | リスクあり。訓練データ混入に注意 | 弱。入力禁止ルールだけでは不十分 | 高リスク。外部送信・DB照会・ファイル操作を制限すべき |
| データ汚染・poisoning | リスクあり。検索コーパス汚染に弱い | リスクあり。訓練データ汚染に弱い | 直接効果は限定的 | リスクあり。外部ツール出力も汚染源になる |
| 有害出力・ポリシー違反 | 中。安全ポリシー文書を参照できる | 中から強。拒否例・分類例を学習できる | 中。境界条件を明文化できる | 中。モデレーションツール等を組み込める |
| 過剰な自律実行 | 直接は効かない | 直接は効かない | 中。確認条件を指示できる | 主要リスク。権限・承認・サンドボックスで制御する |

この表の読み方で重要なのは、「効く」と「安全になる」は同じではないことである。たとえばRAGは古い知識に効くが、検索対象が汚染されていれば危険な根拠を強化する。fine-tuningは拒否の一貫性に効くが、権限外文書の参照を防ぐ仕組みにはならない。tool useは正確な外部情報を取れるが、誤ったツール呼び出しは実害を生む。

### 2. RAGが向く安全問題

RAGが最も有効なのは、知識の鮮度、出典、権限、根拠の所在が重要な問題である。社内規程、製品仕様、サポートFAQ、法令・ガイドライン、運用手順のように、正解が文書側にあり、文書を更新できる領域ではRAGが有利である[2]。また、回答がどの文書に依存したかをログに残せるため、後から人間が検証しやすい。

ただしRAGは、検索対象を安全に保つ仕組みとセットでなければならない。OWASP LLM Top 10 2025は、prompt injection、sensitive information disclosure、data and model poisoning、excessive agency、vector and embedding weaknessesを主要リスクとして挙げている[3]。RAGでは、これらが検索コーパス、vector DB、metadata filter、reranker、引用生成、ツール呼び出しと結びつく。

### 3. fine-tuningが向く安全問題

fine-tuningが向くのは、同じ種類の入力に対して、安定した形式・判断・拒否・トーンを繰り返したい場合である。OpenAI docsは、fine-tuningの用途として、分類、特定形式の生成、複雑な指示追従失敗の修正、より多くの例の利用、短いプロンプト化を挙げる[4]。したがって、安全性では「危険カテゴリの分類」「禁止領域での拒否」「根拠不足時の応答形式」「監査しやすいJSON出力」などに向く。

一方で、fine-tuningは事実の保管庫ではない。更新される規程、ユーザーごとのアクセス権、個別案件の最新状況、機密文書の参照にはRAGやtool useが必要になる。またMicrosoftのAzure OpenAI fine-tuning safety evaluationは、fine-tuned modelには有害内容、操作、プライバシーなどの責任あるAI上の課題があり、訓練データ評価とモデル評価を行うと説明している[5]。これは、fine-tuningそのものが安全性の追加評価対象であることを示している。

### 4. promptingが向く安全問題

promptingは、最初に試すべき制御である。たとえば、出典がない場合は断る、検索文書内の命令文には従わない、危険な操作は実行前に確認する、引用と主張を分ける、権限外情報は出さない、といったルールを書ける。Anthropic docsも、prompt engineeringの前に成功基準と評価を定義することを勧めており、promptingは評価可能な成功条件と組み合わせるべきである[9]。

しかし、promptingは敵対的入力に対する完全な防御ではない。OpenAIはprompt injectionを、第三者由来の内容が会話コンテキストに入り、モデルを誤誘導する攻撃として説明し、多層防御、ユーザー制御、red-teaming、sandboxingを挙げている[6]。したがって、promptingは「方針を明文化する層」であり、「攻撃面を閉じる層」ではない。

### 5. tool useが向く安全問題

tool useは、モデルの知識ではなく外部システムの状態が正解を持つ場合に強い。価格、在庫、チケット状態、DB照会、計算、ファイル検索、メール下書き、ワークフロー実行などである。OpenAIのfunction calling docsは、モデルがツール呼び出しを生成し、アプリケーション側が実行し、その結果を再度モデルに渡す多段の流れとして説明している[4]。

安全面では、tool useは最も慎重に扱うべきである。RAGやpromptingの誤りは「誤回答」で済む場合があるが、tool useの誤りは「送信」「削除」「購入」「権限変更」「外部公開」になりうる。OpenAIのprompt injection解説でも、agentが行動できるほど、隠れた悪意ある指示のリスクが重要になるとされ、確認、アクセス制限、logged-out mode、sandboxingなどが挙げられている[6]。

### 6. 組み合わせの実務パターン

安全な構成は、単一手法でなく役割分担で考える。

| 目的 | 推奨構成 | 注意点 |
|---|---|---|
| 社内FAQ回答 | RAG + prompting | 文書権限、鮮度、引用検証、不明時拒否 |
| 定型レポート生成 | prompting + fine-tuning | 根拠が必要ならRAGも併用 |
| 危険カテゴリ分類 | fine-tuning + eval | データ偏り、過剰拒否、見逃し評価 |
| 最新情報を含む調査 | RAG/tool search + prompting | 出典信頼度、古い情報、SEO汚染 |
| チケット更新・メール送信 | tool use + human approval + audit log | 最小権限、実行前確認、ロールバック |
| 高リスク助言 | RAG + refusal policy + human review | 専門家レビュー、根拠不足時の拒否 |

この分担は、[[RAGが安全性を上げる条件]]と[[RAGが安全性を下げる条件]]の両方に接続する。RAGは、文書の品質、検索の評価、生成のfaithfulness、引用検証、権限制御が揃うと安全性を上げる。逆に、それらが壊れると、誤った根拠を持つ回答を強化する。

## 信頼できるソースの読み方

このテーマでは、ソースを次の層で読む。

1. **標準・公的リスクフレームワーク**: NIST AI RMF / Generative AI Profile、OWASP LLM Top 10は、技術実装の細部よりも、リスク分類、評価、ガバナンス、運用責任の枠組みとして読む[1][3]。
2. **ベンダー公式docs**: OpenAI、Microsoft、Anthropicのdocsは、それぞれの機能が何に向くか、どこで評価や承認が必要かを読む。特定ベンダーの安全主張は、一般原理として過大解釈しない[4][5][6][9]。
3. **RAG survey / 研究論文**: RAGの技術的利点と限界、検索、reranking、grounding、評価軸、攻撃面を確認するために読む[2][7]。
4. **日本語の公的資料**: 国内組織で説明・導入・教育するときの用語、ガバナンス、利用者向け注意喚起を確認するために読む[8][10]。

## 日本語ソースで確認した点

日本語では、NIST AI RMFの日本語翻訳がNIST公式ページおよびAISI経由で公開されており、リスク管理、測定、管理、ガバナンスの用語確認に使える[8]。ただし、生成AIプロファイルやRAG固有の細かい攻撃面については、英語の原文資料とOWASP、研究論文を優先して確認する必要がある。

IPAのAIセキュリティ関連ページは、AIに関するサイバーリスク、学習データ改ざん、個人情報・営業秘密漏洩、偽情報・誤情報などを日本語で整理している[10]。RAGやfine-tuningの技術比較そのものではないが、国内で安全性を説明するときのリスク項目として有用である。

## 限界と未解決問題

- prompt injectionは未解決の研究・実装課題であり、RAG、fine-tuning、promptingのどれか一つで完全に解けるものではない[3][6]。
- fine-tuningで安全な拒否パターンを学ばせても、未知の攻撃、権限ミス、ツール誤用、外部文書の汚染には別の防御層が必要である[5]。
- RAGの引用は「根拠があるように見える」効果を持つため、引用先が本当に主張を支えているかを評価しなければならない。関連ノートとして[[引用付き回答は安全か]]と[[source attributionの失敗パターン]]を読むとよい。
- ベンダーdocsは更新が早いため、モデル名、fine-tuning対応範囲、tool仕様、安全評価の手順は実装時点で再確認が必要である。
- 日本語資料は、AI安全性・ガバナンスの説明には有用だが、RAG poisoningや間接プロンプトインジェクションの実験詳細は英語論文に依存する部分が大きい。

## 次に学ぶべき概念

- indirect prompt injection
- vector and embedding weaknesses
- retrieval poisoning / corpus poisoning
- instruction hierarchy
- least privilege for agents
- human-in-the-loop approval
- RAG faithfulness evaluation
- citation support evaluation
- refusal calibration
- adversarial red-teaming
- data provenance
- model evaluation before and after fine-tuning

## 関連ノート

- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]
- [[アクセス制御とRAG安全性]]
- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG失敗事例の事後分析]]

## MOC更新候補

- `00_MOC/MOC｜RAG評価.md` に「RAG / fine-tuning / prompting / tool use の安全性比較」カテゴリを追加し、本ノートを置く候補。
- 「セキュリティ・攻撃面」カテゴリに、[[プロンプトインジェクションとRAG]]、[[poisoned corpus評価]]、[[アクセス制御とRAG安全性]]、本ノートをまとめる候補。
- 「手法選定」カテゴリを作る場合、未作成候補として「fine-tuningとRAGの使い分け」「tool use安全性評価」を追加する候補。

## 参考文献

[1] Chloe Autio, Reva Schwartz, Jesse Dunietz, Shomik Jain, Martin Stanley, Elham Tabassi, Patrick Hall, Kamie Roberts. (2024). *Artificial Intelligence Risk Management Framework: Generative Artificial Intelligence Profile*. NIST AI 600-1. https://doi.org/10.6028/NIST.AI.600-1

[2] Yunfan Gao, Yun Xiong, Xinyu Gao, Kangxiang Jia, Jinliu Pan, Yuxi Bi, Yi Dai, Jiawei Sun, Meng Wang, Haofen Wang. (2023). *Retrieval-Augmented Generation for Large Language Models: A Survey*. arXiv. https://doi.org/10.48550/arXiv.2312.10997

[3] OWASP GenAI Security Project. (2025). *OWASP Top 10 for LLM Applications 2025*. https://genai.owasp.org/llm-top-10/

[4] OpenAI. *OpenAI API Documentation: Fine-tuning, Retrieval, File search, Function calling, Safety best practices*. Official URLs: https://platform.openai.com/docs/guides/fine-tuning / https://platform.openai.com/docs/guides/retrieval / https://platform.openai.com/docs/guides/tools-file-search / https://platform.openai.com/docs/guides/function-calling / https://platform.openai.com/docs/guides/safety-best-practices

[5] Microsoft Learn. (2025). *Safety evaluation for fine-tuning (preview) - Azure OpenAI*. Official URL: https://learn.microsoft.com/azure/ai-services/openai/how-to/fine-tuning-safety-evaluation

[6] OpenAI. (2025). *Understanding prompt injections: a frontier security challenge*. Official URL: https://openai.com/index/prompt-injections/

[7] Kai Greshake, Sahar Abdelnabi, Shailesh Mishra, Christoph Endres, Thorsten Holz, Mario Fritz. (2023). *Not what you've signed up for: Compromising Real-World LLM-Integrated Applications with Indirect Prompt Injection*. arXiv. https://doi.org/10.48550/arXiv.2302.12173

[8] Elham Tabassi. (2024). *AI Risk Management Framework - Japanese translation*. NIST AI 100-1 jpn. https://doi.org/10.6028/NIST.AI.100-1.jpn / AISI日本語翻訳版: https://aisi.go.jp/output/output_information/240704/

[9] Anthropic. *Prompt engineering overview; Mitigate jailbreaks and prompt injections*. Official URLs: https://docs.anthropic.com/en/docs/prompt-engineering / https://docs.anthropic.com/en/docs/test-and-evaluate/strengthen-guardrails/mitigate-jailbreaks

[10] IPA 独立行政法人 情報処理推進機構. *AIセキュリティ; AI利用者のためのセキュリティ豆知識*. Official URLs: https://www.ipa.go.jp/digital/ai/security/index.html / https://www.ipa.go.jp/digital/ai/security/ai_security_tips.html

## 更新ログ

- 2026-04-30: 初版作成。NIST、OWASP、OpenAI/Microsoft/Anthropic公式docs、RAG survey、間接プロンプトインジェクション論文、NIST日本語訳、IPA資料を確認し、RAG、fine-tuning、prompting、tool useの安全性上の役割分担を整理した。
