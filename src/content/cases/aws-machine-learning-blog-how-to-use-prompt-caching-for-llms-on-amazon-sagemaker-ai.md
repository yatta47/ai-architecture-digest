---
type: guidance
title: SageMaker AIでSGLangのプレフィックスキャッシュを使う
title_original: How to use prompt caching for LLMs on Amazon SageMaker AI
industry: cross-industry
cloud:
- aws
patterns:
- inference-optimization
- cost-optimization
components:
- Amazon SageMaker AI
- SGLang
- RadixAttention
- DeepSeek-R1-Distill-Qwen
outcome:
  type: cost
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/how-to-use-prompt-caching-for-llms-on-amazon-sagemaker-ai/
published_at: '2026-12-07'
---

## 概要

SageMaker AIのエンドポイントでSGLangのRadixAttentionによるプレフィックスキャッシュを使う方法と測定結果。7Bモデルでキャッシュ命中時のTTFTが86.3%減り、スループットは4倍になった。

## 設計のポイント

- 共通プレフィックスを先頭に置き、キャッシュ命中を狙う。
- KV用GPUメモリの残量と命中率の関係を確認する。
- キャッシュ有無で比較してコストを算出する。

## 使いどころ

- 長いシステムプロンプトを持つ自前ホスティングのLLM。
