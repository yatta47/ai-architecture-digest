---
type: announcement
title: JetBrains版GitHub Copilotのエージェント自動化cron実行とMCP elicitation対応
title_original: Automations cron trigger and more in Copilot for JetBrains
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- human-in-the-loop
components:
- GitHub Copilot
- JetBrains IDE
- MCP
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-24-automations-cron-trigger-and-more-in-copilot-for-jetbrains/
published_at: '2026-12-24'
---

## 概要

JetBrains版GitHub Copilotが、自動化のcronトリガーと実行中の停止（プレビュー）、リモートセッション開始の拡充、MCP elicitationに対応した。インラインチャットからCopilot Chatへの引き継ぎや、Assisted approvalsの一般提供も含まれる。

## 設計のポイント

- 定期実行するエージェントタスクには、実行詳細から止められる停止手段を合わせて用意する。
- ツール実行の承認では可否だけでなく、拒否して理由を返す・コマンドをコピーして確認するといった介入手段を持たせる。
- ツール呼び出し中に追加入力が必要な場合は、MCP elicitationで会話内フォームやブラウザに誘導し、キャンセルや辞退も可能にする。

## 使いどころ

- JetBrains IDEで定型の開発タスクをエージェントに定期実行させたいチーム。
- 社内MCPサーバーをHTTPプロキシ環境下で利用したい企業の開発者。
