---
type: guidance
title: KafkaコンシューマーをMSKとLambdaで置き換える
title_original: Retire your Kafka consumer loop with Amazon MSK and AWS Lambda
ai_relevant: false
industry: cross-industry
cloud:
- aws
patterns: []
components: []
outcome:
  type: reliability
source_id: aws-architecture-blog
source_name: AWS Architecture Blog
source_url: https://aws.amazon.com/blogs/architecture/retire-your-kafka-consumer-loop-with-amazon-msk-and-aws-lambda/
published_at: '2026-12-07'
---

## 概要

自作のKafkaコンシューマーループを、MSKとLambdaのイベントソースマッピングへ移す方法。フィルタ条件、失敗時の保存先、ネットワーク設定で誤りやすい点を扱う。
