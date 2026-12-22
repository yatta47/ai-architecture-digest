---
type: announcement
title: GitHub CopilotでClaude Opus 5.6とSonnet 5.6が一般提供
title_original: Claude Opus 5.6 and Claude Sonnet 5.6 in GitHub Copilot
company: GitHub
industry: cross-industry
cloud: []
patterns:
- llmops
components:
- GitHub Copilot
- Claude Opus 5.6
- Claude Sonnet 5.6
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-21-claude-opus-5-6-and-claude-sonnet-5-6-in-github-copilot/
published_at: '2026-12-21'
---

## 概要

Claude Opus 5.6とSonnet 5.6がGitHub Copilotの各クライアントで順次利用可能になった。Opus 5.6はデータ保持が既定で必要で、ZDR対象外の組織では管理者が有効化するまでオフになる。

## 設計のポイント

- データ保持を伴うモデルは既定オフにし、管理者が通知を確認してから有効化する。
- モデルの利用可否は組織のポリシー設定で一元管理する。

## 使いどころ

- Copilotのモデル利用を統制するEnterprise/Businessの管理者。
- エージェント型コーディングのモデル選定をする開発者。
