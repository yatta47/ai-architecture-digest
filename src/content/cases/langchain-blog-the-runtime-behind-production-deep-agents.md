---
type: guidance
title: 長時間エージェントの本番ランタイムに必要な耐久実行とメモリ
title_original: The runtime behind production deep agents
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- human-in-the-loop
- unified-runtime
components:
- Deep Agents
- LangGraph
- PostgreSQL
- Model Context Protocol
outcome:
  type: reliability
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/runtime-behind-production-deep-agents
published_at: '2026-12-14'
---

## 概要

ハーネスの下にある本番ランタイムの要件（耐久実行、メモリ、マルチテナント、HITL、可観測性）を解説。チェックポイント実行が土台で、PostgreSQLにメモリを置きオープンプロトコルで公開する。

## 設計のポイント

- チェックポイント実行で再起動や再デプロイをまたいで再開・再試行する。
- メモリを自前のPostgreSQLに置いて可視性を保つ。
- MCPやA2Aなどオープンな口でモデル非依存にする。

## 使いどころ

- 分〜時間単位で動き承認待ちを含むエージェントの本番化に効く。
