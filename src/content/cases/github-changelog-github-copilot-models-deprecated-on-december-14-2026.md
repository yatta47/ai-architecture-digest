---
type: announcement
title: GitHub Copilotの旧モデル廃止（2026年12月14日）と代替モデル
title_original: GitHub Copilot models deprecated on December 14, 2026
company: GitHub
industry: cross-industry
cloud: []
patterns:
- llmops
components:
- GitHub Copilot
- Claude Fable 5.2
- Claude Haiku 5.5
- Gemini 4
- Grok 4.7
outcome:
  type: reliability
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-15-github-copilot-models-deprecated-on-december-14-2026/
published_at: '2026-12-15'
---

## 概要

Claude Fable 5、Claude Haiku 4.5、Gemini 3.8 Flashなどが主要なCopilot機能で廃止された。モデル指定しているワークフローや連携は代替モデルへの更新が必要。

## 設計のポイント

- モデル名を固定した連携は廃止予定を追い、代替へ差し替えられるようにしておく。

## 使いどころ

- Copilotのモデルポリシーを管理する管理者や、モデル指定の自動化を持つチーム。
