---
type: guidance
title: 専門家の採点と突き合わせてLLMジャッジを較正する手順（AgentCore）
title_original: Calibrate LLM judges with human experts using dataset generation in Amazon Bedrock AgentCore evaluation
company: AWS
industry: financial-services
cloud:
- aws
patterns:
- eval
- human-in-the-loop
- llmops
- ai-agent
components:
- Amazon Bedrock AgentCore evaluation
- Amazon Bedrock AgentCore observability
- Amazon Bedrock AgentCore runtime
- Amazon CloudWatch
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/calibrate-llm-judges-with-human-experts-using-dataset-generation-in-amazon-bedrock-agentcore-evaluation/
published_at: '2026-12-21'
---

## 概要

本番のエージェントセッションからAgentCoreのデータセットを生成し、業務専門家の採点とLLMジャッジの採点を比較して較正する手順を、保険金請求アシスタントを例に解説する。

## 設計のポイント

- 本番セッションから曖昧な入力や境界例を含む較正セットを作り、同一セッションに対する専門家とジャッジの採点を比較する。
- セッションからコピーした応答やツール呼び出しは「実際の挙動」であって正解ではないため、期待される業務結果は専門家が定義する。
- 差が大きいときだけジャッジを修正し、ジャッジとデータセットをバージョン管理して以後の変更を同じ基準で測る。

## 使いどころ

- 流暢だが業務上は誤った応答を高評価してしまうジャッジに悩むチーム。
- 保険や金融など、正誤の判断に専門知識が必要なエージェントの評価基盤づくり。
