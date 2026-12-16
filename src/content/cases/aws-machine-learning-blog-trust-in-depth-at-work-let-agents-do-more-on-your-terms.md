---
type: guidance
title: エージェントに不可逆な操作まで任せるための4層統制（Scope/Know/Bound/Observe）
title_original: 'Trust in Depth at work: Let agents do more, on your terms'
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- guardrails
- policy-as-code
- defense-in-depth
components:
- AWS Greenlight
- AWS IAM for agents
- Amazon Bedrock AgentCore Gateway
- Strands Box
- AWS CloudTrail
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/trust-in-depth-at-work-let-agents-do-more-on-your-terms/
published_at: '2026-12-16'
---

## 概要

エージェントの自律性を広げるため、到達範囲の定義・身元の紐付け・外部からの強制・挙動観察の4点で統制する考え方を、航空券の再予約エージェントを例に解説する。AWS Greenlightとエージェント向けIAM（いずれもプレビュー）でルール生成・検証と実行主体の追跡を行う。

## 設計のポイント

- プロンプトではなくエージェント外部のゲートウェイやサンドボックスでルールを強制し、deny-by-defaultから始める。
- 個々の呼び出しは許可でも順序次第で破綻する経路（新予約確定前の取消など）を自動推論で事前に検出する。
- エージェントごとに検証可能なIDを実行時発行し、監査ログに誰の認可で何をしたかを残す。
- 形式化できる条件はルール化し、できない品質要件は評価と人の判断に残す。

## 使いどころ

- 金銭移動や取消など不可逆な操作をエージェントに任せたい企業。
- 多数のエージェントを横断的に統制・監査したいセキュリティ・プラットフォーム担当。
