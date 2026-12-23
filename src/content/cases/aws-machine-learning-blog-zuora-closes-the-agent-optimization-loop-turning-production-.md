---
type: case
title: 本番トレースを再現環境にしマルチターンRLで障害トリアージエージェントを改善
title_original: 'Zuora closes the agent optimization loop: Turning production traces for agentic RL with Amazon Bedrock AgentCore
  and Amazon SageMaker AI'
company: Zuora
industry: cross-industry
cloud:
- aws
patterns:
- reinforcement-learning
- ai-agent
- eval
- prompt-optimization
components:
- Amazon Bedrock AgentCore
- Amazon SageMaker AI
- Qwen3.6-27B
- Claude Sonnet 4.5
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/zuora-closes-the-agent-optimization-loop-turning-production-traces-for-agentic-rl-with-amazon-bedrock-agentcore-and-amazon-sagemaker-ai/
published_at: '2026-12-22'
---

## 概要

Zuoraは障害トリアージエージェントをオープンウェイトモデルへ移すため、本番トレースから再現環境を作り、プロンプト最適化とマルチターン強化学習を行った。P2インシデントの再現率はオンライン評価で45.3%から93.3%に向上した。

## 設計のポイント

- 本番トレースからツール応答と凍結DBを再構築し、同じツールインターフェースで再生できる模擬環境を作る。
- 重みを変えないプロンプト最適化を先に行い、その後に強化学習で挙動を調整する。
- 人手ラベルがないため現行本番モデルの判定を基準にし、シャドー実行で安全に比較する。

## 使いどころ

- 商用モデルのエージェントを小型のオープンモデルへ置き換えたいチーム。
- 刻々と変わるDBを扱うエージェントをオフラインで評価・学習したい場合。
