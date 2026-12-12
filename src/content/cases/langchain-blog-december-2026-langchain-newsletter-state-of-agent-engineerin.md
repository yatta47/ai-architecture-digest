---
type: announcement
title: LangChain 2027年版エージェントエンジニアリング調査とLangSmith新機能
title_original: 'December 2026: LangChain Newsletter'
company: LangChain
industry: cross-industry
cloud: []
patterns:
- eval
- llmops
- ai-agent
components:
- LangSmith
- LangSmith Managed Agents
- LangSmith Engine
outcome:
  type: quality
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/december-2026-langchain-newsletter
published_at: '2026-12-12'
---

## 概要

LangChainの月次ニュースレター。1,100人超への調査で、セキュリティが本番導入の最大の障壁（33%）で、評価は87%が使う一方、本番の品質劣化を検知できる自信があるのは12%だった。Managed AgentsやEngine Goalsなどの新機能と、Cogent Securityの事例も紹介している。

## 設計のポイント

- エージェントのトレースを自動レビューし、手元の評価が見逃す失敗を拾う運用が紹介されている（週5万件超のトレースで1週間に本番課題3件を検出）。
- 評価を導入するだけでなく、本番での回帰検知まで含めて設計する必要がある。
- 業務文脈・メモリ・専門家の知見を扱うナレッジエンジニアリングを、エージェント開発の柱に据えている。

## 使いどころ

- エージェントを本番投入する前に、評価体制の成熟度を同業の調査結果と比べたいチーム。
- LangSmithで永続エージェントの運用や改善の自動化を検討している開発者。
