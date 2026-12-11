---
type: announcement
title: Bedrock上でエージェントループとセッション状態を丸ごと管理するClaude Managed Agents
title_original: Introducing Claude Managed Agents for Amazon Bedrock (preview)
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- guardrails
components:
- Claude Managed Agents
- Amazon Bedrock
- Amazon Bedrock AgentCore
- AWS IAM
- AWS PrivateLink
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-claude-managed-agents-for-amazon-bedrock-preview/
published_at: '2026-12-11'
---

## 概要

Amazon Bedrock向けにClaude Managed Agentsがプレビュー提供され、エージェントループ・セッション状態管理・サンドボックス基盤をAWSがマネージドで運用する。ツール実行は顧客管理の環境（AgentCore runtimeまたは自前コンピュート）で行い、IAMやPrivateLinkなど既存のAWS統制をそのまま使える。

## 設計のポイント

- 制御プレーン（ループ・履歴・メモリ）をマネージドにし、ツール実行は顧客環境のツールランナーに分離する。
- Agent / Environment / Session / Eventsの4要素でモデル・実行場所・会話・進捗を分けて扱う。
- ツールランナーが外向き接続のみで動くため、受信ポートを開けずに済む。
- セッションごとにコンテナを分けIAMロールを割り当て、隔離と最小権限を実現する。

## 使いどころ

- エージェントのループ基盤を自作せずに本番運用したいチーム。
- 既存のIAM/PrivateLink統制下でエージェントを動かしたい企業。
- 長時間動く自律エージェントのセッション管理を任せたい場面。
