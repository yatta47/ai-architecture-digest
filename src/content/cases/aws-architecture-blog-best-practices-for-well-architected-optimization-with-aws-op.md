---
type: guidance
title: AWS Ops AgentのWell-Architected推奨事項を担当者割り当てと修正まで回す運用手引き
title_original: Best practices for Well-Architected optimization with AWS Ops Agent – Part 3
company: Amazon Web Services
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- human-in-the-loop
- policy-as-code
components:
- AWS Ops Agent
- AWS Well-Architected
- AWS Trusted Advisor
- AWS Systems Manager
- Amazon Bedrock
- AWS CloudFormation
- Terraform
- AWS CDK
- Jira
outcome:
  type: quality
source_id: aws-architecture-blog
source_name: AWS Architecture Blog
source_url: https://aws.amazon.com/blogs/architecture/best-practices-for-well-architected-optimization-with-aws-ops-agent-part-3/
published_at: '2026-12-30'
---

## 概要

Well-Architected optimizationが出すAI分析の推奨事項を、チャットでの照会、変更プロセス経由の修正、状態管理、組織レポートまで運用する方法を解説する。IaCテンプレートをデプロイ前にレビューするシフトレフトも扱う。

## 設計のポイント

- エージェントのチャットは読み取り専用にし、変更はコンソールやCLIと既存の変更管理を通して行う。
- すべての推奨事項を完了・抑止（理由付き）・フィードバックのいずれかに落とし、一覧の優先順位の有用性を保つ。
- AIが示す根拠と影響リソースは、実環境と照合してから対応する。
- 修正はIaCテンプレート側に反映し、以後のデプロイに引き継ぐ。

## 使いどころ

- 複数アカウントの改善指摘を定例トリアージで消化したいプラットフォーム/CCoEチーム。
- 設計レビュー前にIaCの問題を洗い出したいアーキテクトや開発者。
