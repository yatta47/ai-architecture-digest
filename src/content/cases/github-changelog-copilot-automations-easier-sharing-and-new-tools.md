---
type: announcement
title: Copilot Automationsの共有機能とIssue/PR artifacts連携
title_original: 'Copilot Automations: easier sharing and new tools'
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- ci-cd
components:
- GitHub Copilot
- GitHub Issues
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-15-copilot-automations-easier-sharing-and-new-tools/
published_at: '2026-12-15'
---

## 概要

プロンプト・トリガー・ツールを組み合わせたAutomationをリポジトリ間でコピーしたりリンクで共有できる。IssueやPRのartifactsも読み書きでき、バグ再現の自動化などができる。

## 設計のポイント

- 許可したツールだけでクラウド上で自律実行させる。
- 共有時はスナップショットとして複製する。

## 使いどころ

- バグ報告の再現を自動化したいチームに向く。
