---
type: guidance
title: Microsoft Fabricで構築するフェデレーテッドなデータプラットフォーム
title_original: Implement a secure federated access data platform with Microsoft Fabric
ai_relevant: false
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: azure-architecture-center
source_name: Azure Architecture Center
source_url: https://learn.microsoft.com/en-us/azure/architecture/guide/fabric/fabric-secure-federated-access
published_at: '2026-12-02'
---

## 概要

単一のFabricテナントで、中央のプラットフォームチームが共通機能を統治し、各ドメインがデータプロダクトを所有するデータメッシュ設計を示す。IDを主な境界とし、機密ワークロードにのみネットワーク分離を使う。
