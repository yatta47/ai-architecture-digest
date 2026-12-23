---
type: case
title: AgentCoreと実機クラウドで自然言語からモバイルテストを実行するQyrusAI
title_original: How QyrusAI lowered mobile testing costs by 79% with Amazon Bedrock AgentCore
company: QyrusAI
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- cost-optimization
- multi-model-routing
components:
- Amazon Bedrock AgentCore
- AWS Device Farm
- Amazon Bedrock
- Amazon ECS
- Amazon ElastiCache
- Amazon RDS
- Amazon S3
- Amazon CloudWatch
outcome:
  type: cost
source_id: aws-architecture-blog
source_name: AWS Architecture Blog
source_url: https://aws.amazon.com/blogs/architecture/how-qyrusai-lowered-mobile-testing-costs-by-79-with-amazon-bedrock-agentcore/
published_at: '2026-12-22'
---

## 概要

QyrusAIは、自然言語の目的をもとにエージェントが実機を操作し、画面・動画・ログを証跡として残すテスト基盤を構築した。モバイルテストのコストは79%削減できると同社は見積もっている。

## 設計のポイント

- 長時間の多段操作はセッションごとに分離されたマネージド実行環境で動かす。
- エージェントのホスティングとモデル推論を分け、タスクに応じてモデルを差し替えられるようにする。
- 合否だけでなく操作履歴と証跡を残し、リリース判断を人がレビューできるようにする。

## 使いどころ

- 画面変更でテストスクリプトの保守が重いQAチーム。
- 実機で業務の一連の流れを検証したい場合。
