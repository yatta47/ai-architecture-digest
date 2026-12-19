---
type: guidance
title: AgentCore Observabilityでエージェント単位のコストを可視化する
title_original: 'Understanding AI agent costs: Agent-level cost visibility with Amazon Bedrock AgentCore'
company: AWS
industry: financial-services
cloud:
- aws
patterns:
- llmops
- cost-optimization
- multi-agent-orchestration
- eval
components:
- Amazon Bedrock AgentCore
- AgentCore Observability
- AWS Agent Registry
- Amazon CloudWatch
- AWS X-Ray
- AWS Distro for OpenTelemetry
- Strands Agents
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/understanding-ai-agent-costs-agent-level-cost-visibility-with-amazon-bedrock-agentcore/
published_at: '2026-12-18'
---

## 概要

Amazon Bedrock AgentCore Observabilityが、推定コストをエージェント・セッション・トレース・実行ステップ単位に割り当てる機能(プレビュー)を解説する記事。投資メモを作る4エージェントの例で、コスト要因の特定、CloudWatchアラーム、タスク成功との相関分析を示す。

## 設計のポイント

- 推論だけでなくランタイム、ゲートウェイ、メモリ、コード実行、ブラウザ、評価までスパンに推定コストを付与して追う。
- エージェント本体に加え、利用する各AgentCoreリソースでもトレースを有効にしないと内訳が欠ける。
- 実行コスト単体ではなく、カスタム評価器でタスク成功と突き合わせ、業務成果あたりのコストを見る。
- 推定値は公開価格ベースのため、請求照合ではなく運用監視と最適化に使う。

## 使いどころ

- マルチエージェントのコストがどのステップで膨らんでいるか調べたい運用担当者。
- 本番展開の前にエージェントのROIを示す必要があるチーム。
