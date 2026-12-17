---
type: case
title: SeviiがAmazon Bedrockで自律型サイバー防御エージェントを構築
title_original: How Sevii builds autonomous cyber defense agents with Amazon Bedrock
company: Sevii
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- guardrails
- human-in-the-loop
- event-driven
components:
- Amazon Bedrock
- Amazon Bedrock AgentCore
- Amazon MSK
- AWS Lambda
- Amazon EC2
- AWS IAM
- AWS PrivateLink
- CrowdStrike Falcon
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-sevii-builds-autonomous-cyber-defense-agents-with-amazon-bedrock/
published_at: '2026-12-16'
---

## 概要

脅威の調査から修復までをエージェントが実行する自律防御プラットフォームの事例。Amazon Bedrock上の複数モデルを使い、顧客が定めた権限を超える操作は人の承認を求める。

## 設計のポイント

- 資産を分類し、資産クラスごとにエージェントが自律実行できる操作を定義する。
- 権限外の操作は計画を提示して承認を求め、停止とロールバックの手段を人に残す。
- モデル非依存の構成にして、推論モデルを差し替えても運用と検索機能を保つ。

## 使いどころ

- アラート量に調査が追いつかないSOCの自動化検討に向く。
- 自律修復を導入する際のセキュリティ統制の評価に使える。
