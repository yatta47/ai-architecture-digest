---
type: guidance
title: AWS Quickで運用業務の監視・報告・知識検索を自動化
title_original: How operations teams use AWS Quick to achieve operational excellence
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- rag
- event-driven
components:
- AWS Quick
- Amazon Quick Sight
- ServiceNow
- Slack
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-operations-teams-use-aws-quick-to-achieve-operational-excellence/
published_at: '2026-12-17'
---

## 概要

分断した複数システムを扱う運用チーム向けに、AWS Quickでの閾値監視フロー、定期レポート作成、社内知識への自然言語質問を紹介している。Aderantではシステム横断検索が90%速くなったとしている。

## 設計のポイント

- システム間の手作業の引き継ぎは、閾値監視から起票までを1本のフローにする。
- 手順書、ログ、ダッシュボードを1つのスペースに束ねてチャットエージェントに参照させる。
- 配信前に人の承認ステップを挟む。

## 使いどころ

- 週次の業績レビュー資料を手作業で集めている運用・プログラム管理者。
- 障害対応で手順書や履歴の検索に時間がかかるエンジニアリングチーム。
