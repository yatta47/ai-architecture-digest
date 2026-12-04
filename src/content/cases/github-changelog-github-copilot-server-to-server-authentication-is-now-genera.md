---
type: announcement
title: Copilotのサーバー間認証がGA、ユーザー資格情報なしでエージェントが組織名義で利用可能に
title_original: GitHub Copilot server-to-server authentication is now generally available
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- llmops
components:
- GitHub Copilot
- Copilot SDK
- GitHub Apps
outcome:
  type: risk-compliance
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-03-github-copilot-server-to-server-authentication-is-now-generally-available/
published_at: '2026-12-04'
---

## 概要

Copilot SDKで作ったサービスやエージェントが、短命のGitHub Appインストールトークンで組織に代わってリクエストできる機能が一般提供になった。利用は組織に帰属・課金され、モデルポリシーや予算管理が適用される。

## 設計のポイント

- 自律エージェントには個人の資格情報ではなく、短命のアプリ用トークンを使わせる。
- 利用をアプリ単位で帰属させ、停止やアンインストールでアクセスを遮断できるようにする。

## 使いどころ

- CIや社内サービスからCopilotを呼び出す自動化を組む開発基盤チーム。
- エージェントの利用量と権限を組織で統制したい管理者。
