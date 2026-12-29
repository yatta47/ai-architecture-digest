---
type: case
title: コーディングエージェント向け共有MCPメモリ/コード索引サービスのKubernetes運用パターン
title_original: 'Running shared MCP memory for coding agents on Kubernetes: stateless replicas, lease coordination, and guardrails'
company: ClickHouse
industry: cross-industry
cloud:
- multi-cloud
patterns:
- ai-agent
- context-engineering
- defense-in-depth
- unified-runtime
components:
- Kubernetes
- MCP
- HorizontalPodAutoscaler
- PodDisruptionBudget
- StatefulSet
- NetworkPolicy
- Helm
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/29/running-shared-mcp-memory-for-coding-agents-on-kubernetes-stateless-replicas-lease-coordination-and-guardrails/
published_at: '2026-12-29'
---

## 概要

開発者やCIのエージェントが共有するMCPメモリ・コード索引サーバーを、標準のKubernetesプリミティブで運用する際のパターン集。ステートレスな複製、リースによる単一実行の調整、ネットワークや秘密情報の境界設定を扱う。

## 設計のポイント

- MCPの入口はセッション状態をPodに持たせず、全レプリカを同一にする。
- 移行処理や定期ジョブはストレージ上のリースで単一実行にし、重い索引処理は別のワーカーに分離する。
- 埋め込みモデルや次元などの設定指紋を各レプリカで照合し、ドリフトしたPodはreadinessを落とす。
- レート上限は稼働レプリカ数で割って配分し、バースト容量は各レプリカに丸ごと持たせる。

## 使いどころ

- チームやCIでエージェントの記憶・コード索引を共有したい基盤担当。
- 自前のMCPサーバーを本番のマルチレプリカ運用に移すSRE。
