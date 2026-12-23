---
type: guidance
title: コーディングエージェントのスキルで自然言語の規則をDogwoodポリシーに変換する
title_original: Author Dogwood policies in your coding agent for Amazon Bedrock AgentCore
company: AWS
industry: financial-services
cloud:
- aws
patterns:
- policy-as-code
- guardrails
- ai-agent
components:
- Amazon Bedrock AgentCore
- AgentCore Gateway
- Dogwood
- Kiro CLI
- MCP
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/author-dogwood-policies-in-your-coding-agent-for-amazon-bedrock-agentcore/
published_at: '2026-12-22'
---

## 概要

writing-agentcore-policyスキルを使い、自然言語の規則をエージェントのツール呼び出しを制御するDogwoodポリシーに変換する方法を解説する。回数制限や事前条件など時間をまたぐ制御も表現でき、変換できない規則は理由つきで除外される。

## 設計のポイント

- ツールスキーマからアクションスキーマを生成し、ポリシーが宣言済みの項目だけを参照するようにする。
- ポリシーはツールのコードと同じプロジェクトで版管理し、登録前にローカル検証する。
- 規則に不足する情報は黙って補わず、選んだ前提を記録して人が確認する。

## 使いどころ

- 金融などでエージェントの返金や申請操作に制約をかけたい開発者。
- コンプライアンス規則を実行時の強制ルールに落とし込みたい場合。
