---
type: guidance
title: AWS QuickとKiroの利用状況・エージェント稼働時間を自社S3に集めて可視化する
title_original: Monitor AWS Quick and Kiro usage and adoption across your organization
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- llmops
components:
- AWS Quick
- Kiro
- Amazon S3
- Amazon CloudWatch Logs
- AWS Glue
- Amazon Athena
- SPICE
- AWS IAM Identity Center
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/monitor-aws-quick-and-kiro-usage-and-adoption-across-your-organization/
published_at: '2026-12-04'
---

## 概要

AWS Quickのチャット、エージェント稼働時間、フィードバック、インデックス利用のログを自アカウントのS3に配信し、データセットとダッシュボードを作るセットアップ手順を紹介する。KiroのレポートやIdentity Centerの組織情報と結合し、部門別の利用把握や内部コスト配賦に使える。

## 設計のポイント

- ベンダー提供の利用ログを自社所有のS3に配信し、Glue/Athenaで照会できる形にして記録まで追跡可能にする。
- ダッシュボードや自然言語回答の数値は、指標と期間を定義したうえでAthenaの直接集計と突合して確認する。
- ログは個人を特定できるため、S3のIAM権限とBI側の共有設定を別々に管理する。

## 使いどころ

- AIアシスタントの利用定着を経営層に根拠付きで報告したい管理者。
- 部門やコストセンター単位でエージェント利用コストを配賦したい組織。
