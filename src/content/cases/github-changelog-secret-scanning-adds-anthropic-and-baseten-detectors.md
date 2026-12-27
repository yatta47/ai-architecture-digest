---
type: announcement
title: GitHubシークレットスキャンがAnthropic・Basetenなどの認証情報検出に対応
title_original: Secret scanning adds Anthropic and Baseten detectors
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
source_url: https://blog.github.com/changelog/2026-12-26-secret-scanning-adds-anthropic-and-baseten-detectors/
published_at: '2026-12-26'
---

## 概要

GitHubのシークレットスキャンに、AnthropicのOAuthトークン・クライアントシークレット、Baseten APIキー、LogicMonitor SCIMトークン、Stone PagamentosのAPIキーの検出が追加された。AnthropicのOAuth関連シークレットはプッシュ保護の既定ブロック対象になり、公開リポジトリで見つかったBasetenのキーは失効・ローテーションできるよう同社へ通知される。
