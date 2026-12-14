---
type: case
title: AT&Tが通信特化の基盤モデルOTel 2.5をDatabricks上で学習・公開
title_original: 'Breaking the telco AI glass ceilings: how AT&T built Open Telco 2.5 on Databricks'
company: AT&T
industry: telecom
cloud:
- multi-cloud
patterns:
- fine-tuning
- llm-gateway
- multi-model-routing
- policy-as-code
components:
- Databricks
- Unity Catalog
- Unity Gateway
- Genie
- Serverless AI Runtime
- Hugging Face
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/breaking-telco-ai-glass-ceilings-how-att-built-open-telco-25-databricks
published_at: '2026-12-14'
---

## 概要

AT&Tが通信ドメインに特化したオープンモデル群OTel 2.5（Embedding、Reranker、Decision、LLM）を、Databricks上で学習した事例。複数のオープン/フロンティアモデルで3兆トークン超の合成データを処理し、約1兆トークンで学習した。重み・データ・ベンチマークはGSMA経由で公開している。

## 設計のポイント

- 複数プロバイダのモデルをUnity Gatewayで一元的に提供し、アクセス制御・レート制限・コスト可視化を共通化する。
- 合成データの生成に複数モデルを使い、特定モデルの偏りを避けて多モデルスコアリングで品質を担保する。
- 前処理はサーバレス、学習はサーバレスGPUで実行し、研究者がインフラを管理せずマルチクラウドで動かす。
- データ・コンテナイメージ・モデル出力をUnity Catalogで統制し、データのある場所でAI開発を行う。

## 使いどころ

- 業界固有の知識が汎用モデルに不足している領域でドメイン特化モデルを作る場面。
- 複数クラウド・複数モデルプロバイダを使い、ガバナンスとコスト管理を統一したい組織。
