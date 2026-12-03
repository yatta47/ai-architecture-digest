---
type: case
title: テラバイト級LLMの全リージョン配信を50倍高速化
title_original: How we ship terabyte LLM models 50x faster
company: Databricks
industry: cross-industry
cloud:
- multi-cloud
patterns:
- inference-optimization
- parallel-execution
components:
- Unity Gateway
- Databricks Artifact Registry
- Model Delivery Network
- Kimi-K3
outcome:
  type: speed
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-we-ship-terabyte-llm-models-50x-faster
published_at: '2026-12-02'
---

## 概要

Databricksがモデル配信網の遅さを調査し、全転送が単一のHTTP/2接続に多重化されてフロー制御ウィンドウで頭打ちになっていたと特定した事例。接続の並列化で約15MB/sから約800MB/sになり、1.56TBのKimi-K3を約32分でアップロードできるようになった。

## 設計のポイント

- 長距離の大容量転送ではHTTP/2の多重化に頼らず、転送ごとに独立した接続とウィンドウを持たせる。
- モデルのファイルはワーカープールで並列にリージョン間コピーする。
- 帯域・ストレージ・CPU・メモリを段階ごとに計測して除外し、接続あたりのスループットで律速点を特定する。

## 使いどころ

- 大型モデルの重みを複数リージョンへ配る推論基盤チーム。
- 帯域に余裕があるのに大容量転送が遅い原因を調べる場面。
