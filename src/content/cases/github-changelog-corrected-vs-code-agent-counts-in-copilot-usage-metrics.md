---
type: announcement
title: Copilot利用メトリクスのVS Codeエージェント二重計上を修正
title_original: Corrected VS Code agent counts in Copilot usage metrics
ai_relevant: false
company: GitHub
industry: cross-industry
cloud: []
patterns: []
components: []
outcome:
  type: quality
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-17-corrected-vs-code-agent-counts-in-copilot-usage-metrics/
published_at: '2026-12-18'
---

## 概要

VS Codeのエージェント編集がSDKと既存テレメトリの両方から報告され、Copilot利用メトリクスで二重計上されていた不具合が修正された。過去分は補正されないため、集計期間をまたぐ比較には注意が必要である。
