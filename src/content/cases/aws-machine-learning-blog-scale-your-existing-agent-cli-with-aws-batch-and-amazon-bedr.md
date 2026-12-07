---
type: guidance
title: AWS BatchとBedrockで既存エージェントCLIを大規模実行
title_original: Scale your existing agent CLI with AWS Batch and Amazon Bedrock
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- parallel-execution
- cost-optimization
components:
- AWS Batch
- AWS Fargate
- Amazon Bedrock
- Strands Agents
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/scale-your-existing-agent-cli-with-aws-batch-and-amazon-bedrock/
published_at: '2026-12-07'
---

## 概要

既存のエージェントCLIを書き換えず、1作業1コンテナで AWS Batch上に実行する構成。項目別のコスト見積もり、障害分離、台帳による再実行を実現する。

## 設計のポイント

- エージェントを改変せずコンテナ化する。
- 1呼び出しを1項目に対応させ、項目別コストを測る。
- 台帳の終端状態で冪等な再投入にする。

## 使いどころ

- 数千件を無人処理したいエージェント運用。
