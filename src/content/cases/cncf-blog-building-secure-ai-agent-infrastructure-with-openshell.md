---
type: announcement
title: エージェントの権限をインフラ側で強制するCNCFのセキュア実行基盤OpenShell
title_original: Building secure AI agent infrastructure with OpenShell
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- ai-agent
- guardrails
- defense-in-depth
- policy-as-code
components:
- OpenShell
- Kubernetes
- Docker
- Canonical LXD
- 1Password
- Monad
- OCSF
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/01/building-secure-ai-agent-infrastructure-with-openshell/
published_at: '2026-12-01'
---

## 概要

CNCF SandboxプロジェクトのOpenShellは、エージェントを隔離サンドボックスで動かし、権限制御と資格情報の仲介を外側のSupervisorで強制する基盤である。ドライバ、Gatewayインターセプタ、Supervisorミドルウェアの拡張点でエコシステムを広げる。

## 設計のポイント

- サンドボックスは信頼せず、実行ポリシーの強制は別プロセスのSupervisorに分離し、直接の外部通信を遮断する。
- 資格情報はエージェントに見せず、Supervisorが許可先への通信にのみ仲介する。
- エージェントは権限拡張を提案できるが、形式検証で上限を超えないことを確認し、上限は運用者が定義する。
- 許可・拒否の判断をOCSF形式の構造化イベントで出力し、調査とセキュリティ分析に回す。

## 使いどころ

- 自律エージェントを社内で動かす際に、プロンプト任せでない強制力のある境界を作りたい基盤チーム。
- DLPや認証情報管理を共通ランタイムに差し込みたいセキュリティチーム。
