---
type: guidance
title: 常時稼働・学習・権限統制を備えた永続エージェントの設計
title_original: Building Persistent Agents
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- eval
- guardrails
components:
- LangSmith
- LangChain
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/building-persistent-agents
published_at: '2026-12-08'
---

## 概要

単発タスクを超えて目標に向け常時稼働し、過去の実行から学ぶ「永続エージェント」を定義した。振る舞いを設計・観測・統制の3つの視点で捉え、LangSmithでの実現方法を示す。

## 設計のポイント

- コンテキストを管理するハーネスと信頼できるランタイム基盤で、手順を細かく指定せずに進捗を出させる。
- トレースと評価で、人の目に見えない所で動くエージェントの改善を追跡する。
- 権限と境界は決定論的に強制し、利用者ごとに許される操作を制御する。

## 使いどころ

- 長期目標を持つ業務エージェントを設計するチーム。
- エージェントの観測と権限統制を整備したいプラットフォーム担当。
