---
type: case
title: Teliaのチーム所有エージェントとオーケストレーター
title_original: How Telia scales team-owned AI agents on Amazon Bedrock AgentCore
company: Telia
industry: telecom
cloud:
- aws
patterns:
- multi-agent-orchestration
- ai-agent
- human-in-the-loop
components:
- Amazon Bedrock AgentCore
- AgentCore Gateway
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-telia-scales-team-owned-ai-agents-on-amazon-bedrock-agentcore/
published_at: '2026-12-07'
---

## 概要

Teliaが各ドメインのチームにエージェントを所有させ、前段のオーケストレーターで連携させた事例。初のエージェントでサポート工数がピークから約90%減った。

## 設計のポイント

- ドメイン所有チームがエージェントを作る。
- ホップごとにユーザーIDを再検証する。
- 書き込みには人間の承認を挟む。

## 使いどころ

- 複数チームが各自のエージェントを持つ大組織。
