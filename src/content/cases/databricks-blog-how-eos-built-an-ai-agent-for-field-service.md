---
type: case
title: 13万件超の過去事例と図面入りマニュアルを引用付きで検索するEOSの保守支援エージェント
title_original: How EOS built an AI agent for field service
company: EOS
industry: manufacturing
cloud: []
patterns:
- rag
- ai-agent
- document-processing
- eval
components:
- Databricks AI Search
- ai_parse_document
- Model Serving
- Unity Catalog
- MLflow
- Unity Gateway
- Databricks Apps
- OpenAI GPT-6 Luna
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-eos-built-ai-agent-field-service
published_at: '2026-12-15'
---

## 概要

産業用3DプリンタのEOSは、5システムに散在する保守知識を横断し、出典付きで回答するエージェントをDatabricksに構築した。1問あたり2〜15分を節約し、2026年の2.2万問超で推定730〜5,500時間の削減とする。

## 設計のポイント

- PDFは図表も説明文化して抽出し、固定ページ幅ではなく見出し単位で分割する。
- 6つの索引をハイブリッド検索で並列に引き、リランクしてからLLMに渡す。
- 提示する部品番号は製品構成と照合して検証し、全回答に出典リンクを付ける。
- 精度の大半はモデルではなくデータ整備と全回答の採点で作る。

## 使いどころ

- 知識が複数システムに分散するフィールドサービス部門。
- 図面の多い技術文書を扱うRAGを設計するチーム。
