---
type: announcement
title: GitHubの新規アプリで期限付きユーザートークンを必須化
title_original: New GitHub Apps and OAuth apps require expiring user tokens
ai_relevant: false
company: GitHub
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: risk-compliance
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-04-require-expiring-user-tokens-for-new-github-apps-and-oauth-apps-ga-ga/
published_at: '2026-12-04'
---

## 概要

2027年1月5日以降に登録するGitHub AppsとOAuthアプリは、期限付きユーザーアクセストークンのみに対応し、無期限化のオプトアウトはできなくなる。トークンは8時間で失効しリフレッシュトークンで更新するため、アプリやSDKのリフレッシュ対応が必要で、発行済みトークンは影響を受けない。
