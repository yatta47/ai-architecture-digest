---
type: case
title: Carbon Arcのエージェントによるデータパイプライン自動構築
title_original: How Carbon Arc builds data pipelines in hours with Amazon Bedrock AgentCore
company: Carbon Arc
industry: financial-services
cloud:
- aws
patterns:
- ai-agent
- ci-cd
- human-in-the-loop
components:
- Amazon Bedrock AgentCore
- Apache Spark
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-carbon-arc-builds-data-pipelines-in-hours-with-amazon-bedrock-agentcore/
published_at: '2026-12-07'
---

## 概要

Carbon ArcがAgentCore上のMACARONでパイプラインコードを約2.5時間、モデル費用約23ドルで生成する構成。新データ提供までの期間が中央値59日から最短4日に縮んだ。

## 設計のポイント

- エージェント基盤を共通化し、デプロイと観測を統一する。
- 人間はレビューと承認に集中する。

## 使いどころ

- データ連携の開発が属人的で遅い事業者。
