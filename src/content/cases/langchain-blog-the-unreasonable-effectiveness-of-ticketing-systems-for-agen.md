---
type: opinion
title: エージェントの連携基盤としてのチケットシステム
title_original: The unreasonable effectiveness of ticketing systems for agents
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- human-in-the-loop
- multi-agent-orchestration
components:
- LangChain
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/unreasonable-effectiveness-of-ticketing-systems-for-agents
published_at: '2026-12-06'
---

## 概要

チケットシステムが人とエージェント、エージェント同士の連携に有効だとする考察。評価と仕様、長期状態、非同期の人間介在を扱える。

## 設計のポイント

- 自動化したい作業はチケット化し、完了で閉じる。
- 似た独立タスクが多い業務に向く。

## 使いどころ

- カスタマーサポートなどの定型業務の自動化。
