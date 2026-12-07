---
type: guidance
title: 画像要約のコストをプロンプト設計で下げる
title_original: Best practices for reducing image summarization costs with prompt engineering strategies
industry: cross-industry
cloud:
- aws
patterns:
- prompt-optimization
- cost-optimization
- eval
components:
- Amazon Bedrock
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/best-practices-for-reducing-image-summarization-costs-with-prompt-engineering-strategies/
published_at: '2026-12-07'
---

## 概要

画像要約パイプラインで、知覚と構成を分離し構造化シグナルで根拠付けるプロンプト設計により、安価な推論層で品質を保ちコストを下げた手法を紹介する。843枚の評価セットと3審判で検証した。

## 設計のポイント

- 事前計算したCVシグナルを画像と一緒に渡す。
- 推論層の特性に合わせてプロンプトを調整する。
- 開発用とテスト用に分けた評価セットと複数審判で測る。

## 使いどころ

- 大量の画像要約を運用するマルチモーダル基盤。
