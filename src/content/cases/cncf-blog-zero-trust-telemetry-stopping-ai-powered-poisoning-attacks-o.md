---
type: guidance
title: AIエージェントを欺くテレメトリ汚染に備えるゼロトラスト可観測性
title_original: 'Zero-trust telemetry: Stopping AI-powered poisoning attacks on observability pipelines'
industry: cross-industry
cloud: []
patterns:
- defense-in-depth
- guardrails
- ai-agent
components:
- OpenTelemetry
- Prometheus
- cert-manager
- Kubernetes NetworkPolicy
- Cilium
- Hubble
- Falco
outcome:
  type: risk-compliance
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/09/zero-trust-telemetry-stopping-ai-powered-poisoning-attacks-on-observability-pipelines/
published_at: '2026-12-10'
---

## 概要

AIエージェントがテレメトリを根拠に原因分析や自動修復を行うと、改ざんされたメトリクス・ログ・トレースが攻撃経路になる。記事はテールサンプリング・Prometheusフェデレーション・クエリ経路の3つの攻撃面と、CNCFツールを組み合わせた対策を示す。

## 設計のポイント

- エージェントが取得したテレメトリは指示ではなく信頼できないデータとして扱う。
- 送信元認証（mTLS）は内容の正しさを保証しないため、取り込みから参照まで全段で検証する。
- 読み取り経路にも細粒度の認可・クエリ制限・機密データのフィルタ・監査ログを置く。

## 使いどころ

- AIによる自動インシデント対応を導入するSRE・セキュリティチーム。
- 可観測性パイプラインの信頼境界を脅威モデルとして整理したい場面。
