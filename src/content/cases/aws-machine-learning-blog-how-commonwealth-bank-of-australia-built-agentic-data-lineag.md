---
type: case
title: CBAの知識グラフとエージェントによるデータリネージ探索
title_original: How Commonwealth Bank of Australia built agentic data lineage
company: Commonwealth Bank of Australia
industry: financial-services
cloud:
- aws
patterns:
- ai-agent
- rag
components:
- Amazon Bedrock AgentCore
- Amazon Neptune Analytics
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-commonwealth-bank-of-australia-built-agentic-data-lineage/
published_at: '2026-12-07'
---

## 概要

CBAがAWS GenAIICと、ETLコードやクエリログから作った知識グラフと生成AIで、データ系譜を自然言語で調べられるCommDataIQを構築した事例。影響範囲の評価やコスト削減の機会発見を支援する。

## 設計のポイント

- 散在するETL・スケジューラ設定・ログを知識グラフに集約する。
- グラフ分析とエージェントを組み合わせ、根拠付きで検証可能な回答を返す。

## 使いどころ

- 数千のパイプラインを持つ企業でのデータ影響分析。
- 特定の担当者に依存したデータ知識の可視化。
