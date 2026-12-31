---
type: case
title: 'Samsung AccountのAIOps運用実践: Slack/Webコンソールから承認付きでエージェントに運用を任せる'
title_original: 'Samsung Account AIOps: Practical use cases and expanding autonomy with Amazon Bedrock AgentCore'
company: Samsung Electronics
industry: cross-industry
cloud:
- aws
patterns:
- multi-agent-orchestration
- human-in-the-loop
- ai-agent
- eval
components:
- Amazon Bedrock AgentCore
- AWS CloudTrail
- Amazon ElastiCache for Valkey
- Amazon Aurora
- Amazon DynamoDB
- Slack
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/samsung-account-aiops-practical-use-cases-and-expanding-autonomy-with-amazon-bedrock-agentcore/
published_at: '2026-12-31'
---

## 概要

Samsung AccountのSREチームが、AgentCore上のマルチエージェントAIOpsを日々の運用でどう使っているかを紹介する記事。読み取り専用の分析から、人が承認したうえでの運用作業の計画・実行へと範囲を広げ、本番変更の判断は人が保持している。

## 設計のポイント

- SlackとWebコンソールの両チャネルを同じOrchestratorと処理経路に集約し、用途に応じて入口だけを使い分ける。
- タスクは依頼・計画・計画レビュー・承認・実行・結果承認・完了の段階に分け、人とエージェントの責任の受け渡し点を明示する。
- 検証済み手順書（Skill）をタスクに添付し、計画役と実行役の両エージェントが同じ手順に従う。
- 評価指標はエージェントの役割ごとに動的に選び、ツール選択やパラメータの正しさを個別に確認する。

## 使いどころ

- 本番運用にエージェントを入れたいが、変更操作は人の承認を必須にしたいSREチーム。
- インフラ変更とデプロイ履歴を一画面で追い、障害調査を速めたい運用組織。
