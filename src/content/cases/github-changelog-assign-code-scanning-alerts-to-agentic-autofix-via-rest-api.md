---
type: announcement
title: コードスキャンのアラートをREST APIでエージェント自動修正に割り当て
title_original: Assign code scanning alerts to agentic autofix via REST API
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- ci-cd
components:
- GitHub REST API
- agentic autofix
- GitHub Code Security
- GitHub Advanced Security
outcome:
  type: risk-compliance
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-16-assign-code-scanning-alerts-to-agentic-autofix-with-github-rest-api/
published_at: '2026-12-16'
---

## 概要

同じリポジトリのコードスキャンアラートを最大25件まで、REST APIで1つのエージェント自動修正セッションに割り当てられるようになった。画面上の操作と同じ流れを自動化できる。

## 設計のポイント

- 関連するアラートをまとめて1セッションに渡し、非同期のキュー受付(202)として扱う。
- 呼び出しには書き込み権限とアラート管理権限を必須にする。

## 使いどころ

- 脆弱性の修正依頼を自動化したいセキュリティ担当や基盤チームに向く。
