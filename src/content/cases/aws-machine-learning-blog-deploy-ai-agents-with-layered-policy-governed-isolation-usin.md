---
type: announcement
title: Strands BoxをAgentCore runtimeへ展開する多層隔離
title_original: Deploy AI agents with layered, policy-governed isolation using Strands Box on Amazon Bedrock AgentCore runtime
company: Amazon Web Services
industry: cross-industry
cloud:
- aws
patterns:
- defense-in-depth
- guardrails
- policy-as-code
- ai-agent
components:
- Strands Box
- Dogwood
- Amazon Bedrock AgentCore
- Firecracker
- Amazon EKS
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/deploy-ai-agents-with-layered-policy-governed-isolation-using-strands-box-on-amazon-bedrock-agentcore-runtime/
published_at: '2026-12-08'
---

## 概要

AgentCore CLIでStrands Boxをランタイムにデプロイできるようになった。エージェントはBox、セッション単位のmicroVM、AgentCoreゲートウェイ、任意のプライベートVPCという多層で隔離され、資格情報はゲートウェイ側が注入するためエージェントは秘密を持たない。

## 設計のポイント

- OS封じ込めとDogwoodポリシーでファイル、コマンド、HTTP、MCPツール呼び出しを細かく制御する
- 資格情報をmicroVMの外のゲートウェイに置き、エージェントにトークンを渡さない
- セッションごとの専用microVMとVPC無出口で、層ごとに見えない領域を補完する
- ローカルでも本番と同じポリシーでテストする

## 使いどころ

- シェル実行やAPI呼び出しを行うエージェントを多テナントで動かす場面
- 侵害や誤動作時のデータ流出を抑えたい企業
