---
type: announcement
title: AgentCoreのポリシーでサードパーティ製ガードレールをゲートウェイ一括適用
title_original: Bring third-party guardrails to your AI agents in Amazon Bedrock AgentCore
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- guardrails
- policy-as-code
- ai-agent
- defense-in-depth
components:
- Amazon Bedrock AgentCore
- AgentCore gateway
- AgentCore Identity
- Amazon Bedrock Guardrails
- Cedar
- Amazon CloudWatch
- Check Point AI Guardrails
- Netskope AI Guardrails
- Rubrik Agent Cloud
- SentinelOne Prompt Security
- Zscaler AI Guard
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/bring-third-party-guardrails-to-your-ai-agents-in-amazon-bedrock-agentcore/
published_at: '2026-12-24'
---

## 概要

Amazon Bedrock AgentCoreのポリシーで、サードパーティ製ガードレールがGAになった。プロンプト・モデル応答・ツール呼び出しを外部プロバイダで検査し、その結果をAgentCore policyが評価して許可/拒否を決定する。

## 設計のポイント

- 検出は確率的でも、強制はCedarポリシーによる決定的な判定に分離する。
- ガードレール呼び出しはエージェント内ではなくゲートウェイに置き、エージェント側からポリシー判定を変えにくくする。
- プロバイダの到達不可・タイムアウト・認証失敗・エラー時はリクエストを拒否する（fail-closed）。
- APIキーはAgentCore Identityに保管し、判定結果と遅延はCloudWatch等で可観測にする。

## 使いどころ

- 既存のセキュリティ製品とプロファイルを流用し、複数チームのエージェントに統一ポリシーを適用したい組織。
- ツール実行前にプロンプトインジェクションを止めたい、または金融・医療で個人情報を応答に出したくない場面。
