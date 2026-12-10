---
type: announcement
title: 指示ファイル・スキル・MCPを管理できるVisual StudioのCopilot 11月更新
title_original: GitHub Copilot in Visual Studio — November update
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- context-engineering
- human-in-the-loop
components:
- GitHub Copilot
- Visual Studio 2026
- MCP
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-07-github-copilot-in-visual-studio-november-update-2/
published_at: '2026-12-07'
---

## 概要

Visual StudioのGitHub Copilotが11月更新で、コンテキスト・権限・ツールをより細かく制御できるようになった。指示ファイル、スキル、MCPサーバーの管理に加え、クラッシュダンプ解析、Gitコンフリクト解消、プルリクエストの変更グループ化に対応する。

## 設計のポイント

- 会話モードごとにツール権限を分け、MCPツールやスキルは個別に有効・無効を切り替える。
- コンフリクトの自動解消は判断理由を要約し、人が確認してからステージとマージを行う。

## 使いどころ

- 組織の指示やツール構成を統制しながらIDEでエージェントを使う開発チーム。
- 大きなプルリクエストのレビューを効率化したい場面。
