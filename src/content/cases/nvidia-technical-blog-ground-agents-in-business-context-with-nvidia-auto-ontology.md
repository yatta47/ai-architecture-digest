---
type: guidance
title: NVIDIA Auto-Ontologyで分析エージェントに業務定義を与える
title_original: Ground Agents in Business Context with NVIDIA Auto-Ontology
company: NVIDIA
industry: cross-industry
cloud: []
patterns:
- context-engineering
- text-to-sql
- ai-agent
- eval
components:
- NVIDIA Auto-Ontology
- NVIDIA Agent Knowledge Foundation
- Model Context Protocol
- Apache Ossie
outcome:
  type: quality
source_id: nvidia-technical-blog
source_name: NVIDIA Technical Blog
source_url: https://developer.nvidia.com/blog/ground-agents-in-business-context-with-nvidia-auto-ontology/
published_at: '2026-12-16'
---

## 概要

業務概念を定義してデータに対応付けたオントロジーを分析エージェントに参照させるツール群の解説。データベースのメタデータから下書きを生成して専門家が確認し、SQLと根拠を添えて回答させる。

## 設計のポイント

- 自動生成した定義は下書きとし、専門家がレビューして認定したものを使う。
- 全スキーマをプロンプトに詰めず、必要な定義をMCPやRESTで検索させる。
- スキーマのみの基準と比べて回答精度の改善を評価する。
- 質問が固定で小規模なデータベースなら直接SQLで足りるかを先に判断する。

## 使いどころ

- 部門ごとに指標の定義が異なる組織の分析エージェント導入に向く。
- 複数のエージェントで同じ業務定義を共有したい場面に使える。
