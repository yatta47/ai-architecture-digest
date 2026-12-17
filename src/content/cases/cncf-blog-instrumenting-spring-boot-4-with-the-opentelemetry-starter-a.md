---
type: guidance
title: Spring Boot 4のOpenTelemetry計装で経路選択と移行時の確認点
title_original: Instrumenting Spring Boot 4 with the OpenTelemetry starter and Micrometer
ai_relevant: false
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/17/instrumenting-spring-boot-4-with-the-opentelemetry-starter-and-micrometer/
published_at: '2026-12-17'
---

## 概要

Spring Boot 4で名前の似た2つのOpenTelemetryスターターは計装経路が異なるため、依存や設定をコピーする前にどちらかを選ぶ必要があると解説している。移行時はメトリクス名、単位、属性、サンプリング、親子関係の確認が要る。
