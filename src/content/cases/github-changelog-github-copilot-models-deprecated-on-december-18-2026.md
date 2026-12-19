---
type: announcement
title: GitHub CopilotでKimi K3とMAI-Code-1.1-Flashが廃止
title_original: GitHub Copilot models deprecated on December 18, 2026
company: GitHub
industry: cross-industry
cloud: []
patterns:
- llmops
components:
- GitHub Copilot
- Kimi K3
- MAI-Code-1.1-Flash
outcome:
  type: reliability
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-18-github-copilot-models-deprecated-on-december-18-2026/
published_at: '2026-12-18'
---

## 概要

2026年12月18日付で、GitHub Copilotの全機能からKimi K3とMAI-Code-1.1-Flashが廃止された。代替はそれぞれKimi K3.1 ProとMAI Code 2 Flashで、Business/Enterpriseの管理者はモデルポリシーで有効化が必要な場合がある。

## 設計のポイント

- モデル廃止を前提に、ワークフローや連携先のモデル指定を差し替えられるようにしておく。
- 組織利用では代替モデルのポリシー有効化を移行手順に含める。

## 使いどころ

- 廃止モデルを指定したワークフローを持つ開発者。
- Copilotのモデルポリシーを管理する組織管理者。
