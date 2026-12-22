---
type: guidance
title: エージェントAIの信頼性設計原則（Google Cloud）
title_original: 'Agentic AI perspective: Reliability'
company: Google Cloud
industry: cross-industry
cloud:
- gcp
patterns:
- ai-agent
- multi-agent-orchestration
- guardrails
- eval
components:
- Google Cloud
outcome:
  type: reliability
source_id: google-cloud-architecture-center
source_name: Google Cloud Architecture Center
source_url: https://docs.cloud.google.com/architecture/framework/perspectives/agentic-ai/reliability
published_at: '2026-12-22'
---

## 概要

AIエージェントの構成要素ごとの故障モードを整理し、分割・状態管理・縮退・非決定性の検証・決定的な境界という信頼性の原則を示すガイド。

## 設計のポイント

- 巨大な単一エージェントは単一責務のエージェント群に分割し、契約に基づく耐久的な通信と分離で障害を封じ込める。
- 再試行に備えてツールは冪等にし、HTTP 200でも業務処理が確定したかを事後条件で確認する。
- 手順の進行や計算はモデル任せにせず、決定的な状態機械やコードに寄せる。
- 不可逆な操作の手前には人の承認点を置き、意味品質のSLIで静かな劣化を検知する。

## 使いどころ

- エージェントの本番投入前に故障モードを洗い出すSREやアーキテクト。
- 複数エージェント構成の信頼性レビュー。
