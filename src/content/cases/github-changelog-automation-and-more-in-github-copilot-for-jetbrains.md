---
type: announcement
title: JetBrains版Copilotに定期自動タスクとモデル選択の拡充
title_original: Automation and more in GitHub Copilot for JetBrains
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
components:
- GitHub Copilot
- JetBrains IDE
- Microsoft Foundry
- Azure OpenAI
- MCP
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://github.blog/changelog/2026-11-30-automation-and-more-in-github-copilot-for-jetbrains
published_at: '2026-11-30'
---

## 概要

JetBrains版GitHub Copilotに、定期実行できる自動化（プレビュー）とCopilot agentでのFoundry・Azure OpenAIモデル利用が加わった。MCPサーバ統合のGA化やセッション安定性の改善も含まれる。

## 設計のポイント

- カスタムエージェントに優先モデル一覧を持たせ、利用可能な最初のモデルを自動で使わせる。

## 使いどころ

- IDEで定型作業をエージェントに定期実行させたい開発者。
- 自社契約のAzureモデルをCopilot agentで使いたい組織。
