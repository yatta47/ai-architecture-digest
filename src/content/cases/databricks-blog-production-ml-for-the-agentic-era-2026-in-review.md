---
type: announcement
title: Databricksの2026年ML基盤まとめ：エージェント開発・サーバーレスGPU・Feature Views・モデルサービング
title_original: 'Production ML for the Agentic Era: 2026 in Review'
company: Databricks
industry: cross-industry
cloud:
- aws
patterns:
- ai-agent
- llmops
- inference-optimization
- fine-tuning
components:
- Databricks
- Genie Code
- Unity Catalog
- AI Runtime
- Feature Views
- Lakebase
- Databricks Model Serving
- vLLM
- Datadog
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/production-ml-agentic-era-2026-review
published_at: '2026-12-21'
---

## 概要

Databricksが2026年に出したML関連の機能を、モデルのライフサイクル順に振り返る記事。ML向けコーディングエージェント、サーバーレスGPUによる学習、特徴量を一度定義して学習と推論で使い回すFeature Views、カスタムLLMも載せられるモデルサービングを、Unity Catalogのガバナンス下でまとめて提供する。

## 設計のポイント

- 特徴量を一度だけ宣言し、学習、バッチ推論、リアルタイム推論で同じ定義を使うことで、学習時と提供時の不整合と作り直しを減らす。
- 学習用GPUもデータと同じガバナンス境界の中で動かし、データを外に出さずに済むようにする。
- fine-tune済みのLLMをvLLMでOpenAI互換APIとして提供し、一般的な推論基盤と同じ使い方で公開する。
- 特徴量ストア、オンラインストア、サービングを一つのスタックにまとめ、自前の継ぎ接ぎを避ける。

## 使いどころ

- 不正検知やレコメンドなど、ミリ秒単位のリアルタイム予測が必要なチーム。
- 自前のvLLM運用から、マネージドなモデルサービングへ移行したい組織。
- ガバナンスを保ったままGPU学習を回したい、データ基盤チーム。
