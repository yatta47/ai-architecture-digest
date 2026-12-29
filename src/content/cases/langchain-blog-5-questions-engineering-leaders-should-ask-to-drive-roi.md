---
type: guidance
title: コーディングエージェントの費用対効果を測る5つの問い
title_original: 5 Questions Engineering Leaders Should Ask to Drive ROI
company: LangChain
industry: cross-industry
cloud: []
patterns:
- llmops
- cost-optimization
- multi-model-routing
components:
- LangSmith
- Claude Code
outcome:
  type: cost
source_id: langchain-blog
source_name: LangChain Blog
source_url: https://www.langchain.com/blog/engineering-leaders-roi
published_at: '2026-12-29'
---

## 概要

コーディングエージェントの支出を「完了タスク単価」と「マージ済みPR単価」で成果に結び付けて測る考え方を示す記事。LangChain社内ではClaude Code支出の約半分がPRに至らず、その多くは調査作業だという。

## 設計のポイント

- 支出を作業種別・チーム・リポジトリ・ユーザーに帰属させ、PRの成否と突き合わせる。
- PRに至らない支出は分類器で調査と無駄に仕分ける。
- モデル選定は個人任せにせず、組織の既定値で適正化する。

## 使いどころ

- エージェント利用料の説明責任を負う開発マネージャー。
- 利用ログとPRデータを結合した計測基盤を作るプラットフォームチーム。
