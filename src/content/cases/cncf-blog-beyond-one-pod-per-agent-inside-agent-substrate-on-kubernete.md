---
type: guidance
title: 1エージェント1Podを脱するKubernetes上の実行基盤Agent Substrate
title_original: 'Beyond one Pod per agent: Inside Agent Substrate on Kubernetes'
industry: cross-industry
cloud:
- multi-cloud
patterns:
- ai-agent
- unified-runtime
- defense-in-depth
- cost-optimization
components:
- Agent Substrate
- Kubernetes
- PostgreSQL
- Envoy
- gVisor
- OpenFGA
outcome:
  type: cost
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/21/beyond-one-pod-per-agent-inside-agent-substrate-on-kubernetes/
published_at: '2026-12-21'
---

## 概要

待ち時間の長いAIエージェント向けに、休止中はスナップショット化し要求時に500ms未満で復帰させるOSSランタイムAgent Substrateの内部構造を解説する。ウォームなワーカーPodに多数のエージェントを多重化する。

## 設計のポイント

- 低頻度のインフラ定義はCRD、高頻度のエージェント状態はPostgreSQLに分け、etcdとkube-apiserverに負荷をかけない。
- 休止中はプロセスとファイル状態をスナップショットに退避し、要求を一時保留して事前起動済みワーカーへ復元する。
- モデル生成コードは信頼せず、素のLinuxコンテナを使わずVM級サンドボックスで隔離する。

## 使いどころ

- 多数の待機がちなエージェントセッションをKubernetesで運用するプラットフォームチーム。
- ステートフルなMCPツールサーバーのアイドルコストを下げたい場面。
