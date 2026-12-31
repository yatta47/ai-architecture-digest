---
type: case
title: 3,000人の開発者向けにClaudeをワークフローで束ねた自律開発基盤EngOS
title_original: 'Claude Beyond Code Generation: Architecting Autonomous Engineering at Scale'
company: Salesforce
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- event-driven
- human-in-the-loop
components:
- Claude
- EngOS
- GUS
outcome:
  type: productivity
source_id: salesforce-engineering-blog
source_name: Salesforce Engineering Blog
source_url: https://engineering.salesforce.com/claude-beyond-code-generation-architecting-autonomous-engineering-at-scale/
published_at: '2026-12-30'
---

## 概要

SalesforceがClaudeの軽量オーケストレーション層EngOSを構築し、作業チケットのイベントを起点に開発ワークフローを実行する。暫定結果では作業項目の56%で人の検証付きのPR自動生成を達成し、一部チームは最大5倍の生産性向上を報告した。

## 設計のポイント

- 実行対象や使うスキルはAIの意図解釈に任せず、作業管理システムの構造化フィールドから決定的に導く。
- 多数の依頼を作業の種類で整理し、少数の共通ワークフロー（72ユースケースを9本）に集約する。
- 独立開発されたスキルは、サブエージェント実行・コンテキストフック・ルーティング分離で協調させる。
- リポジトリ既存のワークフローへ委譲し、コンテキストは必要時に遅延ロードする。

## 使いどころ

- 多数のチームや既存スキルを抱え、AIコーディングを組織標準の工程にしたい開発基盤チーム。
- チケット駆動で機能開発・バグ修正・調査を自動実行したい組織。
