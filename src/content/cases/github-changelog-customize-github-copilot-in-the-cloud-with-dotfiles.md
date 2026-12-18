---
type: announcement
title: dotfilesで個人のCopilotカスタマイズをクラウドに持ち込む
title_original: Customize GitHub Copilot in the cloud with dotfiles
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
components:
- GitHub Copilot
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-17-sync-your-copilot-customizations-to-the-cloud-with-dotfiles/
published_at: '2026-12-17'
---

## 概要

dotfilesリポジトリの.copilotディレクトリから、個人のスキル、カスタムエージェント、指示をクラウド上のCopilotが読み込めるようになった。どのクライアントから始めたセッションにも引き継がれる。

## 設計のポイント

- エージェントの個人設定はGit管理して環境間で同期する。
- リポジトリ共有の定義と個人の定義を分けて持つ。

## 使いどころ

- ローカルとクラウドで同じエージェント設定を使いたい開発者。
- 複数リポジトリをまたいで自分のスキルを再利用したい場面。
