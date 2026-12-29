---
type: case
title: AIエージェントでボット対策と障害調査を高速化したSREの実践(Salesforce Commerce)
title_original: 'AI-Powered SRE: How Salesforce Commerce Engineering Sustained 99.999% Availability Under Peak Traffic and
  Bot Attacks'
company: Salesforce
industry: retail
cloud: []
patterns:
- ai-agent
- root-cause-analysis
- human-in-the-loop
- context-engineering
components:
- Gauntlet
- Warden
- Odin
- Slack
- Cloudflare
outcome:
  type: reliability
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/ai-powered-sre-how-salesforce-commerce-engineering-sustained-99-999-availability-under-peak-traffic-and-bot-attacks/
published_at: '2026-12-28'
---

## 概要

Salesforce Commerceは、ボット対策のGauntletと障害調査のWardenという2つのAIエージェントを使い、サイバーウィーク中に99.999%の可用性を維持した。調査手順をエージェントのスキルとして再利用可能にしている。

## 設計のポイント

- 知能と権限を分離し、エージェントはWAFルールを提案するだけで、本番適用は承認ワークフローを通す。
- 新ルールはログのみモードで影響を測ってから適用し、切り戻し計画を付ける。
- レビュー・テスト済みの防御は、定義した条件で自動発動する別経路を用意する。
- 顧客環境・サービス・コード・担当の関係をGit管理の知識グラフにしてエージェントに与える。

## 使いどころ

- 大規模な繁忙期を抱えるECや小売のSREチーム。
- 本番変更を伴うエージェント運用の承認設計に悩むチーム。
