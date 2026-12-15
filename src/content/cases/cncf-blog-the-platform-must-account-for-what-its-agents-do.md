---
type: guidance
title: エージェント実行の証跡を各強制境界で残すSafe Operating Modelの拡張
title_original: The platform must account for what its agents do
company: CNCF
industry: financial-services
cloud:
- on-prem
patterns:
- ai-agent
- policy-as-code
- defense-in-depth
- guardrails
components:
- Kubernetes
- Kairos
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/15/the-platform-must-account-for-what-its-agents-do/
published_at: '2026-12-15'
---

## 概要

エージェントの権限境界を同心円状の最小権限で強制するSafe Operating Modelに、各リングで証跡を生成する責務を加える提案。架空の保険会社Northstarの保険金請求エージェントで実装例を示す。

## 設計のポイント

- 各強制ポイントで、検証済みID・適用ポリシー・業務実行に紐づく証跡を出力する。
- エージェント自身の説明に依存せず、基盤側の計装で実行内容を説明可能にする。
- 最小権限の境界をプラットフォームの性質として実装する。

## 使いどころ

- 規制業界でエージェント調査時に誰が何の権限で行ったかを示す必要がある場面に効く。
