---
type: case
title: がん診療記録から研究変数をLLM抽出する大規模パイプライン
title_original: Scaling oncology data extraction with Databricks
company: Flatiron Health
industry: healthcare
cloud:
- aws
patterns:
- document-processing
- llmops
- eval
- parallel-execution
components:
- Databricks
- Ray
- Amazon Bedrock
- Declarative Automation Bundles
- Databricks SDK
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/scaling-oncology-data-extraction-databricks
published_at: '2026-12-02'
---

## 概要

Flatiron HealthはLLMで臨床ノートや報告書から研究用変数を抽出し、専門アブストラクターのラベルを基準に品質を検証している。DatabricksとRayにより、月次抽出は約250万人の患者規模に拡大した。

## 設計のポイント

- 専門家が付けたラベルをモデルの構築と評価の基準にし、人手の品質水準に照らして検証する。
- パイプラインごとに専用の一時クラスタをコードで定義して起動し、終了後に破棄してワークロードを分離する。
- 同じ抽出コードをRayで数千件のチャートから全コホートまでそのまま実行できるようにする。
- インフラ管理とアプリケーションコードの境界を明確にし、MLエンジニアがTerraformに触れずに計算資源を制御できるようにする。

## 使いどころ

- 大量の非構造化文書から規制当局や顧客の品質要求を満たすデータを抽出したいチーム。
- 少人数で数日かかる大規模バッチ推論を複数並行して運用したい組織。
