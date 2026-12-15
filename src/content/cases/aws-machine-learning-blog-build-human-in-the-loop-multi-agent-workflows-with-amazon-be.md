---
type: case
title: Amazonの銀行口座開設業務を人間介在型マルチエージェントで自動化
title_original: Build human-in-the-loop multi-agent workflows with Amazon Bedrock AgentCore
company: Amazon
industry: financial-services
cloud:
- aws
patterns:
- multi-agent-orchestration
- human-in-the-loop
- event-driven
- ai-agent
components:
- Amazon Bedrock AgentCore
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-human-in-the-loop-multi-agent-workflows-with-amazon-bedrock-agentcore/
published_at: '2026-12-15'
---

## 概要

Amazon FinTechが、銀行口座開設を5つの専門エージェントとイベント駆動の調整ループで自動化した事例。人が判断に残る箇所を原則化し、処理期間を新規で5〜7週から2〜3週へ短縮する見込み。

## 設計のポイント

- 計画・書類準備・銀行回答の読取・台帳更新案の作成を専門エージェントに分担させる。
- イベント駆動のリコンシリエーションループでエージェントを調整する。
- 人が介在すべき箇所を原則として定め、ワークフローに組み込む。

## 使いどころ

- 銀行・国ごとに様式が変わる書類中心の業務に向く。
- 規制対応を伴う多段承認業務の自動化に応用できる。
