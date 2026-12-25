---
type: guidance
title: Kafka/RabbitMQ越しのOpenTelemetryコンテキスト伝搬の言語別検証
title_original: When OpenTelemetry context survives a message broker, and when it doesn’t
ai_relevant: false
company: Signadot
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/
published_at: '2026-12-25'
---

## 概要

Signadotが8言語・9構成でKafkaとRabbitMQ越しのトレースコンテキストとbaggageの伝搬を検証した結果を紹介している。発行側はほぼ成功する一方、消費側では5構成でトレースかbaggageが失われ、無改修ですべて通ったのはJavaとNode.jsだけだった。
