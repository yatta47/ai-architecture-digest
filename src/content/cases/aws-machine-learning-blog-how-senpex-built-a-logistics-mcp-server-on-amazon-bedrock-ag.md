---
type: case
title: 配送現場が自然言語でSLAリスクを照会できる物流MCPサーバー
title_original: How Senpex built a logistics MCP server on Amazon Bedrock AgentCore
company: Senpex
industry: logistics
cloud:
- aws
patterns:
- ai-agent
- text-to-sql
- rag
- guardrails
components:
- Amazon Bedrock AgentCore
- Amazon Bedrock
- Amazon Bedrock Knowledge Bases
- Amazon Bedrock Guardrails
- Amazon Redshift
- Claude
- FastMCP
- Auth0
- Amazon EventBridge
- AWS Lambda
- Amazon SQS
- Terraform
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-senpex-built-a-logistics-mcp-server-on-amazon-bedrock-agentcore/
published_at: '2026-12-30'
---

## 概要

ラストマイル配送のSenpexが、AgentCore上のMCPサーバーで配車担当者がSQLなしに運用データを照会できるようにした。開発者に依頼して数分〜数時間かかっていた回答が多くの場合60秒以内になり、ドライバー評価の定期算出も自動化している。

## 設計のポイント

- MCPサーバーをマネージドランタイムに載せ、MCP対応クライアントをそのままUIとして使う。
- 自然言語からのSQL生成は、厳選したクエリ例とスキーマ文脈を与えたSQLナレッジベースに任せる。
- 実行したSQLを回答と一緒に表示し、利用者が結果を検証できるようにする。
- 定型の評価算出は対話型ツールと分け、スケジュール実行のパイプラインにする。

## 使いどころ

- データ担当への依頼待ちで現場の判断が遅れている物流・オペレーション部門。
- 既存のデータウェアハウスを活かして、認証付きのセルフサービス分析を追加したいチーム。
