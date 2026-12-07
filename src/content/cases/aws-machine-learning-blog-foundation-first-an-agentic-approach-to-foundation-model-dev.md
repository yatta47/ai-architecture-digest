---
type: guidance
title: 基盤モデルは先にシステムを作る、エージェント的アプローチ
title_original: 'Foundation first: an agentic approach to foundation model development'
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- fine-tuning
- human-in-the-loop
components: []
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/foundation-first-an-agentic-approach-to-foundation-model-development/
published_at: '2026-12-07'
---

## 概要

独自データで基盤モデルを学習する前に、既存モデルとデータ、ツール、ガードレールで構成したシステムを試すべきだとする指針。足りない能力が見えた段階で学習を検討する。

## 設計のポイント

- 業務課題から始め、モデル学習は最後に検討する。
- システムで能力ギャップを特定してから学習データを用意する。

## 使いどころ

- 基盤モデル投資を判断する経営層と技術チーム。
