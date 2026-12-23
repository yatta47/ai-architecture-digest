---
type: guidance
title: LangSmith Managed Agentsでチーム共有のコーディングエージェントを作る
title_original: How to build a company coding agent
company: LangChain
industry: cross-industry
cloud: []
patterns:
- ai-agent
- human-in-the-loop
- context-engineering
components:
- LangSmith
- LangSmith Managed Agents
- Deep Agents
- Slack
- GitHub
- Claude Sonnet 5
outcome:
  type: productivity
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/how-to-build-a-company-coding-agent
published_at: '2026-12-22'
---

## 概要

チーム全員で共有し、Slackや定期実行で依頼を受けてPRを作るコーディングエージェントの構築手順を解説する。誰の権限で動くか、何に承認が必要か、実行をどう追跡するかが設計の要点になる。

## 設計のポイント

- 指示、スキル、サンドボックス、ミドルウェアなどの機能を別ファイルに分けて定義する。
- スキルは名前と説明だけを先に読み込み、必要時に本文を読んで文脈の肥大を防ぐ。
- 共有システムへの操作は権限を絞り、機微な操作は人の承認を必須にし、全実行をトレースする。

## 使いどころ

- 社内向けの共有コーディングエージェントを立ち上げるプラットフォームチーム。
- Slackからの小さな不具合修正や機能追加を自動化したい場合。
