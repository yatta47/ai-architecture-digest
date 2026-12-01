---
type: guidance
title: SageMakerでのLLMファインチューニング計算量を測りEU AI Actに備える
title_original: Navigating EU AI Act requirements for LLM fine-tuning on Amazon SageMaker AI
company: AWS
industry: cross-industry
cloud:
- aws
patterns:
- fine-tuning
- llmops
- policy-as-code
components:
- Amazon SageMaker AI
- SageMaker Training jobs
- Fine-Tuning FLOPs Meter
- AWS CloudTrail
- Amazon CloudWatch
- Hugging Face
outcome:
  type: risk-compliance
source_id: aws-machine-learning-blog
source_name: AWS Machine Learning Blog
source_url: https://aws.amazon.com/blogs/machine-learning/navigating-eu-ai-act-requirements-for-llm-fine-tuning-on-amazon-sagemaker-ai/
published_at: '2026-11-30'
---

## 概要

ファインチューニングの計算量次第でEU AI ActのGPAIモデル提供者の義務を負い得るため、OSSのFine-Tuning FLOPs MeterをSageMaker学習ジョブに組み込んで計測する手順。欧州委員会ガイドラインの指標的な閾値と比較し、結果をJSONで監査記録に残す。

## 設計のポイント

- 学習パイプラインに計算量計測を設定フラグ一つで組み込み、手計算を排除する。
- 事前学習FLOPsが既知かどうかで適用閾値を自動判定し、不明なら既定値3.3×10²²を使う。
- ジョブごとの比較結果を機械可読な記録として保存し、監査証跡にする。

## 使いどころ

- EU向けにドメイン特化のファインチューニングを行うMLチーム。
- 学習ジョブの規制該当性を説明する必要があるコンプライアンス担当。
