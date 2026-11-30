---
type: announcement
title: 悪用予測スコアとMCPをDatabricksに統合し脆弱性対応の優先順位付けを支援
title_original: Databricks Ventures Invests in Empirical Security to Bring Exploitation Prediction to Security
company: Databricks
industry: cross-industry
cloud: []
patterns:
- ai-agent
- llm-gateway
- guardrails
components:
- Empirical Security
- EPSS
- Empirical MCP
- Databricks Marketplace
- Delta Sharing
- Unity Catalog
- AI Gateway
- Genie Code
- Lakewatch
outcome:
  type: risk-compliance
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/databricks-ventures-invests-empirical-security-bring-exploitation-prediction-security
published_at: '2026-11-30'
---

## 概要

Databricks VenturesがEmpirical Securityに出資し、提携を発表した。毎時更新のEPSSスコアをDelta Sharingで自社の検出結果・資産データと結合でき、MCPサーバ経由でAIエージェントがEmpiricalの悪用予測モデルを利用できる。

## 設計のポイント

- 深刻度（CVSS）だけでなく悪用される確率（EPSS）を自社の未対応検出結果と結合し、対応順を決める。
- 外部脅威情報は取り込みパイプラインを作らず、共有テーブルとして参照する。
- エージェントの外部ツール利用は、呼べるツールの限定、サーバ側のレート制限・ポリシー、全呼び出しの監査記録で統制する。

## 使いどころ

- 未対応の脆弱性が修正工数を上回るセキュリティチームの優先順位付け。
- アラートのトリアージで、関連CVEが実際に悪用されそうかを人やエージェントが確認する場面。
