---
type: guidance
title: Agentforceに学ぶマルチエージェントの分割と連携の設計
title_original: 'Multi-agent AI architecture: how Agentforce balances intelligence, latency, and security'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- multi-agent-orchestration
- ai-agent
- defense-in-depth
components:
- Agentforce
- Model Context Protocol
outcome:
  type: speed
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/multi-agent-ai-architecture-how-agentforce-balances-intelligence-latency-and-security/
published_at: '2026-12-17'
---

## 概要

マイクロサービス流の分割をそのままエージェントに適用すると、遅延と非決定性が増幅する。知能、レイテンシ、セキュリティ、決定性の4観点で分割を判断し、監督型と引き継ぎ型の連携を使い分ける指針を示している。

## 設計のポイント

- 独立した推論が不要な機能はエージェントにせず、MCPサーバーのツールとして提供する。
- 機微な操作は信頼境界を分けた別エージェントに隔離する。
- クリティカルパス上のエージェントの直列呼び出しを避け、監督と引き継ぎを使い分ける。

## 使いどころ

- 企業向けマルチエージェントの境界設計をするアーキテクト。
- 分割後に応答時間が倍増したエージェントシステムの見直し。
