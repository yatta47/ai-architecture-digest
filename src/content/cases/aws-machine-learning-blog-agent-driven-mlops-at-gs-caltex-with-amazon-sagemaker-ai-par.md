---
type: case
title: GS CaltexのエージェントがMLOpsの判断業務を担う仕組み
title_original: Agent-driven MLOps at GS Caltex with Amazon SageMaker AI, part 2
company: GS Caltex
industry: manufacturing
cloud:
- aws
patterns:
- ai-agent
- llmops
- ci-cd
- human-in-the-loop
components:
- Amazon SageMaker AI
- Amazon Bedrock
- Amazon Bedrock AgentCore
- Claude Code
- Jenkins
- GitLab
- AWS Lambda
outcome:
  type: speed
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/agent-driven-mlops-at-gs-caltex-with-amazon-sagemaker-ai-part-2/
published_at: '2026-12-17'
---

## 概要

GS Caltexは定型作業を標準テンプレートと単一のJenkinsパイプラインに集約し、判断が要る作業はGitLabの課題ボード経由でClaude Codeベースのエージェントに任せた。新モデルの導入は1週間から中央値4.3時間に短縮した。

## 設計のポイント

- 定型化できる作業はテンプレートとパイプライン、案件ごとの判断はエージェント、戻しにくい判断は人、と役割を分ける。
- 権限境界はプロンプトの文言ではなく、読み取り専用のMCPツールやフック、権限設定で強制する。
- 複数案件で再発した修正は人がレビューしてテンプレートやスキルに昇格させる。

## 使いどころ

- 多数のMLモデルを少人数のMLOpsチームで運用する組織。
- プラント操業のように誤りの影響が大きい現場へエージェントを導入したい場面。
