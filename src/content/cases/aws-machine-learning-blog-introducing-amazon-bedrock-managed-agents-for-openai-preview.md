---
type: announcement
title: OpenAIモデルの長時間エージェントをAWS管理のループで動かすAmazon Bedrock Managed Agents（プレビュー）
title_original: Introducing Amazon Bedrock Managed Agents for OpenAI (preview)
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- context-engineering
- multi-agent-orchestration
- unified-runtime
components:
- Amazon Bedrock
- Amazon Bedrock Managed Agents for OpenAI
- OpenAI Codex harness
- Amazon Bedrock AgentCore gateway
- AWS IAM
- AWS CloudTrail
- Model Context Protocol (MCP)
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/
published_at: '2026-12-28'
---

## 概要

AWSが、OpenAIのCodexハーネスをBedrock上のマネージド機能として実行するAmazon Bedrock Managed Agents for OpenAIをプレビュー公開した。エージェントループ、セッション状態、コンテキスト圧縮はサービス側が担い、ツール実行は利用者が管理する計算環境で行う。請求書を発注書と照合するエージェントを例に仕組みを解説している。

## 設計のポイント

- エージェントループとセッション保存はマネージド側、コマンドやローカルツールの実行は利用者管理の環境、という形で責務を分離する。
- 実行環境はアウトバウンド接続のexec serverでサービスにつなぎ、インバウンドポートを開けずに済ませる。
- 請求書1件やサポート案件1件のように、文脈を共有する作業単位ごとに1セッションを割り当て、無関係な作業には新しいセッションを使う。
- APIキーではなくIAMロールとSigV4署名で認可し、CloudTrailで記録できるようにして既存の権限・監査の仕組みに載せる。

## 使いどころ

- コードベース調査、文書処理、契約レビューなど、数分から数時間かけて多数のツール呼び出しを行うエージェントを作りたいチーム。
- オーケストレーションやセッションストアを自前で運用せず、ツールとデータの管理は手元に残したい組織。
- すでにOpenAIのAPIで開発しており、AWSのID・監査の枠組みの中で同様のパターンを使いたいチーム。
