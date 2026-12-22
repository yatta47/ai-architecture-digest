---
type: announcement
title: 自作の評価器をAgentCore Evaluationsへ自動移行するコーディングエージェント向けスキル
title_original: 'Introducing migrating-evaluators-to-agentcore skill: Automated migration of custom evaluators to Amazon Bedrock
  AgentCore'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- eval
- llmops
- ai-agent
components:
- Amazon Bedrock AgentCore Evaluations
- Agent Toolkit for AWS
- AWS Lambda
- AWS CDK
- Amazon CloudWatch
- OpenTelemetry
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-migrating-evaluators-to-agentcore-skill-automated-migration-of-custom-evaluators-to-amazon-bedrock-agentcore/
published_at: '2026-12-22'
---

## 概要

Agent Toolkit for AWSのスキルが、DeepEval・RAGAS・Phoenixや自作の評価器をAgentCore Evaluationsへ移行し、元のスコアと指標ごとに比較して検証する。内部ベンチマーク（47タスク・89指標）では、スキルなしよりセッション成功率が45〜53ポイント高く、成功1件あたりのコストは約3分の1だった。

## 設計のポイント

- 移行は必ず元の評価器のベースラインスコアとの指標ごとの比較で締め、黙ってロジックが欠落するのを検出する。
- 似た名前の組み込み評価器に置き換えず、ライブラリのコードや判定プロンプトをそのまま持ち込んで評価の意味を保つ。
- 評価器はOTelのセッションspanを共通入力にし、テストケースからspanへの変換はコードで自動生成する。

## 使いどころ

- 独自評価器を多数抱え、マネージドなオンライン評価へ移したいチーム。
- コーディングエージェントに移行作業を任せつつ、簡易化による品質劣化を防ぎたい場面。
