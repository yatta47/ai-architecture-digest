---
type: announcement
title: SARIFアップロードの処理完了をWebhookで通知するコードスキャン機能
title_original: Code scanning webhook for completed SARIF uploads
ai_relevant: false
company: GitHub
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-21-new-webhook-event-for-sarif-processing-completion/
published_at: '2026-12-21'
---

## 概要

GitHubのコードスキャンで、SARIFアップロードの処理が終わったことをcode_scanning_analysis Webhookのcompletedイベントで受け取れるようになった。APIをポーリングする必要がなく、成功時は解析結果のURL、失敗時は整形済みのエラーメッセージが届く。パブリックプレビューとして提供されている。
