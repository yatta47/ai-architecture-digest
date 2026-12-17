---
type: guidance
title: 顧客管理キーを使うAzureサービス別のマルチリージョン復旧要件
title_original: Service-specific multiregion recovery requirements for customer-managed keys
ai_relevant: false
company: Microsoft
industry: cross-industry
cloud:
- azure
patterns: []
components: []
outcome:
  type: reliability
source_id: azure-architecture-center
source_name: Azure Architecture Center
source_url: https://learn.microsoft.com/en-us/azure/architecture/security/multiregion-service-requirements
published_at: '2026-12-16'
---

## 概要

顧客管理キーを使うAzureサービスごとに、復旧設計で確認すべき制約をまとめた手引き。キーへのアクセス、過去バージョン、ID と接続性、配置リージョン、ライフサイクル、復旧テストを検証する。
