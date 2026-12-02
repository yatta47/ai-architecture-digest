---
type: case
title: OpenTelemetryのメトリクス正確性改善とeBPF計装オーバーヘッドの実測
title_original: 'Lessons from production: Scaling OpenTelemetry and measuring eBPF overhead'
ai_relevant: false
company: STCLab
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/02/lessons-from-production-scaling-opentelemetry-and-measuring-ebpf-overhead/
published_at: '2026-12-02'
---

## 概要

STCLab SREチームが、Collectorの多重書き込みやテールサンプリング後の生成で狂っていたメトリクスを2段構成で修正し、3層のeBPFツールのオーバーヘッドを実測して本番適用範囲を決めた事例。調査AIエージェントHolmesGPTがテレメトリの読み手だが、主題はオブザーバビリティ基盤の運用。
