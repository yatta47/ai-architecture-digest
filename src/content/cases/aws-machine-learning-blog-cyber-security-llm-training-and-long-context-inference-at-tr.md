---
type: case
title: TrendAIのセキュリティ特化小型LLMの学習と長文脈推論最適化
title_original: Cyber security LLM training and long-context inference at TrendAI
company: TrendAI
industry: cross-industry
cloud:
- aws
patterns:
- fine-tuning
- inference-optimization
- ai-agent
components:
- TrendAI Vision One
outcome:
  type: quality
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/cyber-security-llm-training-and-long-context-inference-at-trendai/
published_at: '2026-12-21'
---

## 概要

TrendAIはAWSと協力し、最大256Kトークンのテレメトリを解析するセキュリティ特化の小型LLMを学習し、本番推論を最適化した。正しい判定でも根拠が誤る問題と、長文入力の推論効率が主な課題だった。

## 設計のポイント

- 軽量なVAEで異常候補を先に絞り、LLMを使うReActエージェントは候補だけを調査するファネル構成にする。
- 精度だけでなく根拠の妥当性を評価し、単一の表面的シグナルに頼る判定を見逃さない。
- 推論最適化は短文や合成データでなく実際の長文プロンプト分布で検証し、品質が落ちないことも確認する。

## 使いどころ

- 大量ログをLLMで解析したいがフロンティアモデルのコストと遅延が合わないセキュリティ製品チーム。
- 長文脈の自社ホスト推論を最適化する基盤担当。
