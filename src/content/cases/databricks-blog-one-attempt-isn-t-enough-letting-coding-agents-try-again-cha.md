---
type: guidance
title: コーディングエージェントを「もう一度」の反復試行で評価するベンチマーク手法
title_original: 'One Attempt Isn’t Enough: Letting Coding Agents Try Again Changes the Leaderboard'
company: Databricks
industry: cross-industry
cloud: []
patterns:
- eval
- ai-agent
- llmops
components:
- SWE-bench Live
- Databricks Bench V2
- Codex
- Claude Code
- Genie Code
- Unity Gateway
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/one-attempt-isnt-enough-letting-coding-agents-try-again-changes-leaderboard
published_at: '2026-11-30'
---

## 概要

テストに失敗したエージェントに、通過チェック数と「もう一度」という大まかなフィードバックだけを返し、同じワークスペースで最大5回まで続行させる評価プロトコルを提案している。SWE-bench Liveと社内ベンチマークで通過率が大きく改善し、一発評価とはモデル順位が変わる場合があった。

## 設計のポイント

- ユーザー役のAIを別途構築せず、固定の簡潔なフィードバックで反復を再現し、正解や評価基準の漏えいと追加の変動要因を避ける。
- 指標はN回目までの累積解決率とし、初回の実力と修正能力を分けて見る。
- 不安定または採点不能なタスクを事前の複数回実行で除外し、モデルの学習データ汚染も確認する。

## 使いどころ

- コーディングエージェントやモデルの選定を、実際の手戻りを含む使い方に近い条件で行いたいチーム。
- モデルルーティングで、1回の試行でなくワークフロー全体の品質とコストを最適化したい場面。
