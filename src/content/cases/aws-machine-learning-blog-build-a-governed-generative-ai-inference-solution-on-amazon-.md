---
type: guidance
title: Bedrockで統制された生成AI推論基盤
title_original: Build a governed generative AI inference solution on Amazon Bedrock
industry: cross-industry
cloud:
- aws
patterns:
- llm-gateway
- policy-as-code
- guardrails
components:
- Amazon Bedrock
- AWS STS
- AWS IAM
- AWS CloudFormation
- OIDC
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/build-a-governed-generative-ai-inference-solution-on-amazon-bedrock/
published_at: '2026-12-07'
---

## 概要

OIDCサインインとSTSの一時認証でIAMにより利用モデルとリージョンを制限し、複数クライアントの利用を統制するサンプル。コーディングエージェントやデスクトップアシスタントに共通で適用できる。

## 設計のポイント

- IdPと連携したIAMロールで、モデルとリージョンを絞る。
- 任意のクォータ確認で利用量を管理する。
- サンプルの統制が及ぶ境界を明示する。

## 使いどころ

- Claude CodeやCodex CLIなどを全社展開する管理者。
