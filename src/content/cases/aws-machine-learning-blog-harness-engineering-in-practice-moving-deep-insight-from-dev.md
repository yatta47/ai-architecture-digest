---
type: guidance
title: 本番マルチエージェントを支えるハーネス設計（ワークロード分離・外部ストレージ・多層防御）
title_original: 'Harness engineering in practice: moving Deep Insight from development to production'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- multi-agent-orchestration
- defense-in-depth
- context-engineering
components:
- Amazon Bedrock AgentCore
- Model Context Protocol
outcome:
  type: reliability
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/harness-engineering-in-practice-moving-deep-insight-from-development-to-production/
published_at: '2026-12-15'
---

## 概要

CSVからDOCXレポートを作るマルチエージェント「Deep Insight」を題材に、本番運用に必要な実行環境（ハーネス）の設計を解説する3部作の最終回。ワークロード分離、外部ストレージ、多層セキュリティが柱。

## 設計のポイント

- 推論・ツール実行・ストレージ・セキュリティ制御の責務を分離して構成する。
- 長時間セッションの状態を外部ストレージに退避し再現性を確保する。
- ツールとデータへのアクセス権限を層ごとに絞る。

## 使いどころ

- PoCを抜けてエージェントを本番化するチームの設計指針になる。
- プロンプトインジェクションなど脅威モデルを踏まえた権限設計の参考になる。
