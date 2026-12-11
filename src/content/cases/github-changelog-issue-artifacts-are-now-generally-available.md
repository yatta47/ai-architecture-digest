---
type: announcement
title: Issue artifactsがGA：エージェント成果物をIssueに添付して文脈にする
title_original: Issue artifacts are now generally available
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
components:
- GitHub Issues
- GitHub Copilot app
- GitHub CLI
- Slack
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-10-issue-artifacts-ga/
published_at: '2026-12-10'
---

## 概要

Issue artifactsが一般提供となり、計画・調査・リンク・可視化などエージェント生成物をIssueに添付できる。Copilotアプリでのセッション成果物の自動添付やSlackスレッドの添付、gh issue artifactコマンドによる操作に対応する。

## 設計のポイント

- エージェントの成果物を作業単位（Issue）に紐づけ、永続的な記録にする。
- 添付物を後続のコーディングエージェントの文脈として再利用する。
- CLIで他のエージェントやツールからも操作できる。

## 使いどころ

- 計画書やモックアップをIssueに残したい開発チーム。
- 複数エージェントが同じ作業文脈を共有する場面。
- Slackでの議論を作業項目へ引き継ぐとき。
