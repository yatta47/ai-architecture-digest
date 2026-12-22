---
type: case
title: レガシーETL移行を担う専門エージェントのパイプライン（SnapLogic SLIM）
title_original: Legacy ETL migration with SnapLogic and Amazon Bedrock AgentCore
company: SnapLogic
industry: cross-industry
cloud:
- aws
patterns:
- multi-agent-orchestration
- ai-agent
components:
- Amazon Bedrock
- Amazon Bedrock AgentCore runtime
- Amazon S3
- Amazon Aurora PostgreSQL
- AWS Secrets Manager
- Amazon CloudWatch
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/legacy-etl-migration-with-snaplogic-and-amazon-bedrock-agentcore/
published_at: '2026-12-21'
---

## 概要

SnapLogicは、InformaticaやDataStageの統合ワークフローを解析し、同社の新パイプラインへ生成・テスト・文書化するSLIMをBedrock AgentCore上に構築した。初期の顧客の声では、移行コストが最大80%、期間が約50%削減されたとしている。

## 設計のポイント

- 解析・計画・生成・テスト・リリースの5フェーズに分け、各工程を専門エージェントに担当させる。
- 1対1の行単位変換ではなく、移行先のネイティブ機能を使うパイプラインを生成する。
- セッション分離・スケーリング・版管理はマネージドなエージェントランタイムに任せ、移行ロジックに集中する。

## 使いどころ

- 数千本のレガシーETLを抱え、移行の専門人材が不足している企業。
- 移行SaaSにエージェント基盤を組み込みたい開発チーム。
