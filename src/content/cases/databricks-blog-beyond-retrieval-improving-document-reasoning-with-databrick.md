---
type: case
title: 文書の文脈を保持してエージェントの文書推論精度を高める手法
title_original: 'Beyond retrieval: improving document reasoning with Databricks and NVIDIA'
company: Databricks
industry: cross-industry
cloud: []
patterns:
- rag
- document-processing
- context-engineering
- eval
components:
- Genie
- Databricks Parse API
- NVIDIA Nemotron 3.5 Embed 1B
- NVIDIA Object-Oriented Agents
outcome:
  type: quality
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/beyond-retrieval-improving-document-reasoning-databricks-and-nvidia
published_at: '2026-12-17'
---

## 概要

DatabricksとNVIDIAは、文脈付きインデックス、ドメイン固有の指示、永続Python実行の3手法を検証した。Genieに取り入れた結果、OfficeQA Pro V2の正答率が67.8%から79.0%に向上した。

## 設計のポイント

- 固定長チャンクではなく表や段落の要素単位で索引し、レポート名や見出しを付与して埋め込む。
- 改定値や欠損値の扱いなど、文書固有の慣習を指示として与える。
- 取得した情報はPythonの実行状態に保持して計算し、すべてをコンテキストに流さない。

## 使いどころ

- 財務報告書や規制提出書類に対する数値の質問応答を作るチーム。
- RAGの検索は当たるのに回答を誤る場合の改善。
