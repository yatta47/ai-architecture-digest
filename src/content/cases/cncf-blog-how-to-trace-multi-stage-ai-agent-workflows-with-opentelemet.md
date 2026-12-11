---
type: guidance
title: OpenTelemetryでplan–execute–reviewのエージェントワークフローをトレースする
title_original: How to trace multi-stage AI agent workflows with OpenTelemetry
company: Atlassian
industry: cross-industry
cloud: []
patterns:
- ai-agent
- llmops
components:
- OpenTelemetry
- OpenTelemetry Collector
- Jaeger
- Node.js
outcome:
  type: reliability
source_id: cncf-blog
source_name: CNCF Blog
source_url: https://www.cncf.io/blog/2026/12/11/how-to-trace-multi-stage-ai-agent-workflows-with-opentelemetry/
published_at: '2026-12-11'
---

## 概要

plan–execute–reviewの多段エージェントワークフローをOpenTelemetryでトレースする手順を解説する。レビュー差し戻しによる再実行をステージ試行回数の属性やbounceイベントで可視化し、Collector経由でJaegerで確認する。

## 設計のポイント

- モデル呼び出しだけでなくオーケストレータ自体を計装し、差し戻しループを追跡可能にする。
- 各ステージのspanに試行番号やレビュー判定を属性として持たせ、同名spanでも比較できるようにする。
- アプリ→Collector→Jaegerの構成でバックエンドをコード変更なしに差し替えられる。

## 使いどころ

- コーディングエージェントの再作業コストを把握したい開発組織。
- エージェントの『成功』の裏にある無駄な再試行を発見したいSRE。
- 自作エージェントオーケストレータの可観測性を整備したい場面。
