---
type: announcement
title: リポジトリ全体のAIスキャンを週次で自動実行
title_original: Weekly scheduled AI scans for repositories
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ci-cd
components:
- AI Scan for repositories
- GitHub Code Security
- GitHub Actions
outcome:
  type: risk-compliance
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-16-code-scanning-automatic-triggers-for-full-repo-ai-scans-public-preview/
published_at: '2026-12-16'
---

## 概要

GitHubのAI Scan for repositoriesを、デフォルトブランチに対して週次で自動実行できるようになった（パブリックプレビュー）。実行ごとにCode SecurityのAIクレジットとActionsの実行時間を消費する。

## 設計のポイント

- 定期スキャンは週内に分散させ、オンデマンド実行中は週次分をスキップして二重実行を避ける。

## 使いどころ

- 手動起動に頼らず継続的にコードの脆弱性を点検したいセキュリティ管理者。
