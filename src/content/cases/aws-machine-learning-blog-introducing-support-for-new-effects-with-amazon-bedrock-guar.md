---
type: announcement
title: AgentCore Policyで自然言語からガードレールの遮断・マスキング規則を生成
title_original: Introducing support for new effects with Amazon Bedrock Guardrails in Amazon Bedrock AgentCore Policy authoring
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- guardrails
- policy-as-code
- ai-agent
components:
- Amazon Bedrock AgentCore
- AgentCore Gateway
- Amazon Bedrock Guardrails
- Dogwood
- Anthropic Claude
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-support-for-new-effects-with-amazon-bedrock-guardrails-in-amazon-bedrock-agentcore-policy-authoring/
published_at: '2026-12-15'
---

## 概要

AgentCoreのPolicy Authoringが拡張され、モデルAPIの入出力とツール出力をBedrock Guardrailsで検査する規則を自然言語からDogwoodポリシーに変換できる。入出力のマスキング、応答全体の抑止、ストリーム中断の4効果が加わった。

## 設計のポイント

- 許可/拒否に加え、マスキング・出力抑止・ストリーム中断を用途に応じて使い分ける。
- ストリーム中断は送信済み部分が残るため、漏れてはならない内容は応答全体を検査してから返す。
- 生成されたポリシーは人がレビューしてから配備し、ゲートウェイの実行時に強制する。

## 使いどころ

- 顧客対応エージェントでカード番号などの機微情報を扱う金融機関。
- ツール応答由来の不適切な内容やプロンプト攻撃を防ぎたいチーム。
