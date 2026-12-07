---
type: case
title: 強化学習で生物医学DBエージェントを小型モデルへ特化
title_original: Optimize biomedical database agents on AgentCore with reinforcement learning
industry: healthcare
cloud:
- aws
patterns:
- reinforcement-learning
- ai-agent
- fine-tuning
components:
- Amazon Bedrock AgentCore
- AgentCore RL Toolkit
- Strands Agents
- Qwen3.6-27B
- Open Targets
- GWAS Catalog
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/optimize-biomedical-database-agents-on-agentcore-with-reinforcement-learning/
published_at: '2026-12-07'
---

## 概要

Open TargetsとGWAS Catalog向けのDBエージェントを強化学習で訓練し、MCPツールとして公開した事例。精度は47.8%から73.2%に上がり、フロンティアモデルのトークン使用量が75%減った。

## 設計のポイント

- 定型のDBタスクを特化小型モデルに任せる。
- 学習済みエージェントをMCPツールとして既存エージェントに接続する。

## 使いどころ

- 繰り返しの多いデータベース照会を含む研究ワークフロー。
