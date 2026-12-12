---
type: announcement
title: GitHub CopilotでエージェントコーディングモデルGPT-6.3 Astraが一般提供
title_original: GPT-6.3 Astra in GitHub Copilot
company: GitHub
industry: cross-industry
cloud: []
patterns:
- ai-agent
- multi-model-routing
components:
- GitHub Copilot
- GPT-6.3 Astra
- Copilot CLI
- Copilot coding agent
outcome:
  type: productivity
source_id: github-changelog
source_name: GitHub Changelog
source_url: https://blog.github.com/changelog/2026-12-11-gpt-6-3-astra-in-github-copilot/
published_at: '2026-12-12'
---

## 概要

GitHub CopilotでOpenAIのGPT-6.3 Astraが一般提供された。エージェント型コーディングや長時間タスク、ターミナル作業向けで、GPT-6.2 Astraと同等以上の成果をより少ないトークン・ステップで出し、コードレビューでは実問題の検出数がGPT-6.1 Solの約2倍になったという。

## 設計のポイント

- モデルピッカーで複数のIDE・CLI・coding agentから同一モデルを選べ、モデルを差し替え可能な部品として扱っている。
- 管理者がモデルポリシーで有効化を制御でき、新モデルはデフォルトで自動有効になる。
- トークンとステップ数の削減を効果指標にして、エージェントのコスト効率を比較している。

## 使いどころ

- Copilot Business/Enterpriseの管理者が新モデルの導入可否をポリシーで統制したい場面。
- 長時間のエージェントタスクやコードレビューの品質・コストを改善したい開発チーム。
