---
type: announcement
title: Claude Opus 5.6とSonnet 5.6がAmazon Bedrockで提供開始
title_original: Introducing Claude Opus 5.6 and Claude Sonnet 5.6 on AWS
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- multi-model-routing
- ai-agent
components:
- Amazon Bedrock
- Claude Opus 5.6
- Claude Sonnet 5.6
- Amazon Bedrock Guardrails
- AWS IAM
- AWS CloudTrail
- Amazon CloudWatch
outcome:
  type: productivity
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/introducing-claude-opus-5-6-and-claude-sonnet-5-6-on-aws/
published_at: '2026-12-21'
---

## 概要

Claude Opus 5.6とSonnet 5.6がAmazon BedrockとClaude Platform on AWSで利用可能になった。上位モデルが計画を担い、範囲の明確な小タスクをSonnetに並列で委ねる使い分けも紹介されている。

## 設計のポイント

- 難しい判断は上位モデル、コード探索やテスト実行などの定型サブタスクは下位モデルに並列委譲してコストを抑える。
- 即時応答が不要な要約・抽出・評価はバッチ推論（オンデマンドより50%割引）に回す。
- Opus 5.6はZDR対象外の顧客ではデータ保持モードの設定が必要なため、利用前にデータ要件を確認する。

## 使いどころ

- Bedrock上でコーディングエージェントや知識業務アシスタントを運用するチーム。
- 複数モデルを役割分担させるエージェント構成を検討する設計者。
