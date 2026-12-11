---
type: announcement
title: AgentCoreのcontinuous insightsでエージェント障害を継続追跡
title_original: Track agent failures with continuous insights in Amazon Bedrock AgentCore
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- llmops
- eval
- root-cause-analysis
components:
- Amazon Bedrock AgentCore
- AgentCore optimization
- Failure Analysis evaluator
outcome:
  type: reliability
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/track-agent-failures-with-continuous-insights-in-amazon-bedrock-agentcore/
published_at: '2026-12-10'
---

## 概要

AgentCoreの新機能continuous insightsは、オンライン評価で見つかった失敗を意味でグルーピングし、名前とIDを保ったまま新規セッションで更新し続ける。バッチ分析では難しかった失敗の増減や新種の出現、修正の効果をリリースをまたいで追える。

## 設計のポイント

- 失敗を表現でなく原因の意味でクラスタリングし、一貫したinsight IDを維持する。
- 既存insightに収まらない失敗が溜まると新insightを自動生成する。
- オンライン評価に連動して常時バックグラウンドで更新し、再実行を不要にする。
- 根本原因と修正案まで提示する。

## 使いどころ

- 本番エージェントの失敗傾向を継続監視するチーム。
- プロンプト・ツール・モデル変更の効果検証。
- 規制業種で改善とガバナンスを両立させたい場面。
