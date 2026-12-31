---
type: case
title: 21億ユーザーの認証基盤を支える階層型マルチエージェントAIOps
title_original: 'Samsung Account AIOps: Multiagent operations automation journey with Amazon Bedrock AgentCore'
company: Samsung Electronics
industry: cross-industry
cloud:
- aws
patterns:
- multi-agent-orchestration
- ai-agent
- human-in-the-loop
- guardrails
components:
- Amazon Bedrock AgentCore
- Amazon Bedrock
- Claude
- Amazon API Gateway
- AWS Lambda
- Amazon CloudFront
- Amazon EKS
- Amazon SQS
outcome:
  type: reliability
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-multiagent-operations-automation-journey-with-amazon-bedrock-agentcore/
published_at: '2026-12-31'
---

## 概要

Samsung AccountのSREチームが、インシデント分析・変更追跡・セキュリティレビュー・コスト最適化を担う専門エージェント群を階層構成でAgentCore上に構築した。LLMの非決定性を前提に、分析は委任しつつ本番リソース変更など高リスク操作は人の承認を必須とし、段階的に自律性を広げる。

## 設計のポイント

- Orchestratorの下にドメイン別Supervisorとサブエージェントを置き、知識とツールをドメインごとに分離する。
- Slackと同期Webの両経路をSQSで受けてOrchestratorに渡し、入口の違いを吸収する。
- 分析・要約はエージェントに任せ、取り消しが難しい本番変更は承認必須という自律の境界を先に定める。
- 可観測性・評価・ガードレールを組み込み、エージェント自体を運用対象として管理する。

## 使いどころ

- マルチリージョン・マルチアカウントのマイクロサービスを少人数で運用するSREチーム。
- 単一エージェントでは扱いきれない複数領域の運用業務を分担させたい場面。
