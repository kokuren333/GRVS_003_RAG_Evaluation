---
title: "MOC｜RAG評価"
description: "RAG の品質と安全性を、検索、生成、根拠付け、出典帰属、評価データ、運用監視、用途別リスクに分解して検証するためのノート群。"
aliases:
  - "RAG評価 MOC"
tags:
  - vault/RAG評価
  - 種類/MOC
updated: "2026-04-30"
status: active
---

# MOC｜RAG評価

## この vault の目的

RAG の品質と安全性を、検索、生成、根拠付け、出典帰属、評価データ、運用監視、用途別リスクに分解して検証するためのノート群。

## 入口ノート

- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価レポートの書き方]]

## 分類別ノート

### 全体像・ロードマップ

- [[RAG安全性評価の最小ベンチマーク]]
- [[RAG評価におけるコストとレイテンシ]]
- [[RAG評価の全体像]]
- [[RAG評価の学習ロードマップ]]
- [[RAG評価レポートの書き方]]

### 検索評価

- [[chunking評価]]
- [[context insufficiencyの検出]]
- [[context precisionの意味]]
- [[context recallの意味]]
- [[context relevanceとanswer relevance]]
- [[embedding評価]]
- [[hybrid search評価]]
- [[multi-hop RAG評価]]
- [[query rewriting評価]]
- [[reranking評価]]
- [[retrieval failureの分類]]
- [[retrievalとgenerationを分けて評価する理由]]
- [[retrieval評価の基本]]

### 生成・根拠付け評価

- [[answer correctnessとsemantic similarity]]
- [[answer relevancyの評価]]
- [[faithfulnessと正解性の違い]]
- [[faithfulness指標の読み方]]
- [[generation failureの分類]]
- [[generation評価の基本]]
- [[groundingとは何か]]
- [[hallucinationのRAG評価]]
- [[source attributionの基礎]]
- [[unsupported claimの検出]]
- [[不明時に答えない能力]]
- [[引用付き回答は安全か]]

### 安全性・失敗モード

- [[RAGが安全性を上げる条件]]
- [[RAGが安全性を下げる条件]]
- [[RAGとファインチューニングの安全性比較]]
- [[RAG失敗事例の事後分析]]
- [[poisoned corpus評価]]
- [[source attributionの失敗パターン]]
- [[アクセス制御とRAG安全性]]
- [[プロンプトインジェクションとRAG]]
- [[合成評価データの危険]]
- [[安全性と有用性のトレードオフ]]
- [[負例と拒否ケースの重要性]]

### 評価データ・運用

- [[LLM-as-a-judgeの基礎]]
- [[LLM-as-a-judgeの限界]]
- [[RAG評価ダッシュボード設計]]
- [[freshnessと古い情報の評価]]
- [[golden datasetの設計]]
- [[オフライン評価とオンライン評価]]
- [[人間評価とLLM評価の役割分担]]
- [[継続評価と回帰テスト]]
- [[評価データセットの作り方]]
- [[評価閾値の決め方]]

### ツール・実装

- [[Azure AI FoundryのRAG評価]]
- [[DeepEvalで見るRAG評価]]
- [[LangSmithで見るRAG評価]]
- [[LlamaIndexのRAG評価]]
- [[RAG評価ツール比較]]
- [[Ragasで見るRAG評価]]
- [[TruLensで見るRAG triad]]

### 用途別評価

- [[医療RAGの評価観点]]
- [[多言語RAG評価]]
- [[数値・日付・単位のRAG評価]]
- [[日本語RAG評価の注意点]]
- [[法律RAGの評価観点]]
- [[社内ナレッジRAGの評価観点]]
- [[表・PDF・画像文書のRAG評価]]
- [[長文コンテキストLLMとRAG評価]]

## MOC更新候補

- 新規ノート作成後、この MOC の分類別ノートに追加する。
- 分類が粗くなった項目は、既存ノート数が増えた段階でサブ MOC に分割する。

## 更新ログ

- 2026-04-30: 現存ノートの実ファイルを確認し、存在するノートだけを wikilink 化して MOC を再構成。
