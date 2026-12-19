---
type: guidance
title: ワークスペースに常駐する永続エージェントの設計パターン集
title_original: Patterns for building persistent agents
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- memory-consolidation
- multi-agent-orchestration
components:
- LangSmith Managed Agents
- Slack
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/patterns-for-building-persistent-agents
published_at: '2026-12-19'
---

## 概要

Slackなどに常駐し、長期タスクの追跡や定期実行、記憶、サブエージェントへの委任を行う永続エージェントの作り方を解説する記事。LangSmith Managed Agentsの要素を組み合わせ、ウォッチモード・ゴール・ハートビート・ドリーミング・エージェントスウォームなどのパターンを示している。

## 設計のポイント

- 全メッセージで起動するウォッチモードでは、有用な返答がないときに[quiet]を返すルールを指示に書き、出しゃばりを抑える。
- 後で確認する処理は一回限り(分指定)と定期実行(cron)を1つのスケジューリングツールにまとめ、実行時に返信の要否を再判断させる。
- 長期タスクは目的・完了条件・状態を持つゴールとしてユーザーメモリに保存し、1本のハートビートループでまとめて前に進める。
- 作業中のメモを別のドリーミングジョブで整理し、長期記憶へ統合する。

## 使いどころ

- 毎回メンションしなくても必要な場面で支援するチーム向けSlackエージェントを作りたい開発者。
- 日次ブリーフやメール確認のような反復業務をエージェントに任せたいチーム。
- 1回の応答で終わらない長期タスクを追跡させたい場面。
