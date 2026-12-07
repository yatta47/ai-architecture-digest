---
type: guidance
title: 'Quickのエージェント用OS: コーディネーターとスレッド管理'
title_original: 'Agentic OS: How AWS Quick runs and coordinates agents'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- multi-agent-orchestration
- ai-agent
- unified-runtime
components:
- AWS Quick
- Strands Agents
- AI Functions
outcome:
  type: reliability
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/agentic-os-how-aws-quick-runs-and-coordinates-agents/
published_at: '2026-12-07'
---

## 概要

AWS Quickがエージェントを長時間動かし、状態を保持し、協調させるために作ったエージェントOSの仕組み。モデルを含まないコーディネーターがスレッドを優先度で割り当てる。

## 設計のポイント

- コーディネーターは決定的なコードで実装する。
- エージェントを状態付きスレッドとして扱う。
- 優先度でチャット、調査、定期処理を制御する。

## 使いどころ

- 長時間動くエージェントを安定運用したい開発者。
