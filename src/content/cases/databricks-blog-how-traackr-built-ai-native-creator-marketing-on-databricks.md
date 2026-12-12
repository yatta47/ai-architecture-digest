---
type: case
title: Traackrがクリエイターマーケ基盤をDatabricksの統一インテリジェンス層に再構築
title_original: How Traackr built AI-native creator marketing on Databricks
company: Traackr
industry: media
cloud: []
patterns:
- llm-gateway
- multi-model-routing
- ai-agent
- eval
- unified-transactional-analytical-storage
components:
- Databricks
- Unity Catalog
- Databricks Unity Gateway
- Genie
- Lakebase
- MCP server
outcome:
  type: productivity
source_id: databricks-blog
source_name: Databricks Blog
source_url: https://www.databricks.com/blog/how-traackr-built-ai-native-creator-marketing-databricks
published_at: '2026-12-11'
---

## 概要

クリエイターマーケティング基盤のTraackrが、約7か月でデータとAIの基盤をDatabricksに集約した。アプリ、API、MCPサーバー、AIエージェントが同じ指標定義を共有し、1.3千万人超のクリエイターのAIインサイトを提供する。繰り返し行う分析は数時間から30分に短縮した。

## 設計のポイント

- 指標定義を一箇所に集約し、アプリ・API・MCP・エージェントが同じ答えを返すようにして数値のずれを防ぐ。
- LLMゲートウェイ経由で、処理の種類ごと（大量分析・画像動画・長文脈・エージェント）にモデルを割り当てる。
- モデルの切り替えをコード変更なしで行え、別プロバイダーへの自動フォールバックで障害に備える。
- ドメイン別のGenieエージェントを、専用のゴールデンセットで評価し、日次のAIジャッジで品質低下を検知する。

## 使いどころ

- 複数のサーフェスで同じ指標をAIに使わせたい、データプロダクトのチーム。
- 複数モデルの使い分けとコスト・品質の可視化をゲートウェイで一元化したい企業。
